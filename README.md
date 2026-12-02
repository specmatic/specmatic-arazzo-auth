# Specmatic Arazzo Authentication Sample

This sample shows four FastAPI services with different authentication requirements, tested individually against their
OpenAPI contracts and together through a Specmatic Arazzo workflow. All four APIs also require mutual TLS (mTLS).

![API request flow](assets/api-flow.gif)

![Specmatic Arazzo workflow](assets/specmatic-workflow.gif)

## Services

| API       | Local URL                                        | Operations                              | Application authentication                                                             |
|-----------|--------------------------------------------------|-----------------------------------------|----------------------------------------------------------------------------------------|
| Location  | [https://localhost:8001](https://localhost:8001) | `GET /location`                         | Static bearer token                                                                    |
| Products  | [https://localhost:8002](https://localhost:8002) | `GET /products`                         | OAuth password grant, `products:read`                                                  |
| Orders    | [https://localhost:8003](https://localhost:8003) | `POST /orders`, `GET /orders/{orderId}` | OAuth client credentials with `client_secret_basic`; `orders:create` and `orders:read` |
| Inventory | [https://localhost:8004](https://localhost:8004) | `PUT /inventory`                        | JWT bearer grant with `private_key_jwt`; `inventory:reserve`                           |

The OpenAPI contracts are in [`spec/openapi`](spec/openapi). Each API is an independent FastAPI application under [
`services`](services).

## Arazzo Workflow Composition

This sample demonstrates how multiple Arazzo workflows can be composed into a single business workflow.
The order placement process is split into two reusable workflows, `GetProducts` and `DispatchOrder`, which are orchestrated by the parent `PlaceOrder` workflow.

### GetProducts workflow

Specification: [`GetProducts.arazzo.yaml`](spec/arazzo/GetProducts.arazzo.yaml)

Retrieves the products available at a user's location.

**Inputs**

| Input | Description |
| --- | --- |
| `getLocation.userEmail` | Email address of the user. |

**Steps**

1. `GET /location` — Looks up the user by email.
2. `GET /products` — Retrieves products using the location code obtained from the previous step.

**Outputs**

| Output | Description |
| --- | --- |
| `userId` | Identifier of the user. |
| `userLocationCode` | Location code of the user. |
| `availableProducts` | List of products available at the location. |

### DispatchOrder workflow

Specification: [`DispatchOrder.arazzo.yaml`](spec/arazzo/DispatchOrder.arazzo.yaml)

Handles order creation, inventory reservation, and order status retrieval.

**Inputs**

| Input | Description |
| --- | --- |
| `createOrder.requestId` | Unique request identifier. |
| `createOrder.userId` | Identifier of the user placing the order. |
| `createOrder.productId` | Identifier of the product being ordered. |
| `createOrder.inventory` | Inventory value of the selected product. |

**Steps**

1. `POST /orders` — Creates an order using the supplied inputs.
2. `PUT /inventory` — Reserves inventory using the generated order ID.
3. `GET /orders/{orderId}` — Retrieves the final order details.

**Outputs**

| Output | Description |
| --- | --- |
| `orderId` | Identifier of the created order. |
| `orderStatus` | Final status of the order. |

### PlaceOrder workflow

Specification: [`PlaceOrder.arazzo.yaml`](spec/arazzo/PlaceOrder.arazzo.yaml)

The parent workflow composes `GetProducts` and `DispatchOrder` into an end-to-end order placement process.

**Inputs**

| Input | Description |
| --- | --- |
| `getProducts.getLocation.userEmail` | Email address of the user. |
| `dispatchOrder.createOrder.requestId` | Unique request identifier. |

The remaining inputs required by `DispatchOrder` are obtained from the outputs of `GetProducts`.

**Workflow references**

The two Arazzo documents are registered under `sourceDescriptions` with `type: arazzo`.
Instead of referencing individual API operations using `operationId`, the steps reference the nested workflows using `workflowId`.

**Steps**

1. **getProducts**
   - Executes the `GetProducts` workflow with the supplied user email.
   - Ends the parent workflow if no products are available.
   - Extracts the user ID, product ID, and inventory for the first available product.

2. **dispatchOrder**
   - Executes the `DispatchOrder` workflow.
   - Receives the request ID from the parent workflow inputs.
   - Receives the user ID, product ID, and inventory from the preceding step.

**Outputs**

| Output | Source workflow |
| --- | --- |
| `userId` | `GetProducts` |
| `userLocationCode` | `GetProducts` |
| `availableProducts` | `GetProducts` |
| `orderId` | `DispatchOrder` |
| `orderStatus` | `DispatchOrder` |

### Example inputs

The example inputs are defined in [`PlaceOrder.arazzo_input.json`](spec/arazzo/PlaceOrder.arazzo_input.json).

Two examples demonstrate the different execution paths.

**`DEFAULT`**

- Uses the Bengaluru user (`blr@specmatic.io`).
- Executes both nested workflows.
- Creates an order, reserves inventory, and retrieves the final order status.

**`getProducts.availableProductsIsArrayEmpty`**

- Uses the Delhi user (`del@specmatic.io`).
- Executes only the `GetProducts` workflow.
- Ends the parent workflow when no products are available.
- Skips `DispatchOrder`, without creating an order.

## Authentication

The application-level credentials and token flows differ by API:

- **Location:** the workflow reads a static bearer token from Commerce Vault.
- **Products:** Commerce Keycloak exchanges the sample username and password for a token with the `products:read` scope.
- **Orders:** Commerce Keycloak issues tokens through the client credentials grant. The client authenticates at the
  token endpoint with `client_secret_basic`; create and read operations use separate scopes.
- **Inventory:** Inventory Keycloak uses the JWT bearer grant. The client signs a grant assertion and authenticates
  separately with `private_key_jwt`, using keys stored in Identity Vault.

> Protected operations return `401 Unauthorized` for a missing or invalid token and `403 Forbidden` when a valid token
> lacks the required scope. The local Keycloak token endpoints use HTTP; API calls use HTTPS with mTLS.

The workflow runner configuration in [`tests/workflow/arazzo/specmatic.yaml`](tests/workflow/arazzo/specmatic.yaml)
defines Specmatic Vault profiles and binds the appropriate security profile to each Arazzo step. The service contract
suites have their own Specmatic configuration under `tests/contract/<service>`.

Supporting services used by the sample:

| Component          | Local URL                                      | Purpose                                            |
|--------------------|------------------------------------------------|----------------------------------------------------|
| Commerce Keycloak  | [http://localhost:9002](http://localhost:9002) | Issues Products and Orders tokens                  |
| Inventory Keycloak | [http://localhost:9001](http://localhost:9001) | Issues Inventory tokens                            |
| Commerce Vault     | [http://localhost:8200](http://localhost:8200) | Stores the Location token and Commerce credentials |
| Identity Vault     | [http://localhost:8201](http://localhost:8201) | Stores Inventory signing keys                      |
| PostgreSQL         | `localhost:5432`                               | Stores users, products, orders, and inventory      |

## HTTPS and mTLS

All four APIs serve HTTPS and require a client certificate signed by the sample CA. They share one server certificate
and key; clients use the separate shared client certificate and key. The `/healthz` endpoints also require mTLS.
Application bearer or OAuth authentication is still required for protected API operations after the TLS handshake
succeeds.

The demo fixtures are in [`certs`](certs). Check the health endpoint with `curl`:

```shell
curl --fail \
  --cacert certs/ca.crt \
  --cert certs/client.crt \
  --key certs/client.key \
  https://localhost:8001/healthz
```

Specmatic uses the client identity from `certs/specmatic-client.jks`. The same JKS is configured for the Arazzo workflow
and Studio.

These certificates and keys are demo-only material. Do not reuse them outside this sample. To generate a fresh set, run
`bash scripts/generate_demo_certs.sh`; this requires OpenSSL and Java `keytool` and replaces the certificate fixtures in
`certs`.

## Run the tests

Requirements:

- Docker Engine with Docker Compose
- Python 3.13
- [`uv`](https://docs.astral.sh/uv/)
- Docker access to `specmatic/enterprise:latest` for Specmatic runs

From the project directory, install the locked Python dependencies:

```shell
uv sync --locked
```

Run all Python auth checks, four provider contract suites, mTLS checks, and the Arazzo workflow:

```shell
uv run --locked pytest tests -v -s
```

Run an individual provider suite or the workflow:

```shell
uv run --locked pytest tests/contract/location -v -s
uv run --locked pytest tests/contract/products -v -s
uv run --locked pytest tests/contract/orders -v -s
uv run --locked pytest tests/contract/inventory -v -s
uv run --locked pytest tests/workflow/arazzo -v -s
```

Pytest starts the required Docker services and waits for their health checks. Specmatic runs in containers attached to
the Compose network. If pytest started the stack, it stops it when the test session ends. Test settings and default
endpoints are in [`.env.test`](.env.test); local overrides can go in `.env`.

## Test reports

Reports are written under `build/reports/specmatic/`:

- Arazzo workflow outputs: `build/reports/specmatic/arazzo/html/workflow_outputs.json`; the HTML report is
  `build/reports/specmatic/arazzo/html/index.html`.
- Each API contract suite writes an HTML report to `build/reports/specmatic/<service>/test/html/index.html` and a CTRF
  JSON report to `build/reports/specmatic/<service>/test/ctrf/ctrf-report.json`, where `<service>` is `location`,
  `products`, `orders`, or `inventory`.

## Run the sample in Specmatic Studio

Start the APIs, their dependencies, and Studio:

```shell
docker compose --profile studio up --build -d
```

Open [http://localhost:9000/_specmatic/studio](http://localhost:9000/_specmatic/studio) to access Studio. Stop the stack with:

```shell
docker compose --profile studio down -v --remove-orphans
```

## Project files

- `spec/openapi/` — the four OpenAPI contracts.
- `spec/arazzo/` — the Arazzo workflows and sample inputs.
- `tests/contract/` — per-service Specmatic suites and Python auth checks.
- `tests/workflow/arazzo/` — Specmatic configuration and test for the workflow.
- `scripts/` — database seeding, Keycloak and Vault setup, and demo certificate generation.

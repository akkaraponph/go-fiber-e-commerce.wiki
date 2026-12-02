# Request Flow and Composition

## Composition roots

Wiring happens in three places and nowhere else:

1. **`cmd/main.go`** reads configuration, builds the Fiber app, opens the database and calls `AppContainer`.
2. **`internal/adapters/app/registration.go`** (`AppContainer`) creates the `/v1` group, optionally installs `DevAuth`, then registers modules.
3. **`internal/modules/<name>/module.go`** builds one module's hexagon: repository, then service, then handler.

```go
// internal/adapters/app/registration.go (abridged)
v1 := app.Group("/v1")
if configs.DEV_AUTH {
    v1.Use(middleware.DevAuth())
}
carts := shoppingcart.Register(v1, db) // returns the cart module's public api.Checkout
order.Register(v1, db, carts)          // order receives it as a dependency
```

```go
// internal/modules/order/module.go
func Register(r fiber.Router, db *gorm.DB, carts cartapi.Checkout) {
    repo := persistence.NewOrderRepository(db)
    svc := service.NewOrderService(repo, cartclient.New(carts), transactors.NewTransactorRepo(db))
    httpadapter.NewOrderHandler(svc).Register(r)
}
```

Registration order matters: the cart module is registered first because the order module needs the contract it returns.

## Authentication at the edge

`internal/adapters/http/middleware` provides:

- `RequireUser()`: answers 401 unless an identity is on the request. Both modules mount their routes behind it.
- `UserID(c)`: reads the identity for handlers, which pass it to use cases as `actor`.
- `DevAuth()`: trusts the `X-User-ID` header. It is enabled only when `DEV_AUTH=true` and exists so the API can be exercised before real authentication is built. **Never enable it where clients are untrusted.**

With `DEV_AUTH` off (the default in `env-sample`) and no real authenticator, every module route answers 401.

The core never sees the header or the middleware. It only receives an `actor uuid.UUID`.

## Anatomy of a request: `POST /v1/orders/checkout`

```mermaid
sequenceDiagram
    participant Client
    participant H as HTTP handler (driving adapter)
    participant S as orderService (application)
    participant Tx as Transactor
    participant CR as cartclient (CartReader)
    participant Cart as cart service (api.Checkout)
    participant Repo as OrderRepository (GORM)
    participant DB as PostgreSQL

    Client->>H: POST /v1/orders/checkout (X-User-ID in dev)
    H->>S: Checkout(ctx, actor)
    S->>Tx: WithinTransaction(ctx, fn)
    Tx->>DB: BEGIN, ctx now carries the tx
    Tx->>S: fn(ctx)
    S->>CR: CheckoutActiveCart(ctx, actor)
    CR->>Cart: CheckoutActive(ctx, actor)
    Cart->>DB: complete newest active cart (in the same tx)
    Cart-->>CR: Snapshot(lines)
    CR-->>S: []CartLine
    S->>S: domain.NewOrder(actor, lines)
    S->>Repo: Create(ctx, order)
    Repo->>DB: INSERT order + items (in the same tx)
    S-->>Tx: nil
    Tx->>DB: COMMIT
    H-->>Client: 201 Created, order JSON
```

If any step returns an error (no active cart, empty cart, invalid line, insert failure) the transaction rolls back, including the cart completion. The user keeps an active cart and no order exists.

## Error path

Core errors are sentinel values defined in `domain` and `ports`. The handler's `mapErr` converts them to HTTP statuses (see [Ports and Adapters](Ports-and-Adapters)). Errors it does not recognise go to `configs.ErrorHandler`, which renders `{"error":{"code","message"}}`.

## Startup flags

`DB_RUN_MIGRATION` and `DB_RUN_SEEDER` control database work at startup. Read `internal/adapters/database` before running against a database with data you care about.

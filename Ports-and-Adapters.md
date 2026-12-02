# Ports and Adapters

This page lists every port and adapter in the two modules. Source files are linked by path.

## Order module (`internal/modules/order`)

### Inbound port

`ports.OrderService` in `application/ports/ports.go`. Every method takes the acting user and returns `ErrNotFound` for orders the actor does not own, so ownership checks cannot be forgotten by an adapter.

| Method | Purpose |
| --- | --- |
| `Create(ctx, actor, CreateOrderInput)` | Create a pending order from a total in minor units |
| `GetByID(ctx, actor, id)` | Fetch one of the actor's orders |
| `List(ctx, actor, limit, offset)` | Page through the actor's orders; limit clamped to 1..100 (default 20) |
| `Cancel(ctx, actor, id)` | Move a pending order to cancelled |
| `Checkout(ctx, actor)` | Turn the actor's active cart into an order, atomically |

### Outbound ports

| Port | Responsibility | Implemented by |
| --- | --- | --- |
| `OrderRepository` | `Create`, `FindByID`, `List` (per owner), `UpdateStatus(from, to)` | `adapters/persistence` (GORM) |
| `CartReader` | `CheckoutActiveCart(ctx, owner)` returns cart lines | `adapters/cartclient` |
| `Transactor` | `WithinTransaction(ctx, fn)` | `internal/adapters/transactors` |

`UpdateStatus` is a compare-and-set: it updates only when the stored status still equals `from`, otherwise it returns `ErrConflict`. That makes concurrent cancel and pay safe without a read lock.

### Driving adapter

`adapters/http/order_handler.go` registers, under `/v1/orders`, behind `middleware.RequireUser()`:

| Route | Use case |
| --- | --- |
| `POST /orders/` | `Create` |
| `GET /orders/` | `List` (`limit`, `offset` query parameters) |
| `POST /orders/checkout` | `Checkout` |
| `GET /orders/:id` | `GetByID` |
| `POST /orders/:id/cancel` | `Cancel` |

`mapErr` translates core errors to HTTP statuses:

| Core error | HTTP |
| --- | --- |
| `ports.ErrNotFound` | 404 |
| `service.ErrInvalidInput`, `domain.ErrInvalidLine` | 400 |
| `domain.ErrInvalidTransition`, `ports.ErrConflict` | 409 |
| `ports.ErrEmptyCart`, `ports.ErrNoActiveCart` | 422 |
| anything else | passed on to the global error handler |

### Domain

`domain.Order` is the aggregate. `domain.NewOrder(owner, lines)` computes line and order totals and rejects empty input, non-positive quantity, negative price and `int64` overflow. `Order.Transition(next)` enforces the state machine:

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> paid
    pending --> cancelled
    paid --> shipped
    shipped --> delivered
```

Only `Create`, `Checkout` and `Cancel` are exposed as use cases today; the later transitions exist in the domain for future use cases.

## Shopping cart module (`internal/modules/shopping_cart`)

| Role | Type | File |
| --- | --- | --- |
| Inbound port | `ports.CartService` (`Create`, `GetByID`, `AddItem`, plus `api.Checkout`) | `application/ports/ports.go` |
| Outbound port | `ports.CartRepository` (`Create`, `FindByID`, `AddItem`, `CheckoutActive`) | `application/ports/ports.go` |
| Driving adapter | Fiber handler: `POST /carts/`, `GET /carts/:id`, `POST /carts/:id/items` | `adapters/http` |
| Driven adapter | GORM repository and models | `adapters/persistence` |
| Published contract | `api.Checkout` | `api/api.go` |

`CartRepository.AddItem` merges quantity into an existing line for the same product and variant and returns `ErrNotActive` if the cart is not active. `CheckoutActive` completes the user's newest active cart atomically and returns it with its items.

## Persistence mapping

Each module's `adapters/persistence/models.go` defines GORM models (`OrderModel`, `OrderItemModel`, `CartModel`, `CartItemModel`) with unexported mapper functions (`toModel`/`toDomain` and equivalents). The domain never sees GORM tags. `internal/adapters/database/migration.go` auto-migrates those models.

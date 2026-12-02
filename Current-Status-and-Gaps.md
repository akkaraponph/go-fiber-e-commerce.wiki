# Current Status and Gaps

This project is a reference example. This page lists where the code follows the hexagonal rules and where it does not yet.

## What follows the pattern

- `order` and `shopping_cart` are complete vertical slices: domain, inbound and outbound ports, service, HTTP adapter, GORM adapter and composition root.
- Both modules are registered under `/v1` from `AppContainer` and their models are in the migration list.
- Domain types carry no persistence tags; GORM models and mappers are in the adapters.
- Cross-module use goes through `shopping_cart/api` and `order/adapters/cartclient`.
- Checkout is atomic through a context-carried transaction.

## Known gaps

| Gap | Detail |
| --- | --- |
| No real authentication | Only the `DEV_AUTH` header shim exists. With it off, module routes return 401. |
| Legacy shared domain | `internal/core/domain` types such as `User` still carry GORM and validation tags, and the migration list uses the user type directly. They are not yet moved behind module boundaries. |
| Unused router wrapper | `routers.NewRoute` is created in `AppContainer` but not used for feature routes. |
| Prices come from the client | `AddItem` accepts `unit_price_minor` from the request. A real system would resolve prices from a product module. There is no product, payment or inventory module yet. |
| Orders only partly drive the lifecycle | The domain models `paid`, `shipped` and `delivered`, but no use case triggers them yet. |
| Kafka | `docker-compose.yaml` defines Kafka and Zookeeper, but no producer or consumer is wired in the application. |
| Worker image | `Dockerfile.worker` refers to an entry point that does not exist. |
| Docs drift | `architecture.md` in the repository predates the module wiring and still says the modules are not connected (and quotes an old body limit). Check the code. |

## Suggested next steps

1. Replace `DevAuth` with a real authentication adapter that sets the user id the same way `middleware.SetUserID` does.
2. Move the `user` types behind a module with its own domain, ports and adapters.
3. Add a product module and have the cart obtain prices through its `api`.
4. Add use cases for payment and fulfilment transitions on the order.
5. Introduce events (outbox plus Kafka) only when a concrete flow needs them.

# Testing Strategy

The hexagon lets each layer be tested with the cheapest tool that proves its behaviour.

| Layer | How it is tested | Needs |
| --- | --- | --- |
| Domain | Plain unit tests on `NewOrder`, `Transition` and similar (`order/domain/order_domain_test.go`) | nothing |
| Application service | Unit tests with in-memory fakes of the outbound ports (`application/service/*_test.go`) | nothing |
| Driving adapter (HTTP) | `app.Test(httptest.NewRequest(...))` against a Fiber app with a stub of the inbound port | nothing |
| Driven adapter (persistence) | Integration tests against a real PostgreSQL | `TEST_DB_URL` |

## Service tests: fake the ports

`order_service_test.go` defines `fakeRepo`, `fakeCarts` and `fakeTx`. `fakeTx` runs the function and records whether it returned an error, which stands in for a rollback. This is enough to prove:

- invalid input is rejected before anything is stored;
- one user cannot read or cancel another user's order (`ErrNotFound`, not "forbidden");
- list paging is clamped and scoped to the actor;
- checkout failures (no cart, empty cart) roll back;
- cancelling a non-pending order returns `ErrInvalidTransition`.

## Adapter tests: stub the inbound port

HTTP handler tests build `fiber.New(fiber.Config{ErrorHandler: configs.ErrorHandler})`, register the handler on a group and replace the service with a stub. They assert status codes and bodies, which verifies the error mapping and routing without any business logic.

## Persistence tests: real database

`shopping_cart/adapters/persistence/cart_repository_integration_test.go` checks behaviour that only a real database can prove, such as `AddItem` merging quantities safely under concurrent calls. These tests **skip** when `TEST_DB_URL` is unset.

> Point `TEST_DB_URL` only at a disposable database. The tests create the `uuid-ossp` extension and auto-migrate tables.

## Running

```bash
go test ./...                     # unit tests; integration tests skip
TEST_DB_URL='postgres://...' go test ./internal/modules/...   # include persistence tests
make test                         # go test ./... -cover
```

## Rule for new code

Every new use case gets a service test with fakes covering success and each error branch. Every new adapter gets a boundary test at its own edge: HTTP status mapping for handlers, a real-database test for anything involving SQL semantics, transactions or concurrency.

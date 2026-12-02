# Project Layout

```text
cmd/main.go                          process entry point
internal/
  adapters/                          shared, application-wide adapters
    app/registration.go              AppContainer: composes /v1 and registers modules
    database/                        GORM/PostgreSQL connection, migrations, seeders
    http/middleware/                 shared Fiber middleware (RequireUser, DevAuth)
    http/routers/                    router wrapper
    transactors/                     transaction helper (context-carried *gorm.DB)
  core/domain/                       shared domain types not yet moved into modules
  modules/
    order/
      module.go                      composition root: Register(router, db, carts)
      domain/                        entities and rules, no Fiber or GORM
      application/
        ports/                       inbound + outbound interfaces, sentinel errors
        service/                     use cases implementing the inbound port
      adapters/
        http/                        Fiber driving adapter
        persistence/                 GORM driven adapter, models and mappers
        cartclient/                  driven adapter onto the cart module's public API
    shopping_cart/
      module.go                      composition root: Register(router, db) api.Checkout
      api/                           the cart module's published contract for other modules
      domain/  application/{ports,service}/  adapters/{http,persistence}/
pkg/                                 shared config, helpers, logging, utils
```

## The dependency rule

```mermaid
flowchart TD
    A["adapters (http, persistence, cartclient)"] --> B["application (ports, service)"]
    B --> C["domain"]
    M["module.go / registration.go / main.go<br/>(composition roots)"] --> A
    M --> B
```

Allowed imports, from the outside in:

| Package | May import | Must not import |
| --- | --- | --- |
| `domain` | standard library, `uuid` | `application`, `adapters`, Fiber, GORM |
| `application/ports` | its own `domain` | Fiber, GORM, adapters |
| `application/service` | its own `domain` and `ports` | Fiber, GORM, adapters |
| `adapters/*` | its own `ports` and `domain`, Fiber/GORM, shared adapters | other modules' `domain` or `adapters` |
| `module.go` | everything in its own module, other modules' `api` packages | other modules' internals |

## Why the module is one Go module

Everything under `internal/` belongs to the root Go module. Modules are separated by package boundaries and review discipline, not by deployment. Splitting later into services means replacing an in-process adapter (such as `cartclient`) with a network one; the application core does not change.

## Shared code outside the modules

- `internal/core/domain` holds older shared domain types (users, products, coupons and others). Some carry GORM and validation tags, so they do **not** yet follow the rule above. See [Current Status and Gaps](Current-Status-and-Gaps).
- `internal/adapters/transactors` is shared infrastructure that module adapters import. See [Transactions](Transactions).
- `pkg` holds configuration, pagination, logging and utilities. The `order` module defines its own small `Page[T]` type because the generic GORM-based pagination helper cannot be used from the application layer without importing GORM.

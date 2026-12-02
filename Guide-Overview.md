# Project Guide: Building Go APIs with Hexagonal Architecture

A practical guide for building a **Public API** or a **Backend for Frontend (BFF)** in Go with Fiber v3, using the same hexagonal structure as this repository. The conventions come from the `order` and `shopping_cart` modules; the two worked examples (a `wishlist` Public API module and a `storefront` BFF module) were written for this guide and compiled and unit-tested against Fiber v3.7.0, the version in this repo's `go.mod`.

| Page | Read it when |
| --- | --- |
| **This page** | Choosing between a Public API and a BFF, and learning the workflow both share |
| [Guide: Public API](Guide-Public-API) | Clients you do not control: partners, mobile apps in the wild, third parties |
| [Guide: BFF](Guide-BFF) | A server that exists to serve one frontend (web, iOS, admin) by composing other services |
| [Guide: Cross-Cutting Concerns](Guide-Cross-Cutting-Concerns) | Config, auth, errors, validation, timeouts, observability, shutdown |
| [Guide: Checklists and Anti-Patterns](Guide-Checklists-and-Anti-Patterns) | Reviewing a design or a pull request |

New to the pattern? Read [Hexagonal Architecture Overview](Hexagonal-Architecture-Overview) and [Ports and Adapters](Ports-and-Adapters) first.

## Public API or BFF?

| Question | Public API | BFF |
| --- | --- | --- |
| Who are the clients? | Many, external, on their own release schedule | One frontend that your team ships |
| What is the contract shaped around? | Resources and business capabilities | Screens and user journeys |
| Where does business logic live? | In this service (domain and application layers) | In upstream services. The BFF composes and shapes |
| Main driven adapters | Database, message broker, other modules | HTTP/gRPC clients to upstream services |
| Typical data flow | One request, one use case, one store | One request, several upstream calls in parallel |
| Main failure mode | Bad data, concurrency, abuse | Slow or failing upstream, partial results |
| Compatibility burden | Very high; breaking changes hurt strangers | Moderate; you can ship backend and frontend together |
| Versioning | In the path (`/v1`), additive changes only | Often unversioned or loosely versioned; coordinated releases |

They are not exclusive. A common shape is a Public API (or several internal services) at the bottom and a BFF per channel on top. The BFF's driven adapters are clients of the Public API's contract.

```mermaid
flowchart LR
    Web[Web app] --> BFFW[Web BFF]
    Mobile[Mobile app] --> BFFM[Mobile BFF]
    Partner[Partner systems] --> PUB
    BFFW --> PUB[Public API<br/>orders, carts, wishlist]
    BFFM --> PUB
    BFFW --> CAT[Catalog service]
    PUB --> DB[(PostgreSQL)]
```

Both are built from the same hexagon. Only the **driven side** and the **rules about what belongs in the core** differ.

## The workflow both guides follow

1. **Name the bounded context.** One module under `internal/modules/<name>`. If you cannot describe it in one sentence, split it.
2. **Write the domain.** Plain Go types, constructors that enforce invariants, domain errors. For a BFF this is thin: view models.
3. **Declare the ports** in `application/ports`: one inbound interface (one method per use case or screen), one small outbound interface per dependency, sentinel errors, doc comments for behavioural contracts.
4. **Implement the use cases** in `application/service`. This is where ownership, orchestration, timeouts and degradation policy live.
5. **Write the driven adapters.** GORM repository, HTTP client, gRPC client. They translate between the outside world's types and your ports.
6. **Write the driving adapter.** The Fiber handler: parse, call the inbound port, map errors to statuses, render.
7. **Compose** in `module.go`, then register the module in `internal/adapters/app/registration.go`.
8. **Test at each layer** ([Testing Strategy](Testing-Strategy)).

The order matters. Domain and ports come first so that transport and storage choices cannot shape the core.

## Rules that never change

- `domain` and `application` import neither Fiber nor GORM nor `net/http` clients.
- Handlers contain no business logic: parse, call, map, render.
- Every use-case method takes `ctx` first and the acting user explicitly. Identity is an argument, never read from a global or a header inside the core.
- Core errors are sentinel values. Only the adapter that owns a transport maps them to that transport's codes.
- Wiring happens only in `module.go`, `registration.go` and `cmd/main.go`.
- Another module is reached only through its published `api` package or a port-shaped client (see [Cross-Module Communication](Cross-Module-Communication)).

## Project skeleton to start from

```text
cmd/main.go                          config -> Fiber -> database -> AppContainer -> Listen
internal/
  adapters/
    app/registration.go              the only place modules are listed and ordered
    http/middleware/                 RequireUser, DevAuth (replace with real auth), request id, etc.
    database/                        connection, migrations
    transactors/                     transaction-in-context helper
  modules/<name>/
    module.go  api/  domain/  application/{ports,service}/  adapters/{http,persistence,<upstream>client}/
pkg/configs                          environment, Fiber app, global ErrorHandler
```

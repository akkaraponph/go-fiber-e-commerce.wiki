# go-fiber-e-commerce Wiki

A reference e-commerce application in **Go**, **Fiber v3**, **GORM** and **PostgreSQL**, written to illustrate **Hexagonal Architecture** (Ports and Adapters). It is a teaching example, not a production-ready shop.

## Hexagonal architecture guide

| Page | What it covers |
| --- | --- |
| [Hexagonal Architecture Overview](Hexagonal-Architecture-Overview) | The idea, the vocabulary, and how this repo maps onto it |
| [Project Layout](Project-Layout) | Directory tour and the dependency rule |
| [Ports and Adapters](Ports-and-Adapters) | Every inbound and outbound port in the order and cart modules, and who implements them |
| [Request Flow and Composition](Request-Flow-and-Composition) | Startup wiring and what happens to a request |
| [Cross-Module Communication](Cross-Module-Communication) | How `order` talks to `shopping_cart` without sharing internals |
| [Transactions](Transactions) | Keeping use cases atomic without leaking GORM into the core |
| [Testing Strategy](Testing-Strategy) | What gets tested at which layer |
| [Adding a New Module](Adding-a-New-Module) | Step-by-step recipe |
| [Current Status and Gaps](Current-Status-and-Gaps) | Honest list of what is and is not finished |

## Project guide: building Go APIs

| Page | What it covers |
| --- | --- |
| [Guide Overview](Guide-Overview) | Public API vs BFF, the shared workflow and the rules that never change |
| [Guide: Public API](Guide-Public-API) | Contract design, status codes, ownership, concurrency, plus a worked `wishlist` module |
| [Guide: BFF](Guide-BFF) | Composing upstream services per screen, required vs optional calls, plus a worked `storefront` module |
| [Guide: Cross-Cutting Concerns](Guide-Cross-Cutting-Concerns) | Config, auth, validation, errors, timeouts, idempotency, observability, shutdown |
| [Guide: Checklists and Anti-Patterns](Guide-Checklists-and-Anti-Patterns) | Review checklists and common mistakes |

## Quick facts

- One Go module, one process, one binary. Modules are packages, not microservices.
- Bounded contexts live in `internal/modules/<name>`: currently `order` and `shopping_cart`.
- Routes are mounted under `/v1`; module routes require an authenticated user.
- Go and dependency versions are in `go.mod`; configuration keys are in `env-sample`.

> These pages describe the code as it is in the repository. When the code and these pages disagree, the code wins. Please update the wiki.

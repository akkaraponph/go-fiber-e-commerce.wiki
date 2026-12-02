# Hexagonal Architecture Overview

## The idea

Hexagonal Architecture (Alistair Cockburn, also called *Ports and Adapters*) keeps business logic at the centre and pushes every external technology to the edge. The core does not know whether it is called from HTTP, a CLI or a test, or whether data lives in PostgreSQL or a map in memory.

- A **port** is an interface owned by the core. It states what the core offers or needs.
- An **adapter** is code at the edge that plugs into a port and translates to or from a technology.
- Dependencies point **inward**: adapters import the core; the core never imports adapters.

## Two kinds of ports

| | Inbound (driving) port | Outbound (driven) port |
| --- | --- | --- |
| Direction | Outside world calls the core | Core calls the outside world |
| Declared as | The use-case interface | A repository, gateway or client interface |
| Implemented by | The application service | An adapter (database, other module, external API) |
| Called by | A *driving adapter*, e.g. an HTTP handler | The application service |

## Map of the idea onto this repo

```mermaid
flowchart LR
    subgraph Driving["Driving adapters"]
        H["Fiber HTTP handler<br/>adapters/http"]
    end
    subgraph Core["Module core"]
        IP(["Inbound port<br/>OrderService"])
        S["Application service<br/>application/service"]
        D["Domain<br/>Order, Status, NewOrder"]
        OP1(["Outbound port<br/>OrderRepository"])
        OP2(["Outbound port<br/>CartReader"])
        OP3(["Outbound port<br/>Transactor"])
    end
    subgraph Driven["Driven adapters"]
        P["GORM repository<br/>adapters/persistence"]
        C["cartclient<br/>adapters/cartclient"]
        T["transactors<br/>internal/adapters/transactors"]
    end
    H --> IP
    IP -.implemented by.-> S
    S --> D
    S --> OP1
    S --> OP2
    S --> OP3
    OP1 -.implemented by.-> P
    OP2 -.implemented by.-> C
    OP3 -.implemented by.-> T
```

Concretely, for the `order` module:

| Hexagonal concept | In this repo |
| --- | --- |
| Domain | `internal/modules/order/domain`: `Order`, `OrderItem`, `Status`, `NewOrder`, `Order.Transition` |
| Inbound port | `ports.OrderService` in `application/ports/ports.go` |
| Application service | `service.NewOrderService` in `application/service` |
| Outbound ports | `ports.OrderRepository`, `ports.CartReader`, `ports.Transactor` |
| Driving adapter | `adapters/http` (Fiber v3 handler) |
| Driven adapters | `adapters/persistence` (GORM), `adapters/cartclient`, shared `internal/adapters/transactors` |
| Composition root | `module.go` for the module, `internal/adapters/app/registration.go` for the application, `cmd/main.go` for the process |

## Why it is worth the ceremony

- **Business rules are testable without infrastructure.** Service tests use in-memory fakes of the outbound ports. No database or HTTP server is needed.
- **Technology is replaceable at the edge.** Swapping GORM for another store, or adding gRPC next to HTTP, touches adapters only.
- **Boundaries are explicit.** Another module can use only what a module chooses to publish (see [Cross-Module Communication](Cross-Module-Communication)).

## Rules of thumb used here

1. `domain` and `application` never import Fiber or GORM.
2. Ports are declared by the side that *needs* them, next to the use case, not next to the implementation.
3. Domain structs are plain Go types. GORM models and the mapping to and from domain types live in `adapters/persistence`.
4. Wiring happens only in composition roots (`module.go`, `registration.go`, `cmd/main.go`).
5. Errors cross layers as sentinel errors owned by the inner layer. The outer adapter decides how to present them (for example, HTTP status codes).

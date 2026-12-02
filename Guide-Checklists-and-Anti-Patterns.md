# Guide: Checklists and Anti-Patterns

## New module checklist (Public API or BFF)

**Core**
- [ ] The module has a one-sentence purpose and its own `internal/modules/<name>`
- [ ] `domain` imports only the standard library and small value libraries such as `uuid`
- [ ] Invariants are enforced in constructors and methods, not in handlers
- [ ] `application/ports` has one inbound interface, small outbound interfaces and sentinel errors
- [ ] Every port method takes `ctx` first; use cases take the acting user explicitly
- [ ] Services depend on port interfaces only, and the constructor returns the inbound port

**Adapters**
- [ ] GORM models and mappers are private to `adapters/persistence`
- [ ] Upstream DTOs are private to their client adapter
- [ ] Foreign errors are translated into port errors at the adapter boundary
- [ ] The handler has one `mapErr`; unknown errors fall through to the global handler
- [ ] Routes sit behind `RequireUser()` (or a documented public exception)

**Wiring**
- [ ] `module.go` is the only place the module's pieces are connected
- [ ] The module is registered in `registration.go` after the modules it needs
- [ ] Models are added to the migration list (Public API)
- [ ] Other modules are reached through an `api` package or a client adapter

**Verification**
- [ ] Domain tests for rules and edge cases (overflow, empty input, transitions)
- [ ] Service tests with fakes for success and each error branch
- [ ] Handler tests with a stubbed service asserting status codes
- [ ] Integration test for SQL semantics, uniqueness and concurrency (`TEST_DB_URL`)
- [ ] BFF: tests for required failure, optional failure and timeout
- [ ] `gofmt`, `go vet ./...`, `go build ./...`, `go test ./...` pass

## Pull request review questions

1. Could this code compile if Fiber were replaced? If not, which layer is leaking?
2. Who checks that the actor may touch this resource, and would a second adapter be covered?
3. What happens on retry, and on two concurrent requests?
4. Where is the transaction boundary, and does every repository in it join the transaction in `ctx`?
5. What does the client see on each error, and is any internal detail exposed?
6. For a BFF: which upstreams are required, what is each timeout, and what does the screen show when one is down?
7. For a Public API: is this change additive within the current version?

## Anti-patterns

| Anti-pattern | Why it hurts | Instead |
| --- | --- | --- |
| Handler calls GORM directly | Business logic untestable without a database; logic duplicated per adapter | Handler calls the inbound port; the repository is an outbound port |
| Service imports `gorm` or `fiber` | The hexagon has leaked; fakes become impossible | Move the dependency behind a port or into an adapter |
| GORM tags and JSON tags on one struct used everywhere | Schema changes become API breaks | Domain struct, GORM model and response DTO, mapped at adapter edges |
| Reading `c.Get("X-User-ID")` inside a use case path | Identity depends on transport | Middleware sets identity; pass `actor` as an argument |
| Ownership check only in the handler | A second adapter or job bypasses it | Check in the service (`owned`) |
| One giant repository interface | Every fake grows; unrelated changes collide | Small ports per use case need |
| Importing another module's `domain` or `adapters` | Modules cannot evolve or be split | Use its `api` package behind your own port |
| Module registered by `init()` side effects | Hidden order and wiring | Explicit `Register` calls in `registration.go` |
| Returning raw upstream errors or DTOs from a BFF | Leaks internals; couples the frontend to upstreams | Map to port errors and view models in the adapter |
| Sequential upstream calls in a BFF | Latency is the sum of all calls | Parallel calls, per-call timeouts |
| Business rules in a BFF | Two sources of truth | Push the rule upstream; keep presentation policy only |
| No timeout on outgoing calls | One slow upstream exhausts the server | `context.WithTimeout` per call and a client-level cap |
| Global package variables read in services | Hidden coupling, hard to test | Pass values through constructors |
| Generic `PATCH /orders/:id` that sets any field | Bypasses the state machine | Intent-named endpoints that call domain transitions |
| Test only through HTTP | Slow, and failures are hard to localise | Pyramid: domain, service, adapter, a few integration tests |

## When the hexagon is too much

The pattern costs interfaces, mappers and wiring. For a throwaway script, a single CRUD table with no rules, or a prototype, a flat package is fine. Use the full structure when there are real rules, several adapters (HTTP plus jobs, or database plus upstream services), a team that will grow the code, or a need to test logic quickly. The reference modules in this repo are deliberately small so the pattern is visible; scale it to the complexity you actually have.

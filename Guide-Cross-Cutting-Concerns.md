# Guide: Cross-Cutting Concerns

Concerns that touch every request, and where each belongs in the hexagon. Rule of thumb: **transport concerns live in adapters and middleware; policy lives in the application service; invariants live in the domain.**

| Concern | Lives in | Why |
| --- | --- | --- |
| TLS, CORS, security headers, body limits | Fiber config and middleware | Transport only |
| Authentication (who is this) | Middleware, sets identity | Core receives `actor`, never a header |
| Authorization (may they) | Application service | Must hold for every driving adapter |
| Input shape (JSON parses, ids are UUIDs) | HTTP adapter | Wire-format concern |
| Input invariants (quantity > 0, no overflow) | Domain constructors | True regardless of caller |
| Error to status mapping | One `mapErr` per driving adapter | Core stays transport-neutral |
| Transactions | Service decides, `Transactor` port implements | See [Transactions](Transactions) |
| Timeouts and cancellation | `context.Context` end to end | Every port takes `ctx` |
| Logging, request id, metrics | Middleware, adapters | Core stays quiet and testable |

## Configuration

`pkg/configs` reads environment variables and an optional `.env` through Viper into package variables (`DB_URL`, `DEV_AUTH`, `SERVER_HTTP_PORT`, and others; `env-sample` lists them). Rules:

- Read configuration **only** in composition roots and adapters. The application and domain take values as constructor parameters (for example the per-call timeout passed to the BFF service).
- Never commit secrets. Keep `env-sample` free of real values.
- Validate configuration at startup and fail fast, rather than at first use.

## Authentication

1. A middleware validates the credential (session cookie, bearer JWT, API key) and calls `middleware.SetUserID(c, id)`.
2. `RequireUser()` rejects requests without an identity (401).
3. Handlers read `middleware.UserID(c)` and pass it as `actor` to the use case.

This repo ships only `DevAuth`, which trusts the `X-User-ID` header when `DEV_AUTH=true`. Replacing it with a real authenticator is a change to one adapter; modules do not change because they only know `UserID` and `RequireUser`. Fiber v3's `keyauth` middleware is a starting point for API keys; for JWT or sessions write a small adapter that ends in `SetUserID`.

For a Public API also decide on scopes or roles. Resolve them in middleware into a plain value (such as a `Principal` carrying id and scopes) and let the **service** check the scope it needs.

## Authorization

Put the check where the data is loaded. The pattern in `order_service.go`:

```go
func (s *orderService) owned(ctx context.Context, actor, id uuid.UUID) (*domain.Order, error) {
    o, err := s.repo.FindByID(ctx, id)
    if err != nil { return nil, err }
    if o.CreatedBy != actor { return nil, ports.ErrNotFound }
    return o, nil
}
```

Every read and mutation goes through `owned`. For list endpoints, scope the query by owner in the repository call (`List(ctx, owner, ...)`), not by filtering afterwards.

## Validation

Three layers, each with one job:

1. **Adapter**: does the body parse, is the id a UUID? Return 400.
2. **Application service**: is this request allowed to proceed (clamp paging, reject nil actor)?
3. **Domain**: can this object exist? Constructors such as `NewOrder` reject empty lines, non-positive quantities, negative prices and overflow.

Do not duplicate rules across layers. If two adapters would need the same check, it belongs in the domain.

## Errors

- Define sentinel errors in `domain` (rule violations) and `ports` (infrastructure-independent outcomes such as `ErrNotFound`, `ErrConflict`).
- Wrap with `fmt.Errorf("...: %w", err)` to add context; test with `errors.Is`.
- Adapters translate foreign errors into port errors (`gorm.ErrRecordNotFound` becomes `ports.ErrNotFound`; an upstream 503 becomes `ports.ErrUnavailable`).
- The handler's `mapErr` turns port and domain errors into `*fiber.Error`. Anything else falls through to `configs.ErrorHandler`, which logs it and returns a generic 500.

## Timeouts, cancellation and body limits

- Always pass `c.Context()` from the handler into the service, and `ctx` into GORM (`db.WithContext(ctx)`) and outgoing requests (`http.NewRequestWithContext`). A disconnected client then stops the work.
- Set `ReadTimeout`, `WriteTimeout` and `IdleTimeout` in `fiber.Config`; `Shutdown` does not close keep-alive connections, so a zero `ReadTimeout` can stall shutdown.
- Set `BodyLimit` to what the largest legitimate request needs (this repo uses 1 MiB).
- For long operations prefer returning `202 Accepted` and a status resource over a very long request.

## Idempotency

Retries are inevitable (mobile networks, BFF retries, impatient users).

- Naturally idempotent: `GET`, `PUT`, `DELETE`, and writes with a unique constraint (the wishlist example's `ON CONFLICT DO NOTHING`).
- For `POST` that creates something with side effects (checkout, payment), accept an idempotency key header and store the key with the result so a repeat returns the original response. Fiber v3 has an `idempotency` middleware for the HTTP layer (its default header is `X-Idempotency-Key`; pick one name and document it); for money-moving use cases also enforce it in the data model.
- Make state changes compare-and-set so a replay or race cannot apply twice.

## Observability

- Add `requestid` middleware and log the id on every line; forward it to upstreams.
- Log in adapters and at the global error handler, not inside domain code.
- Count and time requests by route and status; for a BFF also by upstream and outcome (ok, timeout, error, degraded).
- Add liveness and readiness endpoints. Fiber v3's `healthcheck` middleware defaults to `/livez`, `/readyz` and `/startupz`; make readiness check the dependencies you cannot work without.

## Graceful shutdown

On `SIGTERM`: stop accepting connections, let in-flight requests finish within a deadline, then close the database. Fiber offers `ShutdownWithContext` and `ShutdownWithTimeout`. Note that this repo's `cmd/main.go` currently calls `Listen` directly with no signal handling; add it before running in a container orchestrator.

## Database and migrations

- GORM models and their mappers stay in `adapters/persistence`.
- Migrations are listed in `internal/adapters/database/migration.go`. AutoMigrate adds tables and columns but does not safely perform every change (drops, type changes, backfills). For production schemas use versioned migrations.
- Integration tests need a disposable database via `TEST_DB_URL`.

## Security checklist for a public deployment

- [ ] `DEV_AUTH` is off and a real authenticator is in place
- [ ] CORS origins are an explicit allow-list, not `*`
- [ ] Rate limiting per identity and per IP
- [ ] Body, header and timeout limits set
- [ ] Ownership checked in every service method
- [ ] No internals in error responses (keep the generic 500)
- [ ] Secrets only from environment or a secret manager
- [ ] Security headers (Fiber's `helmet`) and HTTPS at the edge

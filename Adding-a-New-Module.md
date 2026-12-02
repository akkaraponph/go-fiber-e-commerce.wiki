# Adding a New Module

A recipe for a new bounded context, for example `payment`. Copy the shape of `internal/modules/shopping_cart`, the smaller of the two.

## 1. Create the skeleton

```text
internal/modules/payment/
  module.go
  api/                  # only if other modules need to call it
  domain/
  application/
    ports/
    service/
  adapters/
    http/
    persistence/
```

## 2. Domain first

Write plain Go structs and the rules that belong to them (constructors that validate, state transitions, money arithmetic). No Fiber, GORM, JSON framework glue or context. Define domain errors here.

## 3. Declare ports in `application/ports`

- An **inbound** `PaymentService` interface: one method per use case, each taking `ctx` and the `actor` where ownership matters.
- **Outbound** interfaces for everything the use cases need: `PaymentRepository`, gateways, clients of other modules, `Transactor` if you need atomicity.
- Sentinel errors for conditions callers must distinguish (`ErrNotFound`, `ErrConflict`).
- Doc comments for behavioural contracts, such as "must join a transaction carried by ctx".

## 4. Implement the use cases in `application/service`

A struct holding only port interfaces, a `New...` constructor returning the inbound port, and no imports of Fiber or GORM. Enforce ownership and validation here, not in handlers.

## 5. Write the adapters

- `adapters/persistence`: GORM models with tags, `TableName`, `toModel` and `toDomain` mappers, and a repository obtaining its connection through `transactors.HelperExtractTx(ctx, db)`. Translate `gorm.ErrRecordNotFound` into your `ErrNotFound`.
- `adapters/http`: a handler holding the inbound port, routes behind `middleware.RequireUser()`, and one `mapErr` function that turns core errors into HTTP statuses.

## 6. Compose in `module.go`

```go
func Register(r fiber.Router, db *gorm.DB /*, deps from other modules' api packages */) {
    repo := persistence.NewPaymentRepository(db)
    svc := service.NewPaymentService(repo, transactors.NewTransactorRepo(db))
    httpadapter.NewPaymentHandler(svc).Register(r)
}
```

If other modules need to use yours, return a narrow interface from `api` (as `shoppingcart.Register` does) rather than the service itself.

## 7. Register and migrate

- Call `payment.Register(v1, db, ...)` from `AppContainer` in `internal/adapters/app/registration.go`, after any module it depends on.
- Add the GORM models to `internal/adapters/database/migration.go`. Consider existing data; AutoMigrate does not handle every change safely.

## 8. Test

Follow [Testing Strategy](Testing-Strategy): domain tests, service tests with fakes, handler tests with a stubbed service, and an integration test for any non-trivial SQL.

## Checklist

- [ ] `domain` and `application` import neither Fiber nor GORM
- [ ] Ports live in `application/ports` and are small
- [ ] Other modules are reached only through their `api` package
- [ ] Wiring only in `module.go` and `registration.go`
- [ ] Ownership enforced in the service; not-found returned for foreign records
- [ ] `gofmt`, `go build ./...`, `go test ./...` pass

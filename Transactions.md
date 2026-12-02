# Transactions

## The problem

Checkout must complete the cart **and** create the order, or do neither. In a hexagon the use case should own that decision, but the application layer must not import GORM or hold a `*gorm.DB`.

## The solution: a transaction carried by `context.Context`

The approach follows [Clean transactions in hexagon](https://www.kaznacheev.me/posts/en/clean-transactions-in-hexagon/).

1. The application declares a tiny outbound port:

   ```go
   type Transactor interface {
       WithinTransaction(ctx context.Context, fn func(ctx context.Context) error) error
   }
   ```

2. `internal/adapters/transactors` implements it with GORM. `WithinTransaction` starts a transaction, stores the `*gorm.DB` in the context (`InjectTx`) and passes that context to `fn`. Returning `nil` commits; returning an error, or panicking, rolls back.
3. Every repository obtains its connection with `HelperExtractTx(ctx, db)`, which returns the transaction from the context if present and the base connection otherwise. Repositories therefore join the transaction without knowing one exists.
4. If the context already carries a transaction, GORM runs the nested call as a savepoint, so nesting is safe.

```go
// application/service: the use case decides what is atomic
err := s.tx.WithinTransaction(ctx, func(ctx context.Context) error {
    lines, err := s.carts.CheckoutActiveCart(ctx, actor) // cart repo joins the tx
    ...
    return s.repo.Create(ctx, o)                          // order repo joins the tx
})
```

```go
// adapters/persistence: join the transaction if there is one
func (r *orderRepository) conn(ctx context.Context) *gorm.DB {
    return transactors.HelperExtractTx(ctx, r.db).WithContext(ctx)
}
```

## Contract for port authors

Port doc comments state it explicitly: `OrderRepository` "must join a transaction carried by ctx", and `api.Checkout.CheckoutActive` "joins a transaction carried by ctx so the caller can roll the completion back". Any new adapter that implements such a port must honour this, or atomicity silently breaks.

## Concurrency without long locks

- `OrderRepository.UpdateStatus(id, from, to)` is a compare-and-set (`WHERE id = ? AND status = ?`) and returns `ErrConflict` when zero rows change.
- `CartRepository.AddItem` merges into an existing line and is covered by a concurrency test against PostgreSQL.
- `CheckoutActive` is atomic with respect to concurrent `AddItem` and other `CheckoutActive` calls.

## Caveat

The transaction spans two modules because they share one process and one database. That is a deliberate simplification of this example. See [Cross-Module Communication](Cross-Module-Communication).

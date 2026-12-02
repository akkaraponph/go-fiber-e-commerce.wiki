# Cross-Module Communication

Bounded contexts should not reach into each other's tables, domain types or adapters. In this repo, `order` needs the contents of a user's cart at checkout. Here is how that is done.

## The pattern

```mermaid
flowchart LR
    subgraph Order["order module"]
        OS["orderService"] --> CRP(["ports.CartReader"])
        CC["adapters/cartclient"]
        CRP -.implemented by.-> CC
    end
    subgraph Cart["shopping_cart module"]
        API(["api.Checkout"])
        CS["cartService"]
        API -.implemented by.-> CS
    end
    CC --> API
```

1. **The cart module publishes a contract.** `shopping_cart/api` defines `Checkout`, `Snapshot`, `Line` and `ErrNoActiveCart`. Its doc comment says: other modules may import this package, never the cart's domain or adapters.
2. **The order module defines what it needs.** `ports.CartReader` speaks the order module's language (`CartLine` with product, quantity and unit price in minor units).
3. **An adapter translates between the two.** `order/adapters/cartclient` implements `CartReader` by calling `api.Checkout` and converting `Snapshot` lines to `ports.CartLine`. It also converts `cartapi.ErrNoActiveCart` into `ports.ErrNoActiveCart`, so the order core never depends on a cart type.
4. **The composition root connects them.** `shoppingcart.Register` returns the `api.Checkout`; `order.Register` receives it as a parameter.

This is an *anti-corruption layer* in miniature. The cart can rename fields or change its internals freely as long as `api` stays stable, and the order core remains unaware that carts exist as a separate module.

## Why not import the cart service directly?

- The order service would depend on the cart's types and error values.
- Tests would need cart fakes instead of a three-line `CartReader` fake.
- Splitting the modules into services later would force changes in the order core.

## Evolving to separate services

Because the order core depends only on `CartReader`, a future network client can replace `cartclient` (HTTP, gRPC or messaging) without touching `application` or `domain`. The in-process version relies on a shared database transaction (see [Transactions](Transactions)); a network version would need a different consistency strategy such as a saga or outbox, and that is a real design change, not just an adapter swap.

## Rules

- A module's `api` package contains only interfaces, plain data types and sentinel errors.
- Only `module.go` files and adapters import another module's `api`. The application and domain layers never do.
- Never import another module's `domain`, `application` or `adapters`.

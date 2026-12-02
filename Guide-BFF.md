# Guide: Building a BFF (Backend for Frontend)

A **BFF** is a server owned by the team that owns one frontend (web, iOS, Android, admin). It exists so that the frontend makes **one** call per screen instead of many, and receives exactly the shape it needs. It composes other services; it does not replace them.

In a hexagon the BFF is the same shape as any module, with a different centre of gravity:

- the **driving** side is the frontend's HTTP API (one endpoint per screen or journey);
- the **driven** side is a set of **clients to upstream services**, each behind a small port;
- the **core** holds composition policy (what runs in parallel, what is required, what degrades) and view models, **not business rules**.

## Hexagon shape

```mermaid
flowchart LR
    FE[Web frontend] --> H["HTTP adapter<br/>GET /v1/web/home"]
    H --> IP(["Inbound port<br/>StorefrontService"])
    IP --> S["Application service<br/>fan-out, timeouts, degradation"]
    S --> V["Domain<br/>view models"]
    S --> P1(["CatalogClient"])
    S --> P2(["OrdersClient"])
    S --> P3(["CartClient"])
    P1 -.-> A1["catalogapi<br/>(HTTP client)"]
    P2 -.-> A2["ordersapi<br/>(HTTP client)"]
    P3 -.-> A3["cartclient<br/>(in-process or gRPC)"]
    A1 --> U1[Catalog service]
    A2 --> U2[Order API]
    A3 --> U3[Cart API]
```

## Design rules for a BFF

### 1. No business rules

If a rule would still be true when the frontend changes (price calculation, order state transitions, stock checks), it belongs in an upstream service. The BFF may decide *presentation* policy: which sections a screen needs, how to rank or trim them, which fields to show. A BFF that starts validating orders has become a second order service.

### 2. One BFF per channel, one endpoint per screen

Name routes after what the frontend shows, under a channel prefix: `GET /v1/web/home`, `GET /v1/mobile/product/:id`. Do not create a generic aggregator that tries to serve every client; that recreates the problem a BFF solves.

### 3. A port per upstream, shaped for the screen

`CatalogClient.Featured(ctx)` returns `[]domain.ProductCard`, not the catalog's response type. The adapter translates. If the upstream renames a field, only the adapter changes. Do not leak upstream DTOs into the core or the response.

### 4. Classify every upstream call: required or optional

| Class | Failure behaviour | Example |
| --- | --- | --- |
| Required | Fail the request (502/504) | Catalog on the home page |
| Optional | Omit the section, report it in `degraded`, still return 200 | Recent orders, cart badge |

Decide this per screen, write it in the service, and test both branches. A frontend can render a partial page; it cannot render an error.

### 5. Run independent calls in parallel, with a budget

Total latency should be the slowest call, not the sum. Give each call its own timeout derived from the request context so a hung upstream cannot hold the request: `context.WithTimeout(ctx, perCall)`. The request's own cancellation (client disconnect) cancels all in-flight calls.

### 6. Map upstream failures once

Upstream errors become one port-level sentinel (`ports.ErrUnavailable`) in the adapter. The HTTP adapter maps it to 502 (or 504 for deadline exceeded). Never forward an upstream's status or message to the browser.

### 7. Propagate identity and trace context

The BFF authenticates the end user (session or token), then calls upstreams **on that user's behalf**. Pass the credential or a signed internal identity down through `context.Context` and let each client adapter attach it to its outgoing request; do not add a token parameter to every port. Propagate the request id header too, so one user action is traceable across services. Do not trust a client-supplied `X-User-ID` outside local development (`DEV_AUTH` in this repo is for exactly that and nothing else).

### 8. Be conservative with state, caching and databases

A BFF should be stateless. Cache only data that is safe to share or keyed per user, with short TTLs, and prefer caching in the adapter. A BFF that owns a database usually signals that logic has leaked into it.

### 9. Keep clients configurable at the composition root

Adapters take an `*http.Client` (or gRPC connection) from `module.go`/`registration.go`. That is where you set transport limits, connection pooling, retries on idempotent calls and circuit breaking. The core never sees them.

## Worked example: a `storefront` module

Goal: `GET /v1/web/home` returns featured products (required), the user's three most recent orders and a cart summary (both optional) in one response.

The code below was compiled and unit-tested against Fiber v3.7.0. It is illustrative, not part of the repo.

### Step 1: view models

```go
// internal/modules/storefront/domain/view.go
// Package domain holds the BFF's view models. A BFF owns presentation rules for
// one channel, not business rules; those stay in the downstream services.
package domain

import "github.com/google/uuid"

type ProductCard struct {
	ID         uuid.UUID `json:"id"`
	Name       string    `json:"name"`
	PriceMinor int64     `json:"price_minor"`
}

type OrderSummary struct {
	ID         uuid.UUID `json:"id"`
	Status     string    `json:"status"`
	TotalMinor int64     `json:"total_minor"`
}

type CartSummary struct {
	Items      int   `json:"items"`
	TotalMinor int64 `json:"total_minor"`
}

// HomeView is the one payload the web home screen needs. Optional sections are
// omitted (nil) when their upstream failed, and named in Degraded.
type HomeView struct {
	Featured     []ProductCard  `json:"featured"`
	RecentOrders []OrderSummary `json:"recent_orders,omitempty"`
	Cart         *CartSummary   `json:"cart,omitempty"`
	Degraded     []string       `json:"degraded,omitempty"`
}
```

### Step 2: ports

One inbound method per screen; one small outbound interface per upstream; one sentinel for "a required upstream failed".

```go
// internal/modules/storefront/application/ports/ports.go
package ports

import (
	"context"
	"errors"

	"example.com/shop/internal/modules/storefront/domain"
	"github.com/google/uuid"
)

// ErrUnavailable means a required upstream failed or timed out.
var ErrUnavailable = errors.New("upstream unavailable")

// StorefrontService is the inbound port: one method per screen.
type StorefrontService interface {
	Home(ctx context.Context, actor uuid.UUID) (domain.HomeView, error)
}

// Outbound ports: one small interface per upstream, shaped for what the screen
// needs, not for what the upstream's API happens to expose.
type CatalogClient interface {
	Featured(ctx context.Context) ([]domain.ProductCard, error)
}

type OrdersClient interface {
	Recent(ctx context.Context, actor uuid.UUID, n int) ([]domain.OrderSummary, error)
}

type CartClient interface {
	Summary(ctx context.Context, actor uuid.UUID) (domain.CartSummary, error)
}
```

### Step 3: the service holds the composition policy

Three calls run in parallel, each with its own timeout. The catalog is required; the others degrade the response. Each goroutine writes to its own variables and `wg.Wait()` orders the reads, so no mutex is needed.

```go
// internal/modules/storefront/application/service/service.go
package service

import (
	"context"
	"fmt"
	"sync"
	"time"

	"example.com/shop/internal/modules/storefront/application/ports"
	"example.com/shop/internal/modules/storefront/domain"
	"github.com/google/uuid"
)

type storefrontService struct {
	catalog ports.CatalogClient
	orders  ports.OrdersClient
	cart    ports.CartClient
	timeout time.Duration // per upstream call
}

func NewStorefrontService(c ports.CatalogClient, o ports.OrdersClient, k ports.CartClient, perCall time.Duration) ports.StorefrontService {
	return &storefrontService{catalog: c, orders: o, cart: k, timeout: perCall}
}

// Home fans out to three upstreams in parallel. The catalog is required; orders
// and cart are optional and degrade the response instead of failing it.
func (s *storefrontService) Home(ctx context.Context, actor uuid.UUID) (domain.HomeView, error) {
	var (
		wg                              sync.WaitGroup
		featured                        []domain.ProductCard
		orders                          []domain.OrderSummary
		cart                            domain.CartSummary
		featuredErr, ordersErr, cartErr error
	)
	call := func(f func(ctx context.Context)) {
		wg.Add(1)
		go func() {
			defer wg.Done()
			cctx, cancel := context.WithTimeout(ctx, s.timeout) // bounded; also cancelled with the request
			defer cancel()
			f(cctx)
		}()
	}
	call(func(c context.Context) { featured, featuredErr = s.catalog.Featured(c) })
	call(func(c context.Context) { orders, ordersErr = s.orders.Recent(c, actor, 3) })
	call(func(c context.Context) { cart, cartErr = s.cart.Summary(c, actor) })
	wg.Wait()

	if featuredErr != nil {
		return domain.HomeView{}, fmt.Errorf("catalog: %w", featuredErr)
	}
	view := domain.HomeView{Featured: featured}
	if ordersErr != nil {
		view.Degraded = append(view.Degraded, "recent_orders")
	} else {
		view.RecentOrders = orders
	}
	if cartErr != nil {
		view.Degraded = append(view.Degraded, "cart")
	} else {
		view.Cart = &cart
	}
	return view, nil
}
```

### Step 4: test the policy with fakes

The test proves a slow upstream (past its timeout) and a failing upstream both degrade the page rather than fail it, and that a failing catalog fails it.

```go
// internal/modules/storefront/application/service/service_test.go
package service_test

import (
	"context"
	"errors"
	"testing"
	"time"

	"example.com/shop/internal/modules/storefront/application/ports"
	"example.com/shop/internal/modules/storefront/application/service"
	"example.com/shop/internal/modules/storefront/domain"
	"github.com/google/uuid"
)

type catalog struct{ err error }

func (c catalog) Featured(context.Context) ([]domain.ProductCard, error) {
	return []domain.ProductCard{{Name: "mug"}}, c.err
}

type orders struct{ delay time.Duration }

func (o orders) Recent(ctx context.Context, _ uuid.UUID, _ int) ([]domain.OrderSummary, error) {
	select {
	case <-time.After(o.delay):
		return []domain.OrderSummary{{Status: "paid"}}, nil
	case <-ctx.Done():
		return nil, ctx.Err()
	}
}

type cart struct{ err error }

func (c cart) Summary(context.Context, uuid.UUID) (domain.CartSummary, error) {
	return domain.CartSummary{Items: 2}, c.err
}

func TestHomeDegradesOptionalSections(t *testing.T) {
	svc := service.NewStorefrontService(catalog{}, orders{delay: time.Second}, cart{err: errors.New("boom")}, 50*time.Millisecond)
	v, err := svc.Home(context.Background(), uuid.New())
	if err != nil {
		t.Fatal(err)
	}
	if len(v.Featured) != 1 || v.RecentOrders != nil || v.Cart != nil {
		t.Fatalf("unexpected view: %+v", v)
	}
	if len(v.Degraded) != 2 {
		t.Fatalf("want both optional sections degraded, got %v", v.Degraded)
	}
}

func TestHomeFailsWhenCatalogFails(t *testing.T) {
	svc := service.NewStorefrontService(catalog{err: ports.ErrUnavailable}, orders{}, cart{}, time.Second)
	if _, err := svc.Home(context.Background(), uuid.New()); !errors.Is(err, ports.ErrUnavailable) {
		t.Fatalf("want ErrUnavailable, got %v", err)
	}
}
```

### Step 5: an upstream client adapter

It takes the `*http.Client` from the caller, keeps the upstream's wire type private, maps every failure to `ErrUnavailable`, and skips a malformed row rather than failing the screen. `ordersapi` and `cartclient` follow the same pattern.

```go
// internal/modules/storefront/adapters/catalogapi/client.go
// Package catalogapi is a driven adapter: it implements ports.CatalogClient by
// calling the catalog service over HTTP. Upstream DTOs stay in this package.
package catalogapi

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"

	"example.com/shop/internal/modules/storefront/application/ports"
	"example.com/shop/internal/modules/storefront/domain"
	"github.com/google/uuid"
)

type client struct {
	baseURL string
	hc      *http.Client
}

// New takes the *http.Client so the composition root controls transport,
// connection pooling and any retry/circuit-breaker round-tripper.
func New(baseURL string, hc *http.Client) ports.CatalogClient {
	return &client{baseURL: baseURL, hc: hc}
}

// productDTO is the catalog's wire format, not ours.
type productDTO struct {
	ID         string `json:"id"`
	Name       string `json:"name"`
	PriceMinor int64  `json:"price_minor"`
}

func (c *client) Featured(ctx context.Context) ([]domain.ProductCard, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, c.baseURL+"/v1/products/featured", nil)
	if err != nil {
		return nil, err
	}
	resp, err := c.hc.Do(req)
	if err != nil {
		return nil, fmt.Errorf("%w: %v", ports.ErrUnavailable, err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("%w: catalog status %d", ports.ErrUnavailable, resp.StatusCode)
	}
	var dtos []productDTO
	if err := json.NewDecoder(resp.Body).Decode(&dtos); err != nil {
		return nil, fmt.Errorf("%w: bad catalog response: %v", ports.ErrUnavailable, err)
	}
	out := make([]domain.ProductCard, 0, len(dtos))
	for _, d := range dtos {
		id, err := uuid.Parse(d.ID)
		if err != nil {
			continue // skip a malformed row instead of failing the whole screen
		}
		out = append(out, domain.ProductCard{ID: id, Name: d.Name, PriceMinor: d.PriceMinor})
	}
	return out, nil
}
```

### Step 6: HTTP adapter

```go
// internal/modules/storefront/adapters/http/handler.go
package http

import (
	"errors"

	"example.com/shop/internal/adapters/http/middleware"
	"example.com/shop/internal/modules/storefront/application/ports"
	"github.com/gofiber/fiber/v3"
)

type Handler struct{ svc ports.StorefrontService }

func NewHandler(svc ports.StorefrontService) *Handler { return &Handler{svc: svc} }

func (h *Handler) Register(r fiber.Router) {
	g := r.Group("/web", middleware.RequireUser()) // channel-specific prefix
	g.Get("/home", h.home)
}

func (h *Handler) home(c fiber.Ctx) error {
	actor, _ := middleware.UserID(c)
	view, err := h.svc.Home(c.Context(), actor)
	if err != nil {
		if errors.Is(err, ports.ErrUnavailable) {
			return fiber.NewError(fiber.StatusBadGateway, "upstream unavailable")
		}
		return err
	}
	return c.JSON(view)
}
```

### Step 7: compose

Upstream clients are parameters, so the composition root decides how each one is reached.

```go
// internal/modules/storefront/module.go
package storefront

import (
	"time"

	httpadapter "example.com/shop/internal/modules/storefront/adapters/http"
	"example.com/shop/internal/modules/storefront/application/ports"
	"example.com/shop/internal/modules/storefront/application/service"
	"github.com/gofiber/fiber/v3"
)

// Register wires the BFF. Upstream clients are parameters, so the composition
// root decides whether each one is HTTP, gRPC or an in-process call.
func Register(r fiber.Router, c ports.CatalogClient, o ports.OrdersClient, k ports.CartClient) {
	svc := service.NewStorefrontService(c, o, k, 800*time.Millisecond)
	httpadapter.NewHandler(svc).Register(r)
}
```

```go
// internal/adapters/app/registration.go (sketch)
hc := &http.Client{Timeout: 2 * time.Second} // outer safety net; per-call budgets are in the service
storefront.Register(v1,
    catalogapi.New(configs.CATALOG_URL, hc),
    ordersapi.New(configs.ORDERS_URL, hc),
    cartclient.New(carts),
)
```

### Resulting contract

| Situation | Response |
| --- | --- |
| All upstreams healthy | 200 with `featured`, `recent_orders`, `cart` |
| Orders or cart failed or timed out | 200 with `featured` and a `degraded` list such as `["recent_orders"]` |
| Catalog failed | 502 `{"error":{"code":502,"message":"upstream unavailable"}}` |
| No identity | 401 |

## Starting inside a monolith

You do not need separate services on day one. In this repo the BFF can begin as another module whose clients call other modules through their published `api` packages, exactly as `order/adapters/cartclient` does. Later, replace one client adapter with an HTTP or gRPC one and leave the service and handler untouched. The guide's own rules make that change local.

## When not to build a BFF

- You have one frontend and a handful of simple calls: put the endpoint in the existing API.
- The "BFF" would hold business rules: that is a service, build it as one.
- Many consumers need the same aggregation: that is a Public API capability, not a channel concern.

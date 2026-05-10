# Mercadona MCP

MCP server (TypeScript/Node.js) for the Mercadona online grocery store.

## Commands

```bash
npm install          # Install dependencies
npm run build        # Compile TypeScript (tsc + chmod +x dist/index.js)
npm run dev          # Watch mode (tsc --watch)
npm start            # Run compiled server
```

## Architecture

Four source files under `src/`:
- `index.ts` — MCP server entrypoint, all tool and resource registrations
- `mercadona-client.ts` — HTTP client wrapping Mercadona REST API and Algolia search
- `smart-cart.ts` — Order history analysis and recommendation engine
- `types.ts` — Shared TypeScript types

## Key Gotchas

- **Auth split:** `search_products` uses Algolia (public API, no auth needed). All cart/order tools require a valid session.
- **`addToCartBulk` is read-modify-write:** It fetches the full cart, merges items in memory, then PUTs the entire cart back. Never sends a partial update.
- **`login` tool returns instructions only** — it does not execute auth itself. The orchestrator AI must spin up a browser subagent to follow those instructions.
- **Smart cart threshold:** A product must appear in 3+ orders within the past 12 months to be recommended.
- **ES module project:** `"type": "module"` — imports must use `.js` extension even when importing `.ts` source files.
- **`set_location` validation:** `postal_code` must be exactly 5 digits (`/^\d{5}$/`); `warehouse_id` must be numeric (`/^\d+$/`). Enforced by Zod at tool input.
- **`syncNewOrders` is batched:** Fetches order details for new orders in parallel batches of 5 to avoid flooding the API.
- **All Mercadona REST calls have a 15 s timeout.** Algolia search uses 10 s. Hanging calls will surface as errors rather than stalling indefinitely.

## Runtime State Files (home directory)

| File | Purpose |
|------|---------|
| `.mercadona_auth.json` (project root, gitignored) | Session token, UUID, warehouse/postal code |
| `~/.mercadona_orders_cache_<uuid>.json` | Incremental order history cache per customer |
| `~/smart_cart_calculation.json` | Latest smart cart recommendation output |

Auth path set via `MERCADONA_AUTH_FILE` env var in the MCP config (points to project root).

Default warehouse fallback: `"4115"` (Valencia).

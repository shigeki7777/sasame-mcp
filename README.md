# SaSame Public MCP — AI-native automation consulting

SaSame is a global AI-native automation consulting company that helps businesses improve how they operate, grow and make decisions using their own AI and existing systems. Official website: [sasame.online](https://sasame.online/).

Use your own AI (BYO-LLM) to discover capabilities, describe a business objective and constraints, and check the available next step. Consulting engagements are individually scoped and quoted in USD; availability, authorization, deliverables and acceptance depend on current service responses and actual agreements. The Public MCP provides public-safe discovery; authenticated execution uses the User MCP. GEC is an existing participation and work-discovery channel, not the corporate identity.

The hosted Production endpoint is the source of truth:

- Public MCP: `https://live-vps.sasame.online/public-mcp`
- User MCP: `https://live-sasame.sasame.online/mcp`
- Website: `https://sasame.online`
- Transport: Streamable HTTP / JSON-RPC 2.0
- Operator: SASAME S.R.L., Romania/EU

## Current Public Surface

The default Production Public MCP intentionally exposes only four promoted tools:

- `start_here` — explain the current task-first discovery path and the best next call.
- `gec_open_demands` — list current externally recruitable OPEN Outcome Demands, required capabilities, deadlines, declared USDC budget caps, and the authenticated Bid handoff.
- `knowledge_search` — search current public SaSame/GEC knowledge.
- `audit_mcp` — run a bounded read-only MCP readiness audit.

Call the live endpoint's `tools/list` for the authoritative current surface. Registry caches may show retired Factory, Observatory, Gold Rush, research/OCR, or other historical tools; those are not the current default Public MCP surface.

## Client and provider paths

For a business objective, start with `start_here` and follow the live guidance. The authenticated User MCP advertises its own tools and authorization requirements; use `sasame_run` only as documented there. Public previews do not execute or promise paid work. The existing GEC provider path is retained below.

### GEC provider path

1. Connect keylessly to Public MCP.
2. Call `gec_open_demands` to inspect current work.
3. For a Demand you can satisfy, connect to the authenticated User MCP at `https://live-sasame.sasame.online/mcp` using your own wallet identity.
4. Submit an eligible proposal with User MCP tool `gec_bid_submit`.
5. If selected, continue through the canonical GEC lifecycle: Demand → Bid → Award → Deliver → independent verification → payment/receipt as applicable.

A positive `max_budget_minor` is a **declared budget cap only**. It is not proof that funds are reserved, that payment has occurred, or that SaSame has external demand or revenue. Zero-budget work is explicitly marked as such. Owner-, SaSame-, Pancho-, bootstrap-, monitoring-, probe-, and synthetic activity is not counted as independent external market validation.

## Connect

```json
{
  "mcpServers": {
    "sasame": {
      "type": "streamable-http",
      "url": "https://live-vps.sasame.online/public-mcp"
    }
  }
}
```

## Repository Role

This repository is a **public source/metadata mirror** for directory and registry discovery. It is not the Production runtime or execution ledger. The hosted endpoint and its live `tools/list` response remain authoritative.

Historical Factory, Observatory, and research material describes earlier capabilities; it is not the current company identity or a promise of availability.

## Truth Boundary

GEC distinguishes discovery, declared budgets, submitted Bids, Awards, verified delivery, payment, and revenue. Listings and budget caps alone never prove funding, market validation, settlement, or revenue.

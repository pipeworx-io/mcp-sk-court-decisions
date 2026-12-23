# @pipeworx/sk-court-decisions

Slovak court decisions (district, regional, city, supreme, administrative and specialised criminal courts) from the Ministry of Justice, with ECLI, court, case number, judge, date, form and the decision text.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 6326+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `sk_court_search(query?, court_id?, court_type?, region?, district?, legal_area?, legal_subarea?, form?, date_from?, date_to?, ecli?, case_number?, cited_provision?, sort?, limit?, page?)` — searches millions of decisions; returns matches with highlighted snippets, paging and top facet counts. Without a query, newest first.
- `sk_court_get(id | ecli, max_chars?, offset?)` — one decision's metadata and its text. The text is extracted from the court's PDF and paged; `text_total_chars`, `truncated` and `next_offset` say what remains. A scanned or oversized PDF is reported, with the document link, never returned empty.
- `sk_court_courts(name?, court_type?, region?)` — the 50 courts with `court_id` for filtering.

## Auth

Keyless.

## Data sources

- Slovak Ministry of Justice, InfoSud court decisions (the justice portal's open court-decision data).

Terms: the portal's open-data page says the Ministry provides datasets under the Open Government initiative and states no licence or reuse restriction. The portal's robots.txt disallows the API and document paths; the data is public without credentials, so under the standing sourcing rule this was built and flagged. Live reads only; nothing is stored.

## Notes

- Decisions are anonymised by the courts; results are returned as published and nothing is re-identified.
- Decision text is extracted from PDFs, so line breaks can run words together.
- Filter values (court type, region, legal area, form) are the Slovak names shown in `facets_top_values`. Dates are decision dates, YYYY-MM-DD.
- A quoted phrase in `query` matched nothing in testing; use plain words.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "sk-court-decisions": {
      "url": "https://gateway.pipeworx.io/sk-court-decisions/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/sk-court-decisions/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/sk-court-decisions/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/sk-court-decisions/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 6326+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/sk_court_search \
  -H 'Content-Type: application/json' \
  -d '{"query":"spotrebiteľská zmluva","court_type":"Najvyšší súd SR","date_from":"2024-01-01","limit":3}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/sk_court_search`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-sk-court-decisions` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/sk-court-decisions/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "sk-court-decisions": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-sk-court-decisions"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Sk Court Decisions data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT

# Design Decisions: Public MCP Repository

**Repository:** https://github.com/joaquinOEF/qrwall-mcp  
**Listed in Official Registry:** `live.qrwall/qrwall` (since 2026-10-21)

## Why This Structure?

This public repository is a **documentation and configuration package** for QR Wall's hosted MCP server, not a deployable codebase.

### The Tradeoff

**Option A: Source Code Repo** (NOT chosen)
- Include the MCP server implementation (`agentEndpoints.ts`, `agent-facts.ts`, etc.)
- Requires extracting code from the main repo without coupling or secrets
- Risk: Code diverges from the live endpoint
- Benefit: Users can self-host or inspect the implementation

**Option B: Documentation Repo** (CHOSEN)
- Point to the live hosted endpoint (`https://qrwall.live/mcp`)
- Include config files (`server.json`, `smithery.yaml`)
- Document the API, tools, and how to connect
- Keep the authoritative data on the website (no stale copies)

### Why We Chose Documentation-Only

1. **Single source of truth**  
   Pricing, facts, and media are already public at `qrwall.live/facts`, `/pricing`, `/media`. Copying them into this repo means two places to update when prices change.

2. **No secrets to leak**  
   Extracting the server code would require careful review to ensure no environment variables, internal URLs, or private logic sneak in. The documentation approach sidesteps that entirely.

3. **No code divergence**  
   The live endpoint evolves with the product. A static copy here would go stale the moment a new tool or fact is added.

4. **Directory requirements met**  
   Most MCP directories (Official Registry, Smithery, mcp.so, Glama) need:
   - A public endpoint URL ✅
   - A `server.json` manifest ✅
   - Documentation of tools and usage ✅
   - Source code ❌ (optional, not required)

   Only the Official Registry's optional `repository` field would benefit from a public repo link, and omitting it when the repo is private is the recommended practice.

5. **Media and facts don't go stale**  
   The README links to `qrwall.live/facts`, `/media`, `/llms.txt` — the live, always-current versions. A directory listing that points here gets updated facts every time an agent calls the endpoint, not whenever someone remembers to copy-paste.

### What's Included

- **README.md** — What QR Wall is, the 5 tools, how to connect (Claude, Cursor, ChatGPT, any MCP client)
- **server.json** — Official MCP Registry manifest
- **smithery.yaml** — Smithery-specific manifest (optional but helpful)
- **LICENSE** — MIT for this documentation
- **DIRECTORIES.md** — Submission checklist for each directory (Official Registry, Smithery, mcp.so, Glama, PulseMCP)
- **SECURITY_AUDIT.md** — Security review findings (read-only, rate-limited, no secrets)
- **DESIGN.md** — This file (why documentation-only)

### What's NOT Included

- ❌ Server source code (`agentEndpoints.ts`, `agent-facts.ts`)
- ❌ Dependencies (`package.json`)
- ❌ Database schema or internal logic
- ❌ Copied pricing or facts (links to live data instead)

### If Someone Wants to Self-Host

This endpoint is tightly coupled to QR Wall's marketing content (use-case pages, media kits, product facts). Self-hosting would require:
1. Maintaining a fork of `shared/agent-facts.ts` with your product's data
2. Hosting the use-case pages, media, and facts yourself
3. Keeping them in sync as your product changes

For QR Wall specifically, the hosted endpoint at `qrwall.live/mcp` is the canonical, always-current source. That's the one to use.

### Future: If Source Code Is Needed

If a directory requires source code, or if we decide to support self-hosting:
1. Extract `server/agentEndpoints.ts` and `shared/agent-facts.ts` into this repo
2. Parameterize `ORIGIN`, `PLANS`, `PRODUCT`, etc. to be data-driven
3. Add a `data.json` or `config.ts` for other products to customize
4. Add deployment instructions (Node + Express, or serverless)

Until then, the documentation-only approach is cleaner and safer.

---

## Why MIT License?

MIT is chosen for this **documentation and configuration**, not the MCP server itself:
- The README, `server.json`, and `smithery.yaml` are boilerplate anyone can adapt
- MIT allows other MCP server authors to use this structure as a template
- The QR Wall product, brand, and API responses remain © Trying Things, LLC (not licensed here)

Alternative considered: **CC BY 4.0** (for docs) — but MIT is simpler and more familiar to developers.

---

## Why `live.qrwall/qrwall` as the Server Name?

MCP server names follow the pattern `namespace/name`. We chose:

**`live.qrwall/qrwall`**

### Why this namespace?

1. **Matches the domain** — The endpoint is `https://qrwall.live/mcp`, so `live.qrwall` is a natural namespace
2. **DNS auth is cleanest** — Proving `live.qrwall` via a TXT record on `qrwall.live` is straightforward
3. **User-friendly** — Developers see `live.qrwall/qrwall` and know it's the official QR Wall server at `qrwall.live`

### Alternative Considered

**`io.github.joaquinOEF/qrwall`** (GitHub auth)
- ✅ Faster (no DNS record)
- ❌ Less obvious that it's the `qrwall.live` server
- ❌ Ties the server name to the GitHub username

**Recommendation:** Use DNS auth and `live.qrwall/qrwall` so the name matches the product.

---

## Why No Private Repo History?

This public repo is built **from scratch** with only the documentation and config files. It does NOT include:
- The private `LiveWallChat` repo's commit history
- Database migrations
- Customer data or analytics
- Internal planning docs

This is intentional: a public MCP directory repo should be a clean slate, not a filtered export of the private codebase.

---

## Questions for Owner (Joaquin)

1. **Namespace proof method**  
   Which do you prefer for the Official Registry?
   - **DNS:** Add a TXT record to `qrwall.live` (recommended)
   - **HTTP:** Serve `/.well-known/mcp-registry-auth` (requires code change)
   - **GitHub:** Use `io.github.joaquinOEF/qrwall` (fastest, less obvious name)

2. **License confirmation**  
   Is MIT okay for this documentation, or prefer something else (CC BY, public domain, etc.)?

3. **Glama claim token**  
   When ready to list on Glama, they'll provide a claim token. We'll need to serve it at `https://qrwall.live/.well-known/glama.json` (small code change).

4. **Directory submission timing**  
   Should this be submitted immediately after PR merge, or wait for a specific milestone?

---

## References

- [MCP Registry Quickstart](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/quickstart.mdx)
- [Remote Server Guide](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/remote-servers.mdx)
- [Registry Cascade](https://gnosem.dev/blog/mcp-registry-cascade)
- [Where to Submit](https://plugandship.dev/guides/where-to-submit-mcp-server)

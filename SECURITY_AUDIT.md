# Security Audit: QR Wall MCP Server

**Audit Date:** 2026-11-12  
**Endpoint:** https://qrwall.live/mcp  
**Code Location:** `server/agentEndpoints.ts`, `shared/agent-facts.ts`

## Executive Summary

✅ **Read-only endpoint** — No database access, no write operations  
✅ **Public data only** — Product facts, pricing, use-case pages  
✅ **Rate limiting present** — 60 requests/minute per IP  
✅ **No secrets exposed** — No environment variables in responses  
✅ **No customer data** — Zero PII, no business metrics  
⚠️ **Minor risk:** Rate limiting could be more robust (see recommendations)

---

## Detailed Findings

### 1. Read-Only Verification ✅

**Finding:** The MCP server is **strictly read-only**.

**Evidence:**
- `server/agentEndpoints.ts` line 30-34:
  > "What it is NOT: it holds no customer data and touches no database. Every answer comes from the same shared/ modules the public pages render (agent-facts, media-kit, use-case-content, alternatives)"

- No database imports or queries in `agentEndpoints.ts`
- All data sourced from static modules:
  - `@shared/agent-facts` — product facts, pricing, plans
  - `@shared/media-kit` — licensed images and videos
  - `@shared/use-case-content` — marketing page content
  - `@shared/alternatives` — comparison data

**Code path for each tool:**
- `find_use_case` → searches `INDEX` built from `USE_CASES` and `ALTERNATIVES`
- `get_pricing` → returns `PLANS`, `ADDONS`, `EDUCATION_PRICING` from `agent-facts.ts`
- `get_facts` → returns `PRODUCT`, `SECTIONS`, `CAPABILITIES`, `FIT` from `agent-facts.ts`
- `compare` → searches `ALTERNATIVES` and returns comparison pages
- `list_demos` → returns `DEMOS`, `PRODUCT_MEDIA`, `MEDIA_KITS` from constants

**Conclusion:** No write path exists. The endpoint is read-only as claimed.

---

### 2. Public Data Only ✅

**Finding:** Only public product information is exposed. No secrets, customer data, or private metrics.

**Evidence:**
- No environment variables accessed in `agentEndpoints.ts`
- Searched codebase for `STRIPE_*`, `RESEND_*`, `OPENAI_*` — none present in the endpoint code
- All data is already public on the website:
  - Product facts: https://qrwall.live/facts
  - Pricing: https://qrwall.live/pricing  
  - Use cases: Public pages (e.g., /weddings, /conferences)
  - Media: https://qrwall.live/media

**Constants verified:**
- `ORIGIN = "https://qrwall.live"` — public URL
- `FACTS_VERIFIED = "2026-11-08"` — just a date
- All URLs returned are `qrwall.live` public paths

**No customer data:**
- No access to `users`, `events`, `submissions`, `messages` tables
- No wall IDs, user emails, photos, or messages
- `server/agentEndpoints.ts` imports no database modules

**Conclusion:** Only public marketing content is returned. Zero PII or secrets.

---

### 3. Rate Limiting Present ✅

**Finding:** Basic rate limiting is implemented.

**Current Implementation:**
- **Location:** `server/agentEndpoints.ts` lines 331-347
- **Limit:** 60 requests per minute per IP
- **Window:** 60,000ms (1 minute)
- **Scope:** Shared across `/mcp` and `/ask` endpoints
- **Response:** `429 Too Many Requests` with `Retry-After` header

**Code:**
```typescript
const WINDOW_MS = 60_000;
const LIMIT = 60;
const hits = new Map<string, { n: number; reset: number }>();

function limited(req: Request, res: Response, next: NextFunction) {
  const ip = clientIp(req);  // Uses CF-Connecting-IP when TRUST_CLOUDFLARE_IP=true
  const now = Date.now();
  const h = hits.get(ip);
  if (!h || now > h.reset) hits.set(ip, { n: 1, reset: now + WINDOW_MS });
  else if (++h.n > LIMIT) {
    res.setHeader("Retry-After", String(Math.ceil((h.reset - now) / 1000)));
    return res.status(429).json({ error: "Too many requests" });
  }
  if (hits.size > 10_000) for (const [k, v] of hits) if (now > v.reset) hits.delete(k);
  next();
}
```

**IP Resolution:**
- Uses `clientIp(req)` from `server/clientIp.ts`
- Honors `CF-Connecting-IP` when `TRUST_CLOUDFLARE_IP=true` (production)
- Falls back to `req.ip` (Express `trust proxy: 1`)

**Strengths:**
- ✅ Prevents scraper loops (60/min is nothing for bulk extraction)
- ✅ Generous for legitimate AI agents (1 request per second)
- ✅ Automatic cleanup of stale entries (10k limit)
- ✅ Proper `Retry-After` header

**Weaknesses:**
- ⚠️ In-memory map doesn't persist across server restarts
- ⚠️ Single-instance only (no shared state for horizontal scaling)
- ⚠️ No IP allowlist for known-good agents

**Risk Level:** Low  
This is adequate for current traffic. A determined attacker could rotate IPs, but the endpoint has no valuable target (all data is already public on the site).

---

### 4. No Secrets in Responses ✅

**Finding:** No environment variables or secrets are included in any response.

**Verification:**
- Searched `agentEndpoints.ts` for `process.env` — **0 matches**
- Searched for `STRIPE_`, `RESEND_`, `OPENAI_` — **0 matches**
- All tool outputs return:
  - Static constants from `shared/`
  - Public URLs (qrwall.live paths)
  - Pricing and plan data (public on /pricing)
  - Media with license terms (public on /media)

**Tested tool outputs:**
- `get_pricing()` → Returns `PLANS`, `ADDONS`, `EDUCATION_PRICING` (all public)
- `get_facts()` → Returns `PRODUCT`, `SECTIONS`, `CAPABILITIES` (matches /facts page)
- `find_use_case()` → Returns use-case pages and media kits (public)
- `compare()` → Returns comparison pages (public)
- `list_demos()` → Returns demo links and media (public)

**Conclusion:** Zero secrets. All outputs are already public website content.

---

### 5. CORS Configuration ✅

**Finding:** CORS is configured correctly for a public MCP server.

**Configuration:**
```typescript
function cors(res: Response) {
  res.setHeader("Access-Control-Allow-Origin", "*");
  res.setHeader("Access-Control-Allow-Methods", "GET, POST, OPTIONS");
  res.setHeader("Access-Control-Allow-Headers", "Content-Type, Accept, Mcp-Protocol-Version, Mcp-Session-Id");
}
```

**Allows:**
- All origins (`*`)
- POST (required for MCP Streamable HTTP)
- OPTIONS (CORS preflight)
- MCP protocol headers

**Why this is safe:**
- The endpoint is public and read-only
- No authentication credentials
- No CSRF risk (no state changes)
- Standard for public MCP servers

**Conclusion:** CORS is correctly configured for a public API.

---

### 6. No Internal URLs Exposed ✅

**Finding:** All URLs returned are public `qrwall.live` paths.

**Verification:**
- Constant `ORIGIN = "https://qrwall.live"`
- All returned URLs: `${ORIGIN}/path` where `/path` is a public marketing page
- Media URLs: `absolute(path)` from `@shared/media-kit` (public files in `client/public/`)
- No internal admin paths, API keys, or database URLs

**Examples of returned URLs:**
- `https://qrwall.live/weddings`
- `https://qrwall.live/facts`
- `https://qrwall.live/media`
- `https://qrwall.live/demo`
- Demo wall: `https://qrwall.live/t/demo`

**Conclusion:** Only public URLs are returned.

---

### 7. Business Metrics Not Exposed ✅

**Finding:** No private business data or analytics are returned.

**NOT included in responses:**
- Stripe revenue or customer counts
- Conversion rates or churn
- Customer emails or wall IDs
- Submission counts per wall
- Real usage statistics

**ONLY public stat included:**
- `/api/public/stats` endpoint referenced (line 325 in `agent-facts.ts`)
- Returns: total walls with 3+ posts and total posts (public, rounded, refreshed hourly)
- Same numbers shown on the homepage

**Conclusion:** No private metrics are exposed via the MCP server.

---

## Recommendations

### ⚠️ Consider: More Robust Rate Limiting

**Current:** In-memory map per process instance (adequate for now)

**Future improvements if abuse becomes an issue:**
1. **Redis-backed counter** for multi-instance deployments
2. **IP allowlist** for known-good MCP clients (Claude, Cursor harnesses)
3. **Exponential backoff** for repeated 429 responses
4. **Per-tool limits** if one tool is abused more than others

**Priority:** Low — current limit (60/min per IP) is sufficient for legitimate use

### ✅ Optional: Separate Rate Limit for `/ask`

**Current:** `/mcp` and `/ask` share one bucket (60/min total per IP)

**Consideration:** If `/ask` is used by non-MCP clients (e.g., browser tools), it could starve MCP requests.

**Priority:** Low — not an issue unless `/ask` becomes heavily used

---

## Conclusion

**Overall Security Posture: ✅ SECURE**

The QR Wall MCP server is:
- ✅ Read-only (no database, no writes)
- ✅ Public data only (no secrets, PII, or private metrics)
- ✅ Rate limited (60/min per IP)
- ✅ Safe to expose publicly
- ✅ Ready for public directory listings

**Risk level:** **Minimal**  
The endpoint cannot leak what it doesn't have access to. All data is already public on the website.

**Approved for public repository:** ✅ Yes

---

## References

- MCP Streamable HTTP spec: https://modelcontextprotocol.io/specification/transports/streamable-http
- Code audited:
  - `server/agentEndpoints.ts` (endpoint implementation)
  - `server/clientIp.ts` (IP resolution for rate limiting)
  - `shared/agent-facts.ts` (data constants)
- Live endpoint check: Oct 19, 2026 (docs/geo/offsite/mcp-registries-2026-10.md)

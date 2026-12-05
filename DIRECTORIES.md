# MCP Directory Submission Checklist

This document tracks the target MCP directories for the QR Wall MCP server and their submission requirements.

**Server URL:** `https://qrwall.live/mcp`  
**Server Name:** `live.qrwall/qrwall`  
**Repository:** https://github.com/joaquinOEF/qrwall-mcp  
**Status:** Official Registry ✅ (published 2026-10-21) · Other directories pending

## Official MCP Registry ✅

**Status:** ✅ **Already published** as `live.qrwall/qrwall` (since 2026-10-21)

**Registry URL:** https://registry.modelcontextprotocol.io  
**Verify listing:**
```bash
curl "https://registry.modelcontextprotocol.io/v0/servers?search=qrwall"
```

**Docs:**
- Quickstart: https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/quickstart.mdx
- Remote servers: https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/remote-servers.mdx

---

## Additional Directories (Pending)

Submit to these directories, which often ingest from the Official Registry:

### 1. Smithery

**URL:** https://smithery.ai/new  
**Type:** Direct URL submission

### Requirements
- [x] Public server URL: `https://qrwall.live/mcp`
- [x] Streamable HTTP, no auth
- [x] Optional: `smithery.yaml` manifest (included)
- [ ] Smithery account (GitHub sign-in)

### Submission Details
- **Server URL:** `https://qrwall.live/mcp`
- **Name:** QR Wall
- **Description:** Read-only facts, pricing, use-case pages, licensed media and demo links for QR Wall (qrwall.live), a live event photo and message wall. No authentication; no customer data.
- **Categories:** Events, Marketing, Reference / Knowledge
- **Tags:** events, event-wall, photo-wall, qr-code, live-events, pricing, read-only, no-auth

### How It Works
Smithery scans the MCP endpoint and fills in tool metadata automatically. Just provide the URL and basic info.

### Verification
- [ ] Server page live at smithery.ai
- [ ] All 5 tools listed with descriptions
- [ ] No-auth badge shown

**Docs:** https://smithery.ai/docs (if available)

---

### 2. mcp.so

**URL:** https://mcp.so/submit  
**Type:** Submit form (free with review)

### Requirements
- [x] Remote server URL
- [ ] mcp.so account
- [ ] Manual review (free tier)

### Submission Details
- **Type:** Remote server
- **URL:** `https://qrwall.live/mcp`
- **Name:** QR Wall
- **Description:** Read-only facts, pricing, use-case pages, licensed media and demo links for QR Wall (qrwall.live), a live event photo and message wall. No authentication; no customer data.
- **Documentation:** https://qrwall.live/facts
- **Tags:** events, event-wall, photo-wall, pricing, read-only, no-auth
- **Category:** Reference / Events

### Notes
- Free listing goes through manual review
- Paid fast-track available (not needed)

### Verification
- [ ] Server listed at mcp.so
- [ ] Search returns QR Wall
- [ ] Tools and documentation links work

**Docs:** https://mcp.so/docs (if available)

---

### 3. Glama

**URL:** https://glama.ai/mcp/servers  
**Type:** Remote connector with claim token

### Requirements
- [x] Remote MCP server
- [ ] Glama account
- [ ] Serve Glama claim token at `https://qrwall.live/.well-known/glama.json`

### Steps
1. Create Glama account
2. Glama provides a claim token in its claim panel
3. **Code change needed:** Serve the token at `https://qrwall.live/.well-known/glama.json`
4. Glama verifies ownership and lists the server

### Submission Details
- **Name:** QR Wall
- **Description:** (same as above)
- **URL:** `https://qrwall.live/mcp`

### Verification
- [ ] Server claimed on Glama
- [ ] Page live at glama.ai
- [ ] Tools visible

**Docs:** https://glama.ai/docs (if available)

---

### 4. PulseMCP

**URL:** Check https://pulsemcp.ai or similar  
**Type:** Auto-ingests from Official MCP Registry

### Requirements
- [x] Listed in Official MCP Registry (step 1)
- No direct submission needed

### Status
Submissions were paused as of Oct 2026. Re-check after Official Registry submission.

### Verification
- [ ] Re-check if submissions are open
- [ ] Server appears (if ingested from registry)

**Docs:** https://plugandship.dev/guides/where-to-submit-mcp-server

---

### Additional Directories (Optional)

### Cursor Directory
**URL:** Check https://cursor.directory or cursor.com documentation  
**Requirements:** TBD—may require public GitHub repo link or manual submission

### LobeHub
**URL:** Check https://lobehub.com or MCP section  
**Requirements:** TBD

### skills.sh
**URL:** https://skills.sh (if MCP-related)  
**Requirements:** TBD

### ClawHub
**URL:** Check for MCP directory  
**Requirements:** TBD

---

## Notes

### Accounts Needed (Owner)
| Directory | Account Required | Status |
|-----------|------------------|--------|
| Official Registry | DNS access or GitHub | ✅ Done (2026-10-21) |
| Smithery | GitHub sign-in | Pending |
| mcp.so | mcp.so account | Pending |
| Glama | Glama account + code deploy | Pending |
| PulseMCP | None (auto-ingests) | Pending |

### Re-check Weekly
Run this command to verify Official Registry listing:
```bash
curl "https://registry.modelcontextprotocol.io/v0/servers?search=qrwall"
```

Then check if Smithery, mcp.so, Glama pages are live and tools are correct.

---

## References

- [MCP Registry Cascade Guide](https://gnosem.dev/blog/mcp-registry-cascade)
- [Where to Submit MCP Servers](https://plugandship.dev/guides/where-to-submit-mcp-server)
- [Official MCP Registry Docs](https://github.com/modelcontextprotocol/registry)
- [QR Wall MCP Registries Research](../docs/geo/offsite/mcp-registries-2026-10.md)

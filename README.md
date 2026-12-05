# Edge Micro-APIs & MCP Server Starter Kit (Cloudflare Workers + MCP + x402 + RapidAPI + Zyla)

A unified suite of **12 ultra-fast (<20ms) Cloudflare Workers edge micro-APIs** + **22-tool MCP Server** (including 10 B2B/RAG/Ads/E-Commerce scrapers) — ready to plug into **Cursor**, **VS Code**, **Claude Desktop**, **n8n**, **Make.com**, **Python**, **Node.js**, or **AI Agent tool pipelines**.

---

## Use via MCP (Cursor, VS Code, Claude Desktop, AI Agents)

Connect all **22 tools** (12 Edge Micro-APIs + 10 Apify Scrapers) in one click through our unified Streamable HTTP MCP gateway (`0ms` cold starts, `100%` Glama Health):

- **MCPize Cloud (30 Free Calls / Pro $15/mo / Business $49/mo):** `https://b2b-ai-rag-ads-ecommerce-mcp.mcpize.run`
- **Unified Edge MCP Endpoint:** `https://viktorealty-x402-mcp-gateway.reconcilekit-app.workers.dev/mcp`
- **Official MCP Registry Package:** `io.github.Viktornovakuae/b2b-ai-rag-ad-spy-ecommerce-mcp`
- **Pay-Per-Call Autonomous Agents (x402 USDC on Base):** `https://viktorealty-x402-mcp-gateway.reconcilekit-app.workers.dev/.well-known/x402` (`$0.002–$0.003` per edge call, `$0.03–$0.05` per scraper call)

### Cursor / Claude Desktop `mcp.json` Config
```json
{
  "mcpServers": {
    "viktorealty-edge-apis": {
      "url": "https://b2b-ai-rag-ads-ecommerce-mcp.mcpize.run/mcp"
    }
  }
}
```

---

## Live REST APIs on RapidAPI Hub (Free Tier Included)

| # | API | Best For | RapidAPI Hub |
| :--- | :--- | :--- | :--- |
| 1 | **Web to Markdown & AI Metadata Extractor** | RAG, AI Agents, n8n, SEO metadata | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/web-to-markdown-ai-metadata-extractor) |
| 2 | **Disposable Email Verifier & Domain DNS Intelligence** | Anti-fraud signups, MX/SPF/DMARC grading | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/disposable-email-verifier-domain-dns-intelligence) |
| 3 | **IBAN, VAT, Card BIN & E.164 Phone Validator** | Fintech, EU/UK/UAE/KSA VAT, SEPA IBAN | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/iban-vat-card-bin-e-164-phone-validator) |
| 4 | **AI Crawler & robots.txt Auditor** | GPTBot/ClaudeBot audit, `llms.txt` check | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/ai-crawler-robots-txt-auditor) |
| 5 | **RSS Atom & Podcast Feed Parser** | News/podcast JSON feeds & auto-discovery | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/rss-atom-podcast-feed-parser) |
| 6 | **Cron Expression Parser, Humanizer & Next Runs** | Scheduling UIs, DevOps, next 50 UTC runs | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/cron-expression-parser-humanizer-next-runs) |
| 7 | **URL Unshortener, Redirect Tracer & UTM Builder** | Redirect chains, strip `fbclid`/`gclid`, UTM | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/url-unshortener-redirect-tracer-utm-builder) |
| 8 | **LLM JSON Repair & Sanitizer** | Fix broken ChatGPT/Claude/Gemini JSON | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/llm-json-repair-sanitizer) |
| 9 | **Business Days, Working Hours & Timezone** | Custom weekends (Sat-Sun / GCC Fri-Sat) | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/business-days-working-hours-timezone) |
| 10 | **Text Diff, Slugify & Content Sanitizer** | Multilingual SEO slugs, line diff, XSS strip | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/text-diff-slugify-content-sanitizer) |
| 11 | **UUID, ULID, Password & Hash Generator** | Batch UUIDv4/ULID, entropy passwords, SHA | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/uuid-ulid-password-hash-generator) |
| 12 | **JWT Decoder, Base64 & Regex Tester** | JWT expiry check, regex capture groups | [Open on RapidAPI](https://rapidapi.com/viktornovakuae/api/jwt-decoder-base64-regex-tester) |

---

## Quickstart Examples

### 1. Fix Broken LLM JSON (`curl`)
```bash
curl -X POST "https://llm-json-repair-sanitizer.p.rapidapi.com/v1/repair" \
  -H "Content-Type: application/json" \
  -H "X-RapidAPI-Key: YOUR_RAPIDAPI_KEY" \
  -H "X-RapidAPI-Host: llm-json-repair-sanitizer.p.rapidapi.com" \
  -d '{"text": "Sure! Here is the JSON:\n```json\n{name: '\''Alice'\'', score: 95,}\n```"}'
```

### 2. Convert Any Webpage to Clean Markdown for RAG (`Python`)
```python
import requests

resp = requests.post(
    "https://web-to-markdown-ai-metadata-extractor.p.rapidapi.com/v1/convert",
    headers={
        "X-RapidAPI-Key": "YOUR_RAPIDAPI_KEY",
        "X-RapidAPI-Host": "web-to-markdown-ai-metadata-extractor.p.rapidapi.com",
    },
    json={"url": "https://example.com", "includeMetadata": True},
)
data = resp.json()
print(data["title"], len(data["markdown"]))
```

### 3. Verify Disposable Email & Domain DNS/DMARC (`Node.js`)
```js
const res = await fetch(
  "https://disposable-email-verifier-domain-dns-intelligence.p.rapidapi.com/v1/verify-email",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-RapidAPI-Key": process.env.RAPIDAPI_KEY,
      "X-RapidAPI-Host": "disposable-email-verifier-domain-dns-intelligence.p.rapidapi.com",
    },
    body: JSON.stringify({ email: "founder@stripe.com" }),
  }
);
console.log(await res.json());
```

---

## Ready-to-Import n8n Workflow Templates

All templates live in `/n8n-templates/` — download any `.json` file and import it into n8n (**Workflows -> Import from File**), then paste your RapidAPI key in the HTTP Request node:

1. **`ai-research-web2markdown.json`** — Fetch any URL -> Convert to clean Markdown + metadata -> Pass to LLM for summarization.
2. **`lead-enrichment-email-intel.json`** — Verify signup email (disposable check + MX/SPF/DMARC) -> Route valid leads to CRM / Slack.
3. **`rss-to-ai-newsletter.json`** — Parse any RSS/Atom/Podcast feed to clean JSON -> Draft daily AI digest.

---

## Also Available on Zyla API Hub (7-Day Free Trial)
- [Web to Markdown and AI Metadata Extractor API](https://zylalabs.com/api-marketplace/data/web+to+markdown+and+ai+metadata+extractor+api/15923) (`15923`)
- [Disposable Email Verifier and DNS Intel API](https://zylalabs.com/api-marketplace/data/disposable+email+verifier+and+dns+intel+api/15924) (`15924`)
- [IBAN VAT Card BIN and Phone Validator API](https://zylalabs.com/api-marketplace/finance/iban+vat+card+bin+and+phone+validator+api/15925) (`15925`)
- [AI Crawler and Robots Txt Auditor API](https://zylalabs.com/api-marketplace/data/ai+crawler+and+robots+txt+auditor+api/15926) (`15926`)
- [LLM JSON Repair and Sanitizer API](https://zylalabs.com/api-marketplace/data/llm+json+repair+and+sanitizer+api/15927) (`15927`)

---

## Architecture Highlights
- **Runtime**: Cloudflare Workers (TypeScript, native Web Crypto & Fetch APIs, ~5–8 KB bundle per worker)
- **Protocols**: REST (RapidAPI / Zyla), Streamable HTTP MCP (`/mcp`), HTTP 402 USDC Micropayments (`x402`)
- **Security**: Constant-time proxy secret verification, strict SSRF protection blocking private IPv4/localhost/non-HTTP(S), bounded response sizes & timeouts
- **Latency**: Sub-20ms compute at Cloudflare Edge, 0ms cold starts

## License
MIT (Starter Kit & n8n Templates)

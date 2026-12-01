# HenryCrawl Domain, Contacts & Phone Specs MCP

Sold as the **Phone & Domain API** plan (that is the name you will see at checkout).

Three lookups agents need all the time, as typed JSON over one remote MCP endpoint: bulk domain registration/DNS data, the public contact details of company websites, and smartphone specifications.

**$9/month = 1,000 credits** · [Buy a key](https://buy.polar.sh/polar_cl_OsXEChLzzgouv7mFioa9iVvPte1yNtI0dXqxz3wT1m1) · Details: https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/data-api

## Tools
| Tool | What it returns | Limits | Credits |
|---|---|---|---|
| `domain_lookup` | Registered or likely available, registrar, created/expiry date, days until expiry, nameservers, DNSSEC, A/MX/NS/TXT, SPF, DMARC (official registry RDAP and public DNS) | 1-100 domains per call | 1 per 5 domains |
| `company_contacts` | Emails on the company domain (mostly role addresses such as sales@ or info@), phone numbers, LinkedIn/X/Facebook/Instagram/YouTube/TikTok, schema.org address, read live from the homepage and contact/about/imprint pages (robots.txt respected) | 1-20 websites per call, 10-90 s | 1 per 2 domains with contacts; parked, blocked or empty domains are free |
| `phone_specs` | 1-10 phones by name or English Wikipedia URL: chipset, RAM, storage, battery mAh, display, cameras, weight, IP rating, 5G, release date, source URL and CC BY-SA attribution | 1-10 per call | 1 per phone |
| `account_usage` | Credits used and left this month | — | free |

1,000 credits = 1,000 phones, up to 5,000 domains checked in batches of 5+, or up to 2,000 company websites with contacts. Batch your domains: credits round up per call.

Example call:
```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"domain_lookup","arguments":{"domains":["example.com","my-new-brand-idea.app"],"include_dns":true}}}
```

Example prompts: "Which of these 40 brand ideas have a free .com?" · "Find the contact email, phone and LinkedIn page of these 20 companies' websites." · "Compare battery, weight and chipset of the Pixel 9 and Galaxy S24."

Comparisons: https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/alternatives/hunter-io · https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/alternatives/snov-io · https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/alternatives/gsmarena-api

## Connect
Streamable HTTP endpoint: `https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp`. Send the key as `Authorization: Bearer <key>`, `X-API-Key: <key>`, or the URL parameter `?key=<key>` if your client cannot set headers.

Claude Code:
```bash
claude mcp add --transport http henrycrawl-data https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp --header "Authorization: Bearer YOUR_LICENSE_KEY"
```
Cursor (`~/.cursor/mcp.json`):
```json
{ "mcpServers": { "henrycrawl-data": { "url": "https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp", "headers": { "Authorization": "Bearer YOUR_LICENSE_KEY" } } } }
```
Claude Desktop: Settings → Developer → Edit Config, use `npx -y mcp-remote https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp --header "Authorization:${HENRYCRAWL_AUTH}"` with `"env": {"HENRYCRAWL_AUTH": "Bearer YOUR_LICENSE_KEY"}`, then restart.

Check it works: ask *"How many credits do I have left?"*; the agent calls `account_usage` (free) and gets `1000` on a fresh key. If it instead says the tool needs a license key and none was sent, the header never reached the server: check the config and restart the client.

`tools/list` works without a key, so you can inspect every tool schema before buying. The endpoint is shared by all HenryCrawl plans (e-commerce, Amazon, YouTube, Phone & Domain), so `tools/list` shows every tool. A $9 key runs only the tools of its own plan; a call to another plan's tool returns that plan's link and costs nothing. The $19 e-commerce key also runs these tools.

## Get a key
Your license key (starts with `HENRY-`) is shown after checkout and in the Polar customer portal `https://polar.sh/tidyware/portal` (Benefits). Polar Software, Inc. is the merchant of record. Cancel any time in the same portal.

## Billing
Credits are per calendar month (UTC) and reset on the 1st; unused credits do not roll over. Credits round up per call, minimum 1 per successful call; failed or empty calls cost 0. 30 calls per minute per key. Every successful data call returns `credits_charged` and `credits_left`.

## Support
`support@tidyware.app` (reply within 1 business day). Refunds asked for within 7 days of a charge are given in full.

Phone data: Wikipedia contributors, CC BY-SA 4.0 (each row carries its source and attribution). Company contacts may include staff addresses a site publishes; those are personal data under GDPR, so use them lawfully.

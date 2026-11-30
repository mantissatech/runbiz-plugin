# RunBiz for AI apps

Connect [RunBiz](https://runbiz.xyz) to your AI app. Ask about sales, stock,
invoices and profit in plain words, and let the app do routine records.

**MCP URL:** `https://api.runbiz.xyz/mcp` (Streamable HTTP, OAuth 2.1)

When you connect, RunBiz asks you to sign in, pick the business, and choose
what the app may see and do. Payments stay with you: no tool moves money.

## Install

| App | How |
| --- | --- |
| Claude | Settings → Connectors → Add custom connector, then paste the URL |
| Claude Code | `/plugin marketplace add mantissatech/runbiz-plugin`, then `/plugin install runbiz@runbiz` |
| ChatGPT | Find RunBiz in the apps directory, or add the URL in developer mode |
| Codex | `codex mcp add runbiz --url https://api.runbiz.xyz/mcp` then `codex mcp login runbiz` |
| Cursor | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=runbiz&config=eyJ1cmwiOiJodHRwczovL2FwaS5ydW5iaXoueHl6L21jcCJ9) |
| VS Code | `code --add-mcp '{"name":"runbiz","type":"http","url":"https://api.runbiz.xyz/mcp"}'` |
| Gemini CLI | `gemini extensions install https://github.com/mantissatech/runbiz-plugin` |

## Tools

| Area | Read | Write |
| --- | --- | --- |
| Products and stock | `products_search`, `products_get`, `stock_levels`, `stock_movements` | `products_create`, `products_update`, `products_update_price`, `stock_record_movement`, `stock_record_count` |
| Customers and orders | `customers_search`, `customers_summary`, `orders_list`, `orders_get`, `payments_list` | `customers_create`, `customers_update`, `orders_create`, `orders_update_status` |
| Invoices | `invoices_list`, `invoices_get` | `invoices_create` (draft), `invoices_send` |
| Bills and assets | `bills_list`, `fixed_assets_list`, `suppliers_list`, `purchase_orders_list` | `bills_record`, `fixed_assets_add`, `purchase_orders_draft` |
| Money and reports | `reports_summary`, `reports_profit`, `books_balance_sheet`, `books_aged`, `expenses_list`, `loans_list` | `expenses_record` |
| Knowledge | `knowledge_search`, `knowledge_get_document`, `knowledge_list_sources`, `business_profile` | `knowledge_add_text` |

Each tool says whether it only reads (`readOnlyHint`) or can change data
(`destructiveHint`). Write tools take an `idempotency_key` and a `dry_run`
flag. You see only the tools your access allows.

## Files in this repository

| File | For |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code, Claude plugin directory, VS Code |
| `plugin.json`, `mcp.json` | Agent Plugins 1.0: ChatGPT and Codex (OpenAI plugin directory), Cursor, VS Code |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Google Antigravity |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extensions gallery |
| `server.json` | Official MCP Registry (`xyz.runbiz/runbiz`) |

## Links

[Setup guide](https://runbiz.xyz/ai) · [Support](https://runbiz.xyz/support) ·
[Privacy](https://runbiz.xyz/privacy) · [Terms](https://runbiz.xyz/terms) ·
hello@mantissatech.xyz

# VeloFlow MCP connector

Ask Claude, or any assistant that takes MCP connectors, about your VeloFlow accounts: balances, net worth, spending, transactions, paychecks and bills, and debts. The connector is **read-only**. It cannot move money, make payments or change anything in VeloFlow.

[VeloFlow](https://veloflow.io) is a personal finance tracker for web, iPhone and Android. It is not a bank, lender, broker or financial adviser.

This repository documents the hosted connector. The server runs at `https://veloflow.io/api/mcp`; there is nothing to install or run yourself.

## What you need

- A VeloFlow account with **VeloFlow Pro**. Without Pro the connector can list its tools, but every tool answers that Pro is needed.
- No API keys and no environment variables. You sign in with your VeloFlow account through OAuth when your assistant asks.

## Connect it

**Address:** `https://veloflow.io/api/mcp`

- **Claude Code:**
  ```
  claude mcp add --transport http veloflow https://veloflow.io/api/mcp
  ```
  Then run `/mcp` in Claude Code and sign in to VeloFlow.
- **Claude (web, desktop and mobile):** Customize → Connectors → + Add → Add custom connector, and paste the address. On a Team or Enterprise plan, an owner adds it first.
- **ChatGPT:** at chatgpt.com on a computer, Plugins → + → Add custom MCP server, with OAuth (Business, Enterprise or Edu workspaces).
- **Gemini:** on a computer at gemini.google.com, Settings → Personal Intelligence → Connected Apps → + Custom (personal Google Accounts in the US, with Gemini history on).
- **Grok:** at grok.com, Connectors → New connector → Custom. If it asks for a Client ID, enter `veloflow-connector` and leave the secret empty.
- **Any other assistant:** add a custom MCP connector with the address.

Then sign in to VeloFlow when the assistant asks, check what it can read, and choose **Allow**.

## Tools

All six are read-only (`readOnlyHint: true`, `destructiveHint: false`) and read only your own VeloFlow data.

| Tool | What it returns |
| --- | --- |
| `get_overview` | Net worth, total assets, credit card and loan balances, and how many accounts are linked |
| `list_accounts` | Every account with its institution, type and current balance. No account numbers |
| `get_spending` | Money spent and received over the last 1 to 90 days, with spending by category |
| `list_transactions` | Settled transactions from the last 1 to 90 days, newest first, optionally filtered by text or category |
| `get_paycheck_plan` | The next paychecks from the Budget Planner: bills due before each, savings, and what is left |
| `get_debts` | Each credit card and loan with its balance and, where known, APR, minimum payment and next due date |

Try: "Using VeloFlow, what bills are due before my next paycheck?" or "Using VeloFlow, what did I spend on food this month?"

## How it works

- Transport: MCP over Streamable HTTP (POST, JSON responses).
- Sign-in: OAuth 2.0 authorization code flow with PKCE (S256) and dynamic client registration. Discovery starts from the `401` response's `WWW-Authenticate` header.
- Answers state facts from your accounts. They are not financial advice from VeloFlow.

## Privacy

The connector never receives your password, bank login or account numbers. What you ask, and the figures the assistant reads, go to the company that runs the assistant, under that company's own privacy policy and terms. You can disconnect an assistant at any time in VeloFlow under **Settings → AI Assistants**, which ends its access at once. Access also stops if Pro ends.

- Documentation: https://veloflow.io/help#ai
- Privacy policy: https://veloflow.io/privacy
- Support: support@veloflow.io

## License

The documentation in this repository is under the MIT License. The VeloFlow service and its server code are not open source.

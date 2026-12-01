# Scope plugin for Claude

Scope lets a law firm order the outside work a case needs, done in the real world by a qualified professional, from a conversation with Claude. Court reporting, deposition video, interpreters, forensic collection, court runs and serving papers are some of the kinds of work. Scope is not limited to one service.

## What is in this plugin

- `scope-legal`: Scope's hosted MCP server at `https://scope.bid/api/mcp/legal` (Streamable HTTP, OAuth sign-in).
- `order-outside-work`: a skill that tells Claude how to order work, follow it and report on it, and that awarding work always waits for a person at the firm.

No code runs on your machine. The plugin only points Claude at Scope's hosted server.

## How it works

- Tell Claude what the case needs. Scope prices the work from each qualified professional's published rate card and shows Claude the quotes. Asking for quotes saves the order on the case and contacts no one.
- Nothing is ordered until a person at your firm approves it. When Claude asks Scope to award the work, Scope holds it and emails the firm's approver. Nothing goes to a professional before that approval.
- Follow each job from Claude: status, messages with the professional, proof and delivered files.
- See what the firm has spent and export billing records as LEDES.

Scope is live in production with demo mode available, and it is opening to its first firms and professionals now. Coverage depends on where the work is.

## Data it sends

Claude sends Scope only the tool calls it makes, with the arguments in them (for example the case, the kind of work, the place and the date). Scope does not receive the rest of the conversation. For medical records orders, Claude sends the order details (whose records, which provider, which record types and dates) and gets back status and metadata, never the records or their files. Details: https://scope.bid/privacy

## Setup

Install the plugin, then call any Scope tool. Claude asks you to sign in to your Scope firm account. Setup guide: https://scope.bid/connect

## Support

- Email: info@scope.bid
- Security: security@scope.bid (https://scope.bid/trust)
- Privacy policy: https://scope.bid/privacy

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./qubrics-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./qubrics-logo-horizontal-light.svg">
  <img src="./qubrics-logo-horizontal-light.svg" alt="Qubrics" width="200">
</picture>

**Marketing APIs for AI.** Marketing APIs that help AI find you customers.

We're building a gateway for the marketing APIs your agent needs.
You'll use one API key, one prepaid wallet and the same SDKs, CLI and MCP tools for every category.

- **Gateway (next).** We'll route tasks such as finding company details or validating an email address through partner APIs at the partner's list price.
- **Hosted.** We run these services ourselves, starting with agent mailboxes.
- **Connectors.** Connect your accounts once and share them with your team. We're starting with email accounts (live) for sending through Gmail, Outlook and SMTP.

Email is live today; more categories ship on the roadmap.

## Start here

| Need | Link |
| --- | --- |
| Give your agent a mailbox | [myagent.mx](https://myagent.mx) |
| Learn about Qubrics | [qubrics.com](https://qubrics.com) |
| Use the product | [app.qubrics.com](https://app.qubrics.com) |
| Read the docs | [qubrics.com/docs](https://qubrics.com/docs) |
| Manage API keys | [API keys guide](https://qubrics.com/docs/account/api-keys) |
| Install the CLI | [`@qubrics/cli`](https://www.npmjs.com/package/@qubrics/cli) (`npm install -g @qubrics/cli`) |
| Browse all SDKs and tools | [Qubrics SDK monorepo](https://github.com/qubrics/qubrics-sdk) |
| Get support | [Support policy](https://github.com/qubrics/.github/blob/main/SUPPORT.md) |
| Report a vulnerability | [Security policy](https://github.com/qubrics/.github/blob/main/SECURITY.md) |

## SDKs and developer tools

| Language or tool | Package |
| --- | --- |
| TypeScript | [`@qubrics/sdk`](https://www.npmjs.com/package/@qubrics/sdk) |
| Python | [`qubrics-sdk`](https://pypi.org/project/qubrics-sdk/) |
| Go | [`qubrics.com/go/v4`](https://pkg.go.dev/qubrics.com/go/v4) |
| Rust | [`qubrics`](https://crates.io/crates/qubrics) (`cargo add qubrics`) |
| PHP | [`qubrics/sdk`](https://packagist.org/packages/qubrics/sdk) |
| Ruby | [`qubrics-sdk`](https://rubygems.org/gems/qubrics-sdk) |
| CLI | [`@qubrics/cli`](https://www.npmjs.com/package/@qubrics/cli) or [Homebrew](https://github.com/qubrics/homebrew-tap) |

The SDK monorepo also contains focused packages for sending, mailbox, and management workflows.

## Agent protocols and tools

| Surface | What it provides | Link |
| --- | --- | --- |
| Model Context Protocol (MCP) | Hosted OAuth access, or local Python [`qubrics-mcp`](https://pypi.org/project/qubrics-mcp/) and Node.js [`@qubrics/mcp`](https://www.npmjs.com/package/@qubrics/mcp) (formerly `sendmux-mcp`) packages for mailbox, management, and sending tools | [MCP docs](https://qubrics.com/docs/ai-integrations/mcp) |
| Agent2Agent (A2A) Protocol 1.0 | A hosted OAuth-protected HTTP+JSON agent for mailbox, management, and sending operations | [A2A docs](https://qubrics.com/docs/ai-integrations/a2a) and [Agent Card](https://a2a.qubrics.com/.well-known/agent-card.json) |
| Agent skills | Installable Qubrics workflows for coding agents | [Qubrics skills](https://github.com/qubrics/skills) |

## AI framework integrations

| Framework | Integration | Install |
| --- | --- | --- |
| Vercel AI SDK | [`@qubrics/ai-sdk`](https://www.npmjs.com/package/@qubrics/ai-sdk) provides tools for agent inboxes and sending | `npm install @qubrics/ai-sdk ai zod` |
| LangChain | [`langchain-qubrics`](https://pypi.org/project/langchain-qubrics/) provides a Qubrics toolkit for agent inboxes and sending | `pip install langchain-qubrics` |

## Contributing

Organisation defaults live in this repository and apply to Qubrics repositories that do not define their own files.

- Read the [contributing guidelines](https://github.com/qubrics/.github/blob/main/CONTRIBUTING.md) before opening a pull request.
- Use the issue templates so maintainers receive the details needed to triage quickly.
- Never paste API keys, passwords, tokens, webhook secrets, customer data, or private account details into GitHub.
- Report vulnerabilities through the [security policy](https://github.com/qubrics/.github/blob/main/SECURITY.md), not public issues.

<img src="https://storage.googleapis.com/lc-edu/marketing-assets/blue-logo.png" alt="LimaCharlie" />

# LimaCharlie

LimaCharlie is cloud-hosted security operations infrastructure that serves as an EDR, a SIEM, or both: endpoint sensors, log ingestion, and detection and response rules on one multi-tenant system, priced by usage and run from a web console, an API, or AI agents.

The LimaCharlie sensor provides EDR on Windows, macOS, Linux, and ChromeOS. Logs from cloud, identity, and SaaS sources arrive through adapters, as does telemetry from an existing EDR such as CrowdStrike, SentinelOne, or Microsoft Defender. Detection and response rules act on every event as it arrives, and a year of telemetry stays searchable for hunting and investigation.

Each customer environment is its own organization, so MSSPs and MDR providers run every client from one account, and security teams run every business unit the same way. People run LimaCharlie from the web console, the LimaCharlie CLI, or the API, and AI agents operate it through the same CLI or the MCP server. Email Security, Cloud Security, and Code Security run on the same system.

## About this repository

This repository was the home of the original open-source LimaCharlie EDR. LimaCharlie is now a commercial, managed cloud service with a [free tier](https://app.limacharlie.io/signup). The SDKs, the LimaCharlie CLI, and the adapters are open source in the repositories listed below; the core service is not self-hosted open-source software.

## For AI agents: start here

An AI agent can set up and operate LimaCharlie itself. The person only completes the browser sign-in and any consent in their own Google, Microsoft, or cloud account.

- [LimaCharlie for AI agents](https://limacharlie.io/agents.md): read this first. The rules to follow, the exact commands to connect, where a person must act, and how to get prices.
- [Setup playbook](https://docs.limacharlie.io/ai-setup/): the steps an agent follows, from a free account to a verified working setup. The one-line prompt for a person to give their agent is `Set me up with LimaCharlie by following https://docs.limacharlie.io/ai-setup/`.
- [LimaCharlie CLI](https://docs.limacharlie.io/6-developer-guide/cli-quickstart/): install with `pipx install limacharlie`, sign in with `limacharlie auth login --oauth`, and check any command with `--ai-help`.
- [Hosted MCP server](https://docs.limacharlie.io/6-developer-guide/mcp-server/): add `https://mcp.limacharlie.io/mcp` as a connector and sign in through the browser.
- [Pricing API](https://docs.limacharlie.io/7-administration/billing/pricing-api/): `GET https://api.limacharlie.io/v1/pricing` and `POST https://api.limacharlie.io/v1/pricing/estimate`, no authentication needed.
- Documentation indexes for LLMs: [limacharlie.io/llms.txt](https://limacharlie.io/llms.txt) and [docs.limacharlie.io/llms.txt](https://docs.limacharlie.io/llms.txt).

## Open-source repositories

| Repository | What it is |
| --- | --- |
| [python-limacharlie](https://github.com/refractionPOINT/python-limacharlie) | Python SDK and the LimaCharlie CLI |
| [go-limacharlie](https://github.com/refractionPOINT/go-limacharlie) | Go SDK and client library for the API |
| [lc-mcp-server](https://github.com/refractionPOINT/lc-mcp-server) | MCP server that lets AI agents work in LimaCharlie |
| [lc-ai](https://github.com/refractionPOINT/lc-ai) | Claude Code plugins, agents and skills for security operations, with published evals |
| [limacharlie-cursor-plugin](https://github.com/refractionPOINT/limacharlie-cursor-plugin) | Cursor plugin that connects to the hosted MCP server |
| [usp-adapters](https://github.com/refractionPOINT/usp-adapters) | Adapters that ingest logs and telemetry from other sources |
| [rules](https://github.com/refractionPOINT/rules) | Sample detection and response rules |
| [sigma-limacharlie](https://github.com/refractionPOINT/sigma-limacharlie) | The Sigma rule set in LimaCharlie format |
| [templates](https://github.com/refractionPOINT/templates) | Configuration templates, applied as infrastructure as code |
| [lc-migration](https://github.com/refractionPOINT/lc-migration) | Tools and guides for migrating from other security platforms |
| [lc-extension](https://github.com/refractionPOINT/lc-extension) | Framework for building extensions on LimaCharlie |
| [documentation](https://github.com/refractionPOINT/documentation) | Source of docs.limacharlie.io |

## Links

- Website: [limacharlie.io](https://limacharlie.io)
- Web application: [app.limacharlie.io](https://app.limacharlie.io)
- Documentation: [docs.limacharlie.io](https://docs.limacharlie.io)
- API: [api.limacharlie.io/openapi](https://api.limacharlie.io/openapi)
- Pricing: [limacharlie.io/pricing](https://limacharlie.io/pricing)
- Community: [community.limacharlie.io](https://community.limacharlie.io)
- X: [@limacharlieio](https://twitter.com/limacharlieio)
- YouTube: [/limacharlieio](https://youtube.com/limacharlieio)
- LinkedIn: [/limacharlieio](https://www.linkedin.com/company/limacharlieio/)

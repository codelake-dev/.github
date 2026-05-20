<div align="center">

# codelake.

### Security intelligence platform. Six modules. One exploit graph.

[**codelake.dev**](https://codelake.dev) · [hello@codelake.dev](mailto:hello@codelake.dev)

</div>

---

Traditional security scanners understand code. **codelake understands applications** — how the call graph flows, what's actually reachable from the internet, which findings would survive a real attack, and how compliance evidence maps to the code that earns it.

One platform, one PR queue, one auditor portal, one exploit graph that connects them all.

## What we build

<table>
<tr>
<td valign="top" width="50%">

#### Backend & Core
- [**codelake**](https://github.com/codelake-dev/codelake) — Laravel backend powering scanning, AI Autofix, compliance evidence, the MCP runtime, and the auditor portal
- [**api-docs**](https://github.com/codelake-dev/api-docs) — OpenAPI 3.1 spec
- [**docs**](https://github.com/codelake-dev/docs) — User documentation
- [**workers**](https://github.com/codelake-dev/workers) — Cloudflare Workers (scan dispatch + signup)

#### Developer surfaces
- [**cli**](https://github.com/codelake-dev/cli) — Go CLI · offline scan · LSP daemon · MCP server · agent-loop review
- [**mcp-server**](https://github.com/codelake-dev/mcp-server) — `@codelake/mcp-server` stdio bridge for Claude Code, Cursor, Windsurf
- [**vscode**](https://github.com/codelake-dev/vscode) — VS Code extension
- [**jetbrains**](https://github.com/codelake-dev/jetbrains) — JetBrains IDE plugin

</td>
<td valign="top" width="50%">

#### SDKs
- [**shield**](https://github.com/codelake-dev/shield) — Shield RASP SDKs · 9 languages · MIT monorepo
- [**error-tracking**](https://github.com/codelake-dev/error-tracking) — Error-tracking SDKs · 9 languages · MIT monorepo

#### Standalone products
- [**freescan**](https://github.com/codelake-dev/freescan) — Free-tier web scanner at [quickaudit.dev](https://quickaudit.dev)
- [**mcp-scanner**](https://github.com/codelake-dev/mcp-scanner) — MCP server security scanner at [mcpscanner.app](https://mcpscanner.app)

#### Marketing
- [**website**](https://github.com/codelake-dev/website) — codelake.dev (Astro)
- [**comingsoon**](https://github.com/codelake-dev/comingsoon) — Pre-launch teaser

</td>
</tr>
</table>

## Security disclosure

Found a vulnerability? We have a structured response policy:

- **Machine-readable:** [`codelake.dev/secrets.json`](https://codelake.dev/secrets.json) (response targets, scope, safe harbor)
- **Email:** [security@codelake.dev](mailto:security@codelake.dev)
- **Response targets:** Critical 4h · High 24h · Medium 7d · Low 30d

## Licensing

Our distribution-strategic open-source pieces (CLI, MCP server, IDE extensions, Shield SDKs, Error-Tracking SDKs) ship under **MIT** so adoption stays frictionless. The backend, standalone products, and marketing surfaces are **proprietary**. Each repo's `LICENSE` is canonical.

## Brand

codelake. is a registered product of **codelake Technologies LLC**, an [Akyros Labs](https://akyros.com) brand. The wordmark always carries the period in `#3a9bb0` architecture-teal — that's the mark.

---

<div align="center">

*Built for engineering teams who measure twice and cut once.*

[codelake.dev](https://codelake.dev) · [@codelake-dev](https://github.com/codelake-dev) · [hello@codelake.dev](mailto:hello@codelake.dev)

</div>

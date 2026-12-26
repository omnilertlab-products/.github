<p align="center">
  <img src="https://raw.githubusercontent.com/omnilertlab-products/.github/main/profile/assets/logo.svg" width="112" alt="OmniLertLab Products logo" />
</p>

<h1 align="center">OmniLertLab Products</h1>

<p align="center"><strong>Security &amp; compliance tooling for AI agents</strong></p>

<p align="center">
  <a href="https://omnilert.tech">Website</a> ·
  <a href="https://api.omnilert.tech">Edge APIs</a> ·
  <a href="https://apify.com/omnilertlab">Apify Actors</a> ·
  <a href="https://github.com/omnilertlab">GitHub @omnilertlab</a> ·
  <a href="mailto:hi@omnilert.tech">hi@omnilert.tech</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/servers/omnilertlab/mcp-doctor"><img src="https://glama.ai/mcp/servers/omnilertlab/mcp-doctor/badges/score.svg" alt="mcp-doctor on Glama" /></a>
  <a href="https://apify.com/omnilertlab"><img src="https://img.shields.io/badge/Apify-10%20public%20Actors-0f766e" alt="10 public Actors on Apify" /></a>
  <a href="https://api.omnilert.tech"><img src="https://img.shields.io/badge/Edge%20APIs-live-0f766e" alt="Edge APIs are live" /></a>
</p>

OmniLertLab is an independent software lab by Mehrshad Hamavandy. This organisation is the flagship hub for its products: small, focused tools that check the things AI agents depend on — MCP configurations, tool schemas, EU-facing websites, and the APIs behind screening and trust checks. Every link below was checked live before it was added here.

## Start here

| You need to | Start with | Try it | Price / status |
| --- | --- | --- | --- |
| Audit an MCP configuration for leaked secrets and risky permissions | **mcp-doctor** | [Try mcp-doctor](https://mcp-doctor.omnilert.tech) · [GitHub](https://github.com/omnilertlab/mcp-doctor) | Free, MIT |
| Stop unreviewed MCP tool-schema drift reaching production | **mcp-lock** | [GitHub](https://github.com/omnilertlab/mcp-lock) · [Action](https://github.com/omnilertlab/mcp-lock-action) · [npm](https://www.npmjs.com/package/@omnilertlab/mcp-lock) · [Trust Ledger](https://ledger.omnilert.tech) | Free, MIT |
| Monitor an EU-facing website against a technical baseline | **Camber** | [Run the free scan](https://camber.omnilert.tech) · [Pricing](https://camber.omnilert.tech/pricing) | Free scan; Evidence Pack $69 one-time; plans from $79/month |
| Add sanctions, domain-trust and content checks to your own stack | **Edge APIs** | [Get an API key](https://api.omnilert.tech) · [Documentation](https://api.omnilert.tech/docs) | Free tier; Starter $19/month; Pro $49/month |
| Run hosted security and compliance checks without hosting them | **Apify Actors** | [Browse the Actors](https://apify.com/omnilertlab) | 10 public Actors; see each Actor for pricing |
| Learn Rattle by running real examples | **Rattle by Example** | [Start learning](https://rattle.omnilert.tech) · [GitHub](https://github.com/omnilertlab/rattle-by-example) | Live interactive guide and playground |
## MCP security

### mcp-doctor — audit the configuration before it leaks

A security scanner for MCP configurations in Claude Code, Cursor, VS Code and Windsurf. It looks for leaked secrets, dangerous permissions, tool poisoning and schema drift, and reports a 0–100 score with concrete fixes. Free and MIT-licensed; run it with `npx @omnilertlab/mcp-doctor`.

[Try mcp-doctor](https://mcp-doctor.omnilert.tech) · [Star on GitHub](https://github.com/omnilertlab/mcp-doctor) · [Listed on Glama](https://glama.ai/mcp/servers/omnilertlab/mcp-doctor)

### mcp-lock — pin tool schemas, fail CI on drift

A companion CLI and GitHub Action that pins MCP tool schemas and fails CI when a tool changes without review — the rug-pull and drift problem, caught in the pull request instead of in production. Free and MIT-licensed; run the CLI with `npx @omnilertlab/mcp-lock`, or use the GitHub Action.

[Star on GitHub](https://github.com/omnilertlab/mcp-lock) · [GitHub Action](https://github.com/omnilertlab/mcp-lock-action) · [npm package](https://www.npmjs.com/package/@omnilertlab/mcp-lock) · [MCP Trust Ledger](https://ledger.omnilert.tech)

## Compliance

### Camber — EU technical baseline monitoring

Camber scans and monitors EU-facing websites against a technical baseline: tracking and consent signals, security headers, accessibility signals, and evidence you can hand to a reviewer. It is a monitoring tool, not legal advice, and it says so.

[Run the free scan](https://camber.omnilert.tech) · [Pricing](https://camber.omnilert.tech/pricing) — free scanner, $69 one-time Evidence Pack, monitoring plans from $79/month.

### In this organisation

- [cf-policy-guardian-lite](https://github.com/omnilertlab-products/cf-policy-guardian-lite) — an early public repository on agent-safety policy guarding. Expect it to change.
## APIs

### Edge APIs — screening and trust checks over HTTP

Pay-per-call APIs for the checks agents and backends keep needing: sanctions screening, domain-trust reports, URL-to-Markdown extraction, and technology-stack audits. Start on the free tier, read the documentation, and upgrade when volume justifies it — Starter is $19/month and Pro is $49/month.

[Get an API key](https://api.omnilert.tech) · [Documentation](https://api.omnilert.tech/docs) · [Pricing](https://api.omnilert.tech)

### Apify Actors — hosted versions of the same checks

Ten public Actors on Apify cover MCP health and configuration checks, EU AI Act and sanctions screening, domain-trust analysis, and website audits. Use them when you want a hosted run instead of wiring up an API key.

[Browse OmniLertLab on Apify](https://apify.com/omnilertlab)

## Learning

### Rattle by Example

An interactive guide and playground for Rattle: read a short lesson, run the example, change it, and run it again. The course site and the source repository are both public.

[Start learning](https://rattle.omnilert.tech) · [Star on GitHub](https://github.com/omnilertlab/rattle-by-example)

## Honest status

- Links and prices on this page were checked on 19 December 2026. If a product is not live yet, it is labelled coming soon above rather than linked to a dead page.
- The open-source tools are early and their star counts are small. They are free to inspect, run and fork — judge them by the code and the checks, not by badges.
- Both MCP tools are on npm: run them with `npx @omnilertlab/mcp-doctor` and `npx @omnilertlab/mcp-lock`.
- Camber and the Edge APIs are paid products with free entry points. Their pricing pages are the source of truth if a price here ever disagrees.

## Contact

Questions, corrections, or a check you wish existed: [hi@omnilert.tech](mailto:hi@omnilert.tech) or [omnilert.tech](https://omnilert.tech). If a tool here saves you time, starring its repository helps the next person find it.

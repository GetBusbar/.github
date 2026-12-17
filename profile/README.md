<!--
  This file is the GitHub ORG PROFILE readme. It renders at https://github.com/GetBusbar
  only when it lives in GetBusbar/.github at the path profile/README.md.

  To publish: copy this file to profile/README.md in GetBusbar/.github, and copy the
  org-profile/assets/ directory next to it as profile/assets/. The image paths below are
  relative and assume that layout. The SVGs are generated from onthebench.ai data and are
  regenerated when the field is re-measured; keep the two copies in step.
-->

<p align="center">
  <img src="assets/busbar-logo.png" alt="Busbar" width="96" height="96">
</p>

<h1 align="center">Busbar</h1>

<p align="center"><strong>Your AI control plane, in one static Rust binary.</strong><br>
Point any SDK at one URL, reach any provider, and keep serving when a provider does not.</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/matrix-dark.svg">
  <img src="assets/matrix-light.svg" alt="Six by six matrix of ingress protocol against upstream protocol. All 36 pairs served. The same-protocol diagonal is forwarded byte for byte.">
</picture>

Six wire protocols, first class on both sides, in either direction. Same-protocol routes are byte-for-byte identical to calling the provider directly, because Busbar forwards your original bytes; cross-protocol, every modelled field arrives in the target's native shape.

Self-hosted, always. No hosted service, no signup, nothing phones home, and your provider keys stay in your own config on your own machine.

## Two lines

```diff
- client = OpenAI(api_key=OPENAI_KEY)
+ client = OpenAI(api_key=BUSBAR_TOKEN, base_url="http://localhost:8080/v1")

  # "fast" is a pool you define in config: 80% Claude, 20% GPT, Bedrock on failover
  client.chat.completions.create(model="fast", messages=[{"role": "user", "content": "Hi"}])
```

That request left as OpenAI, may have been served by Anthropic, and came back as OpenAI. If Anthropic had failed before the first byte, Busbar would have moved to the next lane without your client noticing.

## Why not LiteLLM, Kong or Portkey

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/field-dark.svg">
  <img src="assets/field-light.svg" alt="Wire protocol pairs served, idle resident memory and container image size, comparing Busbar with LiteLLM, Kong and Portkey.">
</picture>

Same box, same harness, same day, published cell by cell with its own verdict and reason at [onthebench.ai](https://onthebench.ai). In the 2026-08-03 Busbar 1.5.1 snapshot, Busbar served all 36 ingress and upstream wire-protocol pairs where LiteLLM served 8, Portkey 8 and Kong 4, at 7.3 MiB idle and 5.74 MiB of compressed image against 360.77 MiB for LiteLLM's.

The full table, with what each row does and does not say, is in the [Busbar README](https://github.com/GetBusbar/busbar#a-boundary-not-just-a-proxy).

## Repositories

| | |
|---|---|
| **[Busbar](https://github.com/GetBusbar/busbar)** | The gateway. One static Rust binary, Apache-2.0. |
| [busbar-deploy-helm](https://github.com/GetBusbar/busbar-deploy-helm) · [terraform-provider-busbar](https://github.com/GetBusbar/terraform-provider-busbar) · [busbar-iac-pulumi](https://github.com/GetBusbar/busbar-iac-pulumi) · [busbar-iac-crossplane](https://github.com/GetBusbar/busbar-iac-crossplane) · [homebrew-busbar](https://github.com/GetBusbar/homebrew-busbar) · [busbar-dist-scoop](https://github.com/GetBusbar/busbar-dist-scoop) | Deploy and install it: Helm, Terraform, Pulumi, Crossplane, Homebrew, Scoop. |
| [busbar-cli-admin](https://github.com/GetBusbar/busbar-cli-admin) · [busbar-go](https://github.com/GetBusbar/busbar-go) · [busbar-python](https://github.com/GetBusbar/busbar-python) · [busbar-js](https://github.com/GetBusbar/busbar-js) | Drive the admin API: a CLI and typed clients. |
| [busbar-plane-llm](https://github.com/GetBusbar/busbar-plane-llm) · [busbar-plane-mcp](https://github.com/GetBusbar/busbar-plane-mcp) · [busbar-plane-a2a](https://github.com/GetBusbar/busbar-plane-a2a) · [busbar-plane-decisions](https://github.com/GetBusbar/busbar-plane-decisions) · [busbar-plane-streaming](https://github.com/GetBusbar/busbar-plane-streaming) | Protocol planes: LLM, MCP, A2A, Decisions, and Streaming. |
| [busbar-store-postgres](https://github.com/GetBusbar/busbar-store-postgres) · [busbar-store-mysql](https://github.com/GetBusbar/busbar-store-mysql) · [busbar-store-sqlite](https://github.com/GetBusbar/busbar-store-sqlite) · [busbar-store-valkey](https://github.com/GetBusbar/busbar-store-valkey) · [busbar-store-memory](https://github.com/GetBusbar/busbar-store-memory) | Governance state, shared across a cluster or in memory. |
| [busbar-auth-oidc](https://github.com/GetBusbar/busbar-auth-oidc) · [busbar-auth-oauth](https://github.com/GetBusbar/busbar-auth-oauth) · [busbar-auth-github](https://github.com/GetBusbar/busbar-auth-github) · [busbar-auth-ldap](https://github.com/GetBusbar/busbar-auth-ldap) · [busbar-auth-sigv4](https://github.com/GetBusbar/busbar-auth-sigv4) · [busbar-secret-vault](https://github.com/GetBusbar/busbar-secret-vault) | Identity and secrets, wired to what you already run. |
| [busbar-hook-webrequest](https://github.com/GetBusbar/busbar-hook-webrequest) · [busbar-hook-complexity](https://github.com/GetBusbar/busbar-hook-complexity) · [busbar-hook-ranking](https://github.com/GetBusbar/busbar-hook-ranking) · [busbar-export-otlp](https://github.com/GetBusbar/busbar-export-otlp) · [busbar-export-prometheus](https://github.com/GetBusbar/busbar-export-prometheus) | Hooks and telemetry exporters on the normalized request path. |
| [benchmarking](https://github.com/GetBusbar/benchmarking) | The neutral harness behind onthebench.ai. |

Docs at **[getbusbar.com](https://getbusbar.com)**, agent-readable at [llms.txt](https://getbusbar.com/llms.txt).

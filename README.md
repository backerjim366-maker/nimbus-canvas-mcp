# Nimbus AI Studio — Official Canvas MCP Server

[![MCP OAuth 2.1](https://img.shields.io/badge/MCP-Streamable_HTTP_%2B_OAuth_2.1-0A0A0A?style=flat-square)](https://nimbusaigc.com/app/docs?lang=en)
[![Website](https://img.shields.io/badge/Nimbus_AI_Studio-nimbusaigc.com-D4AF37?style=flat-square)](https://nimbusaigc.com/?lang=en)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)

Connect **Claude**, **Cursor**, **Codex**, **VS Code / GitHub Copilot**, **Antigravity**, or any Model Context Protocol (MCP) agent directly to **Nimbus AI Studio**'s node-based infinite storyboard canvas via **Remote Streamable HTTP + OAuth 2.1 (PKCE S256)**.

Orchestrate multi-shot AI video, image, and 4K upscaling storyboards across **30+ curated generative models** with **workspace-level spend caps**, **stable asset reference wiring**, and **mandatory signed pre-spend cost quoting**.

- **Remote MCP Endpoint (Streamable HTTP)**: `https://nimbusaigc.com/api/mcp`
- **OAuth 2.1 Protected Resource Metadata (RFC 9728)**: `https://nimbusaigc.com/.well-known/oauth-protected-resource/api/mcp`
- **Developer & MCP Documentation**: https://nimbusaigc.com/app/docs?lang=en
- **Nimbus AI Studio**: https://nimbusaigc.com/?lang=en
- **Support**: support@nimbusaigc.com

---

## Why Cost-Safe by Design?

Autonomous AI agents should never trigger unbounded paid video renders inside a tool loop. Nimbus Canvas MCP enforces four layers of financial and workspace safety:

1. **Read & Draft for Free**: Agents can inspect authorized canvases, search character/scene reference libraries, upload local reference media, wire structured `promptParts` references across shots, and save canvas drafts without spending any credits.
2. **Generation Disabled by Default**: Paid image/video generation is turned **off** by default on new connections. Workspace owners explicitly enable generation per connection and per canvas with a **24-hour credit budget** and **max job cap**.
3. **Mandatory Pre-Spend Quoting & Idempotency**: Every paid submission requires a signed quote (`quote_generation` or `quote_canvas_batch`) and an explicit idempotency key before `submit_generation` / `submit_canvas_batch` can execute.
4. **100% Automatic Refund on Failed Renders**: Pay-as-you-go one-time credit packs (starting at $12, zero monthly subscriptions) with automatic point refunds if an upstream model render fails.

---

## Available MCP Tools (18)

| Category | Tools | Description |
| :--- | :--- | :--- |
| **Canvas & Storyboard** | `list_canvases`, `get_canvas`, `apply_canvas_batch`, `preview_material_matches` | Inspect authorized storyboards, create/connect image & video shot nodes, and resolve `@character` / `@scene` asset references. |
| **Assets & Media** | `list_assets`, `search_assets`, `get_asset`, `prepare_asset_upload`, `get_asset_upload` | Browse reference assets, upload local images/videos/audio via signed upload URLs, and retrieve 2-hour keyless signed `downloadUrl` links for finished renders. |
| **Models & Live Pricing** | `list_models`, `get_model`, `get_model_capabilities`, `get_model_pricing` | Discover 30+ video, image, and 4K upscaling models, supported durations/aspect ratios/resolutions, reference constraints, and live point pricing. |
| **Quoted Generation** | `quote_generation`, `submit_generation`, `quote_canvas_batch`, `submit_canvas_batch`, `get_generation_status` | Obtain exact point quotes prior to execution, dispatch single or multi-shot canvas batches, and track render progress to completion. |

---

## Quick Setup (OAuth 2.1 + PKCE S256)

Nimbus Canvas MCP uses **OAuth 2.1 Authorization Code + PKCE (`S256`)** with workspace-scoped public client IDs created inside your Nimbus account (no plaintext API keys or client secrets are stored in your local IDE config):

1. Sign in at **[nimbusaigc.com](https://nimbusaigc.com/?lang=en)** and open **Canvas → AI Access**.
2. Click **New Connection**, choose the specific canvas(es) you want to grant access to, and keep generation read/draft-only or set a 24-hour credit cap.
3. Select your MCP client preset (**Claude Desktop / Claude Code**, **Cursor**, **Codex**, **VS Code**, or **Generic stdio via `npx -y mcp-remote@0.14.3`**) and paste the generated configuration snippet.
4. Complete the one-time browser OAuth 2.1 approval screen when your agent first connects.
5. Verify with a read-only prompt:
   > *"List my authorized Nimbus canvases and available video models without modifying anything or running generation."*

---

## License

Documentation and MCP registry metadata in this repository are released under the [MIT License](./LICENSE).

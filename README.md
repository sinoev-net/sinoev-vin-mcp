# SinoEV China EV VIN & Battery SOH (`sinoev-vin-mcp`, v5.2.0)

[![SinoEV China EV VIN & Battery SOH MCP connector](https://glama.ai/mcp/connectors/net.sinoev/vin/badges/score.svg)](https://glama.ai/mcp/connectors/net.sinoev/vin)

Verify China-built EVs, plug-in hybrids, hybrids, and petrol vehicles (BYD, Zeekr, Geely, Tesla Shanghai, MG, XPeng, VW ID.4/ID.6 Crozz, Chery, Leapmotor, AITO, Deepal, and more) by their 17-character ISO 3779 `L`-VIN (`^L[A-HJ-NPR-Z0-9]{16}$`, masked example `LFVVB9E60M5******`).

- **Live Multi-Currency Plans (`getPlans`)**: Inspect live Basic (free), Lite (factory battery pack engineering, cell maker and code, voltage platform, factory taxi or ride-hail flag, and exact China build trim), Plus (mainland China insurance claims, total-loss checks, replaced parts, and ownership transfers), and Pro (everything in Plus plus EV/PHEV cloud battery SOH, cycle count, fast-charge share, and wear comparison) pricing without needing a VIN.
- **Free Pre-Check & Interactive Card (`checkVin`)**: Decode factory model, year, powertrain, battery capacity (`kWh`), cell chemistry, rated range, China SAMR model-batch recall notices, `chinaInsuranceRecord` status, grouped free specs (`specGroups`), and private browser checkout handoff links (`unlockUrl`), paired with an interactive MCP Apps pre-check card (`ui://sinoev-vin/precheck-card.html`) in supporting hosts and plain-text output in CLI/IDE clients.
- **Delivered Report Reader (`getReport`)**: Retrieve anonymized pre-export China insurance claims, total-loss checks, replaced-part lists, and cloud battery SOH / DC fast-charge ratio from a buyer-supplied paid report link or credential.
- **Independent MIIT `H`-Prefix Boundary**: Vehicles with `HXM` (Xiaomi), `HLX` (Li Auto), or `HJN` (NIO) prefixes require manual pre-check via `support@sinoev.net`.
- **Single Source of Truth**: Operated by SINOEV LTD (England and Wales, Company No. `17529365`). All tiers, currencies, amounts, and refund policies come live from the API and [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=sinoev_vin_mcp).

## Connect in Claude (Remote MCP Connector)

Connect SinoEV VIN directly in Claude with zero API keys and zero OAuth setup. All three tools (`getPlans`, `checkVin`, `getReport`) are read-only, and paid report checkout happens privately in the buyer's browser.

- **Claude Web / Desktop Custom Connector**: Open `https://claude.ai/settings/connectors`, add a new remote MCP connector, and paste:
  `https://www.sinoev.net/api/vin/mcp`
- **Claude Code CLI**:
```bash
claude mcp add --transport http sinoev-vin https://www.sinoev.net/api/vin/mcp
```
- **Claude Desktop / MCP JSON**:
```json
{
  "mcpServers": {
    "sinoev-vin": {
      "type": "http",
      "url": "https://www.sinoev.net/api/vin/mcp"
    }
  }
}
```
- Supports interactive MCP Apps card (`ui://sinoev-vin/precheck-card.html`) in compatible hosts and structured JSON/text responses everywhere else.
- Official AI setup guide: https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=sinoev_vin_mcp

## Connect in Gemini / Antigravity (`agy plugin install`)

This repository ships as a ready-to-install, keyless Google Antigravity plugin (`plugin.json`, `mcp_config.json`, `skills/sinoev-vin/SKILL.md`, and `assets/logo.svg`).

```bash
agy plugin install https://github.com/sinoev-net/sinoev-vin-mcp
```

- Renders the interactive pre-check card inline in Antigravity App and returns plain-text summaries in Antigravity CLI and IDE extensions.
- For Gemini CLI or custom Gemini MCP clients, point your Streamable HTTP MCP config at `https://www.sinoev.net/api/vin/mcp` (no API key required).
- Once approved in the Partner Marketplace, you can also install via: `agy plugin install sinoev-vin@antigravity-plugins-partners`.

## Option 1: Install in Google Antigravity

This repository is packaged as a zero-auth Google Antigravity plugin (`plugin.json`, `mcp_config.json`, `skills/sinoev-vin/SKILL.md`, and `assets/logo.svg`). It connects directly to `https://www.sinoev.net/api/vin/mcp` with no API keys or OAuth login required, rendering the interactive pre-check card inline in Antigravity App and returning structured plain-text summaries in Antigravity CLI and IDE extensions.

```bash
agy plugin install https://github.com/sinoev-net/sinoev-vin-mcp
```

## Option 2: Connect Remote MCP (`streamable-http`, Zero Install)

Official MCP Registry ID: `net.sinoev/vin` (`5.2.0`)

```json
{
  "mcpServers": {
    "sinoev-vin": {
      "type": "streamable-http",
      "url": "https://www.sinoev.net/api/vin/mcp"
    }
  }
}
```

### Exposed Read-Only Keyless Tools
- `getPlans`: Fetch live multi-currency Basic, Lite, Plus, and Pro plan quotes, supported currencies, a sample report link, and L-prefix vs H-prefix VIN eligibility boundaries.
- `checkVin`: Validate a buyer-supplied 17-character `L`-VIN, inspect factory battery specs, China SAMR model-batch recalls, and `chinaInsuranceRecord` claims/SOH eligibility, render an interactive MCP App pre-check card in supporting hosts, and generate a private browser checkout handoff link (`unlockUrl`).
- `getReport`: Fetch anonymized structured findings for a delivered report link or credential supplied by its holder.

You can also browse the tool schemas, inspect endpoint health, and test calls on [Glama MCP Connector (`net.sinoev/vin`)](https://glama.ai/mcp/connectors/net.sinoev/vin).

## Option 3: Install Agent Skill (`SKILL.md`)

Install into Claude Code, Cursor, Codex, Antigravity, OpenClaw, and compatible agents:

```bash
npx skills add sinoev-net/sinoev-vin-mcp
```

## Official Endpoints & Documentation
- **SinoEV VIN Landing**: https://www.sinoev.net/vin?utm_source=github&utm_campaign=sinoev_vin_mcp
- **AI Hub & Connection Guide**: https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=sinoev_vin_mcp
- **Plans & Coverage**: https://www.sinoev.net/vin/plans?utm_source=github&utm_campaign=sinoev_vin_mcp
- **Sample Report**: https://www.sinoev.net/vin/sample/standard?utm_source=github&utm_campaign=sinoev_vin_mcp
- **Remote MCP Endpoint**: `https://www.sinoev.net/api/vin/mcp`
- **MCP Server Card**: https://www.sinoev.net/.well-known/mcp/server-card.json
- **OpenAPI 3.1 Schema**: https://www.sinoev.net/vin/openapi.json
- **Service Rules (Markdown)**: https://www.sinoev.net/vin/en/service.md
- **Official MCP Registry**: https://registry.modelcontextprotocol.io/v0.1/servers?search=sinoev
- **Glama Connector Listing**: https://glama.ai/mcp/connectors/net.sinoev/vin
- **Telegram Assistant**: https://t.me/SinoEVBot

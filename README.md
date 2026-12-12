# SinoEV China EV VIN & Battery SOH (`sinoev-vin-mcp`)

[![SinoEV China EV VIN & Battery SOH MCP connector](https://glama.ai/mcp/connectors/net.sinoev/vin/badges/score.svg)](https://glama.ai/mcp/connectors/net.sinoev/vin)

Verify China-built EVs, plug-in hybrids, hybrids, and petrol vehicles (BYD, Zeekr, Geely, Tesla Shanghai, MG, XPeng, VW ID.4/ID.6 Crozz, Chery, Leapmotor, AITO, Deepal, and more) by their 17-character ISO 3779 `L`-VIN (`^L[A-HJ-NPR-Z0-9]{16}$`, masked example `LFVVB9E60M5******`).

- **Live Multi-Currency Plans (`getPlans`)**: Inspect live Basic (free), Plus (mainland China insurance claims and total-loss history), and Pro (EV/PHEV battery SOH, cycle count, and fast-charge share) pricing and L-prefix vs H-prefix coverage rules without needing a VIN.
- **Free Pre-Check (`checkVin`)**: Decode factory model, year, powertrain, battery capacity (`kWh`), cell chemistry, rated range, and mainland China archive eligibility before paying anything.
- **Delivered Report Reader (`getReport`)**: Retrieve anonymized pre-export China insurance claims, total-loss checks, replaced-part lists, and cloud battery SOH / DC fast-charge ratio from a buyer-supplied paid report link or credential.
- **Independent MIIT `H`-Prefix Boundary**: Vehicles with `HXM` (Xiaomi), `HLX` (Li Auto), or `HJN` (NIO) prefixes require manual pre-check via `support@sinoev.net`.
- **Single Source of Truth**: Operated by SHINENUX HONGKONG COMPANY LIMITED (Hong Kong Business Registration No. `76773348`). All tiers, currencies, amounts, and refund policies come live from the API and [SinoEV VIN](https://www.sinoev.net/vin?utm_source=github&utm_campaign=sinoev_vin_mcp).

## Option 1: Connect Remote MCP (`streamable-http`, Zero Install)

Official MCP Registry ID: `net.sinoev/vin`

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
- `getPlans`: Fetch live multi-currency Basic, Plus, and Pro plan quotes, supported currencies, and L-prefix vs H-prefix VIN eligibility boundaries.
- `checkVin`: Validate a buyer-supplied 17-character `L`-VIN, inspect factory battery specs and China claims/SOH eligibility, and generate a private browser checkout handoff link.
- `getReport`: Fetch anonymized structured findings for a delivered report link or credential supplied by its holder.

You can also browse the tool schemas, inspect endpoint health, and test calls on [Glama MCP Connector (`net.sinoev/vin`)](https://glama.ai/mcp/connectors/net.sinoev/vin).

## Option 2: Install Agent Skill (`SKILL.md`)

Install into Claude Code, Cursor, Codex, Antigravity, OpenClaw, and compatible agents:

```bash
npx skills add sinoev-net/sinoev-vin-mcp
```

## Official Endpoints & Documentation
- **SinoEV VIN Landing**: https://www.sinoev.net/vin?utm_source=github&utm_campaign=sinoev_vin_mcp
- **AI Hub & Connection Guide**: https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=sinoev_vin_mcp
- **Sample Report**: https://www.sinoev.net/vin/sample/standard?utm_source=github&utm_campaign=sinoev_vin_mcp
- **Remote MCP Endpoint**: `https://www.sinoev.net/api/vin/mcp`
- **MCP Server Card**: https://www.sinoev.net/.well-known/mcp/server-card.json
- **OpenAPI 3.1 Schema**: https://www.sinoev.net/vin/openapi.json
- **Service Rules (Markdown)**: https://www.sinoev.net/vin/en/service.md
- **Official MCP Registry**: https://registry.modelcontextprotocol.io/v0.1/servers?search=sinoev
- **Glama Connector Listing**: https://glama.ai/mcp/connectors/net.sinoev/vin
- **Telegram Assistant**: https://t.me/SinoEVBot

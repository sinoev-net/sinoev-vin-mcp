# SinoEV China EV VIN & Battery SOH (`sinoev-vin-mcp`)

Verify China-built EVs and plug-in hybrids (BYD, VW ID.4/ID.6 Crozz, Zeekr, Li Auto, Chery, Changan, Geely, etc.) by their 17-character ISO 3779 `L`-VIN.

- **Free Pre-Check**: Decode factory battery capacity (`kWh`), rated range, model/year, and check mainland China insurance archive eligibility before spending anything.
- **Pre-Export Claims & Cloud Battery SOH**: Retrieve anonymized pre-export China insurance claims, total-loss checks, replaced-part lists, and cloud battery SOH / DC fast-charge ratio after buyer checkout on `sinoev.net`.
- **Single Source of Truth**: All tiers, currencies, amounts, and policies come live from the API and [sinoev.net/vin](https://www.sinoev.net/vin/en/ai).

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
- `checkVin` — Validate a 17-char `L`-VIN, inspect factory battery & China insurance eligibility, and generate a buyer mobile checkout handoff link.
- `getReport` — Fetch anonymized structured findings for a paid report link or reference ID.

## Option 2: Install Agent Skill (`SKILL.md`)

Install into Claude Code, Cursor, Codex, Antigravity, OpenClaw, and compatible agents:

```bash
npx skills add sinoev-net/sinoev-vin-mcp
```

## Official Endpoints
- **AI Hub & Connection Guide**: https://www.sinoev.net/vin/en/ai
- **OpenAPI 3.1 Schema**: https://www.sinoev.net/vin/openapi.json
- **Official MCP Registry**: https://registry.modelcontextprotocol.io/v0/servers?search=sinoev
- **Telegram Assistant**: https://t.me/SinoEVBot

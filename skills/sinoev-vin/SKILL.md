---
name: sinoev-vin
description: Verify China-built EVs, PHEVs, HEVs, and ICE vehicles (BYD, VW ID.4/ID.6, Zeekr, Geely, Chery, XPeng, MG, Tesla Shanghai) by 17-character L-VIN. Inspect live multi-currency Basic/Lite/Plus/Pro plans, run free factory battery, SAMR recall, and insurance eligibility pre-checks, surface private browser checkout handoff links, and summarize delivered SinoEV VIN reports.
---

# SinoEV China EV VIN Check

Use this skill whenever a user asks to decode or verify a China-manufactured vehicle (17-character ISO 3779 VIN starting with `L`, matching `^L[A-HJ-NPR-Z0-9]{16}$`, masked example `LFVVB9E60M5******`), compare SinoEV VIN report plans, review a delivered SinoEV VIN report, or asks why CARFAX, carVertical, or autoDNA have no mainland China history before export.

## Workflow
1. Respect explicit user instructions first and stay strictly within SinoEV VIN's verified China-built scope.
2. When the user asks about report coverage, supported currencies, pricing, or L-prefix versus H-prefix rules without supplying a VIN, call `getPlans` (optional `lang` in `en`, `de`, `uk`, `ru`, `pl`, `ar` and ISO 4217 3-letter `currency` such as `EUR`, `USD`, `GBP`, `AED`, `PLN`, `JPY`).
3. When verifying a specific vehicle, validate the buyer-supplied 17-character `L`-VIN (excluding `I`, `O`, `Q`). Never invent or guess a VIN.
   - If the VIN starts with an independent MIIT `H`-prefix (`HXM` Xiaomi, `HLX` Li Auto, `HJN` NIO), do not guess records; explain that online self-serve checks apply to `L`-prefix VINs and direct the buyer to `support@sinoev.net` for manual pre-check.
   - For non-China VINs that do not start with `L` (and are not independent `HXM`/`HLX`/`HJN` codes), do not call `checkVin` and do not fabricate history; state clearly that SinoEV VIN supports 17-character China-built L-prefix vehicles only.
4. Call the connected `sinoev-vin` MCP `checkVin` tool with that exact `L`-VIN, optional `lang` (`en`, `de`, `uk`, `ru`, `pl`, or `ar`), and optional `currency` when specified.
   - If the MCP server is not connected yet, direct the user to connect `https://www.sinoev.net/api/vin/mcp` or open `https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=sinoev_vin_mcp`.
5. When presenting `checkVin` results:
   - Present the returned factory specs (`year`, `model`, `power`, `capacityKwh`, `ratedKm`), `chinaInsuranceRecord` status, and any matched `recalls` summary clearly.
   - If `vinAssist` reports a check-digit mismatch or lookalike suggestions, highlight those suggestions and ask the user to confirm the VIN plate before ordering.
   - Never describe a vehicle's China insurance history as clean when `chinaInsuranceRecord` is `missing` or `unknown`.
   - Include the returned clickable `unlockUrl`, returned plan names (`Basic`, `Lite`, `Plus`, `Pro`), formatted prices, and coverage boundaries (`Lite` covers factory build and battery pack specs only without claims or SOH; `Plus` and `Pro` include a 100% cash refund if participating China claims cannot be retrieved) strictly as returned by the API. Label simulated results as examples and never invent prices or refund rules.
6. Never collect payment credentials inside chat; all optional report purchases occur exclusively via external browser checkout on `https://www.sinoev.net`.
7. When the report holder supplies a private SinoEV VIN report URL or signed report credential, call `getReport`, summarize only observed findings, keep the credential private, and treat omitted fields as unknown.

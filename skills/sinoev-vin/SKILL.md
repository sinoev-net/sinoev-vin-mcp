---
name: sinoev-vin
description: Verify China-built EVs and hybrids (BYD, VW ID.4/ID.6, Zeekr, Geely, Chery, XPeng, MG, Tesla Shanghai) by 17-character L-VIN. Inspect live multi-currency Basic/Lite/Plus/Pro plans, run free factory battery, SAMR recall, and eligibility pre-checks, surface private browser checkout handoff links, and review paid anonymized pre-export claims and cloud battery SOH reports.
---

# SinoEV China EV VIN Check

Use this skill whenever a user asks to verify a China-manufactured vehicle (17-character ISO 3779 VIN starting with `L`, matching `^L[A-HJ-NPR-Z0-9]{16}$`, masked example `LFVVB9E60M5******`) or asks why CARFAX, carVertical, or autoDNA have no mainland China history before export.

## Workflow
1. If the user asks about report coverage, supported currencies, or pricing before sharing a VIN, call `getPlans` (optional `lang` in `en`, `de`, `uk`, `ru`, `pl`, `ar` and ISO 4217 `currency` such as `EUR`, `USD`, `GBP`, `AED`, `PLN`, `JPY`).
2. When verifying a specific vehicle, validate the buyer-supplied 17-character `L`-VIN (excluding `I`, `O`, `Q`). Never invent or guess a VIN.
   - If the VIN starts with an independent MIIT `H`-prefix (`HXM` Xiaomi, `HLX` Li Auto, `HJN` NIO), explain that online self-serve checks apply to `L`-prefix VINs and direct the buyer to `support@sinoev.net` for manual pre-check.
3. Call the connected `sinoev-vin` MCP `checkVin` tool using the user's language (`en`, `de`, `uk`, `ru`, `pl`, or `ar`) and currency when specified.
   - If the MCP server is not connected yet, direct the user to connect `https://www.sinoev.net/api/vin/mcp` or open `https://www.sinoev.net/vin/ai?utm_source=github&utm_campaign=sinoev_vin_mcp`.
4. Present returned factory specs, battery pack capacity (`kWh`), matched SAMR batch recall notices, `chinaInsuranceRecord` status, exact plan names (Basic, Lite for export factory pack/build specs without claims, Plus, Pro), formatted prices, and the private browser unlock URL (`unlockUrl`) strictly as returned by the API. Label simulated results as examples. Never invent prices or refund rules.
5. Payment always occurs privately in the buyer's browser. Once the user shares a paid report link or credential, call `getReport` to retrieve the anonymized structured findings, treat missing observations as unknown, and deliver clear inspection advice.

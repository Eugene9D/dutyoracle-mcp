# dutyoracle-mcp - Official MCP Server for 2026 USITC 10-Digit HTS & Chapter 99 Landed Tariff Stacks

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.dutyoracle%2Fdutyoracle-4875ff)](https://registry.modelcontextprotocol.io/v0.1/servers?search=dutyoracle)
[![dutyoracle-mcp MCP server](https://glama.ai/mcp/servers/Eugene9D/dutyoracle-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Eugene9D/dutyoracle-mcp)
[![Live Endpoint](https://img.shields.io/badge/Streamable_HTTP-dutyoracle.com%2Fmcp-20c997)](https://dutyoracle.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Zero-dependency MCP stdio bridge to **DutyOracle** ([https://dutyoracle.com](https://dutyoracle.com)): deterministic **2026 USITC HTS Revision 7** 10-digit duty stacks, **Chapter 99 Section 301/232 surcharges**, CBP MPF/HMF entry fees, Federal Register effective-date notices, and cited CBP CROSS rulings with Ed25519-signed dossiers.

- **Interactive Calculator (GitHub Pages):** [https://eugene9d.github.io/dutyoracle-mcp/](https://eugene9d.github.io/dutyoracle-mcp/)
- **2026 USITC Rev. 7 Edition Diff & Excel Power Query Feed:** [https://dutyoracle.com/migration](https://dutyoracle.com/migration)
- **Shopify 6-Digit HS -> 10-Digit USITC Validator:** [https://dutyoracle.com/shopify-hs-validator](https://dutyoracle.com/shopify-hs-validator)
- **Blind Landed-Cost Ceiling Supplier RFQ Generator:** [https://dutyoracle.com/quote-ceiling](https://dutyoracle.com/quote-ceiling)

## Quick Install

```bash
claude mcp add dutyoracle -- npx -y github:Eugene9D/dutyoracle-mcp
```

Or connect directly over Streamable HTTP: `https://dutyoracle.com/mcp`.

## Live MCP Tools

| Tool | Cost | Description |
|------|------|-------------|
| `plan_evidence` | **Free** | Generates an Ed25519-signed 15-minute spend-approval quote for autonomous procurement agents. |
| `compute_landed_duty_stack` | `$1.50` USDC `x402` (Base/Solana) or Stripe API key | Full deterministic Column 1 + Chapter 99 Section 301/232 + MPF/HMF duty calculation with signed audit dossier. |
| `get_hts_dossier` | `$1.50` USDC `x402` or Stripe API key | Complete 10-digit USITC Rev. 7 heading dossier + CBP CROSS rulings + Federal Register citations. |

## Google Sheets & Excel Formula (`=IMPORTDATA`)

Pull live USITC landed-duty calculations directly into your SKU margin or PO workbook:

```excel
=IMPORTDATA("https://dutyoracle.com/v1/sheets/duty?hts=8507600010&origin=CN&value=10000")
```


## Glama MCP Directory & Online Inspector

[![dutyoracle-mcp MCP server](https://glama.ai/mcp/servers/Eugene9D/dutyoracle-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Eugene9D/dutyoracle-mcp)

Browse **DutyOracle** on Glama ([MCP Server Listing](https://glama.ai/mcp/servers/Eugene9D/dutyoracle-mcp) | [Remote Connector Listing](https://glama.ai/mcp/connectors/com.dutyoracle/dutyoracle)) where you can:
- Inspect every tool schema, safety annotation, and live quality score before installing.
- Test the live server online in your browser using the [Glama MCP Inspector](https://glama.ai/mcp/inspector).

## License

MIT - Operated by Play Rockets LLC, San Francisco, CA (`support@dutyoracle.com`).

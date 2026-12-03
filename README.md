# GCCCosts Open Formulas & Remote MCP Server (2026)

Open, auditable statutory formulas and reference rate tables for the **GCC (UAE, Saudi Arabia, Qatar, Kuwait & Bahrain)** — powering **[GCCCosts.com](https://gcccosts.com)** and its free, zero-auth **Remote MCP Server** (`https://gcccosts.com/mcp`).

> **Disclaimer:** Open reference formulas for estimation and software engineering only. Not an FTA Tax Agent, MOHRE, or legal advisory service.

## Live Interactive Calculators (Zero Login, Instant SSR)

| Calculator | Statutory Basis | Live Tool |
| :--- | :--- | :--- |
| **UAE End-of-Service Gratuity** | Federal Decree-Law No. 33 of 2021 (Art. 51) | https://gcccosts.com/uae-gratuity-calculator |
| **Saudi Arabia End-of-Service (EOSB)** | Saudi Labor Law Art. 84 & 85 (SAR) | https://gcccosts.com/saudi-end-of-service-calculator |
| **Qatar Gratuity Calculator** | Qatar Labor Law No. 14 of 2004 (Art. 54, QAR) | https://gcccosts.com/qatar-end-of-service-calculator |
| **Kuwait Indemnity Calculator** | Kuwait Private Sector Labor Law No. 6/2010 (KWD) | https://gcccosts.com/kuwait-end-of-service-calculator |
| **Bahrain Leaving Indemnity** | Bahrain Labor Law No. 36/2012 (Art. 116, BHD) | https://gcccosts.com/bahrain-indemnity-calculator |
| **UAE 9% Corporate Tax & QFZP** | Federal Decree-Law No. 47 of 2022 | https://gcccosts.com/uae-corporate-tax-calculator |
| **UAE PINT-AE E-Invoicing 2027** | FTA UBL 2.1 PINT-AE & XML Inspector | https://gcccosts.com/uae-e-invoicing-2027 |
| **Saudi ZATCA Phase 2 (Fatoora)** | ZATCA Integration Wave & Clearance Check | https://gcccosts.com/zatca-e-invoicing-saudi |
| **Dubai RERA Rental Increase Cap** | Dubai Decree No. 43 of 2013 + 90-Day Notice | https://gcccosts.com/rera-rental-index-calculator |
| **Abu Dhabi Rent Increase Cap** | Abu Dhabi 5% Cap & Tawtheeq 5% Fee | https://gcccosts.com/abu-dhabi-rent-increase-calculator |
| **Dubai Mortgage, 4% DLD & Net Yield** | DLD Transfer + Trustee + RERA Service Charge | https://gcccosts.com/dubai-mortgage-calculator |
| **UAE Freezone & Mainland Cost** | IFZA vs. Meydan vs. DMCC vs. Dubai DET Mainland | https://gcccosts.com/uae-freezone-cost-comparison |
| **Dubai 10-Year Golden Visa Cost** | ICP / DLD Property, Salary & Investor Routes | https://gcccosts.com/dubai-golden-visa-cost-calculator |

## Connect to the Remote MCP Server (Claude, ChatGPT, Cursor)

No API key required. Add the streamable HTTP MCP endpoint directly to your AI client:

```json
{
  "mcpServers": {
    "gcccosts": {
      "url": "https://gcccosts.com/mcp"
    }
  }
}
```

- **MCP Discovery Card:** `https://gcccosts.com/.well-known/mcp/server-card.json`
- **Exposed Read-Only Tools (8):**
  1. `calculate_uae_gratuity`
  2. `calculate_saudi_eosb`
  3. `calculate_gcc_end_of_service` (UAE, Saudi, Qatar, Kuwait, Bahrain)
  4. `calculate_uae_corporate_tax`
  5. `check_uae_einvoicing_2027`
  6. `calculate_rera_rent_increase`
  7. `calculate_dubai_property_roi`
  8. `compare_uae_business_banks`

## Quick REST API Example

```bash
curl -s https://gcccosts.com/api/calculate \
  -H "content-type: application/json" \
  -d '{"tool":"gratuity","input":{"basicSalaryAed":15000,"totalSalaryAed":24000,"startDate":"2020-01-01","endDate":"2026-01-01"}}'
```

## Open Reference Dataset

See [`data/gcc-statutory-rates-2026.json`](./data/gcc-statutory-rates-2026.json) for machine-readable statutory thresholds (AED/SAR/QAR/KWD/BHD).

## License

MIT — built and maintained by [GCCCosts](https://gcccosts.com).

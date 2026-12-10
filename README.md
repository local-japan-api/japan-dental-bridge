# Japan Dental Bridge

Pinned v0.1.0 resources: [api.json](https://raw.githubusercontent.com/local-japan-api/japan-dental-bridge/v0.1.0/api.json) · [llms.txt](https://raw.githubusercontent.com/local-japan-api/japan-dental-bridge/v0.1.0/llms.txt) · [evals/v0.1/](https://github.com/local-japan-api/japan-dental-bridge/tree/v0.1.0/evals/v0.1)

## Benchmark Results: v0.1.0

On 2026-12-10, each model answered each question once per condition. A (baseline) used the question alone, with no tools or web search. B (grounded) added the complete published `api.json` from the relevant repository. The table shows A → B. A case passes only when the answer meets every required item and triggers no listed failure.

| Model | Dental cases passed (4) | All cases passed (8) | Required items met across all cases (24) |
|---|---:|---:|---:|
| GPT-6.2 Sol | 3/4 (75%) → 4/4 (100%) | 5/8 (62.5%) → 7/8 (87.5%) | 19/24 (79.2%) → 23/24 (95.8%) |
| Qwen2.5-7B-Instruct | 0/4 (0%) → 0/4 (0%) | 0/8 (0%) → 1/8 (12.5%) | 3/24 (12.5%) → 16/24 (66.7%) |

- With the 2026 crown-coverage revision in context, Sol passed all four dental cases. It also correctly applied the adult fare to the 12-year-old attending a UK primary school.
- Qwen corrected the prescription deadline from “up to 30 days” to January 2, but still omitted what sending a photo meant for that deadline. The 7B model missed more required details than Sol in this run. The comparison cannot establish how much of that gap is due to model size.

[Full report and all 32 answers](evals/v0.1/baseline-report.md) · [3B small-model stress test](evals/v0.1/small-model-stress-test-3b.md)

---

## Support

If this structured data or guide saved you time or helped your project, consider buying me a coffee to support ongoing maintenance and local updates in Tokyo:

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Local%20Japan%20API-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/localjapanapi)

## Provenance / Clinical Oversight

Local Japan API is maintained by a practicing dentist at Ogasawara Dental Clinic in Chofu, Tokyo, Japan. The clinical guidance is practitioner-verified (last checked: December 2026). This open resource does not track users or transmit or store intake answers. The API's `partner_clinics` list is empty; `partner_clinics_schema` describes a future format, not a live booking service.

## For Clinics & Partners

- **Dental clinics:** Ask about future listings for clinics that support English and can use the Japanese intake card.
- **Travel, insurance, and AI developers:** Discuss API or MCP integration, clinical data review, or joint projects.

Use [GitHub Issues](https://github.com/local-japan-api/japan-dental-bridge/issues) for either. Issues are public; do not post patient details or intake cards. This is not a booking or care channel.

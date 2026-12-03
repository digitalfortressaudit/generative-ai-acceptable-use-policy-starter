# Generative AI Acceptable Use Policy Starter

**v1.0 · 2026-12-03** · Free and open source (MIT) · by Digital Fortress

## Purpose

A starter acceptable use policy for staff who use generative AI tools and AI agents at work, plus an adoption checklist to track it. The policy template covers approved tools, accounts and access, which data may go into prompts, human review of outputs, disclosure and labelling of AI-generated content, prohibited uses, basic agent and tool permissions, incident reporting, training and AI literacy, exceptions, and review cadence. The 21-control checklist gives each requirement an owner, evidence, status, and a mapping to NIST AI RMF 1.0, the NIST Generative AI Profile (NIST AI 600-1), and, where relevant, EU AI Act Articles 4 and 50(4).

## Who it's for

- Small and mid-sized organizations that need a first written policy for ChatGPT-style assistants, coding assistants, and AI agents
- Security, IT, privacy, and GRC teams who need to show staff rules and evidence for AI use
- Teams preparing for AI literacy expectations under the EU AI Act

## How to use it

1. Fill in `generative-ai-acceptable-use-policy-template.md`: replace everything in `[brackets]`, adjust the data-class rules in section 5 to your own classification scheme, and delete the guidance notes.
2. List every approved tool and agent in `approved-ai-tools-register.csv` (or the **Approved tools register** sheet). Replace the example row.
3. Work through `aup-adoption-checklist.csv` (or the **Adoption checklist** sheet): assign an owner, record the evidence, and set the status for each of the 21 controls.
4. Have legal or compliance review the policy, get it approved, publish it, and collect acknowledgements (section 14).
5. Review the policy and register on the cadence you set in section 13.

## Files

| File | What it is |
|---|---|
| `README.md` | This file |
| `LICENSE` | MIT License, full text |
| `generative-ai-acceptable-use-policy-template.md` | Fill-in policy template with 14 sections, the adoption checklist, key dates, and sources |
| `aup-adoption-checklist.csv` | The 21 adoption controls with empty owner, status, and notes columns, suggested evidence, and framework mapping (UTF-8) |
| `approved-ai-tools-register.csv` | Approved AI tools register with columns for provider, account type, approved uses, data classes, agent permissions, approvals, and review dates, plus one example row (UTF-8) |
| `generative-ai-acceptable-use-policy-starter.xlsx` | Workbook with About, Adoption checklist (with Status dropdown), Approved tools register, Data classes, and Key dates sheets |

## Key dates

| Date | What happens | Source |
|---|---|---|
| 2 February 2025 | EU AI Act Article 4 (AI literacy) applies (Article 113(a)) | [AI Act Service Desk, Article 113](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113) |
| 24 July 2026 | Regulation (EU) 2026/1744 (Digital Omnibus on AI), which amends Article 4, published in the Official Journal | [European Parliament Legislative Observatory](https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0359(COD)) |
| 2 August 2026 | EU AI Act general date of application, including Article 50 transparency obligations (Article 113) | [AI Act Service Desk, Article 113](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113) |

## Frameworks it maps to

| Framework | References | Source |
|---|---|---|
| NIST AI RMF 1.0 (NIST AI 100-1), January 2023 | GOVERN 1.1, 1.3, 1.4, 1.5, 1.6, 1.7, 2.1, 2.2, 2.3, 3.2, 4.3, 6.1 | [NIST AI 100-1 PDF](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) |
| NIST AI 600-1, Generative AI Profile, July 2024 | Suggested actions GV-1.4-002, GV-1.6-001, GV-1.7-001, GV-3.2-003, GV-4.3-002, GV-6.1-001, GV-6.1-007, GV-6.1-010; risks in sections 2.2, 2.4, 2.6, 2.7, 2.8, 2.9, 2.10 | [NIST AI 600-1 PDF](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) |
| EU AI Act, Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744 | Article 4 (AI literacy, as amended); Article 50(4) (deployer disclosure of deep fakes and certain AI-generated text) | [EUR-Lex 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng); [EUR-Lex 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng); [Service Desk Art. 4](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4); [Service Desk Art. 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50); [Service Desk Art. 113](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113) |

Mappings were checked against the public texts linked in this file on 2026-12-03: the NIST AI RMF 1.0 PDF (Table 1, GOVERN categories and subcategories), the NIST AI 600-1 PDF (section 2 risk list and section 3 GOVERN suggested actions), and the European Commission's AI Act Service Desk pages for Articles 4, 50, and 113, which show the AI Act text as amended. EUR-Lex could only be partly retrieved during that check, so the amended Article 4 wording was read on the Service Desk page. Verify before relying on them. A mapping means the control helps with the cited item. It doesn't mean the control satisfies it. Controls marked "Digital Fortress practice (no framework mapping)" are common practice with no clause cited. Requirement wording is Digital Fortress's, not NIST's or the EU's. ISO/IEC 42001 isn't mapped.

**EU AI Act status.** EU AI Act Article 4 (AI literacy) has applied since 2 February 2025 under Article 113(a). It was amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI), published in the Official Journal on 24 July 2026. As amended, providers and deployers shall take measures to support the development of AI literacy of their staff and other persons dealing with the operation and use of AI systems on their behalf, and the obligation does not require them to guarantee any specific level of AI literacy of any individual. Article 50 has applied since 2 August 2026, the general date of application in Article 113. Article 50(4) covers deployers of systems that generate deep fakes, and of systems that generate text published to inform the public on matters of public interest. Whether either article applies to you depends on your role and use.

## Disclaimer

**Not legal advice. This starter is general information to help you write your own policy. It isn't a NIST or EU publication, it isn't endorsed by NIST or the European Commission, and adopting it doesn't by itself make your organization compliant with any law or framework.** Have qualified legal, privacy, and security reviewers check your policy before you adopt it.

## License

Released under the MIT License. See [`LICENSE`](LICENSE) for the full text.

## More from Digital Fortress

- **[AI Vendor & Model-Provider Contract Clause Kit ($249)](https://fortressaudit.gumroad.com/l/ai-vendor-contract-clause-kit)**: clause library, vendor rider, review checklist, and negotiation workbook for buying AI systems, agents, and model APIs. Useful when an approved tool needs contract terms on data use and training (section 3).
- **[MCP & Multi-Agent Authorization Security Pack: Trust, Delegation & Audit Evidence ($79)](https://fortressaudit.gumroad.com/l/wphmlq)**: prompts and worksheets for MCP server trust, agent delegation limits, and authorized-action audit evidence. Useful for the agent permission rules in section 9.
- **[AI Agent Governance & Adverse-Decision Compliance Kit ($799)](https://fortressaudit.gumroad.com/l/ai-agent-governance-adverse-decision-kit)**: policies, checklists, notice templates, and a control-mapping workbook for governing AI agents and automated adverse decisions.
- **[AI Security & Infrastructure Prompt Pack: LLM Agents, MCP, Kubernetes & Cloud Audits ($99)](https://fortressaudit.gumroad.com/l/myyeen)**: audit prompts, threat-model templates, and read-only scripts for reviewing AI agents, MCP, Kubernetes, and cloud.

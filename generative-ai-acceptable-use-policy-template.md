# Generative AI Acceptable Use Policy (template)

**v1.0 · 2026-12-03** · Digital Fortress · MIT License · Not legal advice

> Replace everything in `[brackets]`. Delete guidance notes (lines starting with *Note:*) before you publish. Control IDs (AUP-xx) match `aup-adoption-checklist.csv` and the **Adoption checklist** sheet.

| Field | Value |
|---|---|
| Organization | [Organization name] |
| Policy owner | [Name, role] |
| Approved by | [Name, role] |
| Effective date | [YYYY-MM-DD] |
| Next review | [YYYY-MM-DD] |
| Policy version | [x.y] |

## 1. Purpose and scope

This policy sets the rules for using generative AI tools and AI agents for [Organization] work. It applies to employees, contractors, and other third parties who use these tools on our behalf, on any device. "Generative AI tool" means any service or feature that generates text, code, images, audio, or video from prompts, including AI features built into other software. "AI agent" means a generative AI system that can take actions, such as calling tools, changing files, or sending messages, on someone's behalf.

*Note: controls AUP-01, AUP-02.*

## 2. Roles and responsibilities

| Role | Responsibility |
|---|---|
| Policy owner | [Name/role]. Maintains this policy and the approved tools register, approves exceptions, runs reviews |
| Tool or agent owner | Business owner for each approved tool or agent. Keeps its register entry accurate |
| Security and privacy | Review new tools, data classes, and incidents |
| Legal or compliance | Identify legal requirements that affect use ([list, e.g. privacy law, confidentiality duties, IP, sector rules]) |
| Managers | Make sure their teams complete training and follow this policy |
| Everyone in scope | Follow this policy, review AI output, report incidents |

*Note: controls AUP-03.*

## 3. Approved tools

- Use only tools and agents listed in the approved tools register (`approved-ai-tools-register.csv` or the **Approved tools register** sheet) for work, and only for the uses and data classes listed for each.
- To request a new tool, send [request form/channel] to the policy owner. Before approval, we review the provider's terms on data use, retention, and training on our data, plus security and privacy.
- AI features that appear inside software we already use count as new tools until they are reviewed.

*Note: controls AUP-04, AUP-05.*

## 4. Accounts and access

- Use only organization-managed accounts ([single sign-on / MFA requirement]) for work. Don't use personal accounts with work data.
- Don't share accounts or API keys.
- Access is removed when you leave or change roles, and when a tool is retired.

*Note: controls AUP-06, AUP-07.*

## 5. Data in prompts and uploads

This applies to prompts, file uploads, and data sources you connect to a tool or agent.

| Data class | Examples | Rule |
|---|---|---|
| Public | Information already published or approved for public release | [Allowed in any approved tool] |
| Internal | Everyday business information not meant for the public | [Allowed in tools approved for Internal] |
| Confidential | Customer data, contracts, financials, unreleased plans, source code | [Allowed only in tools approved for Confidential, and only for approved uses] |
| Personal data | Information about identifiable people (staff, customers, others) | [Allowed only in tools approved for personal data, after a privacy review] |
| Special category or sensitive personal data | For example health, biometric, or other legally sensitive personal data | [Prohibited unless an approved exception covers it] |
| Secrets and credentials | Passwords, API keys, tokens, private keys, connection strings | [Prohibited in all tools] |
| Third-party content under restriction | Content under NDA or licence terms that don't allow this use | [Prohibited unless the terms allow it] |

- Never enter secrets or credentials into any tool.
- When unsure about a data class, treat it as the stricter class or ask [contact].

*Note: controls AUP-08, AUP-09. Edit the rules to match your own classification scheme.*

## 6. Human review of outputs

- Generative AI output can be wrong, biased, or made up. Check it for accuracy and suitability before you rely on it, share it, or use it in a decision. You remain accountable for work you produce with AI.
- Don't use generative AI output as the sole basis for decisions about people (for example hiring, performance, credit, or access to services) without documented human review.
- [Add stricter review steps for high-impact uses, e.g. code merged to production, customer-facing content, legal or financial documents.]

*Note: controls AUP-10, AUP-11.*

## 7. Disclosure and labelling of AI-generated content

- Label AI-generated or AI-manipulated content [where and how, e.g. customer-facing content, published images].
- Don't create deep fakes of real people. If an approved use involves deep fakes, or AI-generated text published to inform the public on matters of public interest, follow [labelling procedure]. Where EU AI Act Article 50(4) applies to us as a deployer, disclosure is a legal obligation ([AI Act Service Desk, Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)).
- Don't remove or tamper with labels or markings that tools add to generated content.

*Note: controls AUP-12.*

## 8. Prohibited uses

You must not use generative AI tools or agents for:

- Anything illegal, or that breaches contracts, confidentiality duties, or other policies
- Entering data classes marked Prohibited in section 5
- Using unapproved tools, or personal accounts, for work data
- Creating deceptive content, including undisclosed deep fakes of real people
- Harassment, discrimination, or content that is abusive, hateful, or sexually explicit
- Trying to bypass a tool's safety controls or this policy's controls
- Presenting AI output as reviewed human work when it wasn't reviewed
- Letting an agent take external or irreversible actions without the approval set in section 9
- [Add organization-specific prohibitions]

Don't upload third-party content you don't have rights to use, and check generated output for third-party intellectual property before publishing it.

*Note: controls AUP-13, AUP-14.*

## 9. Agents and tool permissions

- Use only agents, tools, and connectors listed in the register, with the permissions listed there.
- Give agents the least access the task needs. Don't give an agent your own personal credentials. Use credentials issued for that agent.
- Agents must ask for human approval before external or irreversible actions: [e.g. sending messages outside the organization, deleting data, changing production systems, publishing content].
- Every agent has a named owner who can switch it off and revoke its access.

*Note: controls AUP-15, AUP-16.*

## 10. Incident reporting

Report these to [channel/contact] as soon as you notice them, within [timeframe]:

- Sensitive data entered into an unapproved tool, or a prohibited data class entered into any tool
- Harmful, offensive, or seriously wrong output that was shared or used
- An agent acting outside its permissions or instructions
- A suspected account compromise or leaked API key

Include: date and time, tool or agent, what happened, data involved, who is affected, and what you've done so far. Reporting in good faith won't be held against you.

*Note: controls AUP-17.*

## 11. Training and AI literacy

- Complete [training name] before you get access to generative AI tools, and refresh it [frequency] or when tools or this policy change.
- Training covers this policy, data classes, output review, labelling, and incident reporting, adjusted to your role and the tools you use.

*Note: controls AUP-18. EU AI Act Article 4 (AI literacy) has applied since 2 February 2025 under Article 113(a). It was amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI), published in the Official Journal on 24 July 2026. As amended, providers and deployers shall take measures to support the development of AI literacy of their staff and other persons dealing with the operation and use of AI systems on their behalf, and the obligation does not require them to guarantee any specific level of AI literacy of any individual. Article 50 has applied since 2 August 2026, the general date of application in Article 113. Article 50(4) covers deployers of systems that generate deep fakes, and of systems that generate text published to inform the public on matters of public interest. Whether either article applies to you depends on your role and use.*

## 12. Exceptions

Request exceptions in writing to the policy owner. Each request states the tool, use, data involved, risk, and safeguards. Approved exceptions are time-limited (no longer than [period]) and logged.

*Note: controls AUP-19.*

## 13. Review and maintenance

The policy owner reviews this policy and the approved tools register every [12 months] and when tools, laws, or incidents call for it. Breaches of this policy may lead to [consequences under existing disciplinary policy].

*Note: controls AUP-20.*

## 14. Acknowledgement

Everyone in scope acknowledges this policy before first use and after material changes, including contractors and other third-party personnel (control AUP-21).

I have read and will follow the Generative AI Acceptable Use Policy.

Name: ____________ Date: ____________ Signature: ____________

*Note: controls AUP-21.*

---

## Appendix A. Adoption checklist

| ID | Section | Requirement | Owner | Evidence | Status | Framework mapping |
|---|---|---|---|---|---|---|
| AUP-01 | 1 | The policy names an owner and states who it covers: employees, contractors, and other third parties who use generative AI tools or AI agents for the organization's work. |  | Approved policy with owner and scope statement |  | NIST AI RMF GOVERN 2.1; NIST AI 600-1 GV-6.1-010 |
| AUP-02 | 1 | The policy is approved by leadership and published where staff can find it. |  | Approval record; intranet or handbook link |  | NIST AI RMF GOVERN 1.4; NIST AI RMF GOVERN 2.3; NIST AI 600-1 GV-1.4-002 |
| AUP-03 | 2 | Legal and regulatory requirements that affect staff use of generative AI (for example privacy, confidentiality, intellectual property, sector rules) are identified and reflected in the policy. |  | List of applicable requirements reviewed by legal or compliance |  | NIST AI RMF GOVERN 1.1 |
| AUP-04 | 3 | An approved tools register lists every generative AI tool and agent staff may use for work, with the uses and data classes each one is approved for. Only listed tools are used for work. |  | Current approved-ai-tools-register (sheet or CSV) |  | NIST AI RMF GOVERN 1.6; NIST AI 600-1 GV-1.6-001; NIST AI 600-1 GV-6.1-007 |
| AUP-05 | 3 | New tools go through a request and review before use, including the provider's terms on data use, retention, and training on customer data. |  | Tool request records; vendor review notes |  | NIST AI RMF GOVERN 6.1; NIST AI 600-1 GV-6.1-010 |
| AUP-06 | 4 | Work use happens only through organization-managed accounts (for example with single sign-on and multi-factor authentication). Personal accounts are not used with work data. |  | Identity provider configuration; account list per tool |  | Digital Fortress practice (no framework mapping) |
| AUP-07 | 4 | Access is removed when people leave or change roles, and when a tool is retired from the register. |  | Leaver checklist; access review log |  | NIST AI RMF GOVERN 1.7 |
| AUP-08 | 5 | A data-class table states which classes of information may go into prompts, uploads, and connected data sources for each approved tool. |  | Data-class table in the policy (see Data classes sheet) |  | NIST AI RMF GOVERN 6.1; NIST AI 600-1 section 2.4 (Data Privacy); NIST AI 600-1 section 2.10 (Intellectual Property) |
| AUP-09 | 5 | Secrets and credentials, and any data class marked Prohibited, never go into prompts or uploads unless an approved exception covers it. |  | Policy text; awareness material; any data-loss-prevention rule |  | NIST AI 600-1 section 2.4 (Data Privacy); NIST AI 600-1 section 2.9 (Information Security) |
| AUP-10 | 6 | Staff review generative AI output for accuracy and suitability before relying on it, sharing it, or using it in decisions, and stay accountable for the result. |  | Policy text; review step in relevant procedures |  | NIST AI RMF GOVERN 3.2; NIST AI 600-1 GV-3.2-003; NIST AI 600-1 section 2.2 (Confabulation); NIST AI 600-1 section 2.7 (Human-AI Configuration) |
| AUP-11 | 6 | Generative AI output is not the sole basis for decisions about people (for example hiring, performance, credit, or access to services) without documented human review. |  | Procedure for the affected processes |  | NIST AI RMF GOVERN 3.2; NIST AI 600-1 section 2.6 (Harmful Bias and Homogenization) |
| AUP-12 | 7 | The policy says when AI-generated or AI-manipulated content must be disclosed or labelled, including deep fakes and text published to inform the public on matters of public interest where EU AI Act Article 50(4) applies. |  | Labelling rule; examples; content review records |  | EU AI Act Article 50(4); NIST AI 600-1 section 2.8 (Information Integrity) |
| AUP-13 | 8 | The policy lists prohibited uses, including illegal uses, and staff are told about them. |  | Prohibited-uses list in the policy |  | NIST AI RMF GOVERN 1.4; NIST AI 600-1 GV-1.4-002 |
| AUP-14 | 8 | Staff don't upload third-party content they lack rights to use, and check generated output for third-party intellectual property before publishing it. |  | Policy text; publishing checklist |  | NIST AI RMF GOVERN 6.1; NIST AI 600-1 GV-6.1-001; NIST AI 600-1 section 2.10 (Intellectual Property) |
| AUP-15 | 9 | AI agents are used only with tools, connectors, and permissions approved in the register, scoped to the task, and with human approval before external or irreversible actions. |  | Register entries for agents; permission settings; approval settings |  | NIST AI RMF GOVERN 3.2; NIST AI 600-1 section 2.7 (Human-AI Configuration); NIST AI 600-1 section 2.9 (Information Security) |
| AUP-16 | 9 | Each agent has a named human owner and can be switched off or have its access revoked when needed. |  | Agent owner list; documented shutdown or revocation steps |  | NIST AI RMF GOVERN 2.1; NIST AI 600-1 GV-1.7-001 |
| AUP-17 | 10 | Staff know how and where to report generative AI incidents (for example sensitive data entered into an unapproved tool, harmful output, or an agent acting outside its permissions), and reports capture a minimum set of fields. |  | Reporting channel; incident form; incident log |  | NIST AI RMF GOVERN 4.3; NIST AI 600-1 GV-4.3-002 |
| AUP-18 | 11 | Staff complete training before they get access to generative AI tools, with refreshers when tools or the policy change. |  | Training material; completion records |  | NIST AI RMF GOVERN 2.2; EU AI Act Article 4 (as amended by Regulation (EU) 2026/1744) |
| AUP-19 | 12 | Exceptions are requested in writing, risk-assessed, approved by the policy owner, time-limited, and logged. |  | Exceptions log |  | NIST AI RMF GOVERN 1.3 |
| AUP-20 | 13 | The policy and the register are reviewed on a set schedule (for example every 12 months) and when tools, laws, or incidents call for it, with named reviewers. |  | Review calendar; change log |  | NIST AI RMF GOVERN 1.5 |
| AUP-21 | 14 | Everyone in scope acknowledges the policy before first use and after material changes, including contractors and other third-party personnel. |  | Acknowledgement records |  | NIST AI 600-1 GV-6.1-010 |

## Appendix B. Key dates

| Date | What happens | Source |
|---|---|---|
| 2 February 2025 | EU AI Act Article 4 (AI literacy) applies (Article 113(a)) | [AI Act Service Desk, Article 113](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113) |
| 24 July 2026 | Regulation (EU) 2026/1744 (Digital Omnibus on AI), which amends Article 4, published in the Official Journal | [European Parliament Legislative Observatory](https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0359(COD)) |
| 2 August 2026 | EU AI Act general date of application, including Article 50 transparency obligations (Article 113) | [AI Act Service Desk, Article 113](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113) |

## Appendix C. Sources

- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf (DOI: https://doi.org/10.6028/NIST.AI.100-1)
- NIST AI 600-1, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, July 2024: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf (DOI: https://doi.org/10.6028/NIST.AI.600-1)
- EU AI Act, Regulation (EU) 2024/1689, on EUR-Lex: https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng
- Digital Omnibus on AI, Regulation (EU) 2026/1744, on EUR-Lex: https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng
- European Commission AI Act Service Desk: Article 4 https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4; Article 50 https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50; Article 113 https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113
- European Parliament Legislative Observatory, procedure 2025/0359(COD): https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0359(COD)

Mappings were checked against the public texts linked in this file on 2026-12-03: the NIST AI RMF 1.0 PDF (Table 1, GOVERN categories and subcategories), the NIST AI 600-1 PDF (section 2 risk list and section 3 GOVERN suggested actions), and the European Commission's AI Act Service Desk pages for Articles 4, 50, and 113, which show the AI Act text as amended. EUR-Lex could only be partly retrieved during that check, so the amended Article 4 wording was read on the Service Desk page. Verify before relying on them. A mapping means the control helps with the cited item. It doesn't mean the control satisfies it. Controls marked "Digital Fortress practice (no framework mapping)" are common practice with no clause cited. Requirement wording is Digital Fortress's, not NIST's or the EU's. ISO/IEC 42001 isn't mapped.

## Disclaimer

Not legal advice. This starter is general information to help you write your own policy. It isn't a NIST or EU publication, it isn't endorsed by NIST or the European Commission, and adopting it doesn't by itself make your organization compliant with any law or framework.

# Unit 1 — 1.4.3 GDPR

> [!abstract] Main idea
> The General Data Protection Regulation (GDPR) protects people when their personal data are processed. In an authorised security assessment, it means the client and tester must control access to personal data, use only what is necessary, secure evidence, and be ready to follow the correct incident process.

## Learning goals

- Define personal data, processing, data subject, controller, and processor.
- Explain GDPR scope, principles, lawful bases, rights, security, breach notification, and DPIAs.
- Apply GDPR-aware safeguards to a lawful security test.

## Authorisation and ethical boundary

Authorisation to conduct a penetration test does **not** automatically make every collection or use of personal data lawful. The client must establish the appropriate governance and legal basis for the processing, and the tester must follow the agreed instructions, scope, and security controls. Never test a real EU-facing system without explicit written authority. Do not use discovered data for curiosity, demonstration, publication, or any purpose beyond the engagement.

## Core concepts

| Term | Meaning under the GDPR |
|---|---|
| **Personal data** | Any information relating to an identified or identifiable natural person; identifiers include name, ID number, location data, and online identifier (Article 4(1)). |
| **Processing** | Any operation performed on personal data, including collecting, recording, storing, consulting, disclosing, or erasing it (Article 4(2)). |
| **Data subject** | The identified or identifiable natural person to whom the personal data relate. |
| **Controller** | The person/body that determines why and how personal data are processed (Article 4(7)). |
| **Processor** | A person/body that processes personal data on the controller’s behalf (Article 4(8)). |
| **Personal data breach** | A security breach leading to accidental/unlawful destruction, loss, alteration, unauthorised disclosure of, or access to, personal data (Article 4(12)). |

Source: [GDPR, Article 4, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_4/par_1/oj).

## When GDPR applies

Article 3 applies GDPR to processing in the context of an EU establishment, even if processing occurs outside the EU. It can also apply to an organisation outside the EU when its processing relates to offering goods/services to people in the EU or monitoring their behaviour there. Applicability is fact-specific; location of a server alone is not the whole analysis. [GDPR, Article 3, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng) The European Data Protection Board explains that Article 3 uses establishment and targeting criteria. [EDPB Guidelines 3/2018](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-32018-territorial-scope-gdpr-article-3-version_en)

## The seven principles: a memorable test

Article 5 requires processing to be:

1. **Lawful, fair, and transparent** — use a valid basis; do not handle data deceptively.
2. **Purpose-limited** — use data only for specified, legitimate purposes.
3. **Data-minimised** — collect only adequate, relevant, necessary data.
4. **Accurate** — correct or erase inaccurate data where needed.
5. **Storage-limited** — keep data no longer than necessary.
6. **Secure (integrity and confidentiality)** — protect it against unauthorised/unlawful processing and accidental loss/damage.
7. **Accountable** — the controller must be able to demonstrate compliance.

Memory hook: **Lawful Purpose, Minimum Accurate Storage, Secure Accountability**. The actual Article 5 wording is the authority for an exam or compliance decision. [GDPR, Article 5, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng)

## Lawful processing is not “always consent”

Article 6 lists six lawful bases: consent; contract; legal obligation; vital interests; public task/official authority; and legitimate interests (subject to the stated balancing condition). A controller selects and documents the appropriate basis for each purpose; consent is only one option. A security tester should not independently choose a basis for the client—follow the written engagement and escalation process. [GDPR, Article 6, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng)

## Data-subject rights

The GDPR provides rights including access, rectification, erasure in specified circumstances, restriction, portability, objection, and safeguards around solely automated decisions. These rights are not absolute; their exact application has conditions and exceptions. For a test, route any request from an individual to the controller’s privacy contact rather than responding from copied assessment evidence. [GDPR, Articles 12–22, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng)

## Security, breach response, and DPIA

**Article 32** requires controllers and processors to implement appropriate technical and organisational measures, taking account of risk, state of the art, cost, nature/scope/context/purposes, and risks to people. Examples named include pseudonymisation/encryption where appropriate, resilience, restore capability, and regular testing of measures. It is risk-based, not a fixed shopping list. [GDPR, Article 32, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng)

If a personal-data breach occurs, the controller must notify the competent supervisory authority without undue delay and, where feasible, within **72 hours of becoming aware**—unless the breach is unlikely to result in risk to people’s rights and freedoms. Article 34 may require communication to affected people when the breach is likely to result in a high risk. An ethical tester who discovers suspected unauthorised exposure should immediately follow the RoE’s incident contact and preserve only essential evidence; the controller makes or coordinates the legal notification decision. [GDPR, Articles 33–34, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_4/par_1/oj)

A **Data Protection Impact Assessment (DPIA)** is required before processing likely to result in a high risk to people’s rights and freedoms, especially with new technologies; it assesses necessity/proportionality, risks, and safeguards (Article 35). A security test can provide evidence to a DPIA, but it is not automatically a DPIA itself. [GDPR, Article 35, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_4/par_1/oj)

## GDPR-aware rules of engagement

| Agreement item | Why it protects people and the engagement |
|---|---|
| Identify controller, tester/processor role, and privacy contact | Clarifies instruction, responsibility, and escalation path. |
| List approved systems/accounts/data categories | Enforces purpose limitation and scope. |
| Use test accounts and synthetic data where practical | Reduces exposure to real people’s data. |
| Require minimal proof and redacted reports | Supports data minimisation and confidentiality. |
| Encrypt evidence; restrict access; set deletion deadline | Supports Article 32-style protection and storage limitation. |
| Define immediate incident escalation | Enables timely assessment of Article 33/34 duties. |

## Safe scenario

**Situation:** An Indian security firm is engaged by an online retailer that sells to people in the EU. The written RoE permits assessment of a staging application using synthetic customer accounts. It expressly excludes production systems and downloading real customer records.

**Safe response:** A tester finds that a staging log accidentally contains an email-like identifier. They take one redacted screenshot, notify the named incident contact immediately, and delete the local capture as directed after the client preserves needed evidence. They do not search the log for more records or post the issue publicly. This demonstrates data minimisation, confidentiality, and a prompt escalation path.

## Enforcement and limits

GDPR supervisory authorities can use corrective powers. Article 83 says fines must be effective, proportionate, and dissuasive; for certain serious infringements, the maximum is up to EUR 20 million or 4% of preceding worldwide annual turnover, whichever is higher. That is a maximum, not an automatic fine. [GDPR, Article 83, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng)

Common misconceptions:

- **“Encrypting data guarantees GDPR compliance.”** Encryption can be an appropriate control, but compliance also requires lawful, transparent, accountable processing and other safeguards.
- **“Only customer names are personal data.”** Online identifiers and location data can also be personal data where they relate to an identifiable person.
- **“A 72-hour rule means wait 72 hours.”** It means notify without undue delay and, where feasible, no later than 72 hours after awareness when the threshold applies.
- **“GDPR does not apply to non-EU firms.”** Article 3 can apply outside the EU in specific circumstances.

## Exam-ready summary

- GDPR protects natural persons in relation to personal-data processing.
- Core roles: data subject, controller, processor. Core principles: lawfulness/fairness/transparency, purpose limitation, data minimisation, accuracy, storage limitation, security, and accountability.
- Article 3 can give GDPR extra-territorial reach. Article 6 has six lawful bases; consent is not the only one.
- Articles 32–35 connect security with appropriate safeguards, personal-data breach notification, communication of high-risk breaches, and DPIAs.
- Ethical testing reduces data exposure and promptly escalates suspected incidents; it does not give a tester a licence to access unrelated data.

## Self-check

1. Distinguish a controller from a processor.
2. State three Article 5 principles and one way a tester can follow each.
3. When does the 72-hour period in Article 33 begin, and who should a tester notify first?
4. Is a penetration test always a DPIA? Why or why not?

### Answers

1. A controller determines purposes/means; a processor processes personal data on the controller’s behalf.
2. Example: purpose limitation—test only listed assets; data minimisation—capture only needed proof; storage limitation—delete evidence on schedule.
3. It runs from the controller becoming aware of a qualifying personal-data breach; a tester should first follow the engagement’s immediate incident/escalation contact.
4. No. A DPIA is a formal assessment required for processing likely to create high risk; a test may inform it but has a different purpose.

## Related notes

- [[Unit 1 - 1.4 Legal Frameworks]]
- [[Unit 1 - 1.4.2 Information Technology Act, 2000]]

## Sources

- *Regulation (EU) 2016/679 (General Data Protection Regulation)*, EUR-Lex — [official text](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng)
- *Guidelines 3/2018 on the territorial scope of the GDPR (Article 3)*, European Data Protection Board — [final guidelines](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-32018-territorial-scope-gdpr-article-3-version_en)

## My Notes

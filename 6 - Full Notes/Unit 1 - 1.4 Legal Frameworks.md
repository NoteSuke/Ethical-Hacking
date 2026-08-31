# Unit 1 — 1.4 Legal Frameworks

> [!abstract] Main idea
> Ethical hacking is a **permissioned security service**, not a technical exception to the law. The same activity—such as accessing a system or collecting data—can be a lawful test within written scope or an offence outside it. This note covers syllabus item **1.4**: India’s Information Technology Act, 2000 (IT Act) and the EU General Data Protection Regulation (GDPR).

## Learning goals

- Explain why authorisation, scope, and data handling are legal as well as ethical requirements.
- Identify the IT Act provisions most relevant to unauthorised computer activity and an ethical tester’s conduct.
- Explain the GDPR’s purpose, scope, core principles, roles, breach duties, and data-subject rights.
- Compare the two frameworks without treating them as interchangeable.

## Authorisation is the first control

**Authorisation** is explicit permission from the system owner or a person empowered to grant it. **Scope** states the permitted assets, methods, time window, data-handling rules, and contacts. Testing a system without explicit permission is unlawful and unethical; merely having good intentions, finding a weakness, or being able to access a system does not create permission.

Before an authorised assessment, obtain a written Rules of Engagement (RoE) or contract that identifies:

- the client and authorised tester; in-scope and out-of-scope assets;
- permitted test types, timing, rate limits, and a stop/escalation contact;
- how credentials, personal data, evidence, and vulnerabilities will be protected and reported; and
- what must not be done (for example, service disruption, persistence, or accessing unrelated data).

> [!warning] Permission has boundaries
> Permission to test `training.example` does not permit testing its vendors, employees’ personal accounts, or neighbouring cloud tenants. Pause and report when the scope is uncertain.

## Why legal frameworks matter

An **asset** is something valuable to an organisation, such as a server, account, dataset, or service. A **threat** is a potential cause of harm; a **vulnerability** is a weakness that could be used; **risk** combines the likelihood and impact of resulting harm. A technical test can itself affect confidentiality, integrity, availability, or privacy. Law helps define prohibited conduct, evidence obligations, and duties to protect people’s information.

The IT Act is an Indian statute dealing broadly with electronic records, computer-related contraventions/offences, intermediary responsibilities, and related powers. The GDPR is an EU regulation primarily governing the processing of personal data. They overlap around security and privacy, but have different purposes, legal mechanisms, and geographic reach. See [[Unit 1 - 1.4.2 Information Technology Act, 2000]] and [[Unit 1 - 1.4.3 GDPR]].

## Current-law context for India

The syllabus correctly requires the IT Act, but it should not be read as India’s only data-protection development. The **Digital Personal Data Protection Act, 2023 (DPDP Act)** and its **Digital Personal Data Protection Rules, 2025** are being commenced in phases. The notification dated 13 November 2025 schedules many core processing obligations for 18 months after publication (13 May 2027); therefore, as of **31 August 2026**, do not assume those deferred provisions are already in force. The IT Act continues to matter greatly for computer-related conduct. [DPDP commencement notification, MeitY](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)

## The two frameworks at a glance

| Question | IT Act, 2000 (India) | GDPR (EU) |
|---|---|---|
| Primary focus | Electronic transactions, computer-related contraventions/offences, and cyber governance | Protection of natural persons’ personal data and free movement of that data |
| Main ethical-hacking concern | Do not access, damage, alter, or disclose information without lawful authority; respect protected systems and evidence | Ensure the testing arrangement and data handling have a lawful, accountable basis and appropriate security |
| Key people/organisations | Person, body corporate, intermediary, subscriber; statutory authorities | Data subject, controller, processor, supervisory authority |
| Territorial idea | Section 75 can apply to certain conduct outside India when a computer resource located in India is involved | Article 3 covers EU establishments and certain non-EU organisations offering goods/services to, or monitoring, people in the EU |
| Consequences | Civil compensation, criminal penalties, and other statutory consequences depend on the section and facts | Corrective powers, possible administrative fines, compensation claims, and Member-State enforcement |
| Security-test takeaway | Written authority and careful evidence handling reduce the risk of prohibited access or disclosure | A test must minimise personal-data exposure, use safeguards, document responsibilities, and follow breach procedures if a breach occurs |

Sources: [Information Technology Act, 2000, India Code](https://www.indiacode.nic.in/handle/123456789/13683?locale=en); [GDPR, Articles 3–6, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng).

## A safe, lawful assessment flow

1. **Authorise:** client signs the scope and confirms asset ownership/authority.
2. **Plan:** agree safeguards, test window, data-minimisation rule, and emergency contacts.
3. **Test carefully:** validate only the agreed hypothesis; collect the minimum evidence needed to demonstrate risk.
4. **Protect evidence:** restrict access, encrypt storage where appropriate, redact personal data in reports, and follow the retention/destruction agreement.
5. **Report and remediate:** notify the client promptly, explain impact without publishing sensitive details, and re-test the fix only with permission.

This is not bureaucracy. It is how a security assessment produces useful evidence without becoming the incident it was meant to prevent.

## Safe scenario: a student lab

**Situation:** A college provides an isolated, deliberately vulnerable web application at `lab.example.edu` and a signed lab brief. The brief permits observing whether a profile page exposes another fictional student’s record, but prohibits downloading records, scanning other university systems, or contacting real users.

**Safe validation:** record the URL, time, test account, and a redacted screenshot showing only the fictional record; stop after confirming the issue. Report the missing access-control check, affected endpoint, and remediation (server-side authorisation for every object request). Delete the test evidence according to the brief.

**Why this is lawful practice:** the asset, account, purpose, method, and data boundary were authorised. The same interaction against a real student portal without permission would not be an ethical-hacking exercise.

## Common confusions

| Confusion | Correct understanding |
|---|---|
| “I did not cause damage, so access was fine.” | Unauthorised access can still create legal and privacy risk; harm is not limited to deleting data. |
| “A bug-bounty programme authorises everything.” | It authorises only its published scope and rules. Out-of-scope assets and prohibited techniques remain out of bounds. |
| “GDPR applies only to companies in Europe.” | It can also apply to some organisations outside the EU under Article 3’s targeting/monitoring criteria. |
| “Consent is the only legal basis under GDPR.” | Article 6 provides several lawful bases; the appropriate one depends on the processing. |
| “Compliance proves security.” | Compliance supports governance, but no framework guarantees that every technical control is effective. |

## Exam-ready summary

- Ethical hacking requires **prior, explicit, documented authorisation** and strict adherence to scope.
- The IT Act addresses computer-related conduct in India; sections such as 43, 66, 72, 72A, 75, and 79 are especially relevant to security work.
- GDPR regulates personal-data processing. Its core ideas are lawful/fair/transparent processing, purpose limitation, data minimisation, appropriate security, accountability, and rights for data subjects.
- The IT Act and GDPR can both be relevant to a cross-border security assessment, but they answer different legal questions. Seek professional legal advice for a real engagement.

## Self-check

1. Why is written scope necessary even when a client verbally requests a security test?
2. Give one reason the IT Act and GDPR cannot be treated as the same type of law.
3. Name two data-handling safeguards an ethical tester should agree before testing.
4. Does Article 3 of the GDPR necessarily exclude a company based outside the EU? Explain briefly.

### Answers

1. It proves and limits authorisation, identifies assets/methods, and sets safety and reporting obligations.
2. The IT Act broadly addresses electronic and computer-related conduct in India, whereas the GDPR regulates personal-data processing and related rights/obligations in the EU framework.
3. Any two: minimum evidence collection, access restriction, encryption, redaction, retention period, secure deletion, or incident contact procedure.
4. No. Article 3 can cover certain non-EU controllers/processors that offer goods/services to people in the EU or monitor their behaviour there.

## Related notes

- [[Unit 1 - 1.4.2 Information Technology Act, 2000]]
- [[Unit 1 - 1.4.3 GDPR]]

## Sources

- *Information Technology Act, 2000*, India Code — [official consolidated text](https://www.indiacode.nic.in/handle/123456789/13683?locale=en)
- *Regulation (EU) 2016/679 (General Data Protection Regulation)*, EUR-Lex — [official text](https://eur-lex.europa.eu/eli/reg/2016/679/art_32/oj/eng)
- *Guidelines 3/2018 on the territorial scope of the GDPR (Article 3)*, European Data Protection Board — [final guidelines](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-32018-territorial-scope-gdpr-article-3-version_en)
- *Notification G.S.R. 843(E): commencement of DPDP Act provisions*, MeitY — [official notification](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)

## My Notes

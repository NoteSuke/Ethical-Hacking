# Unit 1 — 1.7 Practical Application

> [!abstract] Main idea
> Ethical hacking is a controlled **evidence-and-improvement cycle**: authorise, plan, assess safely, report, remediate, and retest. Real incident data and case studies help prioritise defences; they must never be used as permission to test real systems.

## Learning goals

- Recall the authorised ethical-hacking workflow and its safety controls.
- Recognise safe evidence, useful reporting, and remediation practice.
- Interpret recent scam data without overstating it.
- Extract defensive lessons from real cyber incidents.

## Authorisation and ethical boundaries

Testing any system, person, account, application, network, or data set without the owner’s explicit written permission is unlawful and unethical. Before technical work begins, obtain a **Rules of Engagement (RoE)** that states the approved assets, time window, permitted methods, safety limits, data-handling rules, contacts, and stop conditions.

Do not expand scope because another asset seems related. Use only an isolated personal lab, a deliberately vulnerable training environment, or a client engagement with written authority. NIST defines an RoE as detailed constraints agreed before a test that give authority for the defined activities. [NIST: Rules of Engagement](https://csrc.nist.gov/glossary/term/rules_of_engagement)

## 1. Ethical-hacking workflow

Security testing is valuable when it helps an owner understand and reduce risk. NIST frames technical security assessment around planning and conducting tests, analysing findings, and developing mitigation strategies. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115)

```d2
direction: down
authorize: "1. Authorise\nowner + written RoE" {shape: document}
plan: "2. Plan\nassets, risk, contacts,\nsafety limits" {shape: document}
assess: "3. Assess safely\nobserve + minimum\nnecessary validation" {shape: hexagon}
report: "4. Report\nevidence, impact, fix" {shape: document}
remediate: "5. Remediate\nowner fixes root cause" {shape: rectangle}
retest: "6. Retest\nconfirm fix; record\nresidual risk" {shape: hexagon}
authorize -> plan -> assess -> report -> remediate -> retest
assess -> plan: "unsafe condition, incident,\nor scope doubt: pause/escalate"
```

| Phase | What happens | Safety principle |
|---|---|---|
| **1. Authorise** | Confirm asset ownership, written approval, scope, emergency contact, and stop conditions. | No written approval = no test. |
| **2. Plan** | Agree objectives, assets, permitted test accounts/methods, rate limits, and evidence handling. | Consider confidentiality, integrity, and availability. |
| **3. Assess safely** | Observe, review, and use the least invasive validation that produces adequate evidence. | Follow the RoE exactly; keep a time-stamped log. |
| **4. Report** | State scope, limitations, affected asset, evidence, root cause, impact, severity rationale, and fix. | Protect and redact evidence. |
| **5. Remediate** | The owner prioritises and fixes the underlying weakness. | Fix causes, not merely symptoms; use defence in depth. |
| **6. Retest** | Repeat the original bounded check and record the result. | Confirm the fix and avoid regressions. |

NIST recommends coordination throughout testing and stopping assessment activity when an incident needs to be addressed. [NIST SP 800-115, §7.1](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=152164)

### What a useful finding contains

Remember: **Title → Asset → Evidence → Root cause → Impact → Fix → Retest result**.

OWASP recommends documenting the issue type, threat, root cause, test technique, remediation, and severity. [OWASP WSTG: Security Test Data Analysis and Reporting](https://owasp.org/www-project-web-security-testing-guide/v42/2-Introduction/)

### Safe lab examples

These examples concern a fictional, isolated training application—not a real target.

| Observation in `training-app.local` | Minimum sufficient evidence | Defensive recommendation |
|---|---|---|
| A standard test user can open an administrator-only page. | Test role, redacted response/status, time, expected vs actual result. | Server-side deny-by-default authorisation and regression tests. |
| The app accepts a weak training password despite its policy. | Policy and pass/fail result; never retain the password. | Enforce policy centrally; use MFA where appropriate; add CI tests. |
| A staging site reveals a debug banner. | Redacted screenshot/header and environment. | Disable debug output outside development; review deployment configuration. |

> [!tip] Minimum-evidence rule
> Collect only enough proof to reproduce and fix the issue. A redacted response usually proves unauthorised access; exporting records does not improve the finding and can cause harm.

## 2. Recent hacks and scams: interpreting data

As of **31 August 2026**, the FBI Internet Crime Complaint Center’s published **2024** statistics recorded **859,532 complaints** and **$16.6 billion** in reported losses. This is U.S. IC3 complaint data—not a global total, and not proof that every complaint was independently verified. [FBI IC3: 2024 Statistics](https://www.ic3.gov/Outreach/Brochures/IC3-Brochure.pdf)

| Measure | IC3 figure for 2024 | Correct interpretation |
|---|---:|---|
| Total complaints | 859,532 | Reports submitted to IC3, not all cybercrime worldwide. |
| Complaints with actual loss | 256,256 | Complaints where a financial loss was reported. |
| Reported losses | $16.6 billion | Victim-reported losses, useful for scale but not a precise total of all harm. |
| Change from 2023 | 33% increase in reported losses | Does not prove that any one attack method grew by that amount. |

### Patterns, warning signs, and defences

| Pattern | Warning signs | Key defences |
|---|---|---|
| **Phishing** | Urgency, unexpected link/attachment, look-alike sender or domain. | Verify independently; MFA; reporting culture. |
| **Business email compromise (BEC)** | Sudden invoice/payee change, secrecy, pressure to bypass approval. | Independent call-back using known details; dual approval. |
| **Investment/crypto fraud** | Guaranteed returns, relationship pressure, request to transfer funds quickly. | Stop and independently verify; preserve records; report. |
| **Ransomware** | Unusual login activity, inaccessible files, unexpected security alerts. | MFA, patching, segmentation, tested backups, monitoring, incident response. |
| **Impersonation** | A “bank/government/support” caller wants payment, a code, or remote access. | End contact; use a known official phone number/site. |

BEC illustrates the scale of payment-verification risk: IC3 reported over **$55 billion** in domestic and international exposed losses across incidents from October 2013 to December 2023. That is a cumulative figure, not an annual one. [FBI IC3: Business Email Compromise](https://www.ic3.gov/PSA/2024/PSA240911)

CISA recommends phishing-resistant MFA, segmentation, and separation of IT from operational technology where relevant as ransomware protections. [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)

### If a scam is suspected

1. Stop interacting: do not click, pay, install software, or disclose codes.
2. Contact the bank or organisation through an independently obtained, official channel.
3. Preserve original messages, receipts, URLs, account details, and times.
4. Follow the organisation’s incident process and report through the relevant official channel.

## 3. Case studies

Use this memory frame for every case: **What happened? → Why was impact possible? → How did response work? → What controls improve?** Do not treat case studies as attack instructions.

### Case 1 — Equifax (2017): patching and data protection

The U.S. Federal Trade Commission (FTC) alleged that Equifax did not patch a critical vulnerability after an alert in March 2017. Its 2019 settlement announcement says the 2017 breach affected about 147 million people and alleges insufficient segmentation, intrusion detection for legacy databases, and plaintext storage of sensitive credentials/data. [FTC: Equifax settlement announcement](https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach)

| Lesson | Defensive action |
|---|---|
| Patch management needs verification. | Maintain asset inventory, track owners/deadlines, patch or mitigate, and verify coverage. |
| Sensitive data needs layers of protection. | Segment data stores, use least privilege, encrypt appropriately, and avoid plaintext secrets. |
| Detection must include legacy systems. | Centralise relevant logs, monitor them, and test alerts and response. |

### Case 2 — SolarWinds Orion (disclosed 2020): supply-chain risk

The U.S. Government Accountability Office (GAO) reported that a threat actor breached SolarWinds’ environment, added malicious code to Orion updates, and used the compromised update path to access selected customer networks. The incident affected federal agencies and private organisations using the product. [GAO-22-104746: Federal Response to SolarWinds and Microsoft Exchange Incidents](https://www.gao.gov/products/gao-22-104746)

| Lesson | Defensive action |
|---|---|
| Trusted updates are still a risk path. | Keep a software/dependency inventory and assess supplier risk. |
| Privileged management tools need extra protection. | Apply least privilege, strong authentication, segmentation, and monitoring. |
| Response depends on usable evidence. | Set log-retention/evidence-preservation requirements and rehearse supplier-compromise response. |

GAO identified slow/difficult information sharing and uneven evidence preservation as lessons from the response. [GAO-22-104746](https://www.gao.gov/products/gao-22-104746)

### Case comparison

| Dimension | Equifax | SolarWinds |
|---|---|---|
| Central learning theme | Verified patching and sensitive-data protection | Supplier trust and software supply-chain risk |
| Key defensive emphasis | Patching, segmentation, data/secret handling, detection | Inventory, supplier assurance, least privilege, monitoring |
| Shared lesson | Defence in depth and evidence-rich incident response. | Defence in depth and evidence-rich incident response. |

## Limitations and common confusions

- A scanner alert is a **lead**, not automatically a confirmed vulnerability; it can be a false positive.
- A clean assessment does not prove perfect security; it reflects the agreed scope, time, and methods.
- Statistics show trends and reported impact, not evidence that one organisation has been compromised.
- A breach (unauthorised access/exposure) and a scam (deception to make a victim act) are related but not identical.
- A public settlement may state allegations and terms; describe sources precisely rather than presenting every allegation as a court finding.
- Ethical hacking is one part of a balanced programme, alongside secure design, code review, patching, logging, backups, training, and incident response. [OWASP WSTG: Introduction](https://wstg.owasp.org/latest/2-Introduction/)

## Exam-ready summary

Ethical hacking follows **authorise → plan → assess safely → report → remediate → retest**. An RoE sets legal and safety boundaries; minimum necessary evidence and actionable reporting enable remediation. Current IC3 data describes reported impact, not all cybercrime. Equifax shows the need for verified patching, segmentation, and detection; SolarWinds shows that supply-chain risk demands inventory, least privilege, monitoring, and coordinated response.

## Self-check

1. State the six phases of the ethical-hacking workflow.
2. Why is a scanner alert not necessarily a confirmed vulnerability?
3. What does the IC3 2024 loss figure measure—and not measure?
4. Name two BEC red flags and two corresponding controls.
5. Give two Equifax lessons and two SolarWinds lessons.

### Answers

1. Authorise, plan, assess safely, report, remediate, retest.
2. Automated tools can be wrong or lack context; safe validation is needed before reporting a confirmed finding.
3. It measures victim-reported losses in IC3 complaints; it is neither a global total nor proof that every report was independently verified.
4. Unexpected payee changes and urgency/secrecy are red flags; independent verification and dual approval are controls.
5. Equifax: verified patching, segmentation, secure data/secret handling, detection. SolarWinds: dependency inventory, supplier risk management, least privilege, monitoring, evidence preservation.

## Related notes

- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]
- [[Unit 2 - Footprinting and Reconnaissance]] *(planned)*
- [[Unit 2 - Vulnerability Scanning]] *(planned)*

## Sources

- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115), National Institute of Standards and Technology, 2008.
- [Rules of Engagement (ROE) — Glossary](https://csrc.nist.gov/glossary/term/rules_of_engagement), National Institute of Standards and Technology.
- [OWASP Web Security Testing Guide: Security Test Data Analysis and Reporting](https://owasp.org/www-project-web-security-testing-guide/v42/2-Introduction/), OWASP Foundation.
- [OWASP Web Security Testing Guide: Introduction](https://wstg.owasp.org/latest/2-Introduction/), OWASP Foundation.
- [FBI IC3: 2024 Statistics](https://www.ic3.gov/Outreach/Brochures/IC3-Brochure.pdf), Internet Crime Complaint Center, accessed 31 August 2026.
- [Business Email Compromise: The $55 Billion Scam](https://www.ic3.gov/PSA/2024/PSA240911), FBI Internet Crime Complaint Center, 2024.
- [#StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide), Cybersecurity and Infrastructure Security Agency.
- [Equifax to Pay $575 Million as Part of Settlement with FTC, CFPB, and States Related to 2017 Data Breach](https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach), Federal Trade Commission, 2019.
- [GAO-22-104746: Cybersecurity—Federal Response to SolarWinds and Microsoft Exchange Incidents](https://www.gao.gov/products/gao-22-104746), U.S. Government Accountability Office, 2022.

## My Notes

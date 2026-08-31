# Unit 1 — 1.3 Ethical Hacking Fundamentals

> [!abstract] Main idea
> **Ethical hacking** is an authorised security assessment that uses an adversary's perspective to find and help fix weaknesses. Its legitimacy comes from explicit permission, a defined scope, safe conduct, and responsible reporting—not merely from good intentions or the tools used.

## Learning goals

- Define ethical hacking and distinguish it from unauthorised hacking.
- Explain the purpose of written authorisation, scope, and Rules of Engagement (RoE).
- Apply a professional code of conduct to an assessment.
- Recall the ethical hacker's key do's and don'ts for an exam or a lab.

## Authorisation and ethical boundary

> [!danger] Non-negotiable rule
> Never test a system, account, application, network, person, or data set without the owner's **explicit, written authorisation**. Testing outside the agreed scope or time window is unauthorised, even if the tester believes the goal is helpful. It may be illegal and can harm people or services.

Use only an isolated personal lab, a deliberately vulnerable training environment, or a client engagement with written approval. If scope is unclear, **pause and seek written clarification**; do not interpret silence as permission.

## 1. What is ethical hacking?

Ethical hacking is a structured, permitted attempt to identify and validate security weaknesses so the owner can reduce risk. It is commonly part of a **security assessment** or **penetration test**. NIST describes security testing as a process for finding vulnerabilities, checking requirements, analysing findings, and developing mitigation strategies. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115)

The objective is not “to break in.” The objective is trustworthy evidence that answers:

1. What asset or security control was assessed?
2. What weakness was observed or safely validated?
3. What could the business impact be?
4. How confidently can the owner reproduce the issue?
5. What should be fixed or improved first?

### Essential terms

| Term | Meaning | Example |
|---|---|---|
| **Asset** | Anything valuable that needs protection. | Customer records, a web server, or an API key. |
| **Threat** | A potential cause of harm. | A criminal attempting account takeover. |
| **Vulnerability** | A weakness that a threat could use. | Missing access control on a sensitive function. |
| **Risk** | The possibility and consequence of harm when a threat exploits a vulnerability. | Exposure of customer data due to the missing control. |
| **Attack surface** | The set of reachable places where a system can be interacted with or attacked. | Public web pages, APIs, login flows, and cloud settings. |
| **Security control** | A safeguard that prevents, detects, or limits harm. | Multi-factor authentication, logging, backups, or access rules. |
| **Finding** | A documented assessment result, including evidence and remediation. | “Password-reset rate limiting is absent,” with safe evidence. |

### Ethical hacking is defined by authority and purpose

The same technical action can be permissible in one context and unacceptable in another. For example, examining a deliberately vulnerable lab application that you own is acceptable; doing the same to a university portal without a written mandate is not. A bug-bounty programme or vulnerability disclosure policy (VDP) may define limited permission, but only for its listed assets and rules. CISA explains that VDPs clarify where reports go, which testing is authorised, and what communication participants can expect. [CISA: Vulnerability Disclosure Policy Directive](https://www.cisa.gov/news-events/news/cisa-issues-final-vulnerability-disclosure-policy-directive-federal-agencies)

## 2. Ethical-hacking guidelines: plan before testing

Before an assessment, the owner and tester agree to a **Rules of Engagement (RoE)**. NIST defines an RoE as detailed guidelines and constraints established before a test that give the team authority for the defined activities. [NIST: Rules of Engagement glossary](https://csrc.nist.gov/glossary/term/rules_of_engagement)

An RoE should answer the following:

| Area | Questions that must be agreed |
|---|---|
| **Authority** | Who owns the assets? Who signed the authorisation? Who can approve changes? |
| **Scope** | Which exact domains, IP ranges, applications, accounts, facilities, and third parties are in scope? What is excluded? |
| **Time** | When may testing occur, in which time zone, and when must it stop? |
| **Permitted methods** | Which activities are allowed? Are social engineering, password attacks, or denial-of-service testing prohibited? |
| **Safety limits** | What data may be viewed? Must data be masked? What rate limits and stop conditions protect availability? |
| **Communications** | Who is the 24/7 contact? How are critical findings, outages, or suspected real intrusions escalated? |
| **Evidence and reporting** | How is evidence protected, retained, shared, and destroyed? What report and retest are expected? |

### Safe assessment lifecycle

```d2
direction: down
owner: "Asset owner\nwritten authority + scope" {
  shape: document
}
plan: "Plan\nRoE, contacts, safety limits" {
  shape: document
}
test: "Authorised assessment\nminimum necessary validation" {
  shape: hexagon
}
report: "Protected report\nevidence + risk + remediation" {
  shape: document
}
fix: "Owner remediates\nand approves retest" {
  shape: rectangle
}
owner -> plan -> test -> report -> fix
test -> plan: "unclear scope, safety risk,\nor incident: pause/escalate"
```

The loop matters: a tester does not silently widen an engagement. If testing might cause instability, reveal sensitive data, or encounter signs of a genuine attack, the tester follows the RoE, stops the affected activity when required, and escalates to the named contact. NIST similarly advises that assessors follow the plan/RoE unless written permission to deviate is obtained. [NIST SP 800-115, §7.2](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=152164)

## 3. Professional code of conduct

A code of conduct turns “be ethical” into accountable behaviour. The four widely useful professional principles below align with the [(ISC)² Code of Ethics](https://www.isc2.org/Ethics):

1. **Protect people and the public interest.** Avoid unnecessary harm to users, services, data, and infrastructure.
2. **Act legally and honestly.** Be truthful about authority, methods, evidence, skill level, and limitations. Do not conceal an out-of-scope action.
3. **Serve the owner competently and diligently.** Work within competence, use careful methods, protect confidential information, and communicate material risk promptly.
4. **Strengthen the profession.** Produce useful reports, support remediation, avoid reckless disclosure, and keep learning.

### Confidentiality and minimum necessary access

During testing, a weakness may expose personal, financial, health, commercial, or security-sensitive data. Ethical practice is to collect only the **minimum evidence** needed to demonstrate the finding; mask or redact sensitive values; encrypt and restrict assessment evidence; and follow the agreed retention/deletion rules. “I could access it” is normally sufficient—copying an entire database is not.

### Responsible disclosure

If a researcher finds a weakness through an authorised programme, the normal goal is **coordinated vulnerability disclosure**: report privately through the specified channel, give the owner a reasonable opportunity to investigate and remediate, and disclose publicly only in line with the programme or agreement. ISO/IEC 29147 provides guidance for receiving reports and communicating remediation information to reduce exploitation risk. [ISO/IEC 29147:2018](https://www.iso.org/standard/72311.html)

Do not publish exploitable details, share confidential evidence, demand payment, or use a finding as leverage unless the programme explicitly defines a lawful reward process.

## 4. Ethical hacker do's and don'ts

| Do | Don't |
|---|---|
| Obtain written authorisation before starting. | Assume verbal permission, curiosity, or good intent is enough. |
| Follow the exact RoE: assets, dates, methods, and limits. | Expand scope to “nearby” systems, third parties, or personal accounts. |
| Use the least invasive method that produces adequate evidence. | Cause outages, modify production data, or access more data than necessary. |
| Keep an accurate activity log and preserve evidence securely. | Alter, fabricate, hide, or casually share evidence. |
| Escalate critical findings and safety concerns immediately. | Continue a risky activity because it is technically interesting. |
| Explain impact and remediation clearly and respectfully. | Shame the owner or disclose a weakness recklessly. |
| Stop when the authorisation ends or is revoked. | Treat a previous engagement as continuing permission. |

## 5. Ethical hacking vs related activities

| Activity | Primary purpose | Permission and scope | Output |
|---|---|---|---|
| **Ethical hacking / penetration testing** | Safely validate exploitable weaknesses and realistic impact. | Explicit written authorisation and RoE. | Findings, evidence, risk, remediation, retest. |
| **Vulnerability scanning** | Identify possible known weaknesses at scale. | Still needs permission and safe configuration. | Leads requiring validation; may contain false positives. |
| **Security audit** | Check compliance with a policy, standard, or control requirement. | Authorised review scope. | Conformity/nonconformity and evidence. |
| **Bug bounty / VDP research** | Find and report issues under a published programme. | Only assets and methods the policy permits. | Private report through the programme. |
| **Malicious hacking** | Gain unauthorised access, cause harm, steal, disrupt, or profit. | No valid permission. | Harm, theft, disruption, or unauthorised control. |

> [!note] Common misconception
> Ethical hacking is not made ethical by using Kali Linux, a scanner, or a “white-hat” label. **Permission, scope, safety, and responsible handling** are what distinguish it.

## 6. Safe lab scenario: assess, evidence, remediate

**Scenario:** You own a local, deliberately vulnerable training application called `training-app.local`. Its written lab brief permits checking whether ordinary user accounts can view administrative pages. No real accounts, services, or data are involved.

1. Record the lab scope, start/end time, permitted test accounts, and stop condition (for example, stop if the app becomes unstable).
2. Use only the supplied test accounts and observe whether an ordinary account is denied an administrator-only page.
3. Capture minimal evidence: the test-account role, the request time, the response status or a redacted screenshot, and the expected versus actual result. Do not extract unrelated records.
4. Report the root cause in plain language, likely impact, and a fix such as server-side role enforcement with deny-by-default checks.
5. After the owner applies the fix, repeat the same bounded check to confirm the ordinary account is denied and the administrator account still works.

This illustrates an important principle: a useful finding is reproducible, proportional, and connected to remediation. OWASP notes that security testing needs clear, actionable reporting that states what was tested, root cause, impact, and remediation guidance. [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/2-Introduction/)

## 7. Limitations and common confusions

- **A clean report is not proof of perfect security.** It means no confirmed issue was found within the agreed scope, time, and methods. Testing samples risk; it cannot test every possible state or future change.
- **A tool alert is not automatically a vulnerability.** Scanners can produce false positives; validate safely before reporting a confirmed finding.
- **Ethical hacking is one control, not a complete security programme.** Secure design, code review, patching, logging, backups, training, and incident response remain necessary. OWASP recommends a balanced mix of manual review, threat modelling, code review, penetration testing, and automated testing rather than one technique alone. [OWASP WSTG: Core Principles](https://owasp.org/www-project-web-security-testing-guide/latest/2-Introduction/)
- **Authorisation is not unlimited.** A signed agreement still has boundaries: scope, duration, technique, data handling, and law.

## Exam-ready summary

> Ethical hacking is the lawful, authorised and controlled assessment of systems to identify weaknesses and improve security. Before testing, obtain written permission and a Rules of Engagement defining scope, time, permitted methods, safety limits, contacts, and reporting. An ethical hacker protects confidentiality and availability, collects minimum necessary evidence, does not exceed scope, reports responsibly, and helps remediation. The distinction from malicious hacking is valid authority and defensive purpose, demonstrated through accountable conduct.

## Self-check

1. Why is good intent alone insufficient to make hacking ethical?
2. Name any five items that an RoE should define.
3. A tester finds a sensitive third-party subdomain while testing `app.example`. What should they do?
4. Differentiate vulnerability scanning and penetration testing in one or two sentences.
5. Why should a tester collect only minimum necessary evidence?

### Answers

1. The owner must explicitly authorise the activity and its bounds. Without authority and scope, access or testing can be unlawful and harmful regardless of intent.
2. Authority, in-scope and out-of-scope assets, test window, permitted/prohibited methods, safety limits, contacts/escalation, evidence handling, and reporting are valid answers.
3. Treat it as out of scope unless the written RoE includes it; do not test it. Record only what is permitted and ask the owner for written clarification.
4. A scanner automatically identifies possible weaknesses and can be noisy. A penetration test uses authorised, controlled validation to determine whether weaknesses are real and what impact they could have.
5. It limits privacy, confidentiality, operational, and legal harm while still giving the owner enough proof to reproduce and fix the issue.

## Related notes

- [[Unit 1 - 1.1 Introduction to Hacking]]
- [[Unit 1 - 1.4 Legal Frameworks]]
- [[Unit 1 - 1.5 Core Terminologies]]

## Sources

- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115), National Institute of Standards and Technology, 2008.
- [Rules of Engagement (ROE) — Glossary](https://csrc.nist.gov/glossary/term/rules_of_engagement), National Institute of Standards and Technology.
- [CISA Issues Final Vulnerability Disclosure Policy Directive for Federal Agencies](https://www.cisa.gov/news-events/news/cisa-issues-final-vulnerability-disclosure-policy-directive-federal-agencies), CISA, revised 2022.
- [Code of Ethics](https://www.isc2.org/Ethics), ISC2.
- [ISO/IEC 29147:2018 — Vulnerability disclosure](https://www.iso.org/standard/72311.html), International Organization for Standardization.
- [OWASP Web Security Testing Guide — Introduction](https://owasp.org/www-project-web-security-testing-guide/latest/2-Introduction/), OWASP Foundation.

## My Notes

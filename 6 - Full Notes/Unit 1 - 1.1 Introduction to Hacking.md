# Unit 1 — 1.1 Introduction to Hacking

> [!abstract] Main idea
> **Ethical hacking is authorised security testing that thinks like an attacker in order to improve a defender's security.** The permission, scope, safety limits, evidence handling, and reporting are as important as the technical test.

## Learning goals

By the end of this section, you should be able to:

- explain why an organisation uses ethical hacking;
- distinguish an authorised security assessment from unauthorised intrusion;
- state the minimum conditions that make a test legitimate and safe; and
- place the rest of Unit 1 on a clear mental map.

## Authorisation and ethical boundary

> [!danger] Non-negotiable rule
> Never test a real system, account, network, application, or person without **explicit permission from the authorised owner** and a written scope. Curiosity, public accessibility, or a tool being installed are **not** permission. Unauthorised access or interference can be unlawful and harmful.

An **ethical hacker** works for the asset owner (or with the owner's written authority) to identify and report weaknesses before they are abused. A technical assessment plan should name the authorised people, targets, exclusions, logistics, sensitive-data handling, and incident procedure; this protects both the organisation and the assessment team. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115)

### The permission gate — remember **P-SAFE**

Before any security test, check:

| Letter | Question | Example evidence |
|---|---|---|
| **P — Permission** | Has the right asset owner authorised it in writing? | Signed approval or rules of engagement |
| **S — Scope** | Which exact assets, accounts, times, and techniques are included or excluded? | Domain/IP list and explicit no-test systems |
| **A — Avoid harm** | What safety limits prevent downtime, data loss, or privacy harm? | Rate limits, test window, stop conditions |
| **F — Findings protected** | How will evidence and sensitive data be minimised, stored, and shared? | Approved evidence-handling plan |
| **E — Escalate** | Who must be contacted if a serious issue or unexpected impact appears? | Named incident contact and stop procedure |

If any item is missing or ambiguous, **pause and obtain clarification**. Do not “test first and ask later.”

## Why ethical hacking matters

Security controls are assumptions: “only the right user can access this,” “this service is configured safely,” or “our monitoring will catch abuse.” An authorised assessment tests selected assumptions and gives the owner evidence to fix weaknesses.

NIST describes technical security testing and examination as a way to find vulnerabilities and verify compliance, then analyse findings and develop mitigation strategies. [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) Ethical hacking therefore supports **risk reduction**, not a contest to gain the most access.

### Real-world applications

| Application | Defensive question answered | Useful outcome |
|---|---|---|
| Pre-release application assessment | “Can a design or configuration weakness be found before customers use it?” | Fixes enter the development backlog before release. |
| Infrastructure assessment | “Are exposed systems configured and patched as intended?” | Misconfigurations are prioritised and remediated. |
| Security-control validation | “Do preventive and detective controls work under an agreed simulation?” | Alerts, logging, and response procedures improve. |
| Third-party / cloud assurance | “Are shared responsibilities and boundaries understood?” | Owners clarify controls, contracts, and remediation responsibilities. |
| Compliance evidence | “Can we show that safeguards are assessed?” | Documented findings, scope, decisions, and remediation evidence. |

> [!example] Safe scenario — fictional university portal
> A university authorises a one-week assessment of its **staging** student portal, explicitly excluding production, payment services, and real student data. The team uses synthetic accounts, stops if performance degrades, records only the minimum proof needed, and sends findings to the named security contact. A report explains each risk and how to fix it. That is ethical hacking because it is **authorised, bounded, safe, and useful to the owner**.

## Core idea: attacker mindset, defender purpose

Do not equate a tool or technique with intent. The same kind of security test can be legitimate or harmful depending on authority and conduct.

| Question | Ethical security testing | Unauthorised intrusion |
|---|---|---|
| Who benefits? | The owner and affected users through risk reduction | The unauthorised actor's objective |
| Permission | Explicit and documented | Absent, invalid, or exceeded |
| Scope | Defined targets, time window, and allowed actions | Chosen by the intruder |
| Handling of data | Minimum necessary evidence; protect and report it | Data may be exposed, copied, altered, or misused |
| End result | Responsible report, remediation, and cleanup | Concealment, disruption, theft, or unauthorised access |

### Essential vocabulary

- **Asset:** anything valuable that needs protection—data, a server, an account, a service, reputation, or people’s time.
- **Threat:** a potential cause of harm, such as a criminal group, a malicious insider, or an accidental error.
- **Vulnerability:** a weakness that could be exploited, for example a missing access check or unsafe configuration.
- **Risk:** the possibility of loss when a threat exploits a vulnerability. A useful mental model is:  
  $$\text{Risk} \approx \text{likelihood} \times \text{impact}$$  
  This is a prioritisation model, not a precise physical law. *Likelihood* is how plausible exploitation is in context; *impact* is the harm if it happens.
- **Attack surface:** all reachable points where a system could be interacted with or attacked—interfaces, services, accounts, APIs, devices, and people-facing processes.
- **Security control:** a safeguard that prevents, detects, responds to, or recovers from security problems.
- **Finding:** a documented assessment result, with supporting evidence, affected scope, impact, and remediation advice.
- **Rules of engagement (RoE):** the written boundaries of a test: authorisation, targets, timing, permitted/prohibited actions, contacts, and escalation. NIST calls for an assessment plan to define these boundaries; the modern OWASP APTS glossary similarly defines an RoE as the authoritative source for scope enforcement. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115) [OWASP APTS Glossary](https://owasp.org/APTS/standard/appendix/Glossary.html)

## The Unit 1 map

Think of Unit 1 as the answer to one question: **“How can we assess security responsibly?”**

| This section | What it answers | Memory hook |
|---|---|---|
| **1.1 Introduction to Hacking** | Why test, and what makes testing legitimate? | **Permission before probing** |
| **1.2 Origin & Progression** | How did hacking evolve? | **History explains today’s threats** |
| **1.3 Ethical Hacking Fundamentals** | What professional rules guide the work? | **Scope, safety, secrecy, reporting** |
| **1.4 Legal Frameworks** | Which laws and data duties constrain it? | **Law sets the floor** |
| **1.5 Core Terminologies** | How do intent and threat types differ? | **Labels describe context, not magic** |
| **1.6 Toolkits** | What platforms and frameworks assist assessment? | **Tools need judgement and authority** |
| **1.7 Practical Application** | How does a safe engagement work end-to-end? | **Plan → validate → report → fix** |

### Preview of legal and technical topics

- **India’s Information Technology Act, 2000** is an Indian statute dealing with electronic records, electronic commerce, and related matters; this course later examines its security-relevant provisions and amendments. Use the official consolidated source when studying it, because legal interpretation depends on the jurisdiction and current text. [India Code — Information Technology Act, 2000](https://www.indiacode.nic.in/handle/123456789/1999?locale=en)
- The **General Data Protection Regulation (GDPR)** is EU Regulation 2016/679. When personal data is in scope, its principles include lawfulness, fairness, transparency, purpose limitation, and data minimisation; Article 32 addresses security of processing. Its precise applicability depends on the organisation and processing context. [GDPR, Articles 5 and 32 — EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng)
- **Kali Linux** is an open-source, Debian-based distribution tailored for advanced penetration testing and security auditing; it bundles security-focused tools but does not grant permission or guarantee a result. [Kali Linux documentation](https://www.kali.org/docs/introduction/what-is-kali-linux/)
- **Metasploit Framework** is an open-source platform supporting vulnerability research, exploit development, and custom security tools. In this course it belongs only in an authorised lab or a written engagement scope. [Kali tool documentation — Metasploit Framework](https://www.kali.org/tools/metasploit-framework/)

## Common confusions

| Confusion | Correct understanding |
|---|---|
| “Ethical hacking means hacking with good intentions.” | Good intent alone is insufficient; valid authorisation and scope are required. |
| “A publicly reachable system is fair to test.” | Reachability is not consent. Treat it as out of bounds unless it is your authorised lab or explicitly in scope. |
| “A vulnerability scan is the same as a penetration test.” | A scan identifies possible weaknesses; a penetration test is a broader, authorised assessment that validates selected risks under agreed rules. |
| “Kali Linux or Metasploit makes someone an ethical hacker.” | They are tools. Professional practice requires technical competence, judgement, ethics, and documented authority. |
| “Finding a flaw proves a system is insecure.” | A finding must be assessed in context: affected asset, exploitability, controls, impact, confidence, and remediation. |

## Exam-ready summary

**Ethical hacking** is a planned, authorised security assessment performed to identify and help remediate weaknesses. Its value is proactive risk reduction: testing security assumptions before a real attacker does. The defining features are written permission, explicit scope, safe methods, minimal and protected evidence, escalation, responsible reporting, and remediation. Remember **P-SAFE: Permission, Scope, Avoid harm, Findings protected, Escalate.**

## Self-check

1. Why is written authorisation necessary even when a system is publicly accessible?
2. A test is approved for `portal.example.edu` in a staging environment. May the assessor test the production payment service because it is linked from the portal? Why or why not?
3. Differentiate an asset, a threat, and a vulnerability using one short example.
4. State two real-world reasons an organisation commissions an ethical hacking engagement.
5. What does P-SAFE stand for, and what should happen if the scope is unclear?
6. Is Kali Linux itself an ethical-hacking activity? Explain in one sentence.

### Answers

1. Public reachability does not establish consent; written authorisation establishes authority, boundaries, and accountability.
2. No. Production payment services are outside the stated scope; the assessor must stop and obtain explicit expanded authorisation.
3. Example: customer records are the **asset**; an attacker is the **threat**; a missing access-control check is the **vulnerability**.
4. Examples: discover weaknesses before a release; validate whether security controls and monitoring work; obtain remediation evidence for assurance.
5. **Permission, Scope, Avoid harm, Findings protected, Escalate.** Pause and clarify before proceeding.
6. No. It is a security-focused operating system; ethics depend on authorisation and how it is used.

## Related notes

- [[Ethical Hacking Syllabus]]
- [[Unit 1 - 1.2 Origin and Progression of Hacking]]
- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]

## Sources

- [NIST Special Publication 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — National Institute of Standards and Technology, 2008.
- [Information Technology Act, 2000](https://www.indiacode.nic.in/handle/123456789/1999?locale=en) — India Code / Ministry of Electronics and Information Technology, Government of India.
- [Regulation (EU) 2016/679 (General Data Protection Regulation)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng) — EUR-Lex, European Union.
- [What is Kali Linux?](https://www.kali.org/docs/introduction/what-is-kali-linux/) — Kali Linux Documentation, OffSec.
- [metasploit-framework](https://www.kali.org/tools/metasploit-framework/) — Kali Linux Tools, OffSec.
- [OWASP Autonomous Penetration Testing Standard: Glossary](https://owasp.org/APTS/standard/appendix/Glossary.html) — OWASP.

## My Notes

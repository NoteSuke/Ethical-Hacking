# Unit 2 — 2.2 Reconnaissance

> [!abstract] Main idea
> **Reconnaissance** is the deliberate collection and interpretation of information about an authorised target before deeper security testing. It helps a defender or authorised assessor understand the **attack surface**—the people, systems, interfaces, and information that could be exposed—so that risk can be assessed carefully rather than guessed.

## Learning goals

- Define reconnaissance and explain why it precedes security testing.
- Distinguish **passive** reconnaissance from **active** reconnaissance.
- Give a safe example and a defensive use for each type.
- Explain why authorisation, scope, evidence handling, and rate limits matter.

## Authorisation and ethical boundaries

> [!danger] Permission comes first
> Never conduct active reconnaissance against a domain, IP address, application, account, network, employee, or third party without the owner's explicit written permission. Passive information may be publicly available, but collecting, correlating, retaining, or acting on it can still create privacy, contractual, and legal concerns. Use only the agreed scope and collect the minimum information needed.

For an authorised assessment, the Rules of Engagement (RoE) must specify the in-scope assets, dates, allowed collection methods, request-rate limits, prohibited actions, evidence handling, and a contact/stop procedure. If a discovered hostname or service is not explicitly in scope, record it only as permitted and ask the owner for written clarification—do not test it.

## Why reconnaissance matters

Reconnaissance turns an unclear target into a defensible map. An organisation cannot protect an Internet-facing service it has forgotten, misclassified, or exposed through a supplier. In MITRE ATT&CK, **Reconnaissance** is the adversary goal of gathering information that can be used to plan future operations; defenders use the same high-level knowledge defensively to reduce exposure. [MITRE ATT&CK: Enterprise tactics](https://attack.mitre.org/tactics/)

For an authorised assessor, reconnaissance supports three useful outcomes:

1. **Asset awareness:** identify likely domains, applications, public documents, technologies, and ownership boundaries.
2. **Safer test planning:** understand which activity needs extra care, approval, or a low request rate.
3. **Better remediation:** show owners what their public presence reveals and help them remove or protect unnecessary exposure.

It is not exploitation. Reconnaissance produces **leads** and hypotheses; it does not prove a vulnerability, compromise, or business impact.

## Core concepts and terminology

| Term | Meaning | Example |
|---|---|---|
| **Target** | The authorised organisation, asset, or environment being assessed. | A fictional company's training web application. |
| **Asset** | Something valuable that needs protection. | A public web server, an API, an employee directory, or a DNS domain. |
| **Attack surface** | All reachable or exposed points through which a system may be interacted with or affected. | Login pages, APIs, public cloud storage, support portals, and third-party integrations. |
| **Footprinting** | Building a structured picture of an organisation's technology, people, and public presence. It commonly includes reconnaissance. | An authorised inventory of a company’s public domains and web applications. |
| **Passive reconnaissance** | Gathering information without directly interacting with the target infrastructure. | Reviewing the organisation’s own published contact page or a public certificate-transparency record. |
| **Active reconnaissance** | Gathering information by directly interacting with an in-scope target or its services. | In an approved lab, visiting a supplied application normally and recording its visible entry points. |
| **Enumeration** | Obtaining detailed information from a reachable service after permission is established. It is generally more intrusive than broad discovery. | Identifying the pages and input fields exposed by a lab web application. |
| **Fingerprinting** | Inferring a technology or configuration characteristic from observable evidence. | Noting a documented server header in an authorised lab; it is an inference, not proof of a vulnerability. |
| **Indicator** | An observable fact that may signal a condition requiring investigation. | A public document that names a retired subdomain. |

> [!note] Reconnaissance, OSINT, and scanning are related—but not identical
> **OSINT (open-source intelligence)** is information gathered from publicly accessible sources. It is often used in passive reconnaissance. **Reconnaissance** is the wider planning and information-gathering activity. **Vulnerability scanning** checks systems for possible known weaknesses and is a separate, usually active, assessment activity that needs authorisation.

## How reconnaissance works

An authorised team follows a controlled cycle:

```d2
direction: down
scope: "Written authority\nScope, RoE, safety limits" {
  shape: document
}
passive: "Passive collection\nPublic, permitted sources" {
  shape: rectangle
}
analyse: "Analyse and correlate\nAsset map + hypotheses" {
  shape: diamond
}
active: "Active validation\nOnly in scope; minimise impact" {
  shape: rectangle
}
report: "Evidence and remediation\nOwner reviews findings" {
  shape: document
}
scope -> passive -> analyse -> active -> report
analyse -> scope: "unclear ownership, scope,\nor safety concern: pause"
```

The key decision is not whether a technique is interesting; it is whether the activity is **necessary, authorised, safe, and proportionate**. OWASP describes passive web testing as understanding an application's logic from an end-user perspective and observing requests/responses; its information-gathering work supports later testing by identifying access points and functionality. [OWASP WSTG: Introduction and objectives](https://wstg.owasp.org/latest/4-Web_Application_Security_Testing/00-Introduction_and_Objectives/)

### 1. Define the question and boundaries

Before collecting anything, state the assessment question—for example, “Which public web applications does this lab owner expect to expose?” Then document the scope, time window, permitted sources, storage location, retention period, and stop conditions. This prevents a finding about a similarly named but unrelated third party from becoming accidental scope creep.

### 2. Collect information

Collect only facts relevant to the question. Useful categories include:

| Category | Examples of information | Defensive question |
|---|---|---|
| **Organisation and ownership** | Official domains, business units, public security contact, suppliers named by the owner. | Who is responsible for this asset? |
| **Public web presence** | Published pages, documented APIs, public support portals, login flows. | Which interfaces are intentionally exposed? |
| **Technical exposure** | Authorised observations of protocols, certificates, headers, or application entry points. | Is the configuration current and necessary? |
| **Information exposure** | Public documents, metadata, source repositories, error messages, old references. | Does it reveal internal details, credentials, personal data, or retired assets? |
| **Relationships** | Publicly documented cloud, email, payment, or identity providers. | Does a dependency introduce an unowned or overlooked boundary? |

Search engines and other public indexes can reveal information that was intentionally published, accidentally indexed, or left outdated. OWASP advises organisations to review the sensitivity of online design/configuration information and to periodically review existing public material. [OWASP WSTG: Search-engine discovery reconnaissance](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/01-Conduct_Search_Engine_Discovery_Reconnaissance_for_Information_Leakage)

### 3. Analyse, verify, and record confidence

Information can be stale, incomplete, copied from another organisation, or misleading. Separate:

- **Observation:** “A public page references `legacy.example.test`.”
- **Inference:** “It may be a legacy service.”
- **Verified fact:** “The owner confirmed it is an in-scope retired service.”

Record the source, date/time, scope basis, collector, confidence, and why the item matters. NIST recommends logging assessor activity and handling assessment data securely; such logs provide an audit trail and help distinguish assessor actions from genuine hostile activity. [NIST SP 800-115, §7.4.1](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=152164)

### 4. Validate only when allowed

If a lead needs direct verification, first ensure the asset and method are explicitly authorised. Use the least intrusive method, respect agreed rate limits, avoid authentication bypasses or data extraction, and stop if the system becomes unstable or the results indicate an ownership/scope problem. A direct response alone does not make an asset in scope.

## Passive vs active reconnaissance

| Aspect | Passive reconnaissance | Active reconnaissance |
|---|---|---|
| **Interaction with target infrastructure** | No deliberate direct interaction. | Deliberate requests, connections, or other interaction. |
| **Typical evidence source** | Public web pages, public records, search indexes, certificate-transparency logs, owner-provided documents. | A response, behaviour, banner, or page observed from an authorised in-scope system. |
| **Operational impact** | Usually low, but may still create privacy and data-handling risks. | Can create logs, alerts, load, or unexpected effects; therefore needs tighter controls. |
| **Main value** | Broad asset and exposure hypotheses. | Verifying whether an authorised asset is reachable and understanding its exposed interface. |
| **Main limitation** | Data may be stale or incorrect; it may not show the current system state. | A response can be misinterpreted and direct interaction may affect availability or detection systems. |
| **Authorisation** | Still follow organisational policy, privacy rules, and assessment scope. | Explicit written permission and RoE are essential. |

Passive techniques are often preferred early because they avoid direct target interaction. For example, OWASP lists public DNS records, reverse DNS, search engines, passive-DNS databases, and certificate-transparency logs as passive sources for application discovery. [OWASP WSTG: Attack-surface identification](https://wstg.owasp.org/latest/4-Web_Application_Security_Testing/01-Information_Gathering/04-Attack_Surface_Identification/)

### 2.2.1 Passive reconnaissance — safe example

**Scenario:** The owner of the fictional `northstar-training.test` has authorised a classroom exercise limited to public information and owner-provided materials.

1. Review the organisation's own public website, public security-contact page, and an approved public certificate-transparency entry.
2. Record that the public site mentions `portal.northstar-training.test` and that the owner-provided asset list confirms it belongs to the lab.
3. Label each item with its source and date. Do not treat a hostname as evidence that it is currently live, vulnerable, or in scope for direct testing.
4. Report the defensive observation: the owner should maintain a current external asset inventory and remove or protect public material that exposes unnecessary technical details.

**Expected evidence:** a small asset table containing the publicly observed name, source, observation date, owner confirmation status, and confidence. No credentials, personal data, or interaction with the service is required.

### 2.2.2 Active reconnaissance — safe example

**Scenario:** The same owner now provides a local, deliberately vulnerable training application and explicitly permits normal, low-rate browser interaction with the supplied test account.

1. Visit the supplied lab URL as a normal user. Observe visible pages, navigation, forms, and the application’s documented help/API links.
2. Record the intended entry points (for example, sign-in, password reset, contact form, and a documented API route) and ordinary responses such as “access denied.”
3. Stop at the lab boundary: do not bypass controls, guess passwords, alter data, perform high-volume requests, or test any discovered external host.
4. Report an updated attack-surface map and recommend that the owner remove unused routes, enforce authentication/authorisation server-side, and monitor abnormal request patterns.

**Expected evidence:** a redacted page map or request log, timestamps, the lab account role, and expected versus observed normal behaviour. This demonstrates observation and documentation—not intrusion.

## Detection, prevention, and remediation

Reconnaissance is a normal part of legitimate assessment and ordinary Internet use, so defenders should not assume every lookup is malicious. The goal is to reduce unnecessary exposure and make suspicious patterns actionable.

| Risk revealed by reconnaissance | Preventive control | Detection / validation |
|---|---|---|
| Forgotten public domains or applications | Maintain a verified external asset inventory; retire unused services and DNS entries. | Regular authorised asset-discovery reviews; ownership reconciliation. |
| Sensitive public documents or metadata | Classify content; remove sensitive material before publishing; use access controls where needed. | Periodic reviews of public sites, repositories, and search indexing. |
| Overly revealing error messages or banners | Use safe production error handling; minimise unnecessary version/configuration disclosure; patch and harden systems. | Test error handling in a lab/staging environment and review web-server/application logs. |
| Excessive active probing | Apply rate limiting, resilient configuration, and clear security reporting channels. | Baseline normal traffic; investigate unusual repeated requests, paths, or protocol errors in context. |
| Unclear third-party ownership | Maintain supplier/asset records and contractual security contacts. | Confirm ownership before assessment; route findings to the correct owner. |

Do not depend on hiding information as the only defence. A hidden page, unlinked hostname, or `robots.txt` entry is not an access control. Protect sensitive functions with proper authentication, authorisation, secure configuration, logging, and prompt remediation.

## Limitations and common confusions

- **Passive does not mean harmless or always lawful.** Publicly accessible data can be personal, sensitive, inaccurate, or covered by terms, policy, or data-protection obligations.
- **Active does not automatically mean hostile.** A normal authorised browser visit is active because it reaches the server. Intent, permission, scope, and impact determine whether it is acceptable.
- **A name is not an asset.** A hostname may be stale, shared, third-party-owned, or incorrectly attributed. Confirm ownership and scope.
- **A fingerprint is not a vulnerability.** Technology identification may be wrong, versions may be backported, and compensating controls may exist. Validate safely before reporting a finding.
- **More data is not necessarily better evidence.** Extra data raises confidentiality and retention risk. Prefer the minimum evidence needed to support remediation.
- **Reconnaissance is continuous.** Internet-facing environments change frequently; an inventory is a snapshot that must be maintained.

## Exam-ready summary

> Reconnaissance is the authorised collection and analysis of information about a target to understand its attack surface and plan security testing. Passive reconnaissance uses permitted public or indirect sources without directly contacting the target; active reconnaissance directly interacts with an in-scope target and therefore requires stricter written authorisation, rate limits, and safety controls. Both produce leads, not proof of a vulnerability. Good practice is to define scope, collect minimum necessary information, record source and confidence, verify ownership, validate only when permitted, and report exposure with practical remediation.

## Self-check

1. Define reconnaissance and state its main defensive purpose.
2. What is the key technical distinction between passive and active reconnaissance?
3. Give two passive sources and two active observations that could be used in an authorised assessment.
4. Why is a public reference to a hostname not enough to test that hostname?
5. A tester’s authorised browser observation causes unexpected errors in a production service. What should they do?
6. Why is `robots.txt` not a security control?

### Answers

1. Reconnaissance is collecting and analysing information about an authorised target. Defensively, it helps identify and reduce attack-surface exposure and plan safer testing.
2. Passive reconnaissance does not deliberately interact with the target infrastructure; active reconnaissance does.
3. Passive examples: an organisation’s public website and certificate-transparency logs. Active examples: a normal response from an approved lab web page and visible, documented form/input points on that page.
4. It may be stale, misattributed, third-party-owned, or out of scope. Ownership and written scope must be confirmed first.
5. Follow the RoE: stop the affected activity, preserve minimal relevant evidence, and notify the named owner/contact promptly.
6. It is an instruction to cooperating search crawlers, not an access-control mechanism. Sensitive content still needs real access control or removal.

## Related notes

- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]
- [[Unit 1 - 1.5 Core Terminologies]]

## Sources

- [Enterprise tactics — Reconnaissance (TA0043)](https://attack.mitre.org/tactics/), MITRE ATT&CK, accessed 31 August 2026.
- [Technical Guide to Information Security Testing and Assessment (SP 800-115)](https://doi.org/10.6028/NIST.SP.800-115), National Institute of Standards and Technology, 2008.
- [Web Security Testing Guide — Introduction and objectives](https://wstg.owasp.org/latest/4-Web_Application_Security_Testing/00-Introduction_and_Objectives/), OWASP Foundation, accessed 31 August 2026.
- [Web Security Testing Guide — Search-engine discovery reconnaissance for information leakage](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/01-Conduct_Search_Engine_Discovery_Reconnaissance_for_Information_Leakage), OWASP Foundation, accessed 31 August 2026.
- [Web Security Testing Guide — Attack-surface identification](https://wstg.owasp.org/latest/4-Web_Application_Security_Testing/01-Information_Gathering/04-Attack_Surface_Identification/), OWASP Foundation, accessed 31 August 2026.

## My Notes

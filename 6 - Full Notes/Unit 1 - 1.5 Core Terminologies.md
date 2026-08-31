# Unit 1 — 1.5 Core Terminologies

> [!abstract] Main idea
> **Hats answer “Was the activity authorised, and how was the person acting?”** An **Advanced Persistent Threat (APT)** answers a different question: “Is this a well-resourced adversary pursuing an objective over time?” Never mistake a label for permission.

## Learning goals

By the end of this note, you should be able to:

- define white-hat, black-hat, grey-hat, and APT;
- compare them using authorisation, intent, capability, and persistence;
- explain why “APT” is not a hat category; and
- name defensive priorities that reduce the impact of capable, persistent adversaries.

## Authorisation and ethical boundary

> [!danger] Permission is the dividing line
> Test only systems for which you have the asset owner’s **explicit, written authorisation** and follow the agreed scope. Being curious, skilled, well intentioned, or planning to disclose a weakness does **not** authorise access to someone else’s system. Unauthorised activity may be unlawful and can cause real harm.

For an ethical assessment, the written rules of engagement define the approved targets, time window, activities, exclusions, evidence handling, and escalation contacts. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115)

## The memory map: **Hats are about permission; APTs are about pursuit**

```d2
direction: down

hat_labels: "Hat labels: authority and conduct" {
  white: "White hat\nwritten authority; defensive purpose"
  grey: "Grey hat\nauthority is absent or unclear"
  black: "Black hat\nunauthorised, harmful or illicit activity"
}

apt: "APT: adversary/campaign characteristics\nadvanced capability + persistence + defined objective"

hat_labels -> apt: "different classification questions"
```

The diagram deliberately keeps the ideas apart. “White/grey/black hat” is informal shorthand used in teaching and popular security discussion; it is not a legal defence or a technical classification. **APT** is a threat-model term: CISA/NICCS defines it as an adversary with sophisticated expertise and significant resources that uses multiple attack vectors to achieve objectives. [CISA NICCS Glossary](https://niccs.cisa.gov/about-niccs/glossary)

## Core terms

### 1. White-hat hacker — **authorised tester**

A **white-hat hacker** (ethical hacker) is a security professional who assesses a system on behalf of its authorised owner to identify and help remediate weaknesses. The defining feature is not merely benevolent intent: it is **valid authority plus professional conduct**.

Expected conduct:

- obtain and respect written scope;
- minimise operational and privacy impact;
- protect evidence and confidential information;
- stop and escalate unexpected risk; and
- produce a clear report so the owner can fix the finding.

**Memory image:** a white-hat tester carries a *permission slip*, not a “good intentions” badge.

### 2. Black-hat hacker — **unauthorised adversary**

A **black-hat hacker** is an informal term for a person who carries out unauthorised, malicious, or illicit cyber activity—such as stealing, extorting, disrupting, or secretly accessing information or systems. The term signals conduct contrary to the owner’s interests and authority.

From a defender’s viewpoint, do not focus only on the actor’s label. Record observable behaviour, affected assets, evidence, and impact. MITRE ATT&CK provides a common language for describing adversary **tactics** (why), **techniques** (how), and **procedures** (observed implementation), rather than assuming every intruder is the same kind of actor. [MITRE ATT&CK: Get Started](https://attack.mitre.org/resources/)

**Memory image:** black hat = *breaking the boundary*, not “using advanced tools.”

### 3. Grey hat — **the dangerous middle**

A **grey-hat hacker** is an informal label commonly applied where someone may claim a constructive motive—such as reporting a weakness—but acts **without clear permission** or outside an agreed scope. The phrase is risky because it can make an authorisation failure sound harmless.

The right response is not “grey hats are half ethical.” The correct response is: **stop, obtain written authority, and use an approved disclosure channel.** A later report or disclosure does not erase the possible harm, privacy impact, or legal consequences of unauthorised access.

**Memory image:** grey is fog: if authority is not crystal clear, you cannot safely proceed.

### 4. APT — **Advanced Persistent Threat**

An **APT** is an adversary or sustained threat activity characterised by capability, resources, clear objectives, and persistence. The formal NIST-derived definition used by CISA/NICCS emphasises sophisticated expertise, significant resources, and multiple attack vectors. [CISA NICCS Glossary](https://niccs.cisa.gov/about-niccs/glossary) A fuller government glossary description adds that an APT repeatedly pursues objectives over an extended period and adapts to defensive resistance. [NSTAC report glossary](https://www.cisa.gov/sites/default/files/publications/NSTAC%20Report%20to%20the%20President%20on%20Big%20Data%20Analytics%20%285-11-16%29-%20508%20compliant.pdf)

Break the term apart using **A-P-T**:

| Letter | Meaning | What a defender should infer |
|---|---|---|
| **A — Advanced** | Sufficient expertise, planning, resources, or adaptability for the objective. It does **not** necessarily mean exotic tools. | Basic controls still matter; assess capability against your environment. |
| **P — Persistent** | The adversary returns, adapts, or maintains effort over time to reach its goal. | Detection and response must be continuous, not a one-time checklist. |
| **T — Threat** | An adversary pursuing a harmful objective against an asset. | Focus on what is at risk, likely objectives, and observable behaviour. |

APTs are often associated with state-nexus groups and espionage, but that association is not the definition. ENISA notes that state-nexus groups are often called APTs and are typically well resourced and capable; it also warns that their techniques are not always novel. [ENISA Threat Landscape 2023](https://www.enisa.europa.eu/publications/enisa-threat-landscape-2023)

> [!note] Name ≠ certainty
> Names such as “APTxx,” aliases, or vendor labels are analytic labels, not proof of a particular government, group, or person. MITRE notes that group names can overlap or be disputed across reporting organisations. Attribute incidents cautiously and base decisions on evidence. [MITRE ATT&CK Groups](https://attack.mitre.org/groups/)

## Comparison — use **P.I.C.E.**

For exams, compare terms through **P.I.C.E.**: **P**ermission, **I**ntent, **C**apability/resources, **E**ffort over time.

| Term | Permission | Intent / duty | Capability & resources | Effort over time | Best defensive response |
|---|---|---|---|---|---|
| **White hat** | Explicitly authorised and scoped | Improve the owner’s security; report responsibly | Varies | Limited by engagement | Collaborate, remediate findings, improve controls. |
| **Black hat** | Absent or exceeded | Unauthorised personal, criminal, ideological, or other harmful objective | Varies—from low to high | May be brief or prolonged | Detect, contain, preserve evidence, recover, and investigate. |
| **Grey hat** | Unclear, absent, or exceeded | May claim constructive intent, but lacks valid authority | Varies | Usually not the defining feature | Do not normalise it; use authorised reporting/disclosure procedures. |
| **APT** | Not a permission category; normally an unauthorised adversary | Objective-driven, often strategic or long-term | Typically significant expertise/resources | Persistent and adaptive | Apply defence in depth, monitoring, incident response, and threat-informed prioritisation. |

> [!tip] One sentence that earns marks
> **A white, black, or grey hat describes the relationship to authorisation and conduct; an APT describes the capability and persistence of a threat actor or campaign.**

## Why these terms matter to defenders

Labels help initial communication, but security decisions should be based on **risk**: which **assets** matter, which **threats** are plausible, which **vulnerabilities** exist, and what **controls** lower likelihood or impact.

- An **asset** is something valuable to protect, such as customer data, an account, a service, or an industrial process.
- A **threat** is a potential cause of harm; an **adversary** is an individual, group, organisation, or government that conducts—or intends to conduct—detrimental activity. [CISA NICCS Glossary](https://niccs.cisa.gov/about-niccs/glossary)
- A **vulnerability** is a weakness that could be exploited.
- A **control** is a safeguard that prevents, detects, responds to, or helps recover from harm.

The practical lesson is simple: even an ordinary attacker may exploit an exposed weakness, while a determined APT may adapt around a single control. Use layers.

## Detection, prevention, and response

No single product “stops APTs.” A sensible defensive baseline combines governance, prevention, detection, response, and recovery. CISA organises its Cross-Sector Cybersecurity Performance Goals around the NIST CSF functions **Govern, Identify, Protect, Detect, Respond, and Recover**. [CISA CPGs](https://www.cisa.gov/cybersecurity-performance-goals)

| Defensive layer | Purpose | Example evidence to review |
|---|---|---|
| **Know what you own** | Make valuable assets and exposed services visible. | Current asset inventory and system owner. |
| **Reduce easy access** | Limit unauthorised access and the damage a compromised account can do. | MFA coverage, least-privilege review, access approvals. |
| **Reduce known weaknesses** | Address vulnerabilities and unsafe configurations. | Patch status, configuration baselines, remediation records. |
| **See important activity** | Detect suspicious behaviour early enough to investigate. | Centralised logs, useful alerting, time synchronisation. |
| **Respond and recover** | Contain harm, preserve evidence, restore safely, and learn. | Tested incident plan, offline/recoverable backups, post-incident actions. |

Recent CISA guidance for APT-related activity specifically highlights prompt patching of internet-exposed systems, least privilege, MFA for internet-accessible remote services, and comprehensive historical logging as meaningful mitigations. [CISA advisory AA24-190A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-190a)

## Safe learning scenario — label the situation, then choose the safe action

**Scenario:** Priya discovers that a university web page appears to expose information it should not. She is a student, has no written testing authority, and wants to prove the issue before telling anyone.

| Question | Safe answer |
|---|---|
| Is Priya a white hat because her motive is helpful? | No. Helpful intent does not substitute for permission. |
| Is this safely “grey hat” activity? | No. The ambiguity itself is a warning: do not access further, alter anything, or attempt proof beyond what is already visible. |
| What should she do? | Record only non-sensitive, already-observed details; use the university’s published security-reporting channel or responsible contact; wait for instructions. |
| What should the university do? | Acknowledge, assess within its own authorised process, remediate, and communicate safely. |

For practical study, use only an isolated course lab or intentionally vulnerable training environment, with instructor approval. Never substitute a real university system for a lab.

## Common confusions and limits

| Misconception | Correction |
|---|---|
| “Grey hat is partly legal because the goal is good.” | Legality and harm depend on jurisdiction, conduct, consent, and facts—not a self-applied label. |
| “APT means an attack used sophisticated malware.” | APT describes a resourced, objective-driven, persistent adversary/activity; advanced actors may use ordinary techniques too. |
| “Every state-linked group is definitely an APT.” | Attribution and categorisation can be uncertain; use evidence and disclose confidence. |
| “If an APT is involved, defenders cannot win.” | Persistent adversaries raise the standard, but layered controls, visibility, practiced response, and recovery reduce risk and impact. |
| “A tool determines the hat colour.” | No. Authorisation, scope, intent, and conduct determine whether a security test is ethical. |

## Exam-ready summary

Remember **Hats = permission; APT = pursuit.** A **white hat** is an authorised, defensive tester. A **black hat** acts without authority for harmful or illicit purposes. A **grey hat** is an informal and unsafe label for activity where claimed good intent exists but valid authorisation does not. An **APT** is a capable, well-resourced, objective-driven, persistent adversary or campaign; it is not a fourth hat. Compare all terms with **P.I.C.E.**: Permission, Intent, Capability/resources, and Effort over time.

## Self-check

1. Why does good intent not make an unauthorised test ethical?
2. Define each word in “Advanced Persistent Threat.”
3. In one sentence, distinguish a black-hat actor from an APT.
4. Name the four P.I.C.E. comparison dimensions.
5. Give three defensive measures that help reduce the impact of persistent adversaries.
6. A group uses common tools but repeatedly adapts its approach to steal a specific organisation’s engineering data. Why could it still be treated as an APT?

### Answers

1. Ethical testing requires valid permission and scope; intent alone cannot authorise access or remove potential harm.
2. **Advanced:** adequate expertise/resources/adaptability; **Persistent:** sustained, repeated, adaptive pursuit; **Threat:** an adversary pursuing a harmful objective.
3. Black hat describes unauthorised harmful conduct; APT describes a capable, resourced, persistent, objective-driven threat actor or campaign.
4. Permission, Intent, Capability/resources, Effort over time.
5. Any three: asset inventory, MFA, least privilege, timely patching, centralised logging, incident-response planning, and recoverable backups.
6. “Advanced” does not require novel tools; planned, resourced, adaptive, targeted, sustained activity can meet the threat-model description.

## Related notes

- [[Unit 1 - 1.1 Introduction to Hacking]]
- [[Ethical Hacking Syllabus]]
- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]
- [[Unit 1 - 1.7.1-1.7.2 Ethical Hacking Workflow and Safe Examples]]

## Sources

- [NIST Special Publication 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — National Institute of Standards and Technology, 2008.
- [NICCS Glossary](https://niccs.cisa.gov/about-niccs/glossary) — Cybersecurity and Infrastructure Security Agency; includes NIST/CNSSI-derived APT and adversary definitions.
- [Report to the President on Big Data Analytics, Appendix C](https://www.cisa.gov/sites/default/files/publications/NSTAC%20Report%20to%20the%20President%20on%20Big%20Data%20Analytics%20%285-11-16%29-%20508%20compliant.pdf) — National Security Telecommunications Advisory Committee, 2016.
- [MITRE ATT&CK: Get Started](https://attack.mitre.org/resources/) and [Groups](https://attack.mitre.org/groups/) — MITRE.
- [ENISA Threat Landscape 2023](https://www.enisa.europa.eu/publications/enisa-threat-landscape-2023) — European Union Agency for Cybersecurity.
- [Cross-Sector Cybersecurity Performance Goals](https://www.cisa.gov/cybersecurity-performance-goals) and [Advisory AA24-190A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-190a) — Cybersecurity and Infrastructure Security Agency.

## My Notes

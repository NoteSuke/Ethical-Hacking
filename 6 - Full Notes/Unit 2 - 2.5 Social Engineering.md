# Unit 2 — 2.5 Social Engineering

> [!abstract] Main idea
> **Social engineering manipulates human decisions, trust, and process—not merely software flaws.** Defences help people pause, verify unusual requests independently, report them without blame, and rely on layered controls so one mistake does not become a breach.

## Learning goals

By the end, you should be able to:

- define social engineering and its risk to an organisation;
- recognise major technique families without learning to perform them;
- explain its process from a defender’s viewpoint;
- identify defensive tools and prevention measures; and
- respond safely to a suspected impersonation or phishing attempt.

## Authorisation and ethical boundaries

> [!danger] Never test people without written authority
> Impersonating someone, sending deceptive messages, placing bait, or attempting physical entry can cause financial loss, privacy harm, distress, and legal consequences. Do not conduct social-engineering tests against real people or organisations without explicit written authorisation, defined scope, safeguards, and an approved reporting path.

An authorised awareness exercise needs a written rules-of-engagement document, legitimate learning goal, privacy protections, time limit, clear exclusions, stop/escalation contact, and constructive debrief. It must not collect passwords, one-time codes, money, or unnecessary personal data. NIST treats planning, rules, data handling, and reporting as integral to a security assessment. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115)

## Why it matters

An **asset** is something valuable to protect, such as money, customer data, accounts, intellectual property, or a building. An **attack surface** is every point where an attacker could interact with an asset. People, help-desk processes, approval flows, email, phones, messaging apps, and physical entrances are all part of it.

**Social engineering** is manipulation intended to influence a person into an action that benefits the attacker—for example, disclosure, payment, approval, or bypassing a process. NIST describes phishing as convincing messages that trick users into opening harmful links, downloading malware, or submitting credentials; it may arrive by email, text, or social media. [NIST: Phishing](https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/phishing)

The vulnerability is not “a careless person.” A resilient organisation assumes anyone can be rushed, tired, distracted, or given persuasive false information; it designs people, processes, and controls accordingly.

## Memory model: **S.T.O.P.**

When a request creates urgency, fear, secrecy, authority, reward, or an unusual exception:

1. **S — Slow down.** Pressure is a cue to pause, not to act faster.
2. **T — Test independently.** Use a known phone number, trusted directory, separately opened official site, or established workflow—not details supplied by the request.
3. **O — Obtain help.** Ask a manager, security team, help desk, or other authorised contact.
4. **P — Preserve evidence and report.** Use the official reporting path; do not forward suspicious material broadly or investigate beyond your role.

The FBI likewise advises independently finding a company’s contact details rather than using a number contained in a suspicious message. [FBI: Spoofing and Phishing](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/spoofing-and-phishing)

## Core concepts and terminology

| Term | Meaning | Key distinction |
|---|---|---|
| **Pretext** | A fabricated story or role that makes a request appear legitimate. | A plausible story is not evidence of authority. |
| **Impersonation** | Pretending to be a trusted person, organisation, or service. | Verify identity through an independent channel. |
| **Spoofing** | Disguising an address, sender name, phone number, or URL to appear trusted. [FBI guidance](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/spoofing-and-phishing) | Spoofing creates appearance; social engineering seeks human action. |
| **Phishing** | Deceptive messages that induce unsafe action or disclosure. | Usually email/web, but possible across channels. |
| **Smishing** | Phishing delivered through SMS/text messages. | **S** = SMS. |
| **Vishing** | Phishing delivered through calls, voicemail, or VoIP. | **V** = voice. |
| **Authentication** | Verifying a claimed identity. | “Who are you?” |
| **Authorisation** | Granting permitted actions after identity verification. | “What may you do?” |

> [!tip] Memory hook
> **Identity is claimed; identity must be verified.** A logo, familiar name, or caller ID is a claim—not proof.

## 2.5.1 Social-engineering technique families

This is a recognition-and-defence table. It intentionally omits scripts, targeting steps, pretexts, and delivery instructions.

| Technique family | What a defender may observe | Safe response |
|---|---|---|
| **Phishing** | Unexpected request for a login, link click, attachment, payment, or sensitive information | Do not use the link/attachment. Verify independently and report. |
| **Spear phishing / whaling** | A message tailored to a role, project, or senior person | Treat personal detail as persuasion, not proof; verify independently. |
| **Smishing** | Text about a delivery, account, payment, or security emergency | Do not reply or use the embedded link; find the service separately. |
| **Vishing** | Caller claims to be IT, a bank, supplier, or leadership and asks for a secret, code, payment, or urgent action | End the call politely; contact the claimed organisation using a trusted number. Never disclose a one-time code. |
| **Pretexting / impersonation** | A story asks someone to bypass a normal rule or make an exception | Follow the normal approval and identity-verification process. |
| **Baiting** | Offer, device, file, or download invites unsafe use | Do not connect, open, or install unknown items; use the approved process. |
| **Quid pro quo** | Promise of help, reward, or service in return for unsafe action | Use approved support channels; do not exchange access, data, or credentials. |
| **Tailgating / piggybacking** | Someone tries to enter a restricted area using another person’s access | Do not hold secure doors open; follow the visitor process. |

> [!note] Persuasion cues
> **Urgency, authority, fear, scarcity, curiosity, helpfulness, and reciprocity** are cues to apply S.T.O.P. They are not individually proof of deception.

## 2.5.2 Process: a defensive interruption map

```d2
direction: down

request: "Unexpected request\nmessage, call, visitor, or offer"
pressure: "Pressure cue\nurgency, authority, fear, reward"
decision: "Human decision\nclick, disclose, approve, or bypass"
impact: "Potential impact\naccount, money, data, or access"

request -> pressure -> decision -> impact

verify: "Independent verification"
report: "Easy reporting path"
controls: "Technical and process controls"

pressure -> verify: "pause"
verify -> report: "suspicion"
verify -> decision: "verified request"
report -> controls: "triage and contain"
controls -> impact: "limit or prevent"
```

The diagram shows why defence must be layered: it can interrupt the event before the request reaches a person, at the person’s decision, or after a report.

1. **Request arrives:** Email, text, voice, social media, collaboration platform, or in person. Email is not the only channel. [NIST: Phishing](https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/phishing)
2. **Pressure appears:** An emergency, executive instruction, security claim, or reward encourages bypassing normal practice.
3. **Verify or act:** Verification must be *out of band*: a route the suspicious request did not supply or control.
4. **Report, triage, contain, learn:** Reporting a near miss is a success. Security staff can block related messages, review affected accounts, and improve controls.

## Safe example: detect, do not interact

**Scenario:** A student at fictional *Northstar Learning Ltd.* receives a chat message appearing to be from a finance manager. It requests an urgent purchase of digital gift cards and says, “I am in a meeting, so do not call.”

| Observation | Meaning | Safe action |
|---|---|---|
| Unusual payment method and urgency | Potential fraud signal | Pause; do not purchase anything. |
| “Do not call” instruction | Blocks independent verification | Use the company directory or standard approval workflow. |
| Familiar sender name | Can be impersonated or compromised | Verify identity outside the chat thread. |
| No purchase was made | A near miss | Report the original message with timestamp and channel. |

The learner does not reply, click, buy, forward broadly, or trace the sender. Remediation may include blocking, staff awareness, payment approval controls, and account-protection review.

## 2.5.3 Tools: prioritise defensive capability

Tools must sit inside a policy, trained process, and clear ownership. None removes the need for judgement.

| Defensive tool or control | Purpose | Limitation |
|---|---|---|
| **Email security gateway / filtering** | Reduces delivery of known malicious or suspicious messages | Some malicious messages pass; legitimate mail may be quarantined. |
| **SPF, DKIM, and DMARC** | Support email-origin checks and reduce some domain spoofing | Do not prove that mail is safe or stop look-alike domains and compromised accounts. |
| **Report-phish button / help-desk workflow** | Gives people a fast, consistent reporting path | Needs monitoring, triage, feedback, and a non-punitive culture. |
| **Phishing-resistant authentication** | Uses cryptographic binding to reduce the value of credentials entered at an impostor site | Does not stop every fraud, malware infection, or mistaken payment approval. NIST identifies WebAuthn/FIDO2 as an example. [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) |
| **Password manager** | Encourages unique credentials and may expose an unfamiliar site by not offering an expected saved credential | Not a substitute for verification or secure recovery. |
| **Awareness / authorised simulation platform** | Measures and improves recognition and reporting in a controlled programme | Must be approved, ethical, privacy-aware, and for learning—not punishment. NIST’s Phish Scale rates the human detection difficulty of training emails. [NIST TN 2276](https://doi.org/10.6028/NIST.TN.2276) |
| **Physical access controls** | Badges, reception, visitor logs, and anti-tailgating controls support identity checks | People must follow the process consistently. |

## 2.5.4 Prevention measures: build layers, not blame

| Layer | Examples | Why it helps |
|---|---|---|
| **People** | Role-relevant practice; S.T.O.P.; clear expectation to report mistakes quickly | Gives users a practical action under pressure. |
| **Process** | Callback procedures, dual payment approval, verified supplier-change workflow, visitor procedures | Makes a persuasive request insufficient by itself. |
| **Technology** | Filtering, email authentication, MFA, phishing-resistant authentication, endpoint protection, logging | Prevents or contains some errors and supports investigation. |
| **Culture** | No-blame reporting, rapid feedback, leaders who follow controls | Increases early reporting and reduces hidden incidents. |

NIST recommends employee training to spot and report phishing, email filters and authentication technologies, and MFA; it notes phishing-resistant authentication as a stronger option where appropriate. [NIST: Phishing](https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/phishing) Manual one-time-password entry is **not** phishing-resistant because an impostor can relay the code; phishing resistance requires cryptographic binding to the legitimate verifier. [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)

## If you think you interacted with an attempt

1. Stop interacting: do not send more information, approve prompts, or pay.
2. Report immediately through the official security/incident route.
3. Follow response instructions; if a password was entered, change it using a known-good route and change any reused password.
4. Preserve the original message, sender details, time, and channel; do not distribute suspicious links or attachments.
5. For financial or personal fraud, contact the institution through independently sourced details. In the United States, the FBI directs spoofing/phishing reports to IC3. [FBI: Spoofing and Phishing](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/spoofing-and-phishing)

## Strengths, limitations, and common confusions

| Misconception | Correction |
|---|---|
| “Only gullible people fall for it.” | It exploits normal trust and pressure. Design controls assuming anyone can make a mistake. |
| “Bad spelling proves it is malicious.” | It is one signal, not proof. Independently verify meaningful requests. |
| “MFA solves phishing.” | MFA reduces risk, but some methods can be relayed or socially engineered. Protect recovery flows and prefer phishing-resistant options for higher-risk use. |
| “Caller ID or sender name proves identity.” | These can be spoofed; use known contact details or an approved process. |
| “Deleting it is always enough.” | Reporting can protect others and help investigate a campaign. |
| “Awareness means testing employees.” | It also requires usable processes, reporting, feedback, and technical safeguards. |

## Exam-ready summary

**Social engineering** manipulates people into unsafe actions or control bypasses. Common forms are phishing, smishing, vishing, pretexting, baiting, quid pro quo, and tailgating. Remember **S.T.O.P.: Slow down, Test independently, Obtain help, Preserve evidence and report.** Prevention requires layers: awareness, independent verification, approval workflows, email protections, strong authentication, physical controls, and a no-blame reporting culture. Real-world social-engineering testing requires explicit written permission and safeguards.

## Self-check

1. Define social engineering and give two assets it can endanger.
2. Expand S.T.O.P. Why must testing be independent?
3. Distinguish phishing, smishing, and vishing.
4. Why is a familiar sender name not enough to verify identity?
5. Give one people, one process, and one technology payment-fraud control.
6. What makes an awareness simulation ethical and authorised?
7. Why is a manual one-time code not necessarily phishing-resistant?

### Answers

1. Manipulation intended to influence an unsafe action or disclosure; it can endanger accounts, money, data, systems, and facilities.
2. Slow down, Test independently, Obtain help, Preserve evidence and report. Independent testing stops a suspicious request from validating its own story.
3. Phishing commonly uses email/web; smishing uses SMS/text; vishing uses voice calls, voicemail, or VoIP.
4. Names, numbers, and branding can be spoofed, and legitimate accounts can be compromised.
5. People: S.T.O.P. training; process: dual approval/callback; technology: email filtering or phishing-resistant authentication.
6. Written authority, clear scope/exclusions, privacy safeguards, learning goal, safe data handling, stop path, and constructive debrief—never credential collection or shame.
7. A code entered into an impostor site can be relayed to the real service; it is not bound to the genuine verifier.

## Related notes

- [[Ethical Hacking Syllabus]]
- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]
- [[Unit 2 - 2.1 OSINT Techniques]]
- [[Unit 2 - 2.2 Reconnaissance]]

## Sources

- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — National Institute of Standards and Technology, 2008.
- [Phishing](https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/phishing) — National Institute of Standards and Technology, updated August 2025.
- [NIST SP 800-63B: Digital Identity Guidelines—Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, accessed August 2026.
- [NIST Phish Scale User Guide (NIST TN 2276)](https://doi.org/10.6028/NIST.TN.2276) — National Institute of Standards and Technology, 2023.
- [Spoofing and Phishing](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/spoofing-and-phishing) — Federal Bureau of Investigation, accessed August 2026.

## My Notes

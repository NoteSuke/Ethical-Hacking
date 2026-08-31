# Unit 2 — 2.7 Footprinting & Reconnaissance: Full Summary

> [!abstract] Main idea
> **Unit 2 turns uncertainty into a small, evidence-based picture of an organisation’s exposure.** Observe carefully, verify before believing, directly interact only with explicit authorisation, and use confirmed findings to reduce risk.

## The unit in one sentence

**Find what may exist → organise clues → verify ownership and meaning → assess approved assets safely → report, remediate, and recheck.**

## Authorisation comes first

> [!danger] Scope before tools
> Never scan, probe, contact, impersonate, or test systems or people without explicit written permission. Public information is not permission to access, correlate, publish, or act beyond a lawful, authorised purpose.

The rules of engagement define targets, timeframe, permitted methods, exclusions, data handling, stop conditions, and escalation contacts. NIST treats planning, testing, analysis, and mitigation as one security-assessment process. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115)

## Memory map: **O-R-D-W-S-V**

**Observe → Reason → DNS → WHOIS/RDAP → Social-engineering defence → Vulnerability scanning**.

```d2
direction: right

osint: "1. OSINT\npublic evidence"
recon: "2. Reconnaissance\nquestion, scope, confidence"
dns: "3. DNS\nname → record → answer"
rdap: "4. WHOIS / RDAP\nregistration context"
social: "5. Social engineering\nverify human requests"
scan: "6. Vulnerability scanning\nauthorised identification"
report: "Report, remediate, recheck"

osint -> recon -> dns -> rdap -> social -> scan -> report
report -> osint: "inventory improves"
```

This is a learning order, not an automatic attack path. At every stage, check scope before proceeding.

## 2.1 OSINT — Observe public evidence

**Open-source intelligence (OSINT)** is the collection and analysis of publicly available information for an intended audience. It helps defenders discover candidate domains, brands, services, documents, and exposures that require owner review.

Use **P-C-A-V-R**:

| Stage | Meaning | Exam point |
|---|---|---|
| **Plan** | Ask one scoped, answerable question. | “Find everything” is not an objective. |
| **Collect** | Gather minimum necessary evidence and record source/date. | Preserve provenance. |
| **Analyse** | Group and correlate observations. | Observation ≠ conclusion. |
| **Validate** | Check ownership, currency, relevance, and confidence. | Tool output is a lead, not proof. |
| **Report** | Give the owner an evidence-backed action. | State confidence and remediation. |

**Do not confuse:** OSINT means public-source intelligence; it does not mean open-source software. [NIST OSINT definition](https://www.nist.gov/document/fissea-winter-forum-slide-deck20240214508compliantpdf)

## 2.2 Reconnaissance — Reason before you touch

**Reconnaissance** is purposeful information gathering for an authorised assessment. Its output is a verified, scoped understanding of assets and exposure—not a pile of raw data.

| Passive reconnaissance | Active reconnaissance |
|---|---|
| Consults public or third-party information without directly contacting the target. | Sends a query, request, probe, or traffic to the target. |
| Example: public web or certificate record review. | Example: DNS query, web request, or scan. |
| Still needs lawful purpose, privacy care, and scope. | Requires explicit permission and strict scope. |

**Memory line:** *Passive observes; active touches.* A tool may include both behaviours, so check the individual feature—not only the tool name.

## 2.3 DNS interrogation — Name → type → answer → verify

The **Domain Name System (DNS)** translates readable names into routing and service-related data. It supports configuration checks and authorised asset inventory, but an answer never proves ownership, current exposure, or vulnerability by itself.

| Record | Meaning | Memory cue |
|---|---|---|
| **A / AAAA** | IPv4 / IPv6 address | **Address** |
| **CNAME** | Alias to another name | **Alias** |
| **NS** | Authoritative name server | **Authority** |
| **MX** | Mail exchanger | **Mail** |
| **TXT** | Text-based policy/verification data | **Policy** |
| **PTR** | Reverse address-to-name mapping | **Point back** |

`nslookup` is useful for quick, interactive checks; `dig` usually exposes more detail and suits structured inspection. In an approved lab, record the queried name, record type, resolver, timestamp, response, and interpretation. DNS is specified in [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) and [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035).

## 2.4 WHOIS and RDAP — Registration context, not identity proof

Registration lookups can show registrar information, registration events, authoritative servers, abuse contacts, and IP/ASN allocation context. Results can be redacted, privacy-protected, stale, absent, or unrelated to current operational control.

| WHOIS | RDAP |
|---|---|
| Older text-based lookup protocol with varying output. | Modern, structured, HTTP-based registration-data protocol. |
| May still appear as a fallback. | Supports internationalisation and differentiated access; designed as WHOIS’s replacement. |

ICANN’s lookup service uses RDAP for current registration data and may use WHOIS only as a fallback where RDAP is unavailable. [ICANN Lookup](https://lookup.icann.org/en/lookup)

## 2.5 Social engineering — Verify the human request

**Social engineering** manipulates people into unsafe actions or control bypasses. It exploits normal trust, workload, urgency, and process gaps; it is not simply a “careless user” problem.

| Family | Pattern | Safe response |
|---|---|---|
| Phishing | Deceptive email/web message | Do not click or disclose; verify independently and report. |
| Smishing | SMS/text phishing | Use a separately found official route. |
| Vishing | Voice/phone phishing | End the call; use a trusted callback number. |
| Pretexting / impersonation | Plausible story or authority claim | Follow normal identity and approval checks. |
| Baiting, quid pro quo, tailgating | Offer, exchange, or physical-access pressure | Do not bypass controls; use approved processes. |

Use **S.T.O.P.**: **Slow down, Test independently, Obtain help, Preserve evidence and report.** NIST calls for phishing recognition/reporting training, and the FBI advises independently finding contact details rather than trusting those in a suspicious message. [NIST: Phishing](https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/phishing), [FBI: Spoofing and Phishing](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/spoofing-and-phishing)

## 2.6 Vulnerability scanning — Find possible weaknesses, then validate

A **vulnerability** is a weakness that a threat could exploit. **Vulnerability scanning** uses an approved method to identify *potential* weaknesses such as missing updates, insecure configuration, or exposed versions. It does not prove exploitation, business impact, or ownership.

| Step | Defensive purpose |
|---|---|
| **Plan and scope** | Confirm permission, assets, schedule, limits, contacts, and exclusions. |
| **Scan** | Use an approved scanner only against approved assets. |
| **Validate** | Remove duplicates and false positives; verify ownership and relevance without unsafe exploitation. |
| **Prioritise** | Consider exposure, asset value, exploitability, impact, and remediation—not only a severity number. |
| **Remediate** | Patch, reconfigure, isolate, retire, or formally accept risk. |
| **Re-scan and report** | Verify the fix and retain an auditable record. |

| Vulnerability scanning | Penetration testing |
|---|---|
| Finds potential weaknesses at scale. | Safely validates selected weaknesses and impact under tighter rules. |
| Can have false positives and false negatives. | Does not replace continuous scanning and can miss issues. |
| Requires authorisation. | Requires explicit, tighter authorisation. |

CISA emphasises complete inventory of internet-accessible assets for effective remediation; NIST requires vulnerability monitoring, updated scan content, and remediation within defined response times. [CISA guidance](https://www.cisa.gov/sites/default/files/publications/CISAInsights-Cyber-RemediateVulnerabilitiesforInternetAccessibleSystems_S508C.pdf), [NIST SP 800-171r3](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/800-171r3/NIST.SP.800-171r3.html)

## Safe end-to-end scenario

**Northstar Learning Ltd.** authorises an external-exposure review of a fictional lab.

1. Build a *candidate* domain list using supplied public-style OSINT material.
2. Record source, date, and confidence; compare each candidate with the owner inventory.
3. Interpret approved DNS records as configuration evidence.
4. Consult RDAP for registration context without claiming it proves ownership.
5. Report an impersonation-style finance message via the official route; do not reply or interact.
6. Only after explicit approval, scan the fictional lab assets.
7. Validate, fix, and recheck the confirmed issue.

The output is not “many facts.” It is an accurate inventory, reduced exposure, protected people, and verified remediation.

## The six distinctions most worth memorising

| Do not confuse | With | Difference |
|---|---|---|
| OSINT | reconnaissance | OSINT is public-source collection/analysis; reconnaissance is the wider information-gathering activity. |
| Passive reconnaissance | active reconnaissance | Passive observes; active directly interacts with target infrastructure. |
| DNS data | proof of ownership/vulnerability | DNS is evidence needing context and validation. |
| WHOIS/RDAP | a full identity record | Registration data may be redacted, historical, or limited. |
| Scanner finding | confirmed compromise | Scan results are possible weaknesses requiring validation. |
| Authentication | authorisation | Authentication answers “who?”; authorisation answers “what may they do?” |

## Exam-ready 60-second answer

Unit 2 covers **footprinting and reconnaissance**: authorised collection, analysis, and validation of information about assets and exposure. OSINT uses public sources; reconnaissance can be passive or active, and active methods need explicit permission. DNS interrogation interprets records such as A, AAAA, CNAME, NS, MX, TXT, and PTR. WHOIS and its modern successor RDAP offer limited registration context, not proof of ownership. Social engineering targets trust, so use S.T.O.P.: Slow down, Test independently, Obtain help, Preserve evidence and report. Vulnerability scanning finds potential weaknesses on approved assets; findings must be validated, prioritised, remediated, and rechecked. **Evidence before conclusion, scope before action, remediation after validation.**

## Self-check

1. Expand O-R-D-W-S-V.
2. Why is a DNS or certificate record not proof of current asset ownership?
3. State two differences between WHOIS and RDAP.
4. What distinguishes a scanner finding from a confirmed issue?
5. What does S.T.O.P. stand for?
6. Give one passive and one active reconnaissance example.

### Answers

1. Observe (OSINT), Reason (reconnaissance), DNS, WHOIS/RDAP, Social-engineering defence, Vulnerability scanning.
2. It may be old, shared, misattributed, out of scope, or no longer operational; validate with independent evidence and the owner.
3. WHOIS is older, text-based, and variable; RDAP is newer, structured, HTTP-based, and supports differentiated access.
4. A finding is an indicator of a possible weakness; it needs validation for accuracy, ownership, relevance, risk, and appropriate remediation.
5. Slow down, Test independently, Obtain help, Preserve evidence and report.
6. Passive: review a public certificate record. Active: send a DNS query; active work requires explicit permission.

## Related notes

- [[Unit 2 - 2.1 OSINT Techniques]]
- [[Unit 2 - 2.2 Reconnaissance]]
- [[Unit 2 - 2.3 DNS Interrogation]]
- [[Unit 2 - 2.4 WHOIS Lookup]]
- [[Unit 2 - 2.5 Social Engineering]]

## Sources

- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — National Institute of Standards and Technology, 2008.
- [NIST OSINT definition](https://www.nist.gov/document/fissea-winter-forum-slide-deck20240214508compliantpdf) and [Phishing guidance](https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/phishing) — National Institute of Standards and Technology, accessed August 2026.
- [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) and [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035) — IETF DNS standards.
- [ICANN Lookup](https://lookup.icann.org/en/lookup) — ICANN, accessed August 2026.
- [Spoofing and Phishing](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/spoofing-and-phishing) — Federal Bureau of Investigation, accessed August 2026.
- [Remediate Vulnerabilities for Internet-Accessible Systems](https://www.cisa.gov/sites/default/files/publications/CISAInsights-Cyber-RemediateVulnerabilitiesforInternetAccessibleSystems_S508C.pdf) — CISA.
- [NIST SP 800-171r3](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/800-171r3/NIST.SP.800-171r3.html) — National Institute of Standards and Technology, 2024.

## My Notes

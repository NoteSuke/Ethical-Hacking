# Unit 2 — 2.1 OSINT (Open-Source Intelligence) Techniques

> [!abstract] Main idea
> **OSINT turns publicly available information into evidence for a defined security question.** It helps an organisation understand what it has exposed, what an attacker could learn without touching its systems, and where to reduce risk. Collection is only the beginning: the value comes from validating, recording, and acting on the findings.

## Learning goals

By the end of this note, you should be able to:

- define OSINT and distinguish it from *open-source software*;
- explain the OSINT cycle from a security question to a defensible finding;
- classify common OSINT sources and the information they may reveal;
- distinguish passive OSINT from active reconnaissance;
- choose popular OSINT tools by their purpose rather than memorising names; and
- describe how defenders reduce unnecessary public exposure.

## Authorisation, privacy, and ethical boundary

> [!danger] Public does not mean consequence-free
> Do not collect, correlate, publish, or use personal or organisational information except for a lawful, legitimate, authorised purpose. Never use OSINT to target, impersonate, harass, dox, stalk, or gain unauthorised access. Testing systems without explicit permission is unlawful and unethical.

In an authorised security assessment, the rules of engagement should state the organisation, approved questions, allowed sources and tools, data-handling rules, time window, escalation path, and reporting audience. NIST’s testing guidance treats planning, rules, data handling, and reporting as core parts of a security assessment—not paperwork to skip. [NIST SP 800-115](https://doi.org/10.6028/NIST.SP.800-115)

**OSINT is not a licence to act.** A record visible on a website, a certificate log, or a search index can be stale, incorrect, sensitive, or governed by terms and privacy law. Collect the minimum necessary, protect it, and do not pursue a lead beyond your authorised scope.

## Why OSINT matters

Before an attack or a security assessment touches a target, publicly reachable information can reveal names, brands, domains, cloud services, old documents, job roles, suppliers, and technical clues. This creates an **attack surface**: the set of possible points at which an adversary could interact with an asset.

For defenders, OSINT is a mirror. It can help answer questions such as:

- “Which public domains and services appear to belong to us?”
- “Are staff publishing information that makes impersonation easier?”
- “Do public documents expose unnecessary metadata or internal details?”
- “Does our public inventory match the assets we believe we own?”

The aim is **risk reduction**, not collecting the most data. A **finding** is a supported observation that matters to a decision; an **indicator** is an observable item that can help identify, assess, or investigate an event. Raw search results become useful only after context and validation.

## Core concepts

| Term | Meaning | Memory cue |
|---|---|---|
| **Open-source intelligence (OSINT)** | Collection and analysis of publicly available information for an intended audience. [NIST FISSEA presentation](https://www.nist.gov/document/fissea-winter-forum-slide-deck20240214508compliantpdf) | **Open + analysed + useful** |
| **Source** | Where information came from: for example, a public website, registry, news report, or certificate-transparency log. | “Where did it say that?” |
| **Provenance** | Record of an item’s origin and how it was obtained, handled, and transformed. | “Can I trace it back?” |
| **Correlation** | Connecting separate items that may refer to the same entity or event. | “Do these clues fit?” |
| **Validation** | Checking whether a claim is current, accurate, relevant, and in scope. | “Is it true enough to act on?” |
| **Passive reconnaissance** | Gathering information without directly interacting with the target’s systems. | **Observe** |
| **Active reconnaissance** | Sending queries or traffic to a target or otherwise directly interacting with it. | **Touch** |

> [!warning] OSINT ≠ open-source software
> In **OSINT**, *open source* means information publicly obtainable from sources. In **open-source software**, it means software whose source code is available under a licence. The two ideas can overlap but are not the same.

## The OSINT cycle — remember **P-C-A-V-R**

**P-C-A-V-R** means **Plan → Collect → Analyse → Validate → Report**. It prevents the common mistake of treating a tool’s output as fact.

```d2
direction: down

plan: "1. Plan\nQuestion, scope, privacy limits"
collect: "2. Collect\nMinimum necessary public evidence"
analyse: "3. Analyse\nOrganise and correlate"
validate: "4. Validate\nCross-check, date, confidence"
report: "5. Report\nFinding, risk, owner, action"

plan -> collect -> analyse -> validate -> report
validate -> collect: "gap or contradiction"
report -> plan: "next decision question"
```

### 1. Plan: ask one answerable question

Start with an approved question and a boundary. For example: **“Which public web domains belong to the fictional company `Northstar Learning Ltd.`?”** Define what counts as evidence, which sources are allowed, who may see the results, and when to stop. A vague objective such as “find everything” encourages needless collection and weak conclusions.

### 2. Collect: gather minimally and preserve context

Collect only what answers the question. Record the source URL, retrieval date/time, search or filter used, and any access limitation. Keep the original evidence safely; do not paste personal data into a broad report merely because a tool found it.

### 3. Analyse: turn items into relationships

Normalise equivalent names, group related domains or documents, and distinguish an **observation** from an **inference**.

- Observation: “A public certificate record contains `portal.northstar.example`.”
- Inference: “The hostname may be an organisation-owned portal.”
- Required validation: check ownership with an approved source and confirm with the asset owner before treating it as in-scope.

### 4. Validate: use independent evidence and confidence

Cross-check important claims with more than one credible source where practical. Ask: Is the information current? Is it authoritative? Could it be copied, spoofed, historical, or about another entity with the same name? A source’s presence in a tool is not proof of ownership, vulnerability, or compromise.

A simple confidence statement makes reasoning visible:

| Confidence | Meaning | Appropriate wording |
|---|---|---|
| **High** | Multiple reliable, consistent sources directly support the finding. | “Confirmed by …” |
| **Medium** | Evidence is plausible but incomplete or partly indirect. | “Likely; verify with owner.” |
| **Low** | A single, old, conflicting, or weak source supports it. | “Unverified lead; do not act on it yet.” |

### 5. Report: give an owner an action

A useful report separates facts from interpretation and includes the evidence, date, confidence, affected asset, likely impact, recommended owner, and remediation. NIST guidance on cyber-threat information sharing highlights the value of information that helps organisations identify, assess, monitor, and respond to threats. [NIST SP 800-150](https://doi.org/10.6028/NIST.SP.800-150)

## Common OSINT source families

| Source family | Examples of lawful, public material | Defensive value | Main limitation / risk |
|---|---|---|---|
| **Organisation-controlled web presence** | Official sites, press releases, public contact pages, careers pages | Finds stated brands, services, contacts, and security-reporting channels | Marketing content may be incomplete or outdated. |
| **Search and web archives** | Search-engine results, cached/historical pages where authorised | Reveals publicly indexed pages and changes over time | Indexes can be stale; absence from results does not mean absence online. |
| **Domain and certificate information** | Registration data where available, public certificate-transparency records | Helps build a candidate domain/hostname inventory | A certificate name is not proof of current ownership or exposure. |
| **Public code and documents** | Public repositories, published PDFs, public documents | Identifies accidental exposure patterns and document metadata to remediate | Do not access private repositories or re-share secrets/personal data. |
| **News, advisories, and threat reports** | Vendor advisories, CISA alerts, reputable reporting | Adds business and threat context | Attribution and early reporting can be uncertain. |
| **Public internet-measurement datasets** | Third-party observations of publicly reachable services | Supports external-attack-surface review | Data may be historical; querying a provider is not a substitute for owner validation. |

## Passive versus active: the boundary that prevents mistakes

| Question | Passive OSINT | Active reconnaissance |
|---|---|---|
| Does the activity directly contact the target? | Normally no; it consults third-party or public records. | Yes; it sends a request, query, probe, or traffic to the target. |
| Can the target observe it? | Often not directly, though a provider or platform may log the research. | Often yes, through logs, monitoring, or rate limits. |
| Examples | Reading an official site, reviewing a public report, consulting a certificate-transparency record | DNS interrogation, service probing, web requests, scanning |
| Permission needed | Still follow law, source terms, privacy rules, and assessment scope. | Explicit permission and strict scope are essential. |

The boundary is not always absolute. A tool can combine passive sources with optional active actions. For example, theHarvester labels its public-source collection as passive but identifies DNS resolution and reverse lookup as separate activities; its documentation requires explicit selection for these higher-activity actions. [theHarvester documentation](https://github.com/laramies/theHarvester)

## 2.1.1 Popular OSINT tools — choose by job, not hype

Tools accelerate collection and correlation; they do **not** establish truth or grant permission. Availability, pricing, APIs, source coverage, terms, and output change over time, so verify the tool’s current documentation before relying on it.

| Tool / service | Primary use | Typical output | Important boundary |
|---|---|---|---|
| **Search engines and public web archives** | Find public pages, documents, statements, and historical context | URLs, documents, snippets, dates | Use normal public access; do not try to bypass access controls or index restricted content. |
| **Certificate Transparency (CT) logs** | Discover candidate hostnames recorded in public TLS certificate logs | Certificate names, issuer, time information | Treat names as leads; validate current ownership and scope. [Certificate Transparency](https://certificate.transparency.dev/) |
| **Maltego** | Map entities and relationships through data-source integrations (“Transforms”) | Relationship graph, source-linked entities | Review each Transform’s data provider, terms, and activity before running it. Maltego documents OSINT use cases including DNS, search, social sources, infrastructure mapping, and document metadata. [Maltego Transforms](https://docs.maltego.com/en/support/solutions/articles/15000041468-introduction-to-maltego-standard-transforms) |
| **theHarvester** | Aggregate public sources for an authorised organisation/domain review | Candidate hostnames, emails, IPs, URLs, ASNs, and source provenance | Start with passive sources only; some options directly interact with targets and need separate approval. [theHarvester](https://github.com/laramies/theHarvester) |
| **Shodan / Censys-style internet-measurement search** | Search provider-collected observations of internet-facing infrastructure | Service banners, certificates, ports, historical observations | Provider data can be delayed or misattributed; do not treat it as permission to connect to a host. |
| **VirusTotal** | Enrich suspicious files, URLs, domains, or indicators using multiple security data sources | Reputation/analysis context, relationships | Never upload confidential files or secrets to a third-party service without authorisation; submissions may be shared under the service’s rules. [VirusTotal documentation](https://docs.virustotal.com/) |

> [!tip] Exam line
> **A tool discovers leads; an analyst validates evidence; the asset owner confirms responsibility.**

## Safe lab scenario — external exposure review without touching a real target

**Scenario:** Your instructor gives your team a fictional organisation, `Northstar Learning Ltd.`, a written scope, and a sandbox packet containing public-style webpages, mock certificate records, a mock news article, and a mock asset inventory. No real domain is to be queried.

| Stage | Safe action | Evidence to produce | Defensive outcome |
|---|---|---|---|
| Plan | Define the question: “Which candidate hostnames need owner review?” | Scope statement and data-handling notes | Keeps the work narrow and lawful. |
| Collect | Review only the provided packet; make a source log. | Source, date, item, and retrieval method | Preserves provenance. |
| Analyse | Group matching candidate names and flag duplicates. | Candidate asset table | Makes public exposure visible. |
| Validate | Compare candidates against the supplied mock inventory. | Confirmed / unconfirmed status and confidence | Avoids claiming ownership from one clue. |
| Report | Recommend that the fictional owner remove obsolete public records and maintain an external asset inventory. | Short finding with evidence and owner | Turns OSINT into remediation. |

**Expected result:** Some candidate names will not match the mock inventory. That is not a vulnerability by itself; it is a prompt for the owner to validate ownership, remove stale exposure, or document an approved exception.

## Detection, prevention, and remediation

Organisations cannot—and should not try to—erase all public information. The goal is to publish deliberately and reduce material that creates avoidable risk.

- Maintain an accurate **external asset inventory**: domains, subdomains, public IP ranges, cloud accounts, brands, and owners.
- Make security reporting easy: publish a monitored `security.txt` contact or an equivalent clear disclosure route. RFC 9116 defines the `/.well-known/security.txt` location and fields for a website’s security contact information. [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116.html)
- Review public documents before release; minimise embedded author names, internal paths, software versions, and unnecessary metadata.
- Train staff to recognise impersonation and to limit unnecessary disclosure of roles, systems, schedules, and internal identifiers.
- Protect public-facing services with secure configuration, timely patching, MFA where appropriate, logging, and a tested incident-response process. Public knowledge of a service is not automatically a problem; an unmanaged or weakly protected service is.
- Treat OSINT findings as sensitive assessment data: limit access, retain only as long as needed, and remove secrets from reports and tickets.

## Common confusions, false positives, and limits

| Mistake | Why it fails | Better practice |
|---|---|---|
| “A public result proves the asset belongs to the organisation.” | Shared hosting, old certificates, subsidiaries, and name collisions create false associations. | Confirm with independent evidence and the owner. |
| “A service-search result proves the host is currently vulnerable.” | Observations may be old, incomplete, or not tied to a confirmed asset. | Verify ownership and current state only within authorised processes. |
| “Passive means anonymous and risk-free.” | Platforms log activity; collection can still affect privacy and breach terms or law. | Use a lawful purpose, minimum collection, and protected evidence. |
| “More tools produce better intelligence.” | They can duplicate errors, expand scope, and create unmanageable data. | Begin with a question and stop when evidence supports a decision. |
| “No OSINT results means no exposure.” | Sources have gaps and indexes change. | Treat absence as limited evidence, not proof. |

## Exam-ready summary

**OSINT** is the collection and analysis of publicly available information to answer a defined question. In cybersecurity, it supports authorised footprinting, threat intelligence, incident response, and external-attack-surface management. The reliable workflow is **P-C-A-V-R: Plan, Collect, Analyse, Validate, Report**. Passive OSINT observes public or third-party information; active reconnaissance directly interacts with the target and requires explicit permission. Popular tools include search engines, certificate-transparency logs, Maltego, theHarvester, internet-measurement search services, and VirusTotal, but tool output is only a lead. Validate it, preserve provenance, protect privacy, and turn confirmed findings into remediation.

## Self-check

1. Define OSINT in one sentence. Why is it more than “searching the web”?
2. Expand P-C-A-V-R and state why the validation stage matters.
3. Give two differences between passive OSINT and active reconnaissance.
4. A certificate-transparency record lists `old-api.example.org`. What can you conclude, and what can you not conclude?
5. Match each purpose to a tool category: (a) mapping relationships, (b) discovering public certificate names, (c) enriching a suspicious file, (d) aggregating public domain-related sources.
6. Name three defensive actions an organisation can take after an OSINT review.

### Answers

1. OSINT is collecting and analysing publicly available information for an intended audience. It also requires a question, context, validation, and a decision-oriented result.
2. **Plan, Collect, Analyse, Validate, Report.** Validation prevents stale, false, out-of-scope, or misattributed data from becoming a finding.
3. Passive OSINT normally does not directly contact the target and consults public/third-party information; active reconnaissance sends traffic or queries to the target and needs explicit permission.
4. You can conclude that the name appeared in a public certificate record. You cannot conclude that it is current, in scope, owned by that organisation, reachable, or vulnerable.
5. (a) Maltego; (b) CT logs; (c) VirusTotal; (d) theHarvester.
6. Any three: maintain an external asset inventory, remove obsolete public exposure, minimise document metadata, publish a security-reporting contact, train staff against impersonation, securely configure and patch public services, or protect assessment data.

## Related notes

- [[Ethical Hacking Syllabus]]
- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]
- [[Unit 1 - 1.5 Core Terminologies]]

## Sources

- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — National Institute of Standards and Technology, 2008.
- [NIST SP 800-150: Guide to Cyber Threat Information Sharing](https://doi.org/10.6028/NIST.SP.800-150) — National Institute of Standards and Technology, 2016.
- [Open-Source Intelligence definition (FISSEA presentation)](https://www.nist.gov/document/fissea-winter-forum-slide-deck20240214508compliantpdf) — National Institute of Standards and Technology, accessed August 2026.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency project documentation, accessed August 2026.
- [Introduction to Maltego Standard Transforms](https://docs.maltego.com/en/support/solutions/articles/15000041468-introduction-to-maltego-standard-transforms) — Maltego Knowledge Base, updated January 2026.
- [theHarvester](https://github.com/laramies/theHarvester) — laramies project documentation, accessed August 2026.
- [VirusTotal Documentation](https://docs.virustotal.com/) — VirusTotal, accessed August 2026.
- [RFC 9116: A File Format to Aid in Security Vulnerability Disclosure](https://www.rfc-editor.org/rfc/rfc9116.html) — IETF, 2022.

## My Notes

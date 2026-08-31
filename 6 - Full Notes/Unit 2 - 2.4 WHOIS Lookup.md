# Unit 2 — 2.4 WHOIS Lookup

> [!abstract] Main idea
> A **WHOIS lookup** asks a registration directory for publicly available information about an Internet resource, such as a domain name, IP address, or Autonomous System Number (ASN). It supports attribution and incident triage, but it is not proof of ownership, compromise, or intent. Use it only for a lawful, authorised purpose and handle any returned personal data carefully.

## Learning goals

By the end of this note, you should be able to:

- define WHOIS and distinguish the legacy WHOIS protocol from registration data;
- explain the basic query-and-referral process;
- run and interpret a safe command-line lookup using a reserved example domain;
- identify common fields and their limits; and
- explain why **RDAP** is now preferred for generic top-level domain (gTLD) registration data.

## Authorisation and ethical boundaries

Publicly accessible does **not** mean unrestricted or consequence-free. Query only for a legitimate, lawful purpose, follow the directory’s terms and rate limits, and do not use returned contact data for harassment, spam, doxxing, or social engineering. Testing systems, accounts, applications, networks, or people without the owner’s explicit permission is unlawful and unethical.

For an authorised security assessment, WHOIS/RDAP is a **reconnaissance lead**, not permission to contact, scan, or test the listed organisation. Record only the minimum evidence needed for the approved task; redact personal data in screenshots and reports.

## Why it matters

Registration data can help a defender answer early triage questions:

- Which registrar or registry is responsible for a domain?
- What authoritative name servers are advertised?
- Is there an abuse-reporting contact or a registration status that should be considered during an investigation?
- Which Regional Internet Registry (RIR) manages allocation information for an IP address or ASN?

This can improve incident reporting, asset inventory, and phishing analysis. It cannot identify the person operating a website with certainty: privacy redaction, resellers, proxies, stale data, compromised domains, shared hosting, and delegated administration can all break that inference.

**Memory hook:** *WHOIS tells you about the registration record, not the actor behind the keyboard.*

## Core concepts and terminology

- **Registration data:** information held by a domain-name registry, registrar, or number-resource registry about an Internet identifier. Public responses can be incomplete because of policy, privacy, and access controls.
- **WHOIS:** a legacy, TCP-based, query/response protocol. RFC 3912 specifies that a WHOIS server listens on TCP port 43 and returns human-readable text; the protocol itself has no standard authentication, confidentiality, or integrity mechanisms ([RFC 3912](https://www.rfc-editor.org/info/rfc3912/)).
- **Registry:** the organisation operating the authoritative database for a top-level domain (TLD) or number-resource space.
- **Registrar:** the company through which a registrant registers a domain name. A registrar is not necessarily the registry.
- **Registrant:** the party recorded as the holder of a domain registration. It may be an organisation, an individual, a privacy/proxy service, or a reseller—not necessarily the operator of the service using the domain.
- **TLD / gTLD / ccTLD:** a **top-level domain** is the final label in a domain name (for example, `.com`). A **generic TLD** includes `.com`; a **country-code TLD** (ccTLD) includes `.in` or `.uk`. Policies and output vary by registry.
- **RIR:** a **Regional Internet Registry**, which manages allocation/registration information for IP address space and ASNs in its region.
- **ASN:** an **Autonomous System Number**, an identifier for a network that has a routing policy on the Internet.
- **RDAP:** the **Registration Data Access Protocol**, a newer protocol for registration data. It provides structured JSON responses ([RFC 9083](https://www.rfc-editor.org/info/rfc9083/)).

## How a legacy WHOIS lookup works

The protocol is deliberately simple: a client sends a text query over TCP port 43 and receives text in reply. The first server may return a **referral**—the address of a more specific registry or registrar WHOIS server—so the client can continue the lookup. Output is not globally standardised, so field names, completeness, and referral behaviour differ between operators.

```d2
direction: down
analyst: "Authorised analyst" {shape: person}
client: "WHOIS client\ntext query" {shape: rectangle}
directory: "Registry / WHOIS server\nTCP port 43" {shape: cylinder}
referral: "Specific registry or registrar\n(optional referral)" {shape: cylinder}
record: "Human-readable\nregistration response" {shape: document}
analyst -> client: "approved identifier"
client -> directory: "query"
directory -> referral: "referral, if needed"
directory -> record: "response"
referral -> record: "more specific response"
record -> analyst: "interpret cautiously"
```

> [!warning] No built-in trust guarantee
> Legacy WHOIS text is useful context, but RFC 3912 documents its lack of modern security features. Treat the response as an operational lead, cross-check it with authoritative sources, and never treat it as cryptographic proof of identity or domain control.

## 2.4.1 WHOIS lookup command: safe examples

On many Linux distributions, the command is `whois <identifier>`. The exact options and automatic referrals depend on the installed client and the directory queried; consult `man whois` on your own system for its supported syntax ([Debian `whois(1)` manual](https://manpages.debian.org/bookworm/whois/whois.1.en.html)).

Use documentation-reserved examples in class notes. IANA maintains `example.com`, `example.org`, and related names specifically for illustrative use; they are not available for registration ([IANA: Example Domains](https://www.iana.org/help/example-domains)).

```bash
# Domain-registration example; safe, reserved documentation domain
whois example.com

# IP-registration example; documentation-only IPv4 block (RFC 5737)
whois 192.0.2.0

# Inspect locally installed options before using a client
whois --help
```

The commands send queries to external directory services. In a course lab, do not automate bulk lookups, bypass rate limits, or query personal identifiers. When examining a real organisation during an authorised engagement, the Rules of Engagement must explicitly permit the work.

### What to expect in domain output

The following is an **illustrative field map**, not a copy of a live response. Actual labels and availability vary, and a missing field does not imply that no record exists.

| Field or concept | What it may tell you | What it does **not** prove |
|---|---|---|
| `Domain Name` | The queried registered domain | That the domain hosts malicious or legitimate content |
| `Registrar` / `Registrar IANA ID` | Which accredited registrar manages the registration | Who operates the website or owns the IP address behind it |
| `Registry Domain ID` | A registry-side identifier for the domain | A universal identifier across all TLDs |
| `Creation Date`, `Updated Date`, `Expiry Date` | Registration lifecycle timestamps | When a website, campaign, or attacker activity began |
| `Domain Status` | Registry/registrar status values (for example, transfer or update restrictions) | That the domain is secure or unavailable to attackers |
| `Name Server` | Authoritative DNS servers listed for the domain | Every host, IP address, service, or cloud provider used by it |
| `Registrant`, `Admin`, `Tech`, or privacy service | Contact information when policy permits disclosure | The real-world identity or intent of an operator |
| `Abuse Contact` | A possible channel for reporting registrar-related abuse | An emergency incident-response team or a promise of action |
| `WHOIS Server` / referral | A server that may hold more specific legacy data | That all directories will follow it consistently |

### What to expect in IP/ASN output

For an IP address or ASN, the relevant number-resource registry may show an allocation range, organisation/maintainer information, country or region metadata, registration status, and abuse contact. IANA’s WHOIS service accepts domain names, IP addresses, and ASNs, and provides a gateway to its port-43 service ([IANA WHOIS Service](https://www.iana.org/whois)).

Do not confuse an IP-allocation record with a specific server’s owner. A cloud provider, Internet service provider, university, or enterprise may hold an address block while many customers use individual addresses within it.

## 2.4.2 Examples of output information: interpretation exercise

**Fictional scenario:** An employee reports a suspicious message linking to `login-example.invalid`. Your organisation’s incident procedure authorises a limited, passive registration-data review. The `.invalid` TLD is reserved for special use, so this fictional name cannot be a real Internet target ([RFC 6761](https://www.rfc-editor.org/info/rfc6761/)).

| Observation | Defensible interpretation | Next safe action |
|---|---|---|
| The lookup returns no registration record. | The name may be unregistered, reserved, malformed, or unavailable from that service. It is **not** proof that the email is harmless. | Preserve the message and analyse it under the organisation’s phishing process. |
| A registrar and a creation date appear. | There is a registration record supplied by that service. Age can be a triage signal, not a verdict. | Correlate with authorised mail-gateway, DNS, and web-proxy logs. |
| A privacy/proxy service is listed. | Public contact details have been redacted or represented by a service. | Do not attempt to unmask an individual; use the published abuse channel if reporting is warranted. |
| Name servers differ from an organisation’s expected records. | DNS delegation may have changed, or the report may concern a look-alike domain. | Compare with the organisation’s authorised DNS inventory and document the time of observation. |

**Minimum useful evidence:** query time (including timezone), exact identifier, source/service queried, relevant non-personal fields, response notices/terms, and a redacted copy or hash of the result when your evidence policy permits it.

## WHOIS versus RDAP: the modern distinction

As of **28 January 2025**, ICANN says RDAP is the definitive source for gTLD registration information, replacing sunsetted WHOIS services for most gTLD registries and registrars. The exceptions and availability of legacy service can vary, so do not assume a port-43 lookup will work for every TLD ([ICANN: Launching RDAP; Sunsetting WHOIS](https://www.icann.org/en/announcements/details/icann-update-launching-rdap-sunsetting-whois-27-01-2025-en); [ICANN: Information for RDAP Users](https://www.icann.org/en/contracted-parties/registry-operators/registration-data-access-protocol/information-for-rdap-users-31-08-2018-en)).

| Feature | Legacy WHOIS | RDAP |
|---|---|---|
| Transport and format | TCP port 43; free-form, human-readable text | HTTPS-based service; structured JSON responses |
| Response consistency | Field labels and structure vary widely | Standardised data model, with documented extensions |
| Service discovery | Often relies on client/server-specific referrals | Supports authoritative service discovery |
| Internationalisation and access control | Historically limited | Designed to support internationalisation and differentiated access |
| Best classroom use | Understand legacy records and interpret old output | Prefer for current, structured registration-data lookup |

ICANN’s free [Registration Data Lookup Tool](https://lookup.icann.org/) uses RDAP and may fall back to WHOIS for a gTLD domain only when RDAP information is unavailable. For a modern, manual lookup, use that tool or the relevant registry/RIR’s official RDAP service; avoid unverified third-party “WHOIS” websites that may alter, retain, or monetise query data.

## Detection, prevention, and remediation

WHOIS/RDAP is a support tool—not a standalone defence.

| Use case | Safe defensive use | Control that reduces risk |
|---|---|---|
| Phishing or typosquatting report | Compare the reported domain’s registration/DNS clues with trusted inventory; preserve evidence. | Email authentication, mail filtering, user reporting, domain monitoring, and a reviewed takedown process. |
| Unknown IP seen in logs | Identify the appropriate RIR/abuse contact and correlate with internal telemetry. | Network logging, egress controls, threat-intelligence validation, and incident-response playbooks. |
| Asset inventory discrepancy | Compare known domains and authoritative name servers with approved records. | Centralised inventory, change control, DNS monitoring, and periodic review. |

An apparent mismatch is a **lead**. Confirm it using authorised DNS, certificate, mail, endpoint, and network evidence before declaring a malicious domain or an incident. Legitimate organisations use CDNs, cloud platforms, privacy services, and third-party registrars, so false positives are common.

## Strengths, limitations, and common confusions

- **WHOIS is not DNS.** WHOIS/RDAP describes registration information; DNS maps names to records such as IP addresses. A name server shown in registration output is not the same thing as a full DNS zone response.
- **WHOIS is not OSINT proof.** It adds a data point. Attribution requires corroboration and may remain uncertain.
- **A date is not an intent signal.** Newly registered domains can be legitimate; old domains can be compromised or abused.
- **No visible personal data is expected in many cases.** Privacy law and policy can redact fields. Do not try to defeat those protections.
- **Output is time-sensitive.** Query results, contracts, policies, and ownership can change. Record when and where a result was obtained.
- **Rate limits and terms apply.** High-volume collection can breach terms, consume shared resources, and create privacy/compliance obligations.

## Exam-ready summary

WHOIS is a legacy, TCP port-43 query/response protocol used to obtain registration information for domains, IP addresses, and ASNs. A WHOIS response may reveal a registrar, dates, status, name servers, referrals, or an abuse contact, but its free-form output varies and it does not prove identity, ownership, maliciousness, or permission to test. In a lawful assessment, use it passively and collect minimum, redacted evidence. RDAP is the modern, structured JSON-based replacement; since 28 January 2025, it is the definitive gTLD registration-data source under ICANN’s transition. Remember: **record ≠ actor; clue ≠ conclusion; lookup ≠ authorisation.**

## Self-check

1. What is the difference between a WHOIS protocol query and registration data?
2. Which port does the legacy WHOIS protocol conventionally use?
3. Name four fields that can appear in a domain registration response.
4. Why is a registrant or organisation field not proof of who operates a website?
5. Give two differences between WHOIS and RDAP.
6. A suspicious domain has a recent creation date. What is the correct conclusion?
7. Why should an incident report record the time and source of a lookup?

### Answers

1. WHOIS is the legacy text-based protocol; registration data is the information held and returned by registries, registrars, or number-resource registries.
2. TCP port 43.
3. Any four: domain name, registrar, registry ID, creation/updated/expiry date, domain status, name server, contact/privacy-service field, abuse contact, or referral server.
4. The record can be privacy-protected, delegated, stale, or associated with a reseller; the registrant may not operate the content, server, or campaign.
5. WHOIS normally returns free-form text over port 43, while RDAP provides structured JSON over HTTPS; RDAP also supports consistent service discovery and improved internationalisation/access handling.
6. It is only a triage clue. Corroborate it with authorised evidence before deciding whether the domain is malicious.
7. Registration data and policies change, and different services can return different information. Time and source make the evidence reproducible and interpretable.

## Related notes

- [[Ethical Hacking Syllabus]]
- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]
- [[Unit 2 - 2.1 OSINT Techniques]] *(planned)*
- [[Unit 2 - 2.2 Reconnaissance]] *(planned)*
- [[Unit 2 - 2.3 DNS Interrogation]] *(planned)*

## Sources

- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/info/rfc3912/) — IETF / RFC Editor, September 2004.
- [RFC 9083: JSON Responses for the Registration Data Access Protocol](https://www.rfc-editor.org/info/rfc9083/) — IETF / RFC Editor, June 2021.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/info/rfc5737/) — IETF / RFC Editor, January 2010.
- [RFC 6761: Special-Use Domain Names](https://www.rfc-editor.org/info/rfc6761/) — IETF / RFC Editor, February 2013.
- [IANA WHOIS Service](https://www.iana.org/whois) — Internet Assigned Numbers Authority.
- [Example Domains](https://www.iana.org/help/example-domains) — Internet Assigned Numbers Authority.
- [WHOIS(1) manual](https://manpages.debian.org/bookworm/whois/whois.1.en.html) — Debian GNU/Linux.
- [ICANN Update: Launching RDAP; Sunsetting WHOIS](https://www.icann.org/en/announcements/details/icann-update-launching-rdap-sunsetting-whois-27-01-2025-en) — Internet Corporation for Assigned Names and Numbers, 27 January 2025.
- [Information for RDAP Users](https://www.icann.org/en/contracted-parties/registry-operators/registration-data-access-protocol/information-for-rdap-users-31-08-2018-en) — Internet Corporation for Assigned Names and Numbers.
- [ICANN Registration Data Lookup Tool](https://lookup.icann.org/) — Internet Corporation for Assigned Names and Numbers.

## My Notes

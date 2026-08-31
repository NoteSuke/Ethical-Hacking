# Unit 2 — 2.3 DNS Interrogation

> [!abstract] Main idea
> **DNS interrogation** means asking the Domain Name System (DNS) precise questions about a domain and interpreting the reply. In an authorised assessment it helps verify an organisation's published DNS configuration; for defenders, it reveals mistakes that can affect availability, email delivery, and trust. **A DNS answer is evidence of published data at one moment—not proof that a host, service, or owner is safe or even reachable.**

## Learning goals

- Explain DNS, a resolver, an authoritative name server, a zone, and a resource record (RR).
- Use the basic, safe syntax of `nslookup` and `dig` in an approved lab.
- Identify the purpose of common DNS records: A, AAAA, CNAME, MX, NS, SOA, PTR, TXT, and CAA.
- Compare `nslookup` with `dig` and interpret the main sections of a DNS response.
- State why scope, rate limits, caching, and false conclusions matter during DNS reconnaissance.

## Authorisation and ethical boundary

> [!danger] Querying is still network activity
> Do not interrogate domains, name servers, or IP addresses unless they are your own lab assets or explicitly included in written authorisation. A direct DNS query can be logged and can impose load; repeated, broad, or unusual queries may violate scope or affect service. Never use this topic to probe unrelated organisations or to attempt unauthorised zone transfers.

For coursework, use an isolated local DNS service or a deliberately vulnerable training environment approved by the instructor. Keep query volume low, do not modify DNS data, and record only the minimum evidence required. If a reply reveals unexpected sensitive data or a possible misconfiguration, stop collecting, preserve minimal details, and report it through the agreed channel. These rules follow the planning and Rules of Engagement principles in [[Unit 1 - 1.3 Ethical Hacking Fundamentals]].

## 1. Why DNS interrogation matters

DNS is a distributed, hierarchical database that maps names to typed information. A query asks for a particular **resource-record type** at a particular name; the reply can contain an answer, a referral, or a negative result. DNS separates the data, the name servers that hold it, and the resolvers that obtain it for applications. [RFC 1034, §§2.4 and 3](https://datatracker.ietf.org/doc/html/rfc1034)

For a legitimate defender, DNS interrogation can help answer bounded questions such as:

- Which name servers are published as authoritative for our zone?
- Does `portal.lab.example.` resolve to the intended IPv4 and IPv6 addresses?
- Does the mail-routing configuration point to the intended mail hosts?
- Does reverse DNS match an inventory expectation?
- Do published TXT or CAA policies match the organisation's intended configuration?

It is **reconnaissance**, not a verdict. DNS is often cached, may differ by resolver or geography, and can return deliberately public information. A record does not prove that the corresponding machine is online, that a service is exposed, or that a person or organisation owns an address.

## 2. Mental model — **Name → type → answer → verify**

```d2
direction: down

client: "Authorised learner\nnslookup or dig" {
  shape: person
}
resolver: "Recursive resolver\ncache + lookup" {
  shape: hexagon
}
authoritative: "Authoritative name server\npublished zone data" {
  shape: cylinder
}
evidence: "Interpretation\nrecord, TTL, status, source" {
  shape: document
}

client -> resolver: "query: name + RR type"
resolver -> authoritative: "only if cache lacks an answer"
authoritative -> resolver: "authoritative response"
resolver -> client: "answer / referral / negative response"
client -> evidence: "compare with approved inventory"
```

### Essential vocabulary

| Term | Meaning | Memory hook |
|---|---|---|
| **Domain name** | A human-readable name in DNS's tree, such as `api.lab.example.` | The full name ends at the root (`.`). |
| **Zone** | The portion of the DNS namespace administered as a unit and served authoritatively. A zone is not necessarily identical to a domain. | **Zone = responsibility boundary.** |
| **Authoritative name server** | A server with the zone data that can give authoritative answers for that zone. | The source of published truth for that zone. |
| **Recursive resolver** | A server that obtains answers for clients, follows referrals when needed, and caches results. | The research assistant between user and DNS hierarchy. |
| **Resource record (RR)** | One typed item of DNS data, such as an A record or MX record. | **Name + type + data.** |
| **TTL (Time To Live)** | The period, in seconds, that a cache may retain a DNS record before it should refresh it. | TTL is a cache timer, not a security setting. |
| **FQDN (Fully Qualified Domain Name)** | A complete name ending at the DNS root, conventionally shown with a trailing dot: `api.lab.example.` | The final dot means “no search suffix.” |

DNS supports both **recursive** and **iterative** resolution. In recursion, a server pursues the answer for the client; in iteration, a server gives a referral and the requester continues. The DNS specification requires iterative support and permits recursive service. [RFC 1034, §2.3](https://datatracker.ietf.org/doc/html/rfc1034#section-2.3)

> [!tip] The exam sentence
> **A resolver asks on behalf of a client and may cache; an authoritative server publishes the zone's answer.**

## 3. Reading a DNS response

A normal response is easiest to read in four areas:

| Section | What it usually contains | Why it matters |
|---|---|---|
| **Header** | Status (`NOERROR`, `NXDOMAIN`), flags, query/answer counts. | Tells whether the query succeeded and whether the reply claims authority. |
| **Question** | The name and type requested. | Confirms you asked the intended question. |
| **Answer** | RRs directly answering the query, such as an A or MX record. | The primary evidence. |
| **Authority / Additional** | Delegation, SOA, or helpful related data such as address records. | Gives context; it is not always a direct answer. |

Useful status values include:

| Status | Meaning | Do not conclude |
|---|---|---|
| `NOERROR` | The server processed the query successfully; the answer may still be empty (for example, a name exists but has no requested type). | “The intended service definitely works.” |
| `NXDOMAIN` | The queried domain name does not exist according to the responding DNS data. | “It can never exist” or “there is no network route.” |
| `SERVFAIL` | The server could not complete the query, often because of an upstream, DNSSEC, or configuration problem. | “The name definitely does not exist.” |
| `REFUSED` | The server declined to answer the query, often due to policy. | “The DNS service is broken.” |

The exact DNS message format, including the header and question/answer/authority/additional sections, is specified in [RFC 1035, §4.1](https://datatracker.ietf.org/doc/html/rfc1035#section-4.1).

## 4. Common DNS records — learn them as **Address, Alias, Authority, Mail, Policy**

| Record | What it says | Typical defensive check | Common confusion |
|---|---|---|---|
| **A** | Maps a name to an IPv4 address. | Does the approved hostname point to the intended IPv4 address? | An A record is not a proof of HTTP/HTTPS service. |
| **AAAA** | Maps a name to an IPv6 address. | Is IPv6 intentionally configured and monitored? | AAAA is **not** “four A records”; it is an IPv6 address record. [RFC 3596](https://datatracker.ietf.org/doc/html/rfc3596) |
| **CNAME** | Makes one name an alias of another canonical name. | Does the alias resolve to an approved destination? | A CNAME is an alias, not an address itself. |
| **MX** | Names mail exchanger(s) for a domain, with preference values. | Do mail routes match the intended mail provider and backup design? | Lower preference number is tried first; MX does not itself provide an IP address. |
| **NS** | Names the authoritative name servers for a zone. | Are the published authoritative servers expected and redundant? | NS shows delegation/authority, not necessarily every server that can answer recursively. |
| **SOA** | Holds zone authority and timing/serial information. | Does the zone serial change when approved DNS changes are made? | The SOA is zone metadata, not a list of every record. |
| **PTR** | Maps an IP address to a name in reverse DNS. | Does a managed IP's reverse name meet operational expectations? | A PTR does not prove forward-confirmed ownership or identity. |
| **TXT** | Stores text data used by many applications and policies. | Are published email/security-verification strings current and intentional? | TXT content is public; never place secrets in it. |
| **CAA** | States which certificate authorities may issue certificates for a domain. | Does the policy allow only intended certificate authorities? | CAA helps control issuance but does not replace certificate monitoring. |

The original DNS specifications define A, CNAME, HINFO, MX, NS, PTR, SOA, and TXT formats. [RFC 1035, §3.3](https://datatracker.ietf.org/doc/html/rfc1035#section-3.3) IPv6 support adds AAAA records. [RFC 3596](https://datatracker.ietf.org/doc/html/rfc3596) CAA is defined in [RFC 8659](https://datatracker.ietf.org/doc/html/rfc8659).

### Forward and reverse lookup

- **Forward lookup:** name → address, usually A or AAAA. Example question: “What address is published for `app.lab.example.`?”
- **Reverse lookup:** address → name, using a PTR record under `in-addr.arpa` for IPv4 or `ip6.arpa` for IPv6. Example question: “What PTR name is published for this approved lab IP?” RFC 1034 defines the special inverse-address mapping under `IN-ADDR.ARPA`; `dig -x` constructs the appropriate PTR query. [RFC 1034, §3.5](https://datatracker.ietf.org/doc/html/rfc1034#section-3.5), [BIND 9 `dig` manual](https://bind9.readthedocs.io/en/latest/manpages.html#dig)

## 5. `nslookup` — quick interactive checks

`nslookup` is a DNS diagnostic utility. On Windows it can run interactively or non-interactively, and accepts a query name plus an optional DNS server. [Microsoft: `nslookup`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)

### Safe lab patterns

Use a local lab resolver on `127.0.0.1` rather than a public or third-party server:

```bash
# Ask the local teaching resolver for an IPv4 record.
nslookup -type=A app.lab.example 127.0.0.1

# Ask the same resolver for the zone's mail-exchanger records.
nslookup -type=MX lab.example 127.0.0.1
```

Interactive mode is useful when issuing several deliberate queries to the **same approved server**:

```text
nslookup
> server 127.0.0.1
> set type=TXT
> lab.example
> exit
```

### What to record

For an authorised lab observation, record the query time, server used, query name/type, status, answer, TTL if shown, and the expected configuration. Avoid copying unrelated data or making large query lists.

## 6. `dig` — detailed, script-friendly inspection

`dig` (Domain Information Groper) is a flexible DNS lookup utility. Its standard form is `dig @server name type`; without an explicit server it consults the local resolver configuration, and its default type is A. [BIND 9 `dig` manual](https://bind9.readthedocs.io/en/latest/manpages.html#dig)

### Safe lab patterns

```bash
# Full answer: name, type, and explicitly approved local resolver.
dig @127.0.0.1 app.lab.example A

# Compact output suitable for a lab worksheet; still interpret the value carefully.
dig @127.0.0.1 lab.example MX +short

# Reverse lookup of a fictional RFC 5737 documentation address in the local lab.
dig @127.0.0.1 -x 192.0.2.25
```

`@127.0.0.1` identifies the name server, `-x` simplifies a reverse (PTR) lookup, and `+short` requests terse output. BIND documents that `dig` normally uses UDP and may retry with TCP after a truncated response; this is an implementation behaviour, not something a learner should use to generate load. [BIND 9 `dig` manual](https://bind9.readthedocs.io/en/latest/manpages.html#dig)

### A fictional `dig` answer, annotated

```text
; <<>> DiG <<>> @127.0.0.1 app.lab.example A
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;app.lab.example.             IN      A

;; ANSWER SECTION:
app.lab.example.      300     IN      A       192.0.2.25
```

- `NOERROR` says the query was processed successfully.
- `aa` means the responding server asserts that its answer is authoritative. Its absence does **not** necessarily mean the data is wrong; it may have come from a resolver's cache.
- `300` is the TTL in seconds at the moment this response was produced.
- The answer is a published mapping of `app.lab.example.` to the documentation address `192.0.2.25` in this fictional local lab. It is not evidence that a web service exists.

## 7. `nslookup` vs `dig`

| Dimension | `nslookup` | `dig` |
|---|---|---|
| Best use | Quick lookups and interactive exploration. | Detailed inspection, reproducible output, and scripting. |
| Typical syntax | `nslookup -type=MX name server` | `dig @server name MX` |
| Output | Usually simpler and more conversational. | Shows header, flags, sections, server, timing, and query details by default. |
| Interactive mode | A core, convenient workflow. | Supports multiple queries and batch operation, but is commonly used one command at a time. |
| Compact output | Varies by implementation. | `+short` is explicit and common. |
| Availability | Built into many Windows environments; behaviour can vary across platforms. | Common on Unix-like systems and DNS tool packages; may need installation on Windows. |
| Security conclusion | Neither tool validates a system's overall security. | Neither tool validates a system's overall security. |

Choose the tool that produces clear, repeatable evidence for the approved task. Do not mistake more verbose output for greater authority: the **server queried**, cache state, DNSSEC validation behaviour, and zone configuration affect what a reply means.

## 8. Safe lab scenario — configuration verification, not target hunting

**Scenario:** Your instructor provides an isolated local zone, `lab.example.`, served only at `127.0.0.1`. The written lab scope permits checking A, AAAA, MX, TXT, and PTR records. The expected inventory says `app.lab.example.` should map to `192.0.2.25`, mail should use `mail.lab.example.`, and no secret should appear in TXT records.

1. Record the scope, time window, local resolver address, permitted record types, and stop condition.
2. Make one bounded query per approved question using `nslookup` or `dig`.
3. Compare each answer with the instructor's expected inventory. Mark discrepancies as **observations**, not confirmed vulnerabilities.
4. Preserve minimal evidence: command, timestamp, response status, relevant answer, and expected versus observed value.
5. For a discrepancy, report a likely cause and remediation—for example, update an obsolete A record, remove a secret accidentally placed in TXT, correct an MX target, or document why a PTR mismatch is intentional.
6. After the owner changes the lab zone, repeat only the failed check. Consider TTL/cache delay before concluding that a fix failed.

> [!warning] Do not escalate a lab technique into live reconnaissance
> A direct query to an external authoritative server, bulk subdomain guessing, or attempts to obtain an entire zone are not part of this lab. They require separate written permission and are unnecessary for learning record interpretation.

## 9. Detection, prevention, and remediation

| Risk or mistake | Defensive control | Validation evidence |
|---|---|---|
| Stale records direct users to wrong systems. | Change control, asset inventory, and periodic DNS review. | Approved record matches current service inventory. |
| A TXT record exposes a token or internal-only detail. | Treat DNS data as public; secret scanning and peer review before publishing. | TXT values contain only intended public data. |
| Unauthorised or unexpected DNS changes. | Least-privilege DNS administration, MFA, audit logging, and registrar security. | Reviewable change record and alerts for critical record changes. |
| Mail-routing or certificate-issuance policy is wrong. | Review MX, email-authentication-related TXT records, and CAA as part of deployment. | Policy matches the approved mail/CA design. |
| Resolver answers are misleading due to cache or outage. | Check source, TTL, status, and—when authorised—compare an approved authoritative source. | Findings note server queried and time observed. |

DNS data is designed to be distributed and cached; caching improves performance but means an observation can be temporarily stale. [RFC 1034, §2.2](https://datatracker.ietf.org/doc/html/rfc1034#section-2.2) A strong report therefore states **what was queried, where, when, and with what response**, instead of claiming more than the evidence supports.

## 10. Limitations and common confusions

- **DNS interrogation is not port scanning.** It asks DNS questions; it does not establish whether an application service accepts connections.
- **Public does not mean harmless.** Published records are normally intended to be discoverable, but query volume, scope, and interpretation still matter.
- **DNS is not always current.** A cached response can remain until its TTL expires; different resolvers can observe different states during a change.
- **`NOERROR` does not mean “secure.”** It only reports DNS query processing/result semantics.
- **PTR is not identity proof.** Reverse DNS is useful operational metadata, but it can be absent, stale, or unrelated to a forward name.
- **A record list is not an asset inventory.** It may omit private, split-horizon, ephemeral, or non-DNS-managed assets; conversely it may include retired or third-party destinations.

## Exam-ready summary

DNS interrogation asks a DNS server for a named type of resource record and interprets the reply. The key distinction is that an **authoritative name server** publishes zone data, whereas a **recursive resolver** retrieves and caches answers for clients. Remember **Name → type → answer → verify**. Common records are A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), NS (authoritative servers), SOA (zone metadata), PTR (reverse name), TXT (public text/policy), and CAA (certificate-authority restriction). `nslookup` is convenient for quick and interactive checks; `dig` gives detailed, reproducible output. In ethical hacking, query only approved assets, interpret TTL/cache/source carefully, collect minimal evidence, and report configuration discrepancies responsibly.

## Self-check

1. Differentiate an authoritative name server from a recursive resolver.
2. What does a TTL of 300 mean, and what does it *not* mean?
3. Which record type would you query for: (a) IPv6 address, (b) mail exchanger, and (c) reverse mapping from an IP address?
4. Why might two DNS queries for the same name return different answers or TTLs?
5. Give two reasons why an A record is not proof that a web application is available or secure.
6. Write a safe `dig` command that asks the local lab resolver for the MX records of `lab.example`.
7. In one sentence, compare `nslookup` and `dig`.

### Answers

1. An authoritative server publishes the zone's data; a recursive resolver obtains answers for clients and may return cached results.
2. It is the number of seconds a cache may retain the record before refreshing it; it does not prove a service is secure, alive, or unchanged everywhere.
3. (a) AAAA, (b) MX, (c) PTR (normally with a reverse lookup).
4. They may use different resolvers, cache states, authoritative sources, locations, policies, or observe a DNS change at different times.
5. The mapped host may be down or have no web service, and DNS contains no proof of application configuration, authentication, patching, or other security controls.
6. `dig @127.0.0.1 lab.example MX`
7. `nslookup` is convenient for quick/interactive checks, while `dig` offers more detailed, reproducible, script-friendly DNS output.

## Related notes

- [[Ethical Hacking Syllabus]]
- [[Unit 1 - 1.3 Ethical Hacking Fundamentals]]
- [[Unit 1 - 1.5 Core Terminologies]]

## Sources

- [RFC 1034: Domain Names — Concepts and Facilities](https://datatracker.ietf.org/doc/html/rfc1034) — P. Mockapetris, IETF, 1987.
- [RFC 1035: Domain Names — Implementation and Specification](https://datatracker.ietf.org/doc/html/rfc1035) — P. Mockapetris, IETF, 1987.
- [RFC 3596: DNS Extensions to Support IP Version 6](https://datatracker.ietf.org/doc/html/rfc3596) — S. Thomson, C. Huitema, V. Ksinant, M. Souissi, IETF, 2003.
- [RFC 8659: DNS Certification Authority Authorization (CAA) Resource Record](https://datatracker.ietf.org/doc/html/rfc8659) — P. Hallam-Baker, R. Stradling, IETF, 2019.
- [`dig` manual page](https://bind9.readthedocs.io/en/latest/manpages.html#dig) — Internet Systems Consortium, BIND 9 documentation.
- [`nslookup` command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup) — Microsoft Learn.

## My Notes

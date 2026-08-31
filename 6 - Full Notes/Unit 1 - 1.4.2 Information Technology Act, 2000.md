# Unit 1 — 1.4.2 Information Technology Act, 2000

> [!abstract] Main idea
> India’s Information Technology Act, 2000 (IT Act) gives legal effect to electronic records and defines several computer-related contraventions and offences. For an ethical hacker, the practical rule is simple: access and test only what the owner has explicitly authorised, and protect every piece of information encountered.

## Learning goals

- State the IT Act’s relevance to an authorised security assessment.
- Distinguish selected civil contraventions, offences, confidentiality duties, and intermediary provisions.
- Explain why authorisation, evidence protection, and scope control matter under the Act.

## Scope and legal boundary

This note is a study aid, not legal advice. The authoritative wording and amendments are in the [official India Code text of the IT Act](https://www.indiacode.nic.in/handle/123456789/13683?locale=en). Whether a person is liable depends on facts, intent, authority, and applicable law; a security student must never treat a summary as permission to test a real system.

An ethical hacker needs prior written permission from the asset owner or an authorised representative. It must cover the named systems and approved methods. A signed scope helps show lawful authority, but it does not authorise unrelated systems, unnecessary data collection, disclosure, or disruptive activity.

## Terms to know

- **Computer resource:** broadly, a computer, computer system, computer network, data, database, or software (section 2).
- **Computer contaminant:** a computer instruction designed to modify, destroy, record, transmit data/programmes, or usurp normal operation (section 43 explanation).
- **Unauthorised access:** entering or using a computer resource without the owner/person-in-charge’s permission. It is not made acceptable by curiosity or a defensive motive.
- **Body corporate:** relevant to section 43A’s former-style data-security obligation; read the current-law note below.
- **Intermediary:** an entity receiving, storing, or transmitting electronic records on another’s behalf, such as a platform or network service, subject to statutory conditions.

## Provisions most relevant to security work

| Provision | What it addresses | Ethical-hacking lesson |
|---|---|---|
| **Section 43** | Compensation for certain unauthorised acts, including accessing, downloading/copying/extracting data, introducing a contaminant/virus, disrupting or denying access, and damaging/altering information | Do not access, copy, change, or impair systems beyond written authority. Use the least intrusive validation. |
| **Section 43A** | Compensation where a body corporate handling sensitive personal data/information is negligent in reasonable security practices and causes wrongful loss/gain | Treat data protection as part of the test. Do not expand data exposure while proving a finding. |
| **Section 65** | Tampering with computer source documents that must be kept by law | Preserve source and evidence; do not alter logs or code. |
| **Section 66** | Makes acts referred to in section 43 criminal when done dishonestly or fraudulently | Authorisation and honest, bounded conduct are fundamental. Do not misrepresent identity or purpose. |
| **Sections 66C–66E** | Identity theft, cheating by personation, and violation of privacy | Never use credentials, impersonate people, or capture/share private images or information outside agreed controls. |
| **Section 66F** | Cyber terrorism | Critical systems and national-security-related assets are especially sensitive; they are never student practice targets. |
| **Section 67C** | Intermediaries’ preservation/retention of information | Evidence and log preservation may be legally important; follow the client’s lawful retention process. |
| **Sections 69, 69A, 69B** | Statutory directions concerning interception/decryption, blocking, and traffic-data monitoring for specified purposes | These are government powers with safeguards; they do not grant private testers surveillance authority. |
| **Sections 70–70B** | Protected systems, national critical-information-infrastructure roles, and CERT-In as national incident-response agency | Never test protected/critical systems unless a specific, formal authority covers it; report incidents through the agreed path. |
| **Sections 72 and 72A** | Breach of confidentiality/privacy and disclosure in breach of lawful contract | Keep client information, credentials, reports, and captured evidence confidential. |
| **Section 75** | Extra-territorial application where an offence/contravention involves a computer resource located in India | Physical location of the tester is not a safe assumption about legal reach. |
| **Section 79** | Conditional exemption for intermediaries | It is a conditional safe-harbour provision, not a general immunity for every online actor. |

The Act’s section list confirms these headings, including sections 66C–66F, 67C, 69–70B, 72–72A, 75, and 79. [India Code: IT Act section list](https://www.indiacode.nic.in/handle/123456789/13683?locale=en) Section 43 specifically covers a range of unauthorised access, data, contaminant, disruption, and damage-related acts. [India Code: section 43](https://www.indiacode.nic.in/show-data?abv=CEN&actid=AC_CEN_45_76_00001_200021_1517807324077&orderno=48&orgactid=AC_CEN_45_76_00001_200021_1517807324077&sectionId=13057&sectionno=43&statehandle=123456789%2F1362)

> [!important] Current-law note: section 43A and DPDP
> Section 43A remains useful for this syllabus and is present in the current IT Act text. However, the 13 November 2025 DPDP commencement notification schedules the DPDP Act provisions that include its amendment/repeal transition at 18 months after publication—**13 May 2027**. For real compliance work, verify the in-force text and seek legal advice at the engagement date. [MeitY notification G.S.R. 843(E)](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)

## How an ethical tester applies the law

| Stage | Law-aware practice | Evidence of good practice |
|---|---|---|
| Before testing | Verify authority, assets, date/time, allowed techniques, data rules, and emergency contact | Signed RoE/contract and asset inventory |
| During testing | Work only in scope; avoid service disruption; collect minimum proof; stop on unexpected sensitive data | Time-stamped test notes and redacted evidence |
| On finding a flaw | Report through the agreed private channel; do not disclose publicly without approval | Vulnerability report with impact and remediation |
| After testing | Securely return/delete credentials and evidence per agreement | Closure confirmation and deletion record |

## Safe scenario

**Authorised lab:** A company gives a consultant written permission to assess only `10.10.10.20`, a deliberately isolated staging server, from 09:00–12:00 UTC. The RoE prohibits denial-of-service, credential reuse, and copying customer data. When the consultant sees a production database hostname in a configuration page, they record a redacted screenshot and stop—production was not in scope.

**Finding:** the staging application exposes a file path. The consultant reports the path, the test account used, impact, and a remediation recommendation (remove debug detail and enforce production/staging separation). They do not attempt to connect to the production hostname. This preserves the difference between verifying a risk and creating one.

## Limits and common confusions

- **The IT Act is not a pentesting checklist.** A contract, privacy obligations, sector-specific rules, criminal law, and foreign laws may also apply.
- **“No damage” is not enough.** Accessing, extracting, or disclosing data may still be prohibited.
- **An NDA is not testing permission.** It governs confidentiality; it does not necessarily grant access or define technical scope.
- **CERT-In’s role does not make every finding reportable directly by a student.** Follow the client’s incident process and applicable requirements.
- **Intermediary safe harbour is conditional.** It should not be confused with a right to commit or facilitate unauthorised acts.

## Exam-ready summary

- Section 43 concerns several unauthorised acts involving computer resources and can lead to compensation.
- Section 66 criminalises section 43-type acts when done dishonestly or fraudulently.
- Sections 72 and 72A make confidentiality and lawful handling of obtained information central to ethical practice.
- Sections 70–70B highlight special protection and incident-response governance for critical resources.
- The ethical hacker’s safeguards are written authority, strict scope, minimal evidence collection, confidentiality, responsible reporting, and secure cleanup.

## Self-check

1. What changes a security test from an unauthorised action into an ethical engagement?
2. Contrast sections 43 and 66 in one sentence.
3. Why are sections 72 and 72A relevant after a tester discovers a vulnerability?
4. Does an NDA alone permit a consultant to scan a client’s whole network?

### Answers

1. Prior explicit authority plus adherence to the agreed scope and safeguards.
2. Section 43 addresses specified unauthorised acts and compensation; section 66 makes section 43-type acts criminal when done dishonestly or fraudulently.
3. They concern confidentiality/privacy and disclosure, so evidence and client information must be protected.
4. No. An NDA addresses confidentiality; an RoE or comparable written authorisation must define the testing permission and scope.

## Related notes

- [[Unit 1 - 1.4 Legal Frameworks]]
- [[Unit 1 - 1.4.3 GDPR]]

## Sources

- *Information Technology Act, 2000*, India Code — [official consolidated text](https://www.indiacode.nic.in/handle/123456789/13683?locale=en)
- *Section 43, Information Technology Act, 2000*, India Code — [official section text](https://www.indiacode.nic.in/show-data?abv=CEN&actid=AC_CEN_45_76_00001_200021_1517807324077&orderno=48&orgactid=AC_CEN_45_76_00001_200021_1517807324077&sectionId=13057&sectionno=43&statehandle=123456789%2F1362)
- *Notification G.S.R. 843(E): commencement of DPDP Act provisions*, Ministry of Electronics and Information Technology — [official notification](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)

## My Notes

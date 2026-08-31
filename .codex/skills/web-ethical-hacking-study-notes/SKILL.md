---
name: web-ethical-hacking-study-notes
description: Research an Ethical Hacking or cybersecurity topic on the web and create accurate, self-contained, syllabus-aligned Obsidian study notes. Use for authorised security-learning notes; do not use for live-target intrusion guidance.
---

# Web-Researched Ethical Hacking Study Notes

Use this skill for the Ethical Hacking study-vault workflow in this repository. Turn a topic, unit title, or syllabus outline into notes that are accurate, teachable, exam-useful, independently verifiable, and grounded in lawful, authorised security practice. Do **not** require or rely on a textbook chapter.

## Scope, safety, and output

- Treat the user's stated topic, course-unit title, or syllabus item as the scope. When it covers several substantial subjects, create one note per subject in a logical learning order.
- If no topic is given, inspect the vault's syllabus, unit titles, and existing notes to identify the next sensible topic; ask only if a material choice remains.
- Frame every topic around authorisation, scope, safety, and defensive value. State that testing systems without explicit permission is unlawful and unethical.
- Explain offensive techniques only to the level needed for learning, detection, prevention, and authorised lab validation. Never turn notes into instructions for unauthorised access, persistence, evasion, credential theft, malware delivery, or disruption.
- For practical material, use an isolated, intentionally vulnerable lab or a fictional environment. Identify preconditions, safe boundaries, expected evidence, and remediation; do not target real systems or give live-target playbooks.
- Create polished notes in `6 - Full Notes/`, following neighbouring notes for filenames and Obsidian link style. For example: `Unit 1 - Ethical Hacking Fundamentals.md` or `Unit 3 - Network Reconnaissance.md`.
- Update a relevant completion index only when one exists and its structure is clear. Do not invent an index or completion status.

## Research standard

Research before writing whenever a fact, definition, vulnerability, framework, protocol, control, tool behaviour, legal requirement, or current practice needs support.

1. Prefer primary and authoritative sources: standards bodies and government guidance (for example NIST, CISA, CERT/CC, MITRE), protocol specifications, vendor documentation, OWASP, original advisories, and reputable university material.
2. Use CVE records, vendor advisories, and CISA Known Exploited Vulnerabilities data for vulnerability-specific claims; distinguish a disclosed vulnerability from confirmed exploitation.
3. Use high-quality secondary sources only to clarify or teach. Do not rely solely on blogs, search snippets, unsourced walkthroughs, or generated summaries for consequential, disputed, quantitative, legal, or historical claims.
4. Cross-check central definitions and claims with at least two independent credible sources when practical. For laws and regulations, use the official jurisdictional source and state the relevant jurisdiction and date.
5. Cite externally sourced factual claims close to the claim with descriptive Markdown links. Finish each note with `## Sources`, listing only sources actually used: title, publisher/author, and direct link.
6. For changing material—CVE status, software versions, threat intelligence, tool flags, standards, regulations, or benchmark data—verify the current primary source and state the date or version where it matters.
7. Label uncertainty and assumptions clearly. Never invent a CVE, exploit result, command output, tool behaviour, citation, or implementation detail.

## Note quality

Write for a learner encountering the subject for the first time while preparing for an assessment. Teach concepts rather than collecting definitions.

- Start with why the topic matters to secure, authorised systems.
- Define each term and acronym on first use, including security concepts such as asset, threat, vulnerability, risk, attack surface, control, and indicator where relevant.
- Build from intuition to technical detail, then show how defenders detect, prevent, validate, or remediate the issue.
- State legal and ethical boundaries, assumptions, prerequisites, limitations, trade-offs, common misconceptions, and likely false positives or false negatives where relevant.
- Use readable LaTeX only when it clarifies a security metric or calculation; define every symbol and verify the result.
- Use compact comparison tables for distinctions such as passive versus active reconnaissance, authentication versus authorisation, or vulnerability scanning versus penetration testing.
- Include a small realistic but safe scenario. For hands-on topics, make it a bounded lab exercise with a fictional host or a deliberately vulnerable training target; focus on observation, verification, evidence collection, and remediation rather than exploitation.
- Distinguish enduring security principles from time-sensitive tools, vulnerabilities, and threat activity. Do not present a tool, framework, or control as universally sufficient.
- Include exam-oriented prompts and concise model answers for substantial topics.

Avoid filler, decorative material, lengthy quotations, and unsupported claims. Paraphrase sources in original language; quote only short wording when exact phrasing is necessary.

## Suggested note structure

Adapt this structure to the subject; omit unhelpful headings and add focused ones.

```markdown
# <Topic>

> [!abstract] Main idea
> <One or two sentences explaining the security concept and its defensive relevance.>

## Learning goals
## Authorisation and ethical boundaries
## Why it matters
## Core concepts and terminology
## How it works
## Detection, prevention, and remediation
## Safe lab scenario
## Strengths, limitations, and common confusions
## Exam-ready summary
## Self-check
### Answers
## Related notes
## Sources
## My Notes
```

## Obsidian conventions

- Use clean Markdown, descriptive headings, and Obsidian callouts sparingly.
- Link related local notes using `[[Wiki Links]]` only when the target exists or is planned in the same request.
- Preserve user-authored material exactly when revising an existing note; make additive edits by default.
- Keep the final `## My Notes` section for the learner and never populate it.

## Figures and diagrams

- Add a diagram only when it materially improves understanding, such as a trust boundary, authentication flow, kill-chain phase, or defence-in-depth relationship.
- Prefer a compact D2 diagram in a labelled `d2` code block. Validate it with the installed `d2` CLI when practical and explain it in surrounding text.
- Do not use copied figures unless the licence permits reuse and the note includes attribution. Do not use Mermaid, ASCII art, or improvised Markdown diagrams unless explicitly requested.

## Final quality check

Before saving, confirm that the note:

- Matches the requested Ethical Hacking syllabus scope and states appropriate authorisation boundaries.
- Teaches the topic coherently from foundations through defensive application.
- Supports consequential claims with direct, credible, current sources.
- Separates safe lab validation from unauthorised operational activity.
- Includes correct terminology, a realistic safe scenario, limitations, remediation, and exam-relevant distinctions.
- Contains no fabricated references, stale claims presented as current, or instructions that facilitate misuse.
- Has useful self-check questions, concise traceable sources, and an empty final `## My Notes` section.

---
name: study-diagram-assets
description: Find, download, attribute, and embed clear external diagrams for NLP study notes. Use when a full note would benefit from a sourced visual.
---

# Study Diagram Assets

Use this skill to supplement a note with a small number of genuinely helpful external diagrams. It complements the `web-nlp-study-notes` skill.

## Outcome

For each approved concept, locate a clear visual, save a durable local copy in `6 - Full Notes/Assets/`, embed it in the matching note, and record its source and any known licence/usage information near the image or in an attribution section. Maintain the central asset index at `6 - Full Notes/Assets/README.md` as well.

Use a stable, descriptive filename such as:

`chapter-1-2-star-topology.png`

Prefer **PNG** for raster diagrams. Keep **SVG** when it is a clean original vector diagram and Obsidian can display it without issue. Do not convert formats merely for consistency.

## Selection and sourcing

1. Read the relevant rough note and full note first; identify only concepts where a visual would materially improve comprehension.
2. Search for diagrams using specific technical terms, not generic decorative images.
3. Prefer diagrams that are technically correct, labelled, legible at note size, narrowly focused on the concept, and visually suited to the note.
4. This personal study vault permits saving useful external visuals without researching or requiring a reuse licence. Prefer openly licensed assets when they are similarly suitable, but do not reject an otherwise useful visual solely because its licence is unclear.
5. Always record the source URL. Preserve an explicit licence or usage statement when the source provides one; otherwise state `licence/status: not stated by source` and do not infer one.

Read [asset attribution guidance](references/attribution.md) before downloading or embedding an external asset.

## Integration

- Do not replace a useful original textbook figure; place external visuals only where they add a distinct explanation.
- Immediately before each embed, add a non-rendered `<!-- Visual brief: ... -->` comment. State the concept to show, the key labels/relationships, the learning purpose, and the desired visual style. This gives the user a concise brief for manually replacing an asset later.
- Add a concise caption explaining what the reader should notice.
- Use a relative Obsidian embed such as `![[Assets/chapter-1-2-star-topology.png]]`.
- Add an `## Visual sources` section at the end of the matching full note. For every downloaded asset, record its title/description, creator or publisher when known, direct source URL, and licence/status.
- Add the same asset to `6 - Full Notes/Assets/README.md`, including its filename, note(s) that embed it, source URL, and licence/status.
- Avoid duplicate visuals across notes. Reuse one local asset where it serves the same concept.
- Do not download unrelated, decorative, low-resolution, watermarked, or misleading images.

## Verification

After saving an asset, confirm that it exists, is a readable image file, and that its filename matches the Obsidian embed. Verify that the visual brief, caption, per-note attribution, and central manifest identify the correct visual.

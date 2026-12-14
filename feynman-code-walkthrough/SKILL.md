---
name: feynman-code-walkthrough
description: Explain code changes using adaptive Feynman-style teaching, a visual guide, and optional narrated audio. Use when a developer asks for a voice walkthrough or an explanation calibrated to their familiarity with a codebase.
---

# Feynman code walkthrough

## Understand the change

Identify the requested scope first: inspect the relevant diff, files, tests, and surrounding execution path. Ask for a base or scope only if it cannot be inferred; report uncertainty and avoid claiming unverified behavior. Do not change code as part of an explanation unless asked.

Consult an existing project-specific `knowledge-map.md` if available. Treat missing or stale entries as unknown. Use explicit user statements and demonstrated understanding, not previous exposure, to assess familiarity. When an important gap cannot be inferred, ask one consolidated question; otherwise state your assumption. Explain changed assumptions even for familiar components.

## Teach and produce the guide

Start with a self-contained briefing of roughly 90 seconds: what changed, why, the relevant path, and what to verify. Within the requested time budget (default four minutes), expand unfamiliar areas only as needed. Explain mechanisms in simple language, trace one concrete example where useful, and distinguish observed facts from inference. Include a relevant failure case where it helps. Avoid inventing implementation details.

Produce `guide.md` and `narration.md` in an agreed or suitable output directory; do not silently overwrite existing files. Align narration sections and figure numbers with the guide. Use concise Mermaid diagrams only where they clarify the change, such as a before-and-after flow. Label inferred behavior and link code references with paths and line numbers where possible. Include checks and unresolved questions. Keep diagrams consistent with the code and narration.

Estimate length using approximately 130 spoken words per minute and leave a margin. If the briefing cannot fit in the requested limit, prioritize the limit. For a focused expansion, explain only the requested gap, append a figure to the guide if useful, and create a separate narration and audio clip without overwriting prior output.

## Audio

When audio is requested, use an available speech-generation tool or existing configured workflow; check its instructions, prerequisites, and cost or data-handling implications. Do not send proprietary source code to an external service without appropriate authorization. Generate speech from `narration.md`, verify the audio file exists and duration fits the budget when tools allow, and report its location. If speech generation is unavailable, deliver the script and guide, clearly state that audio was not created, and explain the missing prerequisite. Never claim audio exists when it does not.

## Understanding and memory

On request, test understanding with one practical scenario at a time. Wait for the user's answer, correct only the gaps using code-grounded examples, and stop when they can independently explain and predict the relevant behavior.

Offer to maintain a project-specific `knowledge-map.md` in a user-selected or suitable local location. Record components, familiarity (familiar, partially familiar, unfamiliar, or unknown), supporting explicit confirmation, and date/context. Update only from the user's explicit confirmation or demonstrated understanding; distinguish these sources. Do not infer mastery from listening. Existing project information may be sensitive: do not publish or commit the map without authorization.

## Modes

- `brief`: about 90 seconds, focus on changes and affected assumptions.
- Default: up to four minutes, calibrated to familiarity.
- `deep`: up to eight minutes for unfamiliar architecture.
- `expand [topic]`: up to two minutes on one gap.
- `test`: interactive understanding check.

These are request conventions, not installed slash commands. User-specified durations and scope take precedence.

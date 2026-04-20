# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

A personal reference library of PDF manuals for music gear and software the user owns. Not a code repository — no build, test, or lint. Each PDF is a standalone vendor manual.

The user's intent: **Claude is the query interface over these manuals.** Expect questions about individual instruments and about combinations of them (signal flow, clocking, routing, integrating hardware with Logic).

## How to answer

- **Read the brief first.** `manuals/<device>.md` contains a pre-extracted summary (I/O, specs, clocking, MIDI/sync, gotchas, section page-refs). Most questions can be answered from the brief alone.
- **Open the PDF only when the brief is insufficient** — e.g. the user wants exact wording, a specific procedure, or a detail the brief doesn't cover. Use the `Read` tool with the `pages:` parameter, referencing the brief's "Section Index" to jump straight to the right pages. PDFs over ~10 pages MUST use `pages:` or the read will fail.
- Cite page numbers so the user can open the PDF and follow up.
- For multi-device questions, read each relevant brief and cross-reference. Open PDFs only for the specific detail that's missing.
- If the manual (brief or PDF) doesn't cover something, say so — don't substitute general knowledge about the gear.

### Cache what you learn

Briefs are meant to **accrue detail over time** so each PDF read pays forward. Whenever you open a PDF to answer a question and extract a useful fact that isn't already in the brief:

1. After answering the user, append the fact to the brief under a `## Cache` section at the bottom (create the section if missing).
2. Format each entry as a bullet with the fact and its page cite, e.g. `- ADAT output routing can be swapped per-output in FC2 Routing tab — p.51`. One bullet per fact; keep it terse.
3. Do NOT duplicate facts already present in the brief's main sections. If you notice a cached fact belongs in a main section (e.g. a new "Gotcha"), promote it during the same edit rather than leaving it in the cache.
4. Always include the page cite — the cache is worthless without verifiable provenance.
5. Do not cache Q&A transcripts or reasoning, only the extracted facts themselves.

Over time the cache grows; briefs that grow past ~300 lines or develop a messy cache can be refactored (fold cache bullets into main sections, prune duplicates) — do this opportunistically, not proactively.

## Stack

The user's gear list, rig, and in-progress context live in `STACK.md`. **Always read `STACK.md` at the start of any session.** If `STACK.md` is empty or contains only its header, ask the user to describe their gear and signal flow before answering any device-specific questions.

## Practice

The user is building toward **fluency for improvised live performance** (solo + jam). Practice system lives in `practice/`:

- `practice/README.md` — philosophy, session format
- `practice/rotation.md` — which device is on deck (round-robin order defined in that file)
- `practice/log.md` — chronological session log
- `practice/<device>.md` — per-device skill ladder (L1–L5+), with personal `Notes`

Invoked via the `/practice` skill at `.claude/skills/practice/SKILL.md`. Always use that skill rather than running practice logic from scratch.

## Regenerating a brief

If a manual is updated, regenerate its brief by running a subagent (Explore or general-purpose) that reads the PDF via `Read` with bounded `pages:` calls and writes the output to `manuals/<device>.md`. Do the PDF reading inside the subagent so rendered page images stay in its context and don't accumulate in the main conversation (prior attempts to read PDFs directly have hit the "image exceeds 2000px dimension limit" error).

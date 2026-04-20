---
name: brief-manual
description: Generate a text brief for a newly added PDF manual in this library. Use when the user adds a new PDF to the project root and wants it summarized into manuals/<device>.md so Claude can answer questions without re-reading the PDF. Also use to regenerate an existing brief if the source PDF was updated.
---

# Brief a manual

Turn a PDF manual into a concise text brief at `manuals/<device>.md` and register it in `CLAUDE.md`.

## When to use

- User says "brief the new X manual", "add X to the library", "regenerate the Y brief", or similar.
- User mentions having dropped a new PDF into the directory.

## Inputs

Ask the user (only if not obvious from the request):
1. Which PDF file (filename in the project root)
2. What the device *is*, if ambiguous from filename
3. What emphasis to bias the brief toward (usually: Logic Pro integration, MIDI/sync, I/O) — skip this question if the device is an obvious category (synth, drum machine, interface, mixer).

## Procedure

1. **Do NOT read the PDF yourself.** Rendered PDF page images accumulate in the main conversation's context and can trigger the 2000px many-image error. All PDF reading happens inside a subagent.

2. **Pick a slug.** Lowercase, hyphenated, no version/gen unless meaningful (e.g. `scarlett-18i20-4th-gen.md`, `minilogue-xd.md`).

3. **Determine the project root** by running `git rev-parse --show-toplevel` (or use the known working directory). All paths below are relative to this root — pass absolute paths to subagents.

4. **Dispatch a general-purpose subagent** (NOT Explore — Explore lacks the Write tool). Prompt it with:
   - Absolute path of the source PDF
   - Absolute path to write the brief: `$PROJECT_ROOT/manuals/<slug>.md`
   - A reminder: "MUST pass the `pages:` parameter on every Read call — reading without it fails for any PDF over ~10 pages."
   - A reminder: "Do not fabricate page references. Cite only pages you actually read."
   - The target structure below (adapt section headers to device category)
   - A read budget: ~20–40 pages total, skim strategically from the TOC, ≤10 pages per Read call
   - For large PDFs (>10MB), tell it to bias toward hardware/integration content and skim aggressively — do not attempt full coverage

5. **Review the returned summary** for red flags: agent claiming read-only mode, no failed pages but suspicious page numbers, wildly off target length. Spot-read the written file if anything feels off.

6. **Update `STACK.md`**: add a row to the "Manuals on hand" table. Keep the existing markdown table alignment/padding style.

## Target brief structure

Target 100–200 lines. Adapt section names to device type. Always include:

```markdown
# <Device Name>

Source: `<original PDF filename>`

## I/O Summary
## Key Specs
## MIDI & Sync            ← or "Clocking" for interfaces
## <device-specific section>   ← e.g. "ADAT / Multi-interface", "Engines", "Sequencer", "USB Audio Mode"
## Gotchas
## Section Index (page refs)
## Cache
<!-- Empty on creation. Future PDF reads append verified facts here, one bullet with a page cite. See CLAUDE.md "Cache what you learn". -->
```

Section Index entries should look like `- Hardware overview — p.12` so future reads can jump straight there.

## Good dispatch prompt (template)

```
Generate a concise markdown brief for <DEVICE> and WRITE it to
$PROJECT_ROOT/manuals/<slug>.md using the Write tool.

Source PDF: $PROJECT_ROOT/<filename> (~<size>).
MUST pass the `pages:` parameter on every Read call.

Why: the user integrates this with Logic Pro and other gear. Emphasize
<I/O, MIDI, sync, USB audio if relevant>.

Structure (100–200 lines):
  # <Device>
  Source: `<filename>`
  ## I/O Summary
  ## Key Specs
  ## MIDI & Sync
  ## <device-specific>
  ## Gotchas
  ## Section Index (page refs)

Read strategy: TOC first (pages 1-8), then jump to relevant sections via TOC,
≤10 pages per Read call. ~20–40 pages total is enough. Cite pages inline ONLY
for facts you actually extracted — do not fabricate page numbers.

Only write the brief file. Do not modify CLAUDE.md.

Return a short summary of what you extracted and any pages that failed to read.
```

## Verification

- `ls manuals/<slug>.md` shows the file
- Open the brief and check: has all required sections, page refs look plausible (integers, within PDF's page count), no suspiciously round page ranges
- CLAUDE.md table includes the new row in the correct column alignment

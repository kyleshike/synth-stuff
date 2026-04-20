# Practice system

Goal: **fluency for live improvised performance** (solo or jam) with the full rig — TR-1000 + TB-03 + Microfreak + pedalboard + Scarletts + Logic — in tandem.

## How it works

- `/practice` kicks off a session (or say "ready to practice" / "start a session").
- Claude reads `rotation.md`, the current focus device's ladder (`<device>.md`), the last few log entries, and the relevant brief in `../manuals/`.
- Claude proposes a **mission** — one concrete musical task, 5–20 min, that advances one unchecked item on the focus device's ladder while keeping the other three devices sounding the whole time.
- You run the mission. At the end, tell Claude how it went ("done — passed", "partial, stopped once", "revisit — couldn't pull it off").
- Claude appends to `log.md`, ticks the ladder if passed, and advances `rotation.md` to the next device.

## Rotation

Round-robin, equal weight:

```
TR-1000 → Microfreak → Gen Loss MKII → Empress Reverb → (back to TR-1000)
```

`rotation.md` tracks who's on deck. Don't edit it by hand unless you mean to skip.

## Ladders

Per-device files (`tr-1000.md`, `microfreak.md`, `gen-loss.md`, `empress-reverb.md`). Levels are a rough difficulty arc:

- **L1 — Foundation** — know the thing exists, can do it cold with the manual open; standalone is fine.
- **L2 — Solid** — can do it without the manual; standalone or full rig is fine.
- **L3 — In Time** — can do it mid-clock without stopping the rig.
- **L4 — Improv-Ready** — can deploy it as a deliberate move in a solo improv without planning in advance.
- **L5+ — Ensemble / Jam** — can deploy it responsively to something another musician (or a backing loop) is doing.

Levels are not capped — ladders grow. When an unchecked set dries up, Claude proposes new items (from brief details the seeding missed, or from the device's `Notes` section).

## Mission design principles

- **Whole-rig always** — other three devices must be sounding; focus device is where deliberate practice happens.
- **One skill per session** — depth over breadth; no multi-topic missions.
- **Pass criterion must be observable** — "pulled it off without stopping" or "recovered within 2 bars", not "felt good."
- **Failure is data** — failed missions get logged and re-attempted next rotation of that device, at lower complexity if needed.
- **Improv-first pressure** — L3+ missions forbid stopping the clock, undoing, or pre-composing. The mission describes the *move* to practice, not the notes to play.
- **Constraint as instrument** — prefer missions that restrict options over ones that add options (e.g. "use only Harmo for 3 minutes" beats "try different oscillators"). Scarcity forces inventiveness.

## Files

- `rotation.md` — which device is on deck next
- `log.md` — chronological session log (append-only)
- `tr-1000.md`, `microfreak.md`, `gen-loss.md`, `empress-reverb.md` — per-device ladders + personal Notes

Briefs in `../manuals/` are read-only reference during practice. If Claude opens a PDF during a session and finds something new about a device's manual, it caches that fact into the brief (per CLAUDE.md "Cache what you learn"), NOT into the practice log. Personal discoveries (preferred patches, quirks you noticed) go in the ladder's `## Notes` section.

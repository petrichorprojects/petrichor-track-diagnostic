# Petrichor — Diagnostic Track

> Routes you into the right diagnostic first, carries findings forward between all three, and closes with a synthesis no individual tool produces.

A Claude Code skill that runs the full Petrichor Diagnostic Track — sequencing the Belief Stress Test, TAM Lie Detector, and Relevancy Audit based on your situation, then generating a cross-diagnostic synthesis that identifies the 2–3 root causes underneath all the surface findings. Part of the [Petrichor Intelligence Lab](https://petrichorgrowth.com/intelligence-lab).

**This is not three diagnostics run back-to-back.** It is one integrated session where each diagnostic informs the next, and the synthesis is where the real value lives.

## Install

```
git clone https://github.com/petrichorprojects/petrichor-track-diagnostic ~/.claude/skills/track-diagnostic
```

> Note: This meta-command requires all three individual skills to also be installed.

```
git clone https://github.com/petrichorprojects/petrichor-belief-stress-test ~/.claude/skills/belief-stress-test
git clone https://github.com/petrichorprojects/petrichor-tam-lie-detector ~/.claude/skills/tam-lie-detector
git clone https://github.com/petrichorprojects/petrichor-relevancy-audit ~/.claude/skills/relevancy-audit
```

## Run

```
/track-diagnostic
```

## What you'll produce

All deliverables from each individual diagnostic, plus:

- `DIAGNOSTIC-SYNTHESIS.md` — The 2–3 root causes underneath all three reports, with a prioritized action sequence

## Pricing

[Get the Diagnostic Track →](https://petrichorgrowth.com/intelligence-lab) — $997 (includes all three individual skills)

---

Built by [Petrichor Projects](https://petrichorgrowth.com). The facilitated version of this track is $22,500. The skill bundle is $997 — same methodology, same deliverables, no consultant in the room.

# Samber selection notes

See the [skill catalog](../../CATALOG.md) for skill paths and status.

## S01: deep-research

**Benefit:** Parallel research tracks with per-claim citations, source tiers and a confidence ladder; a separate report-writer sub-agent keeps the coordinator's context clean.

**Example:** "Research the AI coding assistant market and write a cited report."

**Overlap:** Matt research (M12) for single cited notes from primary sources; deep-research is broader and multi-track.

**Cost/scope:** standard depth spawns many sub-agents across three fan-out steps. A calling workflow can narrow it to one fan-out. Default output goes to `./research/` unless a caller overrides it.

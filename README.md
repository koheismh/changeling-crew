# Changeling Crew

A Kiro Crew app that reviews rule-change proposals produced by [Changeling Kit](https://github.com/koheismh/kiroween-2026). It writes a review note and never approves anything.

Status: feasibility spike (S4, S5 alignment). Gate-report format aligned with Changeling Kit core on 2026-12-01. Not published to the Crew App Store.

## What it contributes
- Agent `rule-change-reviewer`
- Skill `rule-change-review`, which defines the fixed review note format

## Contract with Changeling Kit
- Input: a directory with `pack.json`, `gate-report.json` (a core `GateReport`: `schemaVersion` 1, `packDigest`, `gates[{id, status: pass|fail, message?}]`) and `pack-digest.txt` (digest computed by core).
- Output: one file, `review.md`, in the same directory.
- The app is not a runtime dependency of any Changeling Kit application. Approval is a separate human action and does not involve this app.

## Install (local, for development)
```
kirocrew app install <path-to-this-repo>
```
Crew refuses to enable a third-party app until you trust it: Settings, Security, Third-party apps, then trust `changeling-crew`. After that:
```
kirocrew app enable changeling-crew
```

Do not uninstall and reinstall to pick up changes: uninstalling revokes the trust grant. Use the dashboard's Update action instead.

## Try it
Point the reviewer at `examples/s5/run-1`, `run-2` or `run-3`. Each holds a real Changeling Kit pack and gate report from spike S5 (historical replay, tax year 2025 standard deduction). Expected: run 1 DO NOT APPROVE (citations failed), run 2 DO NOT APPROVE (ground-truth failed, deliberate negative control), run 3 APPROVE-ELIGIBLE (the human-corrected candidate, not a pass for the unedited proposal). `review.md` in each folder is output of a real reviewer run with `kiro-cli chat --agent` on a copy of this agent whose skill resource pointed at this repo's `SKILL.md` (not through the installed Crew app, which needs the dashboard Update action to pick up this change). Source commit of the fixtures: see `examples/s5/SOURCE.md`.

## Limits
- Tools: `fs_read` and `fs_write` only. Crew's governance empties `allowedTools`, so reads are not auto-approved. Writes to `**/review.md` are auto-approved through `toolsSettings`. Other writes need approval. This is an approval guard, not a hard deny.
- The reviewer can only check a quote if the proposal points to a snapshot file it can read.
- A reviewer comment is advice. It is not a gate.
- The reviewer cannot authenticate gate results. A forged or edited report with an unchanged `packDigest` is not detectable here. Trust comes from the human `approve` command in Changeling Kit, which reruns all gates.
- `review.md` is advice. It is never an approval.

# Changeling Crew

A Kiro Crew app that reviews rule-change proposals produced by [Changeling Kit](https://github.com/koheismh/kiroween-2026). Given a rule pack and its gate report, it writes one review note (`review.md`) for a human. It never approves anything.

Status: hackathon submission, feasibility spike (S4, S5). The gate-report format was aligned with Changeling Kit core on 2026-12-01. Not published to the Crew App Store.

## Why it is useful

Changeling Kit runs automated gates (schema, citations, ground-truth) on an AI-proposed rule change. Passing gates does not mean the change is right. A person still has to read the pack, and that is slow and easy to skim. This app does a first read for them and writes a short note in a fixed format:

- a recommendation (`APPROVE-ELIGIBLE` or `DO NOT APPROVE`) derived from the gate results
- a gate summary and a check that the report's `packDigest` equals the digest computed by core
- the values and effective dates the pack contains, compared with the pack's own quotes
- risks and things the reviewer could not check

It saves reading time and states what was not checked. It does not replace the human decision.

## What it contributes

- Agent `rule-change-reviewer`
- Skill `rule-change-review`, which defines the fixed review note format

## Contract with Changeling Kit

- Input: a directory with `pack.json`, `gate-report.json` (a core `GateReport`: `schemaVersion` 1, `packDigest`, `gates[{id, status: pass|fail, message?}]`) and `pack-digest.txt` (digest computed by core).
- Output: one file, `review.md`, in the same directory.
- The app is not a runtime dependency of any Changeling Kit application. Approval is a separate human action and does not involve this app.

## Install (local)

Requires Kiro Crew with the `kirocrew` command available.

```
kirocrew app install <path-to-this-repo>
```

Crew refuses to enable a third-party app until you trust it: Settings, Security, Third-party apps, then trust `changeling-crew`. After that:

```
kirocrew app enable changeling-crew
```

Do not uninstall and reinstall to pick up changes: uninstalling revokes the trust grant. Use the dashboard's Update action instead.

## Usage

1. Put `pack.json`, `gate-report.json` and `pack-digest.txt` in one directory. Changeling Kit produces them.
2. Ask the `rule-change-reviewer` agent in Crew to review that directory.
3. Read `review.md` in the same directory. Writes to `**/review.md` are auto-approved. Any other write asks for approval.
4. Approve or reject with the Changeling Kit `approve` command. That step is separate and reruns all gates.

## Examples and evidence

`examples/s5/run-1`, `run-2` and `run-3` each hold a real Changeling Kit pack and gate report from spike S5 (historical replay, tax year 2025 standard deduction). Fixture provenance and report hashes are in `examples/s5/SOURCE.md`.

| Run | Input | Review recommendation |
|---|---|---|
| 1 | Unedited proposal | DO NOT APPROVE (citations gate failed) |
| 2 | Baseline pack, deliberate negative control | DO NOT APPROVE (ground-truth gate failed) |
| 3 | Human-corrected candidate | APPROVE-ELIGIBLE. This is not a pass for the unedited proposal. |

### How each review was produced

This is as reported by the developer. The repository does not contain logs that prove which tool produced each file.

- Runs 1 and 2: produced with `kiro-cli chat --agent`, using a copy of this agent whose skill resource pointed at this repo's `SKILL.md`. They did not go through the installed Crew app.
- Run 3: the original review was also produced with `kiro-cli`. A later review was produced with the installed Crew app.
- Before replacing the CLI review for run 3, the Crew app run read the existing CLI-produced `review.md`. The new review is therefore not an independent, from-scratch result.

### Both versions of run 3 are preserved in git history

- `f576dea`: `examples/s5/run-3/review.md` as produced by the CLI run (this commit also adds the aligned reviewer, the S5 fixtures and the runs 1 and 2 reviews).
- `f52cf21`: `examples/s5/run-3/review.md` replaced by the installed Crew app run.

To compare them:

```
git diff f576dea f52cf21 -- examples/s5/run-3/review.md
```

The current working tree shows the `f52cf21` version. The earlier version stays available with `git show f576dea:examples/s5/run-3/review.md`.

## Limits

- This is a feasibility spike. Three fixtures from one scenario were reviewed. That does not show the reviewer is accurate in general, and no accuracy measurement was made.
- Review output comes from a language model and can vary between runs and contain mistakes. Read it as advice.
- Tools: `fs_read` and `fs_write` only. Crew's governance empties `allowedTools`, so reads are not auto-approved. Writes to `**/review.md` are auto-approved through `toolsSettings`. Other writes need approval. This is an approval guard, not a hard deny. It is not a sandbox.
- The reviewer can only check a quote if the proposal points to a snapshot file it can read. The S5 packs cite snapshots by id and hash only, so the reviews state that they did not compare values with sources.
- A reviewer comment is advice. It is not a gate.
- The reviewer cannot authenticate gate results. A forged or edited report with an unchanged `packDigest` is not detectable here. Trust comes from the human `approve` command in Changeling Kit, which reruns all gates.
- `review.md` is advice. It is never an approval.

## License

The code, agent, skill and documentation in this repository are released under the MIT License. See LICENSE.

The license covers this project's own work only. Third-party source material keeps its original rights and terms. This includes the IRS publication text quoted in the S5 fixtures under examples/s5/. The MIT License does not relicense it.

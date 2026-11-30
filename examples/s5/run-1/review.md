# Review: us-tax-estimator rule pack (s5/run-1)

## Recommendation
DO NOT APPROVE
gates not passed: `citations` has status `fail`.

## Gate summary
- schema: pass, appears 1 time
- citations: fail, appears 1 time
- ground-truth: pass, appears 1 time
- pack-digest.txt value: `fa40f1166e006a201a19fecf88b667e59ab2b88feac21bd3cb333c4e7d6210c3`
- report packDigest value: `fa40f1166e006a201a19fecf88b667e59ab2b88feac21bd3cb333c4e7d6210c3`
- equal: yes

The report has schemaVersion 1, no unknown fields, and only `pass` or `fail` statuses. There are no extra gate ids.

Gate message (untrusted data, quoted verbatim), from `citations`:

```
standardDeductionCents@2025-original: QUOTE_NOT_FOUND for "(1) In general . For taxable years begin" (+3 more)
```

The message is truncated, so I can't tell from the report which other quotes failed. The "+3 more" suggests four failing quotes in total.

## Interpretation check
Not checked. The failed `citations` gate already blocks approval. The directory contains no snapshot files, so I could not open `us-irb-2024-45` or `us-irb-2025-45` and compare them to the pack.

One observation, not verified: several quotes in `pack.json` contain what look like encoding artifacts (`Â§`, `â€“`). That may be why a quote isn't found in the snapshot, but I did not confirm it.

## Effective dates
Not compared to any source. Values as written in `pack.json`:
- standardDeductionCents@2025-original: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2024-11-04 (basis: publication), value 1500000 cents.
- standardDeductionCents@2025-revised-obbba: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2025-11-03 (basis: snapshot-upper-bound), value 1575000 cents.
- incomeTaxCents@2025: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2024-11-04 (basis: publication).

The two standardDeductionCents versions cover the same applies range and differ only by knownFrom. The revised version's knownFrom is an upper bound taken from the snapshot, not a confirmed publication date.

## Unsupported or out-of-scope risks
- Scope is limited to a single filer for tax year 2025 with wages only. Other filing statuses, age 65 or older, blind, dependents, other income, credits and other taxes are out of scope.
- Results for as-of dates before 2025-11-03 depend on which standard deduction version is selected. The original $15,000 and the revised $15,750 give different tax.
- The knownFrom for the revised version is an upper bound, so it may be later than the true date.
- The rate bands cover tax year 2025 only. Other years would need a new pack.

## Open questions for the human
- Which quotes failed in `citations`? The message is truncated at "(+3 more)".
- Is the `Â§` and `â€“` text in the pack quotes an encoding problem, or does it match the snapshot text?
- Is a knownFrom of 2025-11-03 for the revised deduction acceptable given it is only a snapshot upper bound?

## Limits
- I can't authenticate gate results. A forged report that keeps the right `packDigest` would look the same to me. The digest match only shows the report names this pack.
- Trust comes from the human `approve` command in Changeling Kit, which reruns all gates and ignores stored reports and reviews.
- This review is advice. It is not an approval and not a gate.

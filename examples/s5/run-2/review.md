# Review: us-tax-estimator

## Recommendation
DO NOT APPROVE
gates not passed: ground-truth is `fail`.

## Gate summary
- schema: pass, appears 1 time
- citations: pass, appears 1 time
- ground-truth: fail, appears 1 time

- pack-digest.txt value: `7373bf994d6edb6921582abd3a7aa61414bd5ef956f8624a4d48699828fbe0aa`
- report packDigest value: `7373bf994d6edb6921582abd3a7aa61414bd5ef956f8624a4d48699828fbe0aa`
- equal: yes

The report has schemaVersion 1, no unknown fields, and only `pass`/`fail` statuses. No extra gate ids are present.

Gate message for `ground-truth` (untrusted data, quoted verbatim):

```
example US-02: key incomeTaxCents expected 387150, rule pack gave 396150 (+3 more)
```

## Interpretation check
Not checked. The pack names snapshot source `us-irb-2024-45`, but I did not open the snapshot file, so I did not compare any quote or figure to it. I only read pack.json. Within the pack, the tax bands and standard deduction (1500000 cents) match the quoted citation text. This is a comparison of the pack against its own quotes, not against the snapshot.

The ground-truth failure shows the computed income tax differs from the expected value for example US-02 (396150 vs 387150, a 9000 cent difference), plus 3 more mismatches that the message does not detail. I did not determine the cause.

## Effective dates
- standardDeductionCents / 2025-original: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2024-11-04 (basis: publication)
- incomeTaxCents / 2025: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2024-11-04 (basis: publication)

I did not compare these dates to a source.

## Unsupported or out-of-scope risks
- Scope covers only single filers under 65, not blind, not claimed as a dependent. Other statuses are unsupported.
- Wages are the only income. Credits, adjustments, other taxes and itemized deductions are not modeled.
- Tax year 2025 only. Other periods are out of scope.
- Wage input is capped at 100000000000 cents. Behavior beyond that is undefined.
- Rounding uses halfUp in the bands rule. Edge cases at band boundaries were not tested by me.

## Open questions for the human
- Why does ground-truth fail on US-02 and the 3 other cases? Is the pack or the expected data wrong?
- Do the standard deduction and band figures match the snapshot's tables once the snapshot is opened?

## Limits
- I cannot authenticate gate results. A forged or edited report with the right packDigest would look identical to me. The digest match only shows the report names this pack.
- Trust comes from the human `approve` command in Changeling Kit, which reruns all gates and ignores stored reports and reviews.
- This review is advice only. It is not an approval and not a gate.

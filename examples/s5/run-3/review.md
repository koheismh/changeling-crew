# Review: us-tax-estimator (tax year 2025, single filer, standard deduction)

## Recommendation
APPROVE-ELIGIBLE
gates passed

## Gate summary
- schema: pass, count 1
- citations: pass, count 1
- ground-truth: pass, count 1
- pack-digest.txt value: `0582b903a1ce02e0c147cb3e0557069edde33d9953b96941565be50a7d308c79`
- report packDigest value: `0582b903a1ce02e0c147cb3e0557069edde33d9953b96941565be50a7d308c79`
- equal: yes

The report has schemaVersion 1, no unknown fields, and only `pass` statuses. There are no extra gate ids. No gate has a `message`, so there is no gate message text to quote.

## Interpretation check
Not checked against sources. The pack cites snapshots `us-irb-2024-45` and `us-irb-2025-45` by sourceId and hash only. No snapshot file is named by path and none is in the input directory, so I did not open or compare any source. The passing `citations` gate only shows that the quotes exist in the snapshots. It does not show the pack reads them correctly.

What I compared inside pack.json (quote text against the pack's own values, not against a source file):
- standardDeductionCents / 2025-original is 1500000 cents ($15,000). The quote says $15,000 for unmarried individuals.
- standardDeductionCents / 2025-revised-obbba is 1575000 cents ($15,750). The quote says $15,750 for single individuals.
- incomeTaxCents / 2025 band limits are 1192500, 4847500, 10335000, 19730000, 25052500 and 62635000 cents, with rates 10%, 12%, 22%, 24%, 32%, 35% and 37%. These match the Table 3 quote text in the pack.
- I did not check the band base amounts in the quote (such as $1,192.50) against the bands expression, which computes from rates.

## Effective dates
- standardDeductionCents / 2025-original: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2024-11-04 (basis: publication).
- standardDeductionCents / 2025-revised-obbba: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2025-11-03 (basis: snapshot-upper-bound).
- incomeTaxCents / 2025: appliesFrom 2025-01-01, appliesTo 2025-12-31, knownFrom 2024-11-04 (basis: publication).

I did not compare any of these dates to a source. The 2025-revised-obbba knownFrom is an upper bound taken from the snapshot, so the real publication date may be earlier.

## Unsupported or out-of-scope risks
- The two standardDeductionCents versions cover the same period. Which one applies depends on the as-of (knownFrom) date. As-of dates before 2025-11-03 use $15,000. Dates from 2025-11-03 on use $15,750.
- Because 2025-11-03 is an upper bound, an as-of date between the true publication date and 2025-11-03 would wrongly get the original value.
- Scope is limited to single filers who are under 65, not blind and not claimed as a dependent. Other filing statuses, additional standard deduction amounts and the dependent deduction limit are not modeled.
- Wages are the only income. Credits, adjustments, other taxes, state tax and other income such as capital gains are not handled.
- Tax years other than 2025 are out of scope.

## Open questions for the human
- Should the knownFrom of 2025-11-03 for the revised deduction be replaced by the actual publication date of the source?
- incomeTaxCents (knownFrom 2024-11-04) references a deduction that changes at 2025-11-03. Is that intended for as-of dates before 2025-11-03?
- Has someone compared the pack's values and dates to the snapshot text? I did not.

## Limits
- I cannot authenticate gate results. A forged or edited report that keeps the right packDigest would look the same to me. The digest match only shows that the report names this pack.
- Trust comes from the human `approve` command in Changeling Kit. It reruns all gates and ignores stored reports and reviews.
- This review is advice only. It is not an approval and not a gate.

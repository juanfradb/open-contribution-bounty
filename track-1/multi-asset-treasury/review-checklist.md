# Review Checklist

Reviewers can use this checklist to evaluate submissions for issue #12.

## Correctness

- [ ] The submission uses `pallet_treasury` for treasury spend tracking.
- [ ] The submission uses `pallet_assets` or another FRAME fungibles backend for
  multiple local token classes.
- [ ] The submission separates treasury payout from governance voting.
- [ ] Voting with multiple asset classes is implemented through explicit
  allowlisting, not through arbitrary user-created assets.
- [ ] Asset voting power is converted into a common unit through documented
  rates.
- [ ] Vote balances are held, frozen, or otherwise prevented from being reused
  before the vote closes.
- [ ] Approved votes dispatch `pallet_treasury::spend` from a deliberately
  configured origin.
- [ ] Native payout is verified.
- [ ] Successful payout is followed by `check_status` for current treasury
  spend processing.
- [ ] Local asset payout is verified if claimed.
- [ ] Underfunded payout expectations match the Paymaster implementation.
- [ ] Deprecated treasury proposal/approval storage is not the main path.

## Economic Safety

- [ ] Newly created assets do not automatically gain governance power.
- [ ] Low-liquidity or high-supply assets cannot dominate without a cap.
- [ ] Rate updates are governance-controlled.
- [ ] Open votes are protected from later rate or supply changes, or the local
  demo clearly states that live values are a simplification.
- [ ] The spend origin has a bounded limit.
- [ ] Failed payouts are visible and recoverable through `check_status`, retry,
  or `void_spend`.

## Technical Depth

- [ ] The module explains `AssetKind`.
- [ ] The module explains `Paymaster`.
- [ ] The module explains `BalanceConverter`.
- [ ] The module explains treasury account funding.
- [ ] The module explains support versus approval thresholds.
- [ ] The module explains asset holds or freezes.
- [ ] The module distinguishes course simplifications from production economics.

## Learner Experience

- [ ] A learner can identify which runtime files usually change.
- [ ] Commands or test steps are sequenced from build to payout verification.
- [ ] Expected events and balance changes are explicit.
- [ ] Failure modes are concrete and actionable.
- [ ] Exercises extend the core implementation without changing the learning
  objective.

## Submission Quality

- [ ] Markdown renders cleanly.
- [ ] Code snippets are version-aware and do not claim to be drop-in for every
  SDK release.
- [ ] Links point to primary documentation where possible.
- [ ] The work is scoped to issue #12.
- [ ] The PR description states duplicate checks and validation performed before
  submission.

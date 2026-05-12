# Proof-of-Stake Review Checklist

Use this checklist to review learner submissions.

## Scope Review

- [ ] Submission covers direct self-staked PoS.
- [ ] Submission does not duplicate NPoS as the base lesson.
- [ ] Submission distinguishes staking from consensus.
- [ ] Submission explains block production and finality separately.

## Runtime Review

- [ ] `pallet_staking` is present.
- [ ] `pallet_session` is present.
- [ ] Block authoring pallet is present.
- [ ] GRANDPA is present.
- [ ] Balances and transaction payment are present.
- [ ] Offences and im-online are included only if taught.
- [ ] Sudo or governance is local-only or justified.
- [ ] Weights are generated or marked course-only.

## Genesis Review

- [ ] Initial validator accounts are endowed.
- [ ] Initial validator stake is bonded.
- [ ] Initial validators have session keys.
- [ ] Validator count matches lesson.
- [ ] Era and session periods are local-friendly.
- [ ] Sudo or governance key is documented.

## Functional Review

- [ ] Blocks are produced.
- [ ] Finality advances.
- [ ] New validator can bond.
- [ ] New validator can set session keys.
- [ ] New validator can call `validate`.
- [ ] New validator joins only after boundary.
- [ ] Bonded stake is locked.
- [ ] Rewards or reward events are observable.
- [ ] Unbonding respects bonding duration.
- [ ] Slashing behavior is tested if included.

## Documentation Review

- [ ] Commands are reproducible.
- [ ] Session key setup is explicit.
- [ ] Validator changes are not described as immediate.
- [ ] Production caveats are separated from local testing.
- [ ] References point to current staking and consensus docs.

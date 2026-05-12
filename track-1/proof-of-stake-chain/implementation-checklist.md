# Proof-of-Stake Implementation Checklist

Use this checklist when building the local PoS course chain.

## Planning

- [ ] Choose Polkadot SDK release.
- [ ] Choose Aura or BABE for block production.
- [ ] Choose GRANDPA for finality.
- [ ] Decide era length for fast local testing.
- [ ] Decide bonding duration for fast local testing.
- [ ] Decide validator count.
- [ ] Keep nominators out of the base lesson.
- [ ] Document how this differs from NPoS.

## Runtime

- [ ] Add `pallet_staking`.
- [ ] Add `pallet_session`.
- [ ] Add `pallet_authorship`.
- [ ] Add `pallet_aura` or `pallet_babe`.
- [ ] Add `pallet_grandpa`.
- [ ] Add `pallet_balances`.
- [ ] Add `pallet_timestamp`.
- [ ] Add `pallet_transaction_payment`.
- [ ] Add `pallet_offences` if slashing is taught.
- [ ] Add `pallet_im_online` if liveness is taught.
- [ ] Add sudo or governance for local recovery.
- [ ] Generate or document weights.

## Genesis

- [ ] Endow initial validator accounts.
- [ ] Bond initial validator stake.
- [ ] Configure validator intent.
- [ ] Configure session keys.
- [ ] Configure initial validator set.
- [ ] Configure sudo or governance key.
- [ ] Set local-friendly era and session periods.

## Node

- [ ] Wire consensus engine service.
- [ ] Wire GRANDPA finality service.
- [ ] Expose RPC for local testing.
- [ ] Document session key generation.
- [ ] Document key insertion command.
- [ ] Document multi-validator startup commands.

## Tests

- [ ] Genesis validators exist.
- [ ] Session keys match validators.
- [ ] Blocks are produced.
- [ ] GRANDPA finality advances.
- [ ] Validator can bond.
- [ ] Underfunded validator cannot bond.
- [ ] Validator can call `validate`.
- [ ] Validator joins after session or era boundary.
- [ ] Bonded funds are locked.
- [ ] Rewards are paid or events are emitted.
- [ ] Slashing hook works if included.
- [ ] Unbonding and withdrawal timing work.

## Course Material

- [ ] Explain stake versus session keys.
- [ ] Explain validator set changes.
- [ ] Explain eras and sessions.
- [ ] Explain reward destination.
- [ ] Explain slashing at high level.
- [ ] Explain why sudo force calls are local-only.
- [ ] Explain production caveats.

## Submission Checks

- [ ] Run Markdown linting for all added docs.
- [ ] Run whitespace check.
- [ ] Run ASCII scan.
- [ ] Check every reference link returns HTTP 200.
- [ ] Re-check issue comments and open PRs before submitting.

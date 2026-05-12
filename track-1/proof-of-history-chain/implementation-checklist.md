# Proof-of-History Implementation Checklist

Use this checklist when building the experimental PoH course chain.

## Planning

- [ ] Choose Aura or manual-seal for block production.
- [ ] Decide whether GRANDPA finality is included.
- [ ] Choose initial PoH seed.
- [ ] Choose hash function.
- [ ] Choose max steps per block.
- [ ] Decide whether data mixing is included.
- [ ] Document that PoH is not standalone consensus.

## Runtime

- [ ] Add `pallet_poh_clock`.
- [ ] Add storage for current hash.
- [ ] Add storage for current tick.
- [ ] Add max steps config.
- [ ] Add `submit_checkpoint`.
- [ ] Add accepted checkpoint event.
- [ ] Add errors for zero steps, too many steps, bad checkpoint, and overflow.
- [ ] Add bounded weight model.
- [ ] Add genesis config for seed and max steps.

## Node Helper

- [ ] Read current hash.
- [ ] Read current tick.
- [ ] Compute sequential hashes off-chain.
- [ ] Mix block data at deterministic position if enabled.
- [ ] Submit checkpoint extrinsic.
- [ ] Log accepted tick and hash.

## Tests

- [ ] Genesis initializes hash and tick.
- [ ] Valid checkpoint updates hash.
- [ ] Valid checkpoint increments tick.
- [ ] Invalid checkpoint fails.
- [ ] Zero steps fail.
- [ ] Too many steps fail.
- [ ] Tick overflow fails.
- [ ] Mixed data changes checkpoint.
- [ ] Wrong mix fails.
- [ ] Weight scales with step count.

## Advanced Digest Path

- [ ] Define pre-runtime digest format.
- [ ] Include checkpoint in block header digest.
- [ ] Verify checkpoint during block import.
- [ ] Reject invalid digest.
- [ ] Keep this separate from the base course.

## Submission Checks

- [ ] Run Markdown linting for all added docs.
- [ ] Run whitespace check.
- [ ] Run ASCII scan.
- [ ] Check every reference link returns HTTP 200.
- [ ] Re-check issue comments and open PRs before submitting.

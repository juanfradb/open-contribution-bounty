# Parachain Implementation Checklist

Use this checklist when building the course parachain.

## Planning

- [ ] Choose the target Polkadot SDK release.
- [ ] Choose local para id.
- [ ] Confirm para id is unused in the local network.
- [ ] Choose relay chain binary and chain spec.
- [ ] Choose whether to use parachain template node or Polkadot Omni Node.
- [ ] Decide whether XCM is in scope for the first lesson.
- [ ] Decide whether production deployment covers coretime or local testing only.

## Runtime

- [ ] Start from the Polkadot SDK parachain template.
- [ ] Keep `frame_system`.
- [ ] Keep `pallet_timestamp`.
- [ ] Keep `pallet_balances`.
- [ ] Keep `pallet_transaction_payment`.
- [ ] Keep `cumulus_pallet_parachain_system`.
- [ ] Keep collator authoring support such as Aura.
- [ ] Add XCM and message queue pallets only if the lesson teaches them.
- [ ] Add course custom pallet.
- [ ] Add bounded storage for all learner-added data.
- [ ] Add events and errors for course custom pallet.
- [ ] Add weights or explain placeholder weights as course-only.

## Chain Spec

- [ ] Generate plain parachain chain spec.
- [ ] Review para id in plain spec.
- [ ] Review bootnodes and authorities.
- [ ] Review sudo or governance key.
- [ ] Convert plain spec to raw spec.
- [ ] Store relay and parachain specs under course config path.
- [ ] Document that chain spec is for genesis, not runtime upgrades.

## Relay Registration

- [ ] Build runtime Wasm.
- [ ] Export genesis state.
- [ ] Export validation code.
- [ ] Register para id on local relay chain.
- [ ] Register genesis state.
- [ ] Register validation code.
- [ ] Confirm relay chain accepts registration.

## Zombienet

- [ ] Define relay chain with at least two validators.
- [ ] Define parachain id matching the chain spec.
- [ ] Define at least one collator.
- [ ] Assign unique RPC ports.
- [ ] Use correct collator binary path.
- [ ] Use correct relay binary path.
- [ ] Spawn the network.
- [ ] Save logs for debugging.

## Verification

- [ ] Relay chain produces blocks.
- [ ] Collator connects to relay validators.
- [ ] Parachain produces blocks.
- [ ] Parachain finalized head advances.
- [ ] Candidate inclusion appears in logs or events.
- [ ] Balance transfer works.
- [ ] Course custom pallet call works.
- [ ] Fees are charged.
- [ ] Runtime upgrade path works in local network.

## Production Notes

- [ ] Replace local sudo registration with network onboarding flow.
- [ ] Explain coretime requirement.
- [ ] Explain collator key management.
- [ ] Explain monitoring and alerting.
- [ ] Explain runtime upgrade governance.
- [ ] Explain XCM asset and origin filters before production use.

## Submission Checks

- [ ] Run Markdown linting for all added docs.
- [ ] Run whitespace check.
- [ ] Run ASCII scan.
- [ ] Check every reference link returns HTTP 200.
- [ ] Re-check issue comments and open PRs before submitting.

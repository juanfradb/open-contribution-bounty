# PVM Review Checklist

Use this checklist to review learner submissions.

## Scope Review

- [ ] Submission states `pallet_revive` is experimental.
- [ ] Submission does not claim full runtime Wasm executor replacement.
- [ ] Submission explains the difference between PVM contracts and runtime
      execution.
- [ ] Submission explains JAM/PVM relation without overstating readiness.

## Runtime Review

- [ ] `pallet_revive` is included in the runtime.
- [ ] Runtime compiles.
- [ ] Metadata exposes revive calls.
- [ ] Currency and balance config are defined.
- [ ] Storage deposits are defined.
- [ ] Upload and instantiate origins are intentional.
- [ ] Address mapping mode is intentional.
- [ ] Chain id is explicit when EVM compatibility is enabled.
- [ ] Gas scale and fee conversion are documented.
- [ ] Memory limits are configured.
- [ ] `DebugEnabled` is local-only or justified.
- [ ] Weights are generated or marked course-only.

## Contract Review

- [ ] `solc` and `resolc` versions are documented.
- [ ] Contract compiles to PolkaVM-compatible output.
- [ ] Code upload succeeds.
- [ ] Instantiation succeeds.
- [ ] Contract call succeeds.
- [ ] State change is observed.
- [ ] Storage deposit is charged.
- [ ] Refcount or code removal behavior is explained.

## Negative Tests

- [ ] Invalid code upload fails.
- [ ] Low gas or weight fails.
- [ ] Insufficient storage deposit fails.
- [ ] Missing account mapping fails when explicit mapping is used.
- [ ] EVM bytecode fails when disabled.
- [ ] Known EVM semantic differences are documented.

## Documentation Review

- [ ] Current Polkadot and docs.rs references are included.
- [ ] Compiler commands are tied to a version or marked as placeholders.
- [ ] Production warnings are visible.
- [ ] Runtime executor research extension is clearly separated.
- [ ] Common mistakes section warns against confusing `pallet_contracts` and
      `pallet_revive`.

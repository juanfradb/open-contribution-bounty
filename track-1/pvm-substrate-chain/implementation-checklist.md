# PVM Implementation Checklist

Use this checklist when building the experimental course chain.

## Planning

- [ ] Choose Polkadot SDK release.
- [ ] Confirm `pallet_revive` version.
- [ ] Confirm `resolc` version.
- [ ] Confirm `solc` version supported by `resolc`.
- [ ] Decide whether EVM bytecode upload is enabled.
- [ ] Decide whether explicit or automatic account mapping is used.
- [ ] Mark course as experimental.
- [ ] Separate contract-level PVM from runtime-executor replacement research.

## Runtime

- [ ] Start from a minimal Substrate or parachain template.
- [ ] Add `pallet-revive` dependency.
- [ ] Add `pallet_revive` to `construct_runtime!`.
- [ ] Configure currency and balance types.
- [ ] Configure storage deposit constants.
- [ ] Configure code hash lockup deposit percent.
- [ ] Configure upload origin.
- [ ] Configure instantiate origin.
- [ ] Configure address mapper.
- [ ] Configure chain id.
- [ ] Configure gas scale and native-to-ETH ratio if EVM compatibility is used.
- [ ] Configure runtime and PVF memory limits.
- [ ] Configure `DebugEnabled` for local debugging only.
- [ ] Configure production `WeightInfo` or clearly mark placeholders.
- [ ] Expose required runtime APIs.

## Contract Tooling

- [ ] Install `solc`.
- [ ] Install `resolc`.
- [ ] Check compiler versions.
- [ ] Compile a minimal Solidity contract.
- [ ] Save the generated PolkaVM artifact.
- [ ] Record exact command used for the chosen compiler release.

## Contract Lifecycle

- [ ] Start local node.
- [ ] Fund deployer account.
- [ ] Map account if explicit mapping is used.
- [ ] Upload code.
- [ ] Capture code hash.
- [ ] Instantiate from code hash.
- [ ] Call contract.
- [ ] Read state.
- [ ] Remove code only when refcount permits.

## Tests

- [ ] Node builds.
- [ ] Metadata exposes revive calls.
- [ ] `upload_code` succeeds with valid PolkaVM blob.
- [ ] Invalid blob fails.
- [ ] `instantiate` succeeds.
- [ ] `call` changes contract state.
- [ ] Low gas or weight fails.
- [ ] Insufficient storage deposit fails.
- [ ] Account mapping behavior is tested.
- [ ] EVM bytecode behavior is tested if enabled.
- [ ] Host tracing instructions work in local mode.

## Research Extension

- [ ] List missing components for full PVM runtime executor replacement.
- [ ] Do not claim production readiness.
- [ ] Explain JAM relation at a high level.
- [ ] Explain metering versus benchmarking open questions.
- [ ] Explain consensus-critical test requirements.

## Submission Checks

- [ ] Run Markdown linting for all added docs.
- [ ] Run whitespace check.
- [ ] Run ASCII scan.
- [ ] Check every reference link returns HTTP 200.
- [ ] Re-check issue comments and open PRs before submitting.

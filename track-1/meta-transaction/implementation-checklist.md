# Meta Transaction Implementation Checklist

Use this checklist when building the course runtime.

## Before Coding

- [ ] Confirm target Polkadot SDK revision and extension names.
- [ ] Confirm whether the runtime uses `CheckEra` or `CheckMortality`.
- [ ] Confirm whether the runtime uses `CheckMetadataHash`.
- [ ] Read `pallet_meta_tx` docs and mock tests.
- [ ] Read `pallet_verify_signature` docs.
- [ ] Decide which call learners will relay in the lesson.
- [ ] Decide how signer accounts keep provider references and nonces.

## Dependencies

- [ ] Add `pallet-meta-tx` to runtime dependencies.
- [ ] Add `pallet-verify-signature` to runtime dependencies.
- [ ] Add `frame-metadata-hash-extension` if the runtime uses metadata hash
      checking.
- [ ] Enable matching `runtime-benchmarks` features for all new pallets.
- [ ] Regenerate `Cargo.lock` if the course includes a runnable workspace.

## Runtime Wiring

- [ ] Add `MetaTx: pallet_meta_tx` to `construct_runtime!`.
- [ ] Add `VerifySignature: pallet_verify_signature` to `construct_runtime!`.
- [ ] Configure `pallet_verify_signature::Config`.
- [ ] Configure `pallet_meta_tx::Config`.
- [ ] Provide production `WeightInfo` types.
- [ ] Use `pallet_meta_tx::WeightlessExtension<Runtime>` only for benchmarks.
- [ ] Add generated weight modules for both pallets.

## Meta Transaction Extensions

- [ ] Start the signer-side tuple with
      `pallet_verify_signature::VerifySignature<Runtime>`.
- [ ] Include `pallet_meta_tx::MetaTxMarker<Runtime>`.
- [ ] Include `CheckNonZeroSender`.
- [ ] Include `CheckSpecVersion`.
- [ ] Include `CheckTxVersion`.
- [ ] Include `CheckGenesis`.
- [ ] Include `CheckEra` or `CheckMortality`.
- [ ] Include `CheckNonce`.
- [ ] Include `CheckMetadataHash` when the runtime uses metadata hash checks.
- [ ] Do not include `ChargeTransactionPayment` in the signer-side tuple.
- [ ] Keep the extension order identical between signer, relayer, and runtime.

## Relayer Flow

- [ ] Build the target `RuntimeCall`.
- [ ] Build signer-side bare extensions with current nonce and era.
- [ ] Sign the payload with the signer key.
- [ ] Create `pallet_meta_tx::MetaTxFor::<Runtime>`.
- [ ] Encode the meta transaction for off-chain sharing.
- [ ] Decode it on the relayer side.
- [ ] Build `RuntimeCall::MetaTx(pallet_meta_tx::Call::dispatch { ... })`.
- [ ] Set `meta_tx_encoded_len` to the encoded size of the meta transaction.
- [ ] Submit the outer transaction signed by the relayer.

## Tests

- [ ] Happy path dispatches inner call as signer.
- [ ] Relayer pays outer fee.
- [ ] Signer does not pay outer fee.
- [ ] Invalid signer signature fails.
- [ ] Wrong signer account fails.
- [ ] Modified call fails signature verification.
- [ ] Modified extension tuple fails signature verification.
- [ ] Replay fails after nonce changes.
- [ ] Expired era fails.
- [ ] Wrong genesis or metadata hash fails.
- [ ] Relayer with insufficient balance is rejected before inner dispatch.
- [ ] Large payload weight and length are charged correctly.

## Course Material

- [ ] Explain current upstream status and Westend parachain availability.
- [ ] Explain why Westend Relay Chain is not the current target.
- [ ] Explain signer, relayer, outer transaction, and inner meta transaction.
- [ ] Explain replay protection and provider reference requirements.
- [ ] Explain wallet and signer compatibility limits.
- [ ] Include a diagram or step list for the two-layer flow.
- [ ] Include a debugging section for bad proofs, nonce errors, and fee errors.
- [ ] Include exact commands for running the lesson tests.

## Submission Checks

- [ ] Run Markdown linting for all added docs.
- [ ] Run whitespace check.
- [ ] Run ASCII scan if repository style requires ASCII.
- [ ] Check every reference link returns HTTP 200.
- [ ] Re-check issue comments and open PRs before submitting.

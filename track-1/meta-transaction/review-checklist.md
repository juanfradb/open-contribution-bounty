# Meta Transaction Review Checklist

Use this checklist to review learner submissions.

## Runtime Review

- [ ] `pallet_meta_tx` is included in the runtime.
- [ ] `pallet_verify_signature` is included in the runtime.
- [ ] `pallet_meta_tx::Config::Extension` is a signer-side extension tuple.
- [ ] `pallet_verify_signature::VerifySignature` is first in the tuple.
- [ ] `MetaTxMarker` is present.
- [ ] Nonce, era, genesis, spec version, and tx version checks are present.
- [ ] Metadata hash check is present if the runtime supports it.
- [ ] Fee charging is not part of the signer-side meta transaction tuple.
- [ ] Runtime uses real generated weights outside benchmark-only code.

## Flow Review

- [ ] Signer constructs the target call off-chain.
- [ ] Signer signs call, extension version, extension tuple, and implicit data.
- [ ] Relayer wraps the signed meta transaction in `MetaTx::dispatch`.
- [ ] `meta_tx_encoded_len` matches actual encoded size.
- [ ] Inner call is dispatched with signer origin.
- [ ] Outer transaction is signed and paid by relayer.
- [ ] Events prove signer origin, not relayer origin, for the inner call.

## Security Review

- [ ] Replay of the same payload fails.
- [ ] Signature cannot be reused for another call.
- [ ] Signature cannot be reused on another chain.
- [ ] Signature cannot be reused across runtime metadata changes.
- [ ] Immortal payloads are rejected or explicitly limited to tests.
- [ ] Signer account nonce is durable and cannot be reset without review.
- [ ] Relayer policy rejects calls outside lesson scope.
- [ ] Relayer policy checks payload length and fee risk before submission.

## Test Review

- [ ] Happy path passes.
- [ ] Invalid signature test passes.
- [ ] Wrong signer test passes.
- [ ] Replay test passes.
- [ ] Expired era test passes.
- [ ] Wrong genesis or metadata hash test passes.
- [ ] Relayer insufficient balance test passes.
- [ ] Fee assertion proves relayer paid.
- [ ] Balance assertion proves signer did not pay the outer fee.

## Documentation Review

- [ ] Docs distinguish current `pallet_meta_tx` from old custom pallet designs.
- [ ] Docs mention current Westend parachain support.
- [ ] Docs do not claim current Westend Relay Chain support.
- [ ] Docs explain wallet and signer compatibility risks.
- [ ] Docs explain why `MetaTxMarker` exists.
- [ ] Docs explain why signer-side fee charging is excluded.
- [ ] References point to current Polkadot SDK and docs.rs pages.

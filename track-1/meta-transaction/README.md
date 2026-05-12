# Substrate Blockchain With Meta Transactions

This module guides learners through adding meta transaction support to a
Polkadot SDK based chain. The target behavior is simple: Alice authorizes a
call, Bob relays it, Bob pays the transaction fee, and the runtime dispatches
the inner call as Alice only if Alice signed the exact payload.

## Learning Outcomes

After completing this module, learners should be able to:

- Explain signer, relayer, outer transaction, and inner meta transaction roles.
- Add `pallet_meta_tx` and `pallet_verify_signature` to a FRAME runtime.
- Configure the signer-side meta transaction extension pipeline.
- Build and relay a `MetaTx` payload through `MetaTx::dispatch`.
- Test replay protection, signature binding, fee charging, and wallet limits.

## Current SDK State

The original bounty reference points to the Polkadot SDK vision issue for meta
transactions. Since then, upstream work landed in Polkadot SDK:

- `pallet_meta_tx` enables a relayer to submit a regular transaction that calls
  `meta_tx.dispatch(meta_tx, meta_tx_encoded_len)`.
- `pallet_verify_signature::VerifySignature` validates the signer signature
  against the target call and the rest of the meta transaction extension
  pipeline.
- The feature was merged in Polkadot SDK PR 6428.
- Westend Asset Hub, Collectives, Coretime, and People runtimes received meta
  transaction support in PR 11469.
- Westend Relay Chain support was removed later in PR 11668, so examples should
  target parachain runtimes unless the relay chain re-enables it.

This course therefore teaches the current pallet-based design, not a custom
legacy relayer pallet.

## Architecture

Meta transaction support has two layers.

The outer layer is a normal signed extrinsic submitted by the relayer. It uses
the runtime transaction extension pipeline and pays fees through the normal
transaction payment path.

The inner layer is the signer's meta transaction payload. It contains:

- the target runtime call;
- an extension version;
- a configured meta transaction extension tuple;
- `VerifySignature`, which binds the signer account and signature to that
  payload.

The runtime receives the inner payload as an argument to
`MetaTx::dispatch`. The pallet validates the meta transaction extensions,
dispatches the target call with the signer as origin, and emits the dispatch
result. The relayer pays for the outer transaction regardless of whether the
inner call succeeds.

## Runtime Setup

Add these pallets to the runtime:

```rust
construct_runtime!(
    pub enum Runtime {
        System: frame_system,
        Balances: pallet_balances,
        TransactionPayment: pallet_transaction_payment,
        MetaTx: pallet_meta_tx,
        VerifySignature: pallet_verify_signature,
    }
);
```

The signer-side extension tuple should include signature verification, a domain
separator marker, and the same safety checks that make the authorization valid
only for the intended chain and lifetime. Current Westend parachain runtimes use
this shape:

```rust
pub type MetaTxExtension = (
    pallet_verify_signature::VerifySignature<Runtime>,
    pallet_meta_tx::MetaTxMarker<Runtime>,
    frame_system::CheckNonZeroSender<Runtime>,
    frame_system::CheckSpecVersion<Runtime>,
    frame_system::CheckTxVersion<Runtime>,
    frame_system::CheckGenesis<Runtime>,
    frame_system::CheckEra<Runtime>,
    frame_system::CheckNonce<Runtime>,
    frame_metadata_hash_extension::CheckMetadataHash<Runtime>,
);

impl pallet_meta_tx::Config for Runtime {
    type WeightInfo = weights::pallet_meta_tx::WeightInfo<Runtime>;
    type RuntimeEvent = RuntimeEvent;

    #[cfg(not(feature = "runtime-benchmarks"))]
    type Extension = MetaTxExtension;

    #[cfg(feature = "runtime-benchmarks")]
    type Extension = pallet_meta_tx::WeightlessExtension<Runtime>;
}

impl pallet_verify_signature::Config for Runtime {
    type Signature = MultiSignature;
    type AccountIdentifier = MultiSigner;
    type WeightInfo = weights::pallet_verify_signature::WeightInfo<Runtime>;

    #[cfg(feature = "runtime-benchmarks")]
    type BenchmarkHelper = ();
}
```

For older SDK revisions, examples may use `CheckMortality` instead of
`CheckEra`. Match the exact extension types used by the runtime version being
taught.

Do not blindly copy the outer transaction extension tuple. The signer-side meta
transaction tuple should not charge transaction fees. The relayer pays through
the outer extrinsic's normal `TransactionPayment` path.

## Call Flow

1. Signer selects a target `RuntimeCall`, such as
   `System::remark_with_event` or a dApp pallet call.
2. Signer builds the meta transaction extension tuple with nonce, era, genesis,
   runtime version, metadata hash, and `MetaTxMarker`.
3. Signer signs the encoded tuple of extension version, call, extensions, and
   implicit extension data.
4. Signer wraps the call and signed extension tuple in `MetaTx`.
5. Signer sends the encoded `MetaTx` payload to a relayer off-chain.
6. Relayer checks expected profit, target call, fee risk, and payload size.
7. Relayer submits a normal signed extrinsic calling `MetaTx::dispatch`.
8. Runtime validates the signer payload and dispatches the inner call as signer.
9. Relayer pays the outer fee. Signer balance is unchanged unless the inner call
   itself moves signer funds.

Minimal test-style shape:

```rust
let meta_tx = pallet_meta_tx::MetaTxFor::<Runtime>::new(
    target_call.clone(),
    META_EXTENSION_VERSION,
    meta_tx_extension,
);

let dispatch_call = RuntimeCall::MetaTx(pallet_meta_tx::Call::dispatch {
    meta_tx: Box::new(meta_tx.clone()),
    meta_tx_encoded_len: meta_tx.encoded_size() as u32,
});
```

## Security Requirements

### Signature Binding

The signer signature must cover the target call and all signer-side extension
data. A signature for one call must fail if reused with a different call,
different nonce, different era, different genesis hash, or different metadata
hash.

### Replay Protection

Use `CheckNonce` for signer replay protection. The signer account must have a
provider reference, normally by existing above existential deposit or by a
runtime-specific account onboarding policy. Without durable signer account
state, nonce-based replay protection cannot be trusted.

### Domain Separation

Use `MetaTxMarker`. It adds meta transaction context so that a meta transaction
signature cannot be treated as a regular transaction signature.

### Mortality

Use `CheckEra` or `CheckMortality`, depending on the SDK revision. Avoid
immortal meta transactions in production examples unless the lesson explicitly
demonstrates replay risk.

### Metadata Awareness

`CheckMetadataHash` helps bind the signed payload to runtime metadata. Current
forum discussion notes that signer-side meta transaction extension metadata is
not exposed as cleanly as regular transaction extension metadata. Treat wallet
support as a compatibility requirement, not an assumption.

### Relayer Risk

The relayer pays the outer fee even if inner validation or dispatch fails.
Relayers should inspect:

- whether `meta_tx_encoded_len` matches the encoded payload size;
- whether the target call is allowed by policy;
- whether the signer has the expected nonce and account state;
- whether the payload is still within its era;
- whether any promised reimbursement is part of an atomic inner call.

## Testing Plan

Build tests from the pallet mock and then adapt to the target runtime.

1. Happy path:
   - Alice signs a harmless call.
   - Bob relays it through `MetaTx::dispatch`.
   - Event shows the call ran as Alice.
   - Alice's balance is unchanged except for inner-call effects.
   - Bob's balance decreases by the fee.

2. Invalid signer signature:
   - Charlie signs while the payload claims Alice.
   - Dispatch fails with bad proof.
   - Bob still pays the outer fee.

3. Replay:
   - Submit the same meta transaction twice.
   - First dispatch succeeds.
   - Second dispatch fails because Alice's nonce changed.

4. Wrong chain or metadata:
   - Change genesis, runtime version, or metadata hash input.
   - Signature verification fails.

5. Expired era:
   - Advance past the mortality window.
   - Relayer submission fails validation.

6. Relayer fee failure:
   - Bob lacks funds for the outer transaction.
   - Transaction pool rejects the outer transaction before meta dispatch.

7. Block weight and encoded length:
   - Increase payload size.
   - Confirm `meta_tx_encoded_len` is used for weight accounting.

## Learner Exercise

Implement a small `pallet_sponsored_remarks` pallet with a single call:

```rust
remark_for_course(Vec<u8>)
```

Then prove it works through meta transactions:

- Alice signs `remark_for_course(b"hello")`.
- Bob relays `MetaTx::dispatch`.
- The event sender is Alice.
- Alice does not pay the outer transaction fee.
- Replaying the same payload fails.

## Common Mistakes

- Treating `pallet_proxy` or `pallet_utility::as_derivative` as meta
  transactions. Those are useful tools but do not by themselves make a relayer
  pay for a signed user's call.
- Omitting `CheckNonce`, which enables replay.
- Omitting genesis or metadata checks, which weakens cross-chain and
  cross-runtime replay protection.
- Including fee charging in the signer-side meta transaction extensions. Fees
  belong to the relayer's outer transaction.
- Assuming all wallets can sign meta transaction payloads today. Test the exact
  signer stack the course recommends.
- Using immortal payloads in production without explaining the replay model.

## References

- [Polkadot SDK vision issue: meta transaction](https://github.com/paritytech/polkadot-sdk/issues/266)
- [Polkadot SDK RFC: meta transaction implementation](https://github.com/paritytech/polkadot-sdk/issues/4123)
- [Polkadot SDK PR 6428: FRAME meta transaction](https://github.com/paritytech/polkadot-sdk/pull/6428)
- [Polkadot SDK PR 11469: Westend parachain support](https://github.com/paritytech/polkadot-sdk/pull/11469)
- [Polkadot SDK PR 11668: Westend relay removal](https://github.com/paritytech/polkadot-sdk/pull/11668)
- [pallet-meta-tx docs](https://docs.rs/pallet-meta-tx/latest/pallet_meta_tx/)
- [pallet-meta-tx Config docs](https://docs.rs/pallet-meta-tx/latest/pallet_meta_tx/pallet/trait.Config.html)
- [pallet-verify-signature docs](https://docs.rs/pallet-verify-signature/latest/pallet_verify_signature/)
- [Polkadot transaction docs](https://docs.polkadot.com/reference/parachains/blocks-transactions-fees/transactions/)
- [Polkadot forum: meta transactions support for Polkadot](https://forum.polkadot.network/t/meta-transactions-support-for-polkadot/17551)

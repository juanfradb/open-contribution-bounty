# Parachain Review Checklist

Use this checklist to review learner submissions.

## Architecture Review

- [ ] Submission distinguishes solo chain from parachain.
- [ ] Relay chain and parachain roles are accurate.
- [ ] Collator role is accurate.
- [ ] Relay-chain validator role is accurate.
- [ ] Shared security is attributed to the relay chain.
- [ ] Course uses current coretime language, not slot-auction language.

## Runtime Review

- [ ] `cumulus_pallet_parachain_system` is present.
- [ ] Para id is configured consistently.
- [ ] Runtime includes block authoring support.
- [ ] Runtime includes transaction payment.
- [ ] Custom course pallet uses bounded storage.
- [ ] Events identify the correct origin.
- [ ] Weights are generated or explicitly course-only.
- [ ] XCM filters are explicit if XCM is included.

## Chain Spec Review

- [ ] Plain spec is human-readable and reviewed.
- [ ] Raw spec is generated from plain spec.
- [ ] Para id matches runtime and Zombienet config.
- [ ] Authorities are local-only for a local course network.
- [ ] Sudo or governance key is documented.
- [ ] Docs do not require a new chain spec for runtime upgrade.

## Network Review

- [ ] Zombienet starts relay validators.
- [ ] Zombienet starts parachain collator.
- [ ] Ports do not conflict.
- [ ] Collator syncs relay chain.
- [ ] Parachain blocks are authored.
- [ ] Relay chain includes parachain candidates.
- [ ] Logs are included for failed startup cases.

## Functional Review

- [ ] Balance transfer succeeds on parachain RPC.
- [ ] Custom course pallet call succeeds.
- [ ] Custom pallet event is emitted.
- [ ] Transaction fee is charged.
- [ ] Runtime upgrade path is tested in local network.
- [ ] Para id mismatch negative test is documented or tested.

## Documentation Review

- [ ] Setup steps are reproducible.
- [ ] Version placeholders are explicit.
- [ ] Current official Polkadot docs are referenced.
- [ ] Production caveats are separated from local testing.
- [ ] Common mistakes section covers para id mismatch and missing relay chain.

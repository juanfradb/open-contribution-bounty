# Polkadot-Compatible Substrate Parachain

This module guides learners through building a Polkadot SDK parachain: a
Substrate-based layer 1 that connects to a relay chain, uses relay-chain
validators for shared security, and runs its own runtime logic in parallel with
other parachains.

## Learning Outcomes

After completing this module, learners should be able to:

- Explain relay chain, parachain, collator, validator, PoV, and coretime roles.
- Start from the Polkadot SDK parachain template.
- Identify the Cumulus runtime pieces that make a chain parachain-capable.
- Generate plain and raw chain specifications with a stable para id.
- Run a local relay chain plus parachain collator with Zombienet.
- Verify relay-chain inclusion, collator block production, and runtime upgrades.

## Current Network Model

Older resources describe parachain slots, lease auctions, and crowdloans.
Current Polkadot docs and wiki material describe Agile Coretime as the active
model. Course material should therefore teach this split:

- In local development, register a para id with a test relay chain.
- In production, obtain coretime for the parachain workload.
- Do not teach slot auctions or crowdloans as the current launch path.

The technical chain build is still the same core idea: the parachain provides
validation code and genesis state to the relay chain, collators produce
candidate blocks, and relay-chain validators validate those candidates.

## Architecture

A parachain has two major parts.

The client is the node binary. It handles networking, database, RPC, block
authoring, relay-chain syncing, and collator services.

The runtime is the Wasm state transition function. It defines balances,
transaction payment, governance, XCM, and custom pallets. The runtime is stored
on-chain and can be upgraded through runtime governance or sudo in a course
network.

Cumulus connects those pieces to Polkadot. It provides:

- `cumulus_pallet_parachain_system` for relay-chain validation data and
  parachain block inclusion;
- collator consensus glue for producing parachain candidates;
- relay-chain interface code for talking to the backing relay chain;
- XCM queue pallets for cross-chain messages;
- validation code exported to the relay chain.

## Template Setup

Use the Polkadot SDK parachain template for the course baseline. It is already
structured as a parachain runtime and collator node, which keeps the lesson
focused on the integration points rather than bootstrapping every file.

Expected repository shape:

```text
runtime/
node/
chainspec/
zombienet/
```

The course should teach learners to inspect these files first:

- runtime `construct_runtime!` for Cumulus and FRAME pallets;
- node service code for relay-chain and collator startup;
- chain spec or genesis preset for para id and initial authorities;
- Zombienet config for relay validators and collator topology.

## Runtime Requirements

A minimal parachain runtime should include:

- `frame_system`;
- `pallet_timestamp`;
- `pallet_balances`;
- `pallet_transaction_payment`;
- `pallet_sudo` or a small governance path for the course;
- `cumulus_pallet_parachain_system`;
- an authoring pallet such as Aura for local collator production;
- Cumulus Aura extension support when the template uses Aura;
- XCM queue and message queue pallets if the course includes cross-chain
  messaging.

The exact pallet names vary by Polkadot SDK release and template revision, so
the course should explain purpose first and point learners to the current
template implementation for exact imports.

## Para Id and Chain Spec

The para id is the identity of the parachain from the relay chain's point of
view. It must be consistent across:

- runtime parachain info;
- chain spec genesis config;
- collator command arguments;
- relay-chain registration;
- Zombienet network config.

Use a local para id such as `1000` for the lesson unless the local relay chain
already reserves it.

Teach both chain spec forms:

- Plain chain spec: human-readable JSON used for review and customization.
- Raw chain spec: encoded spec used by nodes at genesis.

The chain spec is a genesis artifact. Runtime upgrades after launch do not need
a new chain spec.

## Local Network

The fastest course feedback loop is a local relay chain with two validators and
one parachain collator.

Minimal Zombienet topology:

```toml
[settings]
timeout = 1000
provider = "native"

[relaychain]
chain_spec_path = "./configs/relay-local.json"
default_command = "./bin/polkadot"

[[relaychain.nodes]]
name = "alice"
validator = true
rpc_port = 9944

[[relaychain.nodes]]
name = "bob"
validator = true
rpc_port = 9945

[[parachains]]
id = 1000

[[parachains.collators]]
name = "collator01"
command = "./target/release/parachain-template-node"
rpc_port = 9988
```

Run:

```sh
zombienet spawn network.toml --provider native
```

Expected result:

- relay-chain validators produce relay blocks;
- collator syncs relay chain and parachain state;
- parachain blocks appear on the collator RPC;
- relay-chain logs show parachain candidate backing and inclusion.

## Registration Flow

A local relay chain can be configured by Zombienet or manually registered. A
manual registration lesson should cover:

1. Build the parachain runtime Wasm.
2. Export or generate genesis state.
3. Export validation code.
4. Register para id, genesis state, and validation code on the relay chain.
5. Start the collator with the same para id and chain spec.
6. Confirm the collator starts authoring after the relay chain accepts the para.

For production, replace the local registration section with coretime and network
deployment steps. Do not imply that a local sudo registration is a mainnet
launch procedure.

## Verification

Use these checks before considering the lesson complete.

1. Node health:
   - relay validators are peers;
   - collator is connected to relay validators;
   - collator RPC is reachable.

2. Block production:
   - relay block height increases;
   - parachain block height increases;
   - parachain finalized head advances after relay inclusion.

3. Para id consistency:
   - runtime para id matches Zombienet config;
   - chain spec para id matches registration;
   - collator logs do not show para id mismatch.

4. Candidate inclusion:
   - relay logs show candidate backing or inclusion;
   - parachain system events show validation data being consumed.

5. Runtime behavior:
   - balances transfer works on parachain RPC;
   - custom pallet call works;
   - transaction fees are charged;
   - sudo or governance can schedule a runtime upgrade in the course network.

6. XCM readiness:
   - message queue pallets are configured if taught;
   - XCM version and location filters are explicit;
   - reserve assets and fee assets are not left as placeholders.

## Learner Exercise

Build a course parachain called `course-chain`:

1. Start from the Polkadot SDK parachain template.
2. Set local para id `1000`.
3. Add a small `pallet_course_notes` pallet with:
   - `store_note(Vec<u8>)`;
   - event `NoteStored { who, hash }`;
   - max note length bound.
4. Generate a local relay chain spec and parachain spec.
5. Spawn two relay validators and one collator with Zombienet.
6. Submit `store_note`.
7. Prove the event appears on the parachain and relay inclusion continues.

## Common Mistakes

- Building a solo chain and calling it a parachain.
- Forgetting `cumulus_pallet_parachain_system`.
- Using a para id in runtime genesis that differs from Zombienet registration.
- Starting only the collator and no relay chain.
- Assuming collators provide shared security. Relay-chain validators provide
  shared security; collators provide block candidates and liveness.
- Teaching slot auctions as current production onboarding.
- Generating a new chain spec for a runtime upgrade after launch.
- Leaving XCM filters wide open in a production-facing example.
- Treating Zombienet success as production readiness without coretime,
  monitoring, key management, and upgrade process.

## References

- [Polkadot Developer Docs: parachains overview](https://docs.polkadot.com/polkadot-protocol/architecture/parachains/)
- [Polkadot Developer Docs: parachain consensus](https://docs.polkadot.com/polkadot-protocol/architecture/parachains/consensus/)
- [Polkadot Developer Docs: parachain template](https://docs.polkadot.com/tutorials/polkadot-sdk/parachains/zero-to-hero/set-up-a-template/)
- [Polkadot Developer Docs: run a parachain network](https://docs.polkadot.com/tutorials/polkadot-sdk/testing/spawn-basic-chain/)
- [Polkadot Developer Docs: deploy on Polkadot](https://docs.polkadot.com/develop/parachains/deployment/)
- [Polkadot Developer Docs: Polkadot Omni Node](https://docs.polkadot.com/reference/tools/omninode/)
- [Polkadot Wiki: parachains](https://wiki.polkadot.com/docs/learn-parachains/)
- [Polkadot SDK parachain template](https://github.com/paritytech/polkadot-sdk-parachain-template)

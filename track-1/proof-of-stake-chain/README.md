# Substrate Proof-of-Stake Blockchain

This module guides learners through building a simple Substrate proof-of-stake
chain where validators are selected from accounts that bond stake and operate
session keys. It intentionally keeps nominations out of scope so learners can
understand the base PoS mechanics before studying NPoS.

## Learning Outcomes

After completing this module, learners should be able to:

- Explain stake, validator, stash/controller, session, era, slashing, and
  rewards.
- Distinguish block production, finality, and validator election.
- Configure staking with a self-staked validator set.
- Wire staking to session keys and a block authoring engine.
- Test bonding, validating, session rotation, rewards, and slashing hooks.

## Scope

Substrate staking is modular. `pallet_staking` manages stake, exposures,
rewards, slashing, eras, and validator intent. It does not by itself produce
blocks or finalize blocks.

A working PoS chain needs:

- staking or another stake-weighted validator selection mechanism;
- session keys to connect accounts to validator authority keys;
- block production such as BABE or Aura;
- finality such as GRANDPA;
- offences and im-online hooks if the lesson includes liveness penalties.

This course uses direct self-staked validators. Nominators are disabled or left
unused. The NPoS module can then build on top by adding nominators and election
provider details.

## Architecture

The staking system has three layers.

The account layer holds bonded funds. A validator account locks stake to become
eligible for selection. In older staking terminology, stash and controller roles
can be separate. Many newer lessons can use one account per validator unless the
target SDK template still demonstrates stash/controller separation.

The session layer maps selected validators to session keys. Session keys are the
operational keys used by consensus engines. They can rotate without moving the
bonded funds.

The consensus layer produces and finalizes blocks. BABE or Aura produces blocks.
GRANDPA finalizes blocks. Staking changes the validator set used by these
engines at session and era boundaries.

## Runtime Pallets

A course runtime should include:

- `frame_system`;
- `pallet_timestamp`;
- `pallet_balances`;
- `pallet_transaction_payment`;
- `pallet_session`;
- `pallet_staking`;
- `pallet_authorship`;
- `pallet_babe` or `pallet_aura`;
- `pallet_grandpa`;
- `pallet_sudo` or local governance;
- `pallet_offences` for slashing integration;
- `pallet_im_online` if liveness detection is taught.

For a minimal local course, Aura plus GRANDPA is easier to reason about. For a
Polkadot-like solo-chain lesson, BABE plus GRANDPA is closer to production
concepts.

## Staking Configuration

Teach these staking concepts before showing code:

- minimum validator bond;
- validator count;
- era length;
- bonding duration;
- slash defer duration;
- reward curve or reward destination;
- session rotation;
- offence handling;
- force operations for local admin recovery.

For a direct PoS lesson:

- set initial validators in genesis;
- let validators call `validate`;
- do not add nominators in the first exercise;
- explain that stake backs each validator's own account;
- defer NPoS election provider details to the NPoS module.

## Genesis Setup

The local genesis should create:

- endowed validator accounts;
- bonded balances for each validator;
- session keys for each validator;
- initial validator set;
- sudo key or governance origin for controlled recovery.

Checklist for each validator:

1. Account is endowed.
2. Account bonds enough stake.
3. Account sets session keys.
4. Account declares validate intent.
5. Session pallet includes matching keys.
6. Consensus engine sees authority keys after session rotation.

## Local Flow

1. Build node.
2. Start a local chain with at least two validators.
3. Confirm block production.
4. Confirm GRANDPA finality.
5. Bond a new validator account.
6. Set session keys.
7. Call `validate`.
8. Wait until next era or session boundary.
9. Confirm validator joins the active set.
10. Stop one validator if im-online/offences are in scope.
11. Confirm offence or liveness events fire.
12. Unbond and withdraw after bonding duration.

## Tests

1. Genesis:
   - initial validators exist;
   - validator stake is bonded;
   - session keys match validators.

2. Block production:
   - chain produces blocks with validator authorities;
   - finality advances.

3. Bonding:
   - underfunded validator cannot bond;
   - funded validator can bond;
   - bonded funds are locked.

4. Validator intent:
   - account can call `validate`;
   - inactive validator does not enter until session or era change;
   - validator count limit is enforced.

5. Rewards:
   - authored blocks or era payout creates reward events;
   - reward destination matches configuration.

6. Slashing:
   - mock offence reduces stake;
   - slash defer behavior is explained;
   - unapplied slashes can be inspected if configured.

7. Unbonding:
   - unbond creates unlocking chunks;
   - withdraw fails before bonding duration;
   - withdraw succeeds after bonding duration.

## Learner Exercise

Create `local-pos-chain` with three initial validators:

- Alice;
- Bob;
- Charlie.

Then add Dave:

1. Fund Dave.
2. Bond Dave's stake.
3. Generate and set Dave's session keys.
4. Call `validate`.
5. Advance sessions until Dave joins the active validator set.
6. Prove blocks continue and finality continues.
7. Unbond Dave and withdraw after the bonding period.

## Production Notes

This course is for a local learning chain. Production PoS needs additional work:

- key management and validator key rotation;
- telemetry and monitoring;
- secure slashing policy;
- validator election economics;
- runtime upgrade governance;
- benchmarking and weight generation;
- high-availability validator infrastructure;
- incident recovery procedures.

## Common Mistakes

- Treating staking as consensus. Staking selects validators; consensus engines
  produce and finalize blocks.
- Forgetting session keys. Bonded stake without session keys cannot author.
- Expecting validator changes immediately. Changes apply at session or era
  boundaries.
- Mixing PoS and NPoS too early. Nominators and election providers belong in the
  NPoS extension lesson.
- Using sudo force calls as if they were production staking operations.
- Ignoring unbonding duration and locked funds.
- Testing only block production and never testing finality.

## References

- [Polkadot Wiki: staking](https://wiki.polkadot.com/docs/learn-staking)
- [pallet-staking docs](https://docs.rs/pallet-staking/latest/pallet_staking/)
- [pallet-session docs](https://docs.rs/pallet-session/latest/pallet_session/)
- [pallet-babe docs](https://docs.rs/pallet-babe/latest/pallet_babe/)
- [pallet-grandpa docs](https://docs.rs/pallet-grandpa/latest/pallet_grandpa/)
- [pallet-im-online docs](https://docs.rs/pallet-im-online/latest/pallet_im_online/)
- [pallet-offences docs](https://docs.rs/pallet-offences/latest/pallet_offences/)
- [Polkadot Developer Docs: consensus](https://docs.polkadot.com/polkadot-protocol/architecture/polkadot-chain/pos-consensus/)

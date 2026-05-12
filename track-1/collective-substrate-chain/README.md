# Collective Substrate Chain Course

This module shows how to build a local Substrate-based chain with a
collective membership system. Members can submit motions, vote aye or nay, close
motions, and dispatch approved runtime calls through the collective origin.

The course uses `pallet_collective`, as requested by issue #11. It models the
basic council-style part of a collective system: a bounded set of accounts, a
prime member, proposal thresholds, and member-only voting. It does not try to
recreate the full Polkadot Collectives parachain, which also uses newer ranked
collective and fellowship pallets for specialized production governance.

## Learning Goals

After completing this module, a learner should be able to:

- Add `pallet_collective` to a Polkadot SDK runtime.
- Configure bounded membership, proposal count, motion duration, proposal weight,
  and default vote behavior.
- Explain the difference between root-managed membership and collective-approved
  dispatch.
- Initialize council members and a prime member in genesis.
- Submit a motion, vote from member accounts, close the motion, and inspect the
  resulting events.
- Reject non-member propose and vote attempts.
- Use collective origins to gate another runtime call.
- Explain when to use one collective instance and when to use multiple instances.

## Mental Model

`pallet_collective` is not a token-voting pallet. It stores a set of member
accounts. Each member has one vote on motions in that collective instance.

```text
+-----------------------+
| member account set    |
| Alice, Bob, Charlie   |
+-----------+-----------+
            |
            v
+-----------------------+       +-----------------------+
| propose runtime call  +------> | motion storage        |
| threshold = 2         |       | hash, index, votes    |
+-----------+-----------+       +-----------+-----------+
            |                               |
            v                               v
+-----------------------+       +-----------------------+
| members vote aye/nay  +------> | close motion          |
+-----------+-----------+       +-----------+-----------+
                                            |
                                            v
                                +-----------------------+
                                | dispatch approved call|
                                | as collective origin  |
                                +-----------------------+
```

Important concepts:

- `set_members` updates the member set and optional prime member.
- `propose` stores a motion or executes it immediately when threshold is below 2.
- `vote` records an aye or nay from a member.
- `close` finishes a motion and dispatches it when the threshold rules pass.
- `PrimeDefaultVote` can use the prime member's vote for abstentions.
- `MaxMembers` is a weight assumption and must match governance policy.

## Repository Starting Point

Use a recent Polkadot SDK solo-chain template or parachain template. Exact file
names change by SDK release, but the usual edit points are:

```text
runtime/
  src/lib.rs
  src/weights/
node/
  src/chain_spec.rs
```

Keep the first course chain small. `frame_system`, `pallet_balances`,
`pallet_timestamp`, `pallet_sudo`, and `pallet_collective` are enough to show
membership and motions.

## Step 1: Add Dependencies

Use one Polkadot SDK release family for every runtime and node crate.

```toml
[dependencies]
pallet-collective = { workspace = true }
pallet-balances = { workspace = true }
pallet-sudo = { workspace = true }
frame-support = { workspace = true }
frame-system = { workspace = true }
sp-runtime = { workspace = true }
sp-std = { workspace = true }
```

If your template uses the umbrella `polkadot-sdk` crate, enable the
`pallet-collective` feature in the same release family.

## Step 2: Define the Collective Instance

Use an explicit instance so the runtime can later add a second collective without
rewriting the first one.

```rust
pub type CouncilCollective = pallet_collective::Instance1;
```

Then add a runtime alias in `construct_runtime!` or the current SDK runtime
macro:

```rust
Council: pallet_collective::<Instance1>,
```

If the template uses the newer attribute-style runtime declaration, keep the same
meaning: one pallet entry named `Council` backed by `pallet_collective` instance
`Instance1` with its own storage prefix and pallet index.

## Step 3: Configure Membership Bounds

Start with small limits so learners can reason about outcomes:

```rust
parameter_types! {
    pub const CouncilMotionDuration: BlockNumber = 3 * DAYS;
    pub const CouncilMaxProposals: u32 = 100;
    pub const CouncilMaxMembers: u32 = 16;
    pub CouncilMaxProposalWeight: Weight =
        Perbill::from_percent(50) * RuntimeBlockWeights::get().max_block;
}
```

`MaxMembers` should be a real policy limit, not only a benchmark number. The
collective pallet assumes member count stays within that bound for weight
calculation.

## Step 4: Configure `pallet_collective`

Example shape for current SDK releases:

```rust
impl pallet_collective::Config<CouncilCollective> for Runtime {
    type RuntimeOrigin = RuntimeOrigin;
    type Proposal = RuntimeCall;
    type RuntimeEvent = RuntimeEvent;
    type MotionDuration = CouncilMotionDuration;
    type MaxProposals = CouncilMaxProposals;
    type MaxMembers = CouncilMaxMembers;
    type DefaultVote = pallet_collective::PrimeDefaultVote;
    type WeightInfo = pallet_collective::weights::SubstrateWeight<Runtime>;
    type SetMembersOrigin = EnsureRoot<AccountId>;
    type MaxProposalWeight = CouncilMaxProposalWeight;
    type DisapproveOrigin = EnsureRoot<AccountId>;
    type KillOrigin = EnsureRoot<AccountId>;
    type Consideration = ();
}
```

This course uses `EnsureRoot` for membership changes because it is simple and
safe for a local development chain. A production chain can route membership
changes through a separate governance origin, a membership pallet, or another
collective.

## Step 5: Gate Calls With Collective Origins

The collective pallet exposes origins that other pallets can use:

```rust
type EnsureCouncilMember =
    pallet_collective::EnsureMember<AccountId, CouncilCollective>;

type EnsureCouncilMajority =
    pallet_collective::EnsureProportionMoreThan<
        AccountId,
        CouncilCollective,
        1,
        2,
    >;
```

Use them to protect a demo call in another pallet, or keep the first lesson
simple and dispatch `System::remark` as the proposal. The point is to show that
an approved collective motion can produce a privileged origin distinct from a
normal signed account.

## Step 6: Initialize Genesis

Add three members and one prime member:

```rust
pallet_collective::GenesisConfig::<Runtime, CouncilCollective> {
    members: vec![alice(), bob(), charlie()],
    phantom: Default::default(),
}
```

Then call `set_members` in a local setup step if your SDK version stores the
prime member outside genesis, or set the prime through the genesis field when
available. Confirm the final state before the exercise:

```text
members = [Alice, Bob, Charlie]
prime = Alice
```

Keep member order sorted exactly as the runtime expects. Incorrect ordering can
break membership updates and make tests misleading.

## Step 7: Run the Chain

Build and start the node:

```bash
cargo build --release
./target/release/collective-node --dev --tmp
```

Open Polkadot.js Apps or use `subxt` against `ws://127.0.0.1:9944`.

Confirm storage:

```text
Council::members() -> Alice, Bob, Charlie
Council::prime() -> Alice
Council::proposal_count() -> 0
```

## Step 8: Execute a Motion

Use a harmless proposal first, such as `System::remark`.

1. Alice calls `council.propose` with threshold `2`, boxed `System::remark`, and
   the encoded proposal length bound.
2. Confirm `Proposed` event and record `proposal_hash` and `proposal_index`.
3. Bob calls `council.vote(proposal_hash, proposal_index, true)`.
4. Confirm `Voted` event.
5. Any signed account calls `council.close` with the proposal hash, index,
   proposal weight bound, and length bound.
6. Confirm `Approved`, `Closed`, and `Executed` events.
7. Confirm proposal storage is removed after close.

Repeat with threshold `1` and confirm the proposal executes immediately through
the direct execution path instead of staying open for votes.

## Step 9: Verify Rejection Paths

Minimum negative tests:

- Dave is not a member and cannot propose.
- Dave is not a member and cannot vote.
- Alice cannot close before threshold unless the early close rules are satisfied.
- A proposal with weight above `MaxProposalWeight` is rejected.
- `set_members` fails from a normal signed origin.
- Removing a member updates vote state and old member count correctly.
- A motion that reaches enough nays is closed as disapproved.

## Step 10: Add a Second Collective

A production-style chain often needs different groups for different jobs. Add a
second instance only after the single council works:

```rust
pub type TechnicalCommitteeCollective = pallet_collective::Instance2;
```

Then configure a second `impl pallet_collective::Config<Instance2>` with
different values:

```text
Council               -> broader local governance
TechnicalCommittee    -> faster technical motions
```

Use distinct pallet names, instance types, pallet indices, origins, genesis
members, motion durations, and maximum proposal limits. The official Polkadot
Developer Docs cover this multiple-instance pattern.

## Failure Modes

- Non-members can vote.
  Cause: call origin is not checked or test used a member by accident.
  Fix: assert `BadOrigin` for a known non-member account.
- `close` fails even after votes.
  Cause: wrong proposal hash, wrong index, low weight bound, or low length bound.
  Fix: record the `Proposed` event values and pass matching bounds.
- Membership update corrupts votes.
  Cause: wrong `old_count` or unsorted member list.
  Fix: use the current member count and sorted account list.
- Proposal executes with one vote unexpectedly.
  Cause: threshold is below 2, so `propose` executes directly.
  Fix: use threshold 2 or higher for the motion workflow.
- Prime vote changes result.
  Cause: default vote strategy uses the prime member for abstentions.
  Fix: document `DefaultVote` and test prime/no-prime cases separately.
- Runtime builds but benchmark weights are wrong.
  Cause: `MaxMembers` policy exceeds weight assumptions.
  Fix: benchmark with the configured maximum and keep limits realistic.

## Security and Production Notes

This course uses simple root-managed membership for clarity. Production chains
should answer:

- who can add or remove members;
- whether membership changes are immediate or delayed;
- whether a prime member is needed;
- what threshold protects each privileged call;
- whether one collective can control another collective;
- how many open motions are allowed;
- how proposal deposits or `Consideration` prevent spam;
- how to benchmark worst-case member and proposal counts;
- how to migrate from `pallet_collective` to ranked/fellowship governance if the
  chain needs Polkadot Collectives-style ranks.

The safe local message is: use `pallet_collective` for bounded-account motions,
not open token voting.

## Learner Exercises

1. Change the threshold from 2-of-3 to 3-of-3 and observe close behavior.
2. Remove Bob through `set_members` and verify he can no longer vote.
3. Add a second collective instance with shorter motion duration.
4. Gate a custom pallet call with `EnsureCouncilMajority`.
5. Compare `PrimeDefaultVote` and `MoreThanMajorityThenPrimeDefaultVote`.
6. Add tests that fail if `MaxMembers` is exceeded by genesis members.

## References

- `pallet_collective` crate docs:
  <https://docs.rs/pallet-collective/latest/pallet_collective/>
- `pallet_collective::Config`:
  <https://docs.rs/pallet-collective/latest/pallet_collective/pallet/trait.Config.html>
- `pallet_collective` dispatchables:
  <https://docs.rs/pallet-collective/latest/pallet_collective/pallet/struct.Pallet.html>
- Polkadot Developer Docs on multiple pallet instances:
  <https://docs.polkadot.com/parachains/customize-runtime/add-pallet-instances/>
- `pallet_ranked_collective` crate for newer ranked collective designs:
  <https://docs.rs/pallet-ranked-collective/latest/pallet_ranked_collective/>

# Substrate Proof-of-History Blockchain

This module guides learners through an experimental Proof-of-History style
Substrate chain. The course teaches PoH as a verifiable ordering clock that can
be paired with a normal consensus engine, not as a complete replacement for
block production and finality.

## Learning Outcomes

After completing this module, learners should be able to:

- Explain PoH as a sequential hash clock.
- Explain why PoH is not consensus by itself.
- Build a runtime pallet that stores PoH checkpoints.
- Verify checkpoint continuity and bounded hash steps.
- Attach PoH checkpoints to blocks or extrinsics.
- Test invalid checkpoints, skipped steps, and fork behavior.

## Scope

Solana's Proof of History records a cryptographic sequence that proves ordering
and approximate passage of time. The core idea is a sequence:

```text
h0 = seed
h1 = hash(h0)
h2 = hash(h1)
h3 = hash(h2)
...
```

If data is mixed into a specific position in that sequence, observers can verify
that the data existed before later hashes. The sequence is expensive to produce
because each step depends on the previous step, but checkpoints can be verified
by recomputing a bounded number of steps.

This course implements a learning version:

- a `pallet_poh_clock` stores current PoH hash and tick;
- block authors submit the next checkpoint;
- runtime verifies the checkpoint by recomputing bounded hash steps;
- Aura or manual-seal still produces blocks;
- GRANDPA or another finality gadget still finalizes blocks.

This is not a production Solana clone and does not claim production timing
security.

## Architecture

The learning chain has three parts.

The consensus engine authors blocks. Use Aura for a local multi-validator demo
or manual-seal for deterministic tests.

The PoH pallet stores clock state:

- current hash;
- current tick;
- maximum steps per block;
- checkpoint event;
- optional mixed-in block data hash.

The verifier recomputes the hash chain from the previous hash for the submitted
step count. If the result matches the submitted checkpoint and the step count is
within bounds, the runtime accepts the checkpoint.

## Pallet Design

Storage:

```rust
CurrentHash: H256
CurrentTick: u64
MaxStepsPerBlock: u32
```

Dispatchables:

```rust
submit_checkpoint {
    steps: u32,
    checkpoint: H256,
    mix: Option<H256>,
}
```

Events:

```rust
CheckpointAccepted {
    tick: u64,
    hash: H256,
    steps: u32,
}
```

Errors:

```rust
ZeroSteps
TooManySteps
BadCheckpoint
TickOverflow
```

Verification rule:

1. Start from `CurrentHash`.
2. For each step, hash the previous value.
3. If `mix` is present, combine it at a deterministic step.
4. Compare the computed value to `checkpoint`.
5. Increase `CurrentTick` by `steps`.
6. Store `checkpoint` as `CurrentHash`.

Keep `MaxStepsPerBlock` low in the course so runtime verification stays cheap.

## Runtime Setup

Use a small local chain with:

- `frame_system`;
- `pallet_timestamp`;
- `pallet_balances`;
- `pallet_transaction_payment`;
- `pallet_aura` or manual-seal;
- `pallet_grandpa` if finality is taught;
- `pallet_poh_clock`;
- `pallet_sudo` for local course recovery.

The PoH pallet should have benchmarked weights in a real runtime. For the course
module, make the cost model explicit:

- hashing loop cost grows with `steps`;
- max steps prevents block overweight;
- checkpoints are small;
- verification is bounded and deterministic.

## Block Author Flow

1. Node reads `CurrentHash` and `CurrentTick`.
2. Node computes a sequential hash chain off-chain.
3. Node selects a bounded `steps` count.
4. Node optionally mixes block payload hash into the sequence.
5. Node submits `submit_checkpoint`.
6. Runtime verifies the bounded sequence.
7. Runtime emits `CheckpointAccepted`.
8. Normal consensus and finality handle block choice.

## Tests

1. Genesis:
   - initial hash is set;
   - initial tick is zero;
   - max steps is nonzero.

2. Happy path:
   - submit valid checkpoint;
   - event is emitted;
   - tick increases by `steps`;
   - current hash updates.

3. Invalid checkpoint:
   - submit wrong hash;
   - transaction fails with `BadCheckpoint`;
   - state does not change.

4. Bounds:
   - zero steps fail;
   - steps above max fail;
   - tick overflow fails.

5. Mix data:
   - same start hash and steps with different `mix` produce different
     checkpoints;
   - wrong mix fails.

6. Fork behavior:
   - two competing blocks can contain different valid checkpoints from the same
     parent;
   - finality decides canonical history;
   - non-canonical PoH checkpoints do not matter after reorg.

7. Weight:
   - weight scales with steps;
   - max steps keeps verification bounded.

## Learner Exercise

Build `pallet_poh_clock` and run it on a local Aura dev chain:

1. Set initial hash to a fixed seed.
2. Set max steps to `1024`.
3. Write a CLI helper that computes the next checkpoint.
4. Submit checkpoint every block.
5. Mix the parent block hash into the checkpoint.
6. Reject a tampered checkpoint.
7. Show events for five accepted checkpoints.

## Advanced Extension

Move the checkpoint from a normal extrinsic into a pre-runtime digest:

- block author includes PoH checkpoint in the block header digest;
- runtime or block import verifies it;
- invalid PoH digest rejects the block;
- tests cover block import failure.

This extension is closer to a consensus integration, but it is more complex and
should be separate from the first course milestone.

## Common Mistakes

- Claiming PoH alone finalizes blocks.
- Letting block authors submit unbounded steps.
- Trusting a submitted timestamp without verifying a hash chain.
- Recomputing too many hashes in runtime.
- Ignoring forks and finality.
- Mixing data at ambiguous positions.
- Treating local Aura plus PoH as production-grade Solana-style consensus.

## References

- [Solana whitepaper](https://solana.com/solana-whitepaper.pdf)
- [Solana docs: proof of history terminology](https://solana.com/docs/references/terminology#proof-of-history)
- [Substrate Aura docs](https://docs.rs/pallet-aura/latest/pallet_aura/)
- [Substrate GRANDPA docs](https://docs.rs/pallet-grandpa/latest/pallet_grandpa/)
- [Substrate digest item docs](https://docs.rs/sp-runtime/latest/sp_runtime/generic/digest/enum.DigestItem.html)
- [Polkadot Developer Docs: Polkadot SDK tutorials](https://docs.polkadot.com/tutorials/polkadot-sdk/)

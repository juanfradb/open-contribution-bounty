# Proof-of-History Review Checklist

Use this checklist to review learner submissions.

## Scope Review

- [ ] Submission states PoH is not standalone consensus.
- [ ] Submission pairs PoH with block production.
- [ ] Submission pairs PoH with finality or explains why finality is out of
      scope.
- [ ] Submission is marked experimental.

## Pallet Review

- [ ] Current hash is stored.
- [ ] Current tick is stored.
- [ ] Max steps are bounded.
- [ ] Valid checkpoint updates state.
- [ ] Invalid checkpoint leaves state unchanged.
- [ ] Data mixing position is deterministic.
- [ ] Weight model accounts for hash iterations.
- [ ] Genesis seed is explicit.

## Test Review

- [ ] Happy path passes.
- [ ] Bad checkpoint fails.
- [ ] Zero steps fail.
- [ ] Too many steps fail.
- [ ] Overflow fails.
- [ ] Mix mismatch fails.
- [ ] Fork or reorg behavior is explained.
- [ ] Weight bound is tested.

## Documentation Review

- [ ] Solana whitepaper is referenced.
- [ ] Substrate consensus pieces are referenced.
- [ ] Advanced digest path is separate from base lesson.
- [ ] Production caveats are explicit.
- [ ] Common mistakes warn against unbounded runtime hashing.

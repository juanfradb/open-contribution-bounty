# Implementation Checklist

Use this checklist when turning the course into a working node.

## Runtime Dependencies

- [ ] Start from one Polkadot SDK release family.
- [ ] Add `pallet-collective`.
- [ ] Keep `frame-system`, `pallet-balances`, `pallet-timestamp`, and
  `pallet-sudo` wired for the local template.
- [ ] Add weights for the configured collective instance.
- [ ] Decide whether membership is root-managed, membership-pallet-managed, or
  governed by another origin.

## Collective Configuration

- [ ] Define a named instance such as `CouncilCollective = Instance1`.
- [ ] Add the collective instance to the runtime with a unique pallet index.
- [ ] Configure `RuntimeOrigin`.
- [ ] Configure `Proposal = RuntimeCall`.
- [ ] Configure `RuntimeEvent`.
- [ ] Configure `MotionDuration`.
- [ ] Configure `MaxProposals`.
- [ ] Configure `MaxMembers`.
- [ ] Configure `DefaultVote`.
- [ ] Configure `SetMembersOrigin`.
- [ ] Configure `MaxProposalWeight`.
- [ ] Configure `DisapproveOrigin`.
- [ ] Configure `KillOrigin`.
- [ ] Configure `Consideration`.

## Genesis

- [ ] Add at least three council members.
- [ ] Set or document the prime member.
- [ ] Keep member list sorted as expected by the runtime.
- [ ] Fund all demo members with native balance for fees.
- [ ] Fund one non-member account for rejection tests.

## Motion Flow

- [ ] Submit a threshold-2 motion from a member.
- [ ] Record proposal hash and proposal index from the `Proposed` event.
- [ ] Vote aye from a second member.
- [ ] Close with matching hash, index, weight bound, and length bound.
- [ ] Confirm `Approved`, `Closed`, and `Executed` events.
- [ ] Confirm proposal storage is removed after close.
- [ ] Submit threshold-1 proposal and confirm direct execution.

## Negative Tests

- [ ] Non-member propose fails.
- [ ] Non-member vote fails.
- [ ] Signed `set_members` fails.
- [ ] Close with wrong proposal hash fails.
- [ ] Close with wrong proposal index fails.
- [ ] Close with low proposal weight bound fails.
- [ ] Proposal above `MaxProposalWeight` fails.
- [ ] Disapproved motion does not dispatch the proposal.

## Optional Second Instance

- [ ] Add `TechnicalCommitteeCollective = Instance2`.
- [ ] Give the second instance a unique runtime name and pallet index.
- [ ] Configure separate motion duration and max proposal values.
- [ ] Initialize separate genesis members.
- [ ] Verify storage and events do not overlap with the council instance.

## Documentation

- [ ] Explain one-account-one-vote collective membership.
- [ ] Explain threshold, motion duration, proposal hash, proposal index, weight
  bound, and length bound.
- [ ] Explain prime member behavior and default vote strategy.
- [ ] Explain why `MaxMembers` is a real weight and policy limit.
- [ ] Include commands or UI steps for propose, vote, close, and storage checks.
- [ ] Link to primary Polkadot SDK or docs.rs references.

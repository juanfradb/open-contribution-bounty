# Review Checklist

Reviewers can use this checklist to evaluate submissions for issue #11.

## Correctness

- [ ] The submission uses `pallet_collective`.
- [ ] The collective is configured as a named runtime instance.
- [ ] Membership is initialized and bounded.
- [ ] `SetMembersOrigin` is not an ordinary signed origin.
- [ ] `Proposal = RuntimeCall` or equivalent runtime call type is configured.
- [ ] `MaxProposalWeight` is enforced or documented.
- [ ] Members can propose, vote, and close a motion.
- [ ] Non-members cannot propose or vote.
- [ ] A threshold-1 proposal executes immediately.
- [ ] A threshold-2-or-higher proposal follows the motion workflow.
- [ ] Closing uses the proposal hash, proposal index, weight bound, and length
  bound from the submitted proposal.

## Technical Depth

- [ ] The module explains member set storage.
- [ ] The module explains prime member behavior.
- [ ] The module explains `DefaultVote`.
- [ ] The module explains proposal hash and proposal index.
- [ ] The module explains `MotionDuration`.
- [ ] The module explains `MaxMembers` as a weight assumption.
- [ ] The module distinguishes `pallet_collective` from ranked collective or
  fellowship governance.

## Learner Experience

- [ ] Runtime files that usually change are listed.
- [ ] Commands or UI steps are sequenced from build to motion execution.
- [ ] Expected events are explicit.
- [ ] Negative tests are concrete.
- [ ] Failure modes include bad hash, bad index, non-member origin, and bounds.
- [ ] Optional multiple-instance extension is isolated from the main flow.

## Submission Quality

- [ ] Markdown renders cleanly.
- [ ] Code snippets are version-aware and do not claim to be drop-in for every
  SDK release.
- [ ] Links point to primary documentation where possible.
- [ ] The work is scoped to issue #11.
- [ ] The PR description states duplicate checks and validation performed before
  submission.

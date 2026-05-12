# Review Checklist

Use this checklist when reviewing an Agile Coretime course submission.

## Accuracy

- [ ] Explains Agile Coretime as flexible core scheduling, not legacy slot
      auctions.
- [ ] Separates bulk coretime from on-demand coretime.
- [ ] Treats regions as ownable bulk coretime rights.
- [ ] Describes renewal as a predictable path for existing workloads.
- [ ] Makes the standalone-course boundary explicit.
- [ ] Uses current official references.

## Runtime Design

- [ ] Sale phases are explicit and testable.
- [ ] Price calculation is deterministic.
- [ ] Purchases cannot exceed available cores.
- [ ] Region ownership is enforced on every mutating call.
- [ ] Partition and interlace cannot mint extra capacity.
- [ ] Assignments cannot overlap incompatibly.
- [ ] Final assignments and renewals are linked.
- [ ] Expired regions are handled safely.

## Security And Economics

- [ ] Admin-only calls use a narrow origin.
- [ ] Buyer balances and price limits are checked before state mutation.
- [ ] Payment, refund, and revenue behavior is documented.
- [ ] Overflow-prone time and balance arithmetic uses checked operations.
- [ ] Worst-case storage paths are benchmarked.
- [ ] Pool accounting cannot double-pay contributors.

## Teaching Quality

- [ ] Learners can explain every state transition before coding it.
- [ ] Constants are small enough for local tests.
- [ ] Tests cover failure cases, not only happy paths.
- [ ] The module names which pieces are simplified for the lab.
- [ ] Advanced relay-chain, XCM, and production deployment work is clearly
      separated from the core lesson.

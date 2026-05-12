# Implementation Checklist

Use this checklist to build the Agile Coretime course module.

## Scope

- [ ] State that the lab models broker mechanics, not production Polkadot
      scheduling.
- [ ] Define cores, coretime, timeslices, regions, tasks, renewals, and the
      on-demand pool.
- [ ] Link to current Polkadot docs, RFC 1, and `pallet_broker` docs.
- [ ] Explain why Agile Coretime replaces fixed slot-lease thinking.

## Runtime Setup

- [ ] Start from a minimal Substrate node template or existing course runtime.
- [ ] Add balances, timestamp, sudo or governance origin, and broker/course
      pallet dependencies.
- [ ] Define compact local constants for timeslice length, region duration,
      sale windows, and maximum cores.
- [ ] Mock the relay-chain/coretime interface for local tests.
- [ ] Benchmark every dispatchable that mutates sale, region, assignment, or
      pool state.

## Broker State

- [ ] Store current sale information.
- [ ] Store core count and offered cores.
- [ ] Store region ownership.
- [ ] Store final and provisional assignments.
- [ ] Store renewable workloads.
- [ ] Store pool contributions and revenue history if on-demand coretime is
      included.

## Dispatchables

- [ ] `start_sales` or equivalent admin call.
- [ ] `purchase(price_limit)`.
- [ ] `renew(core)` or equivalent workload renewal call.
- [ ] `transfer(region_id, new_owner)`.
- [ ] `partition(region_id, pivot)`.
- [ ] `interlace(region_id, mask)`.
- [ ] `assign(region_id, task, finality)`.
- [ ] `pool(region_id, payee)` as an extension.
- [ ] `purchase_credit(beneficiary, amount)` as an extension.
- [ ] Cleanup call for expired regions and old pool history.

## Tests

- [ ] Sale can only be initialized by admin origin.
- [ ] Purchase enforces sale phase and buyer balance.
- [ ] Price limit prevents accidental overpayment.
- [ ] Region count cannot exceed available cores.
- [ ] Region transfer requires owner.
- [ ] Partition preserves total duration.
- [ ] Interlace preserves total core-mask coverage.
- [ ] Assignment rejects missing, expired, or non-owned regions.
- [ ] Final assignment is renewable.
- [ ] Renewal is accepted only in the renewal window.
- [ ] Pool contribution cannot double-spend assigned coretime.
- [ ] Cleanup does not remove active regions or active assignments.

## Course Deliverables

- [ ] Architecture explanation.
- [ ] Runtime configuration guide.
- [ ] State transition diagrams or tables.
- [ ] Step-by-step local test flow.
- [ ] Review checklist.
- [ ] Known limitations and production boundary.

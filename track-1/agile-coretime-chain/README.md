# Substrate-Based Blockchain With Agile Coretime

This module teaches how to model Agile Coretime mechanics in a Substrate runtime.
The goal is not to replace Polkadot Coretime, but to build a small learning chain
that explains how core scheduling, bulk sales, region ownership, renewal, and
assignment fit together.

Agile Coretime changes blockspace from long parachain slot leases into flexible
core usage. A core is relay-chain validation capacity. Coretime is the right to
use that capacity during relay-chain timeslices. Bulk coretime is represented as
a region that can be owned, renewed, transferred, split by time, interlaced by
regularity, assigned to a task, or pooled for on-demand use.

## Learning Goals

- Explain cores, coretime, timeslices, regions, tasks, leases, renewals, and
  on-demand coretime.
- Configure a runtime module that models `pallet_broker` concepts.
- Track ownership of bulk coretime regions and enforce ownership checks.
- Run a sale cycle with renewal, descending-price, and fixed-price phases.
- Assign a purchased region to a workload such as a parachain id.
- Split and interlace regions without creating overlapping claims.
- Test economic, scheduling, and access-control invariants.

## Source References

- [Polkadot Developer Docs: Agile Coretime](https://docs.polkadot.com/reference/polkadot-hub/consensus-and-security/agile-coretime/)
- [Polkadot Developer Docs: Coretime Renewal](https://docs.polkadot.com/parachains/runtime-maintenance/coretime-renewal/)
- [Polkadot Fellowship RFC 1: Agile Coretime](https://polkadot-fellows.github.io/RFCs/approved/0001-agile-coretime.html)
- [`pallet_broker` latest docs](https://docs.rs/pallet-broker/latest/pallet_broker/)

## Runtime Shape

Use the real `pallet_broker` design as the reference model. For a self-contained
course chain, keep the relay-chain interface mocked so learners can focus on the
state machine before connecting to Cumulus or real XCM.

Core runtime dependencies:

- `frame_system` for accounts and block numbers.
- `pallet_balances` for purchase and renewal payments.
- `pallet_timestamp` for predictable block-time exercises.
- `pallet_broker` or a course pallet that mirrors its concepts.
- `pallet_uniques` or local storage to represent region ownership if the course
  does not import the production broker pallet directly.
- `pallet_sudo` or governance origin for admin-only setup in the lab.

Recommended course abstraction:

| Concept | Runtime representation |
| --- | --- |
| Core | `CoreIndex` available for scheduling |
| Timeslice | Relay block window divided by `TimeslicePeriod` |
| Region | Owned bulk coretime span with begin, end, core mask, and owner |
| Task | Workload id, usually equivalent to a parachain id in production |
| Sale | Current sale parameters, offered cores, start block, and price curve |
| Renewal | Right to extend an existing workload before open sale competition |
| Assignment | Mapping from a region to a final or provisional task |
| Pool | Region contributed to on-demand coretime liquidity |

## Course Path

### 1. Model the problem

Start with the pre-Agile-Coretime model: a project locks funds for a long slot
lease and receives a fixed core whether or not it uses it. Then introduce the
new model: teams buy measured access to cores, renew predictable workloads, or
use on-demand capacity for bursty workloads.

The important distinction is that a Substrate solo chain can model the broker
logic, but only a relay chain and its coretime system chain can actually sell
Polkadot validation capacity. The lab should be explicit about this boundary.

### 2. Define timeslices and sale phases

Pick small constants for local tests:

- `TimeslicePeriod = 10` relay blocks.
- `RegionLength = 20` timeslices.
- `InterludeLength = 5` relay blocks.
- `LeadinLength = 20` relay blocks.
- `FixedPriceLength = 10` relay blocks.

Teach the sale as three windows:

1. Interlude: existing workloads can renew.
2. Lead-in: price descends from `start_price` to `end_price`.
3. Fixed price: remaining regions can be bought at the terminal price.

Each purchase must check that the buyer can pay, the submitted price limit is
high enough, a core is still available, and the sale is currently open.

### 3. Implement region ownership

A region needs enough data to prove what capacity is owned:

```text
Region {
  begin: Timeslice,
  end: Timeslice,
  core: CoreIndex,
  mask: CoreMask,
  owner: AccountId,
  paid: Balance,
}
```

The course should require these operations:

- `purchase(price_limit)` creates a region for the caller.
- `transfer(region_id, new_owner)` changes ownership.
- `partition(region_id, pivot)` splits one region into two time-disjoint
  regions.
- `interlace(region_id, mask)` splits one region into two overlapping regions
  with complementary regularity masks.
- `drop_expired(region_id)` removes stale regions after their end timeslice.

Partitioning must preserve total time. Interlacing must preserve total mask
coverage. Neither operation may mint extra coretime.

### 4. Add assignment

Assignment connects owned coretime to a workload:

```text
assign(region_id, task, finality)
```

The call must verify ownership, region existence, and schedule compatibility.
Final assignments should become renewable. Provisional assignments can be
reworked before they become final.

In production, the broker ultimately communicates scheduling instructions to the
relay-chain core scheduler. In the lab, use a mock `CoretimeInterface` that logs
requested core count and scheduled workloads.

### 5. Add renewal

Renewal is the course's main economic lesson. The same workload should be able
to renew during the renewal window at a predictable price instead of competing
again in the open sale.

Test cases should cover:

- renewal before the sale period starts;
- rejection when the workload has no renewable final assignment;
- rejection after the renewal window;
- successful renewal moving the workload to a new region;
- price and balance updates.

### 6. Add on-demand pool

After learners understand bulk coretime, add a small on-demand exercise:

- region owner contributes capacity to the pool;
- buyer purchases credit for a beneficiary;
- the runtime records pool contribution and revenue;
- stale history can be pruned safely.

Keep this as an extension if the course time is short. Bulk sales, ownership,
and assignment are the core path.

## Suggested Tests

Use runtime unit tests first, then add integration tests only when the state
machine is stable.

- Admin can initialize sale parameters; normal users cannot.
- Purchase fails before sale start and after sale end.
- Purchase respects `price_limit`.
- Sold core count cannot exceed offered cores.
- Transfer requires current owner.
- Partition creates non-overlapping child regions.
- Interlace creates complementary masks.
- Assignment requires owner and existing region.
- Final assignment creates a renewable workload.
- Renewal works in the renewal period and fails outside it.
- Expired regions cannot be transferred or assigned.
- Weight limits cover worst-case storage reads and writes.

## Review Notes

Reviewers should reject any implementation that describes Agile Coretime as
ordinary parachain slot auctions. Slots are useful historical context, but the
current model is region ownership and core scheduling.

Also verify that the course does not imply a standalone chain can sell real
Polkadot relay-chain coretime. A standalone chain can teach the broker state
machine. Real scheduling requires the Polkadot relay-chain/coretime-chain
environment and the broker's relay-chain interface.

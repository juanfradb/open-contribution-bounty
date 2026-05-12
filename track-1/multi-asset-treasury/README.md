# Substrate Multi-Asset Treasury Course

This module shows how to build a local Substrate-based chain where treasury
spends are approved by token-holder voting across multiple assets. The core
runtime uses Polkadot SDK treasury and assets pallets, then adds a small
multi-asset governance layer that converts selected asset balances into voting
power and dispatches approved treasury spends.

The important design point is that `pallet_treasury` manages spending and payout
state. It does not, by itself, decide who may approve a spend or how votes are
counted. This course makes that approval path explicit.

## Learning Goals

After completing this module, a learner should be able to:

- Configure a Substrate runtime with native balances, local assets, and treasury
  spending.
- Explain the difference between a treasury pot, an asset class, a voting asset,
  and a spend asset.
- Use `pallet_treasury::spend` for current multi-asset treasury spending instead
  of relying on deprecated proposal storage.
- Design a voting adapter that accepts several `AssetId` values and converts
  their balances into one common voting unit.
- Lock or hold voting balances until the referendum finishes.
- Dispatch an approved treasury spend only from an origin that the runtime has
  deliberately authorized.
- Test that Alice can vote with one asset, Bob can vote with another asset, and
  the approved spend pays the requested beneficiary.

## Mental Model

The finished chain has three separate jobs:

```text
---------------------+
| pallet_assets      |
| issues local tokens |
+----------+----------+
           |
           v
+---------------------+       +----------------------+
| multi-asset voting  +------> | approval origin      |
| counts balances     |       | created by runtime   |
+----------+----------+       +----------+-----------+
                                      |
                                      v
                           +--------------------------+
                           | pallet_treasury::spend   |
                           | creates approved spend    |
                           +------------+-------------+
                                        |
                                        v
                           +--------------------------+
                           | Paymaster sends native    |
                           | funds or local assets     |
                           +--------------------------+
```

`pallet_assets` records balances for many asset classes. The voting layer decides
which assets count, how much each asset is worth, and how balances are locked.
`pallet_treasury` receives one approved spend call and tracks the payout.

Do not let arbitrary asset creation become arbitrary governance power. A real
chain needs an allowlist, rate provider, caps, and governance-controlled asset
registration before an asset can vote.

## Repository Starting Point

Use a recent Polkadot SDK solo-chain template. Exact file names change across
SDK releases, but the implementation usually touches:

```text
runtime/
  src/lib.rs
  src/weights/
pallets/
  multi-asset-voting/
    src/lib.rs
node/
  src/chain_spec.rs
```

Keep the first version local and deterministic. The course chain only needs:

- `pallet_balances` for the native token and treasury deposits;
- `pallet_assets` for local voting and spend assets;
- `pallet_treasury` for spend tracking and payout;
- `pallet_preimage`, if proposals are stored as call hashes;
- one custom `pallet_multi_asset_voting` or an equivalent governance adapter.

## Step 1: Add Runtime Dependencies

Keep every dependency in one Polkadot SDK release family.

```toml
[dependencies]
pallet-balances = { workspace = true }
pallet-assets = { workspace = true }
pallet-treasury = { workspace = true }
pallet-preimage = { workspace = true }
frame-support = { workspace = true }
frame-system = { workspace = true }
sp-runtime = { workspace = true }
sp-std = { workspace = true }
```

If the template does not use workspace dependencies, pin all crates to the same
SDK release. Do not mix release families.

## Step 2: Define Asset Kinds

Use one type for all treasury spend assets. Start with native and local assets:

```rust
#[derive(
    Clone,
    Eq,
    PartialEq,
    Encode,
    Decode,
    MaxEncodedLen,
    RuntimeDebug,
    TypeInfo,
)]
pub enum TreasuryAssetKind<AssetId> {
    Native,
    Local(AssetId),
}
```

This type becomes `pallet_treasury::Config::AssetKind`. It lets an approved spend
say exactly what asset should be paid.

## Step 3: Configure Assets

`pallet_assets` stores named fungible assets. In a template runtime the important
configuration choices are:

- `AssetId`, usually `u32` or `u128`;
- `Balance`, usually the same width as the native balance;
- asset creation and force origins;
- deposits for asset metadata and accounts;
- hold or freeze hooks if votes need balance locks.

Example shape:

```rust
impl pallet_assets::Config for Runtime {
    type RuntimeEvent = RuntimeEvent;
    type Balance = Balance;
    type AssetId = AssetId;
    type AssetIdParameter = codec::Compact<AssetId>;
    type Currency = Balances;
    type CreateOrigin = AsEnsureOriginWithArg<EnsureSigned<AccountId>>;
    type ForceOrigin = EnsureRoot<AccountId>;
    type AssetDeposit = AssetDeposit;
    type AssetAccountDeposit = AssetAccountDeposit;
    type MetadataDepositBase = MetadataDepositBase;
    type MetadataDepositPerByte = MetadataDepositPerByte;
    type ApprovalDeposit = ApprovalDeposit;
    type StringLimit = StringLimit;
    type Freezer = ();
    type Holder = MultiAssetVoting;
    type Extra = ();
    type CallbackHandle = ();
    type WeightInfo = pallet_assets::weights::SubstrateWeight<Runtime>;
    type RemoveItemsLimit = ConstU32<1000>;
    type ReserveData = ();
}
```

The exact hold types vary by SDK version. The invariant is stable: votes must not
be counted from balances that can immediately move and vote again.

## Step 4: Configure Treasury

Modern `pallet_treasury` separates the native pot from generic spend assets by
using `AssetKind`, `Paymaster`, and `BalanceConverter`.

The review target is:

- native pot account from `PalletId`;
- explicit `SpendOrigin`;
- `AssetKind = TreasuryAssetKind<AssetId>`;
- a `Paymaster` that can pay native funds and local assets;
- a converter that maps spend-asset balances to the native balance limit returned
  by `SpendOrigin`;
- `spend`, `payout`, `check_status`, and `void_spend` documented as the happy
  path calls.

Example shape:

```rust
impl pallet_treasury::Config for Runtime {
    type PalletId = TreasuryPalletId;
    type Currency = Balances;
    type RejectOrigin = EnsureRoot<AccountId>;
    type RuntimeEvent = RuntimeEvent;
    type SpendPeriod = SpendPeriod;
    type Burn = ConstU32<0>;
    type BurnDestination = ();
    type WeightInfo = pallet_treasury::weights::SubstrateWeight<Runtime>;
    type SpendFunds = ();
    type MaxApprovals = ConstU32<100>;
    type SpendOrigin = TreasurySpendOrigin;
    type AssetKind = TreasuryAssetKind<AssetId>;
    type Beneficiary = AccountId;
    type BeneficiaryLookup = AccountIdLookup<AccountId, ()>;
    type Paymaster = MultiAssetTreasuryPaymaster;
    type BalanceConverter = TreasuryAssetRateProvider;
    type PayoutPeriod = PayoutPeriod;
    type BlockNumberProvider = System;
}
```

`TreasurySpendOrigin` should be difficult to obtain. For this course, the custom
voting pallet can dispatch approved calls with `RuntimeOrigin::root()` or a
dedicated custom origin. In production, use track-specific origins and spend
limits, not an unrestricted shortcut.

## Step 5: Add a Paymaster

The `Paymaster` is the boundary between an approved treasury spend and the token
backend that actually pays the beneficiary.

For the course:

```text
TreasuryAssetKind::Native      -> transfer from treasury account through Balances
TreasuryAssetKind::Local(id)   -> transfer asset id through Assets
```

Keep payment failure visible. With direct `PayFromAccount` or
`PayAssetFromAccount` style payment, an underfunded treasury makes `payout`
return an error before an attempted payment is stored. `check_status` applies
after `payout` has returned a payment id and moved the spend into attempted
state.

Minimum tests:

- native payout succeeds when the treasury account has native balance;
- local asset payout succeeds when the treasury account owns that asset;
- direct local asset payout returns an error when the treasury account has no
  balance;
- asynchronous or externally checked payout can report failure through
  `check_status` before retrying.

## Step 6: Add Multi-Asset Voting

Stock native-balance conviction voting does not make every local asset a safe
governance token. Add a small pallet that owns these rules:

```rust
pub struct VotingAsset<AssetId, Balance> {
    pub asset_id: AssetId,
    pub rate: Balance,
    pub max_vote_power: Balance,
    pub enabled: bool,
}

pub struct Vote<AccountId, AssetId, Balance> {
    pub who: AccountId,
    pub asset_id: AssetId,
    pub aye: bool,
    pub locked: Balance,
    pub weight: Balance,
}
```

Suggested dispatchables:

```text
register_asset(asset_id, rate, max_vote_power)
open_spend_vote(asset_kind, amount, beneficiary, valid_from, metadata)
vote(referendum_id, asset_id, aye, amount)
close(referendum_id)
unlock(referendum_id)
```

Rules:

- only governance or root registers voting assets;
- each referendum records the allowed asset list or snapshots the global list at
  open time;
- a voter picks one `asset_id` per vote unless the course explicitly teaches
  multi-vote aggregation;
- the pallet converts asset balance to common voting weight through a rate
  provider;
- vote power is capped per asset and, if needed, per account;
- voted balance is held or frozen until the vote is closed;
- closing the vote dispatches exactly one approved `Treasury::spend` call if
  support and approval thresholds pass.

For a first implementation, use simple thresholds:

```text
support = aye_weight / total_registered_supply_weight
approval = aye_weight / (aye_weight + nay_weight)
```

Then require both:

```text
support >= 20%
approval >= 50%
```

Do not use raw asset supply without a cap for production. A cheaply minted asset
would dominate the vote.

## Step 7: Fund Genesis

Genesis should make the local demo easy:

- Alice owns native funds for fees.
- Alice owns asset `100` and Bob owns asset `200`.
- The treasury account owns native funds and some asset `100`.
- Asset `100` and asset `200` are both registered as voting assets.
- At least one beneficiary account starts below the payout target balance.

In `chain_spec.rs`, derive the treasury account from `TreasuryPalletId` instead
of hard-coding an address.

## Step 8: Run the Chain

Build and start the node:

```bash
cargo build --release
./target/release/multi-asset-treasury-node --dev --tmp
```

Create or inspect demo assets:

```bash
subxt tx assets create 100 \
  --url ws://127.0.0.1:9944 \
  --suri //Alice \
  --admin 5GrwvaEF5zXb26Fz9rcQpDWSGH5z9gogqGbQYQFjwbXy4Y3h \
  --min-balance 1

subxt tx assets mint 100 \
  --url ws://127.0.0.1:9944 \
  --suri //Alice \
  --beneficiary 5GrwvaEF5zXb26Fz9rcQpDWSGH5z9gogqGbQYQFjwbXy4Y3h \
  --amount 1000000000000
```

Exact commands depend on metadata and the chosen CLI. Polkadot.js Apps,
`subxt`, or a small integration test are all acceptable.

## Step 9: Verify a Multi-Asset Treasury Spend

Happy path:

1. Register asset `100` and asset `200` as voting assets.
2. Open a spend vote for `TreasuryAssetKind::Native`.
3. Alice votes aye with asset `100`.
4. Bob votes aye with asset `200`.
5. Close the vote after the configured voting period.
6. Confirm the voting pallet emitted an approved event.
7. Confirm `pallet_treasury::spend` created a spend index.
8. Call `payout(index)`.
9. Call `check_status(index)`.
10. Confirm the beneficiary balance increased and the spend is processed.
11. Unlock Alice and Bob voting balances.

Repeat with `TreasuryAssetKind::Local(100)` and confirm the beneficiary receives
asset `100`.

Negative path:

- vote with an unregistered asset and expect failure;
- transfer held voting tokens and expect failure or reduced free balance;
- open a spend above the origin limit and expect failure;
- close a vote below support threshold and confirm no treasury spend is created;
- try direct payout when the treasury account lacks the asset and expect a
  `payout` error;
- use `check_status` for failed payments only when the Paymaster records an
  attempted payment id.

## Failure Modes

- Any new asset can decide votes.
  Cause: missing voting asset allowlist.
  Fix: require root or governance to register voting assets.
- Voter moves tokens after voting.
  Cause: balance not held or frozen.
  Fix: wire `pallet_assets` hold/freeze support into voting pallet.
- Tiny asset dominates treasury.
  Cause: no rate cap or bad rate provider.
  Fix: add per-asset rate, max vote power, and governance review.
- Spend passes but payout fails.
  Cause: treasury account lacks requested asset.
  Fix: pre-fund treasury account, reject spend before dispatch, or document the
  direct `payout` error.
- Spend remains stored after payout.
  Cause: `check_status` was not called after `payout`.
  Fix: call `check_status(index)` to process the recorded payment id.
- `pallet_treasury::spend` rejects origin.
  Cause: voting pallet dispatches wrong origin or limit.
  Fix: configure `SpendOrigin` and use an approved runtime origin.
- Deprecated proposal calls appear.
  Cause: old treasury flow copied from older tutorials.
  Fix: use `spend`, `payout`, `check_status`, and `void_spend`.
- Vote totals change unexpectedly.
  Cause: total supply read live at close.
  Fix: snapshot supply or rates when the vote opens.

## Security and Economics Notes

Multi-asset voting is an economic design, not only a runtime wiring exercise.
For a production chain, specify:

- who can register a voting asset;
- how rates are updated;
- whether rates come from governance, an oracle, or asset-conversion liquidity;
- how low-liquidity assets are capped;
- how long vote locks last;
- whether one account can vote with multiple assets;
- how asset managers, freezes, and forced transfers affect voting fairness;
- which treasury spend assets are supported by the Paymaster;
- how failed payouts are retried or voided.

The course should be honest about tradeoffs. "Any token can vote" is unsafe if
it means any user can mint a worthless token and gain treasury control. The safe
version is "any governance-approved token class can vote under explicit limits."

## Learner Exercises

1. Add a third voting asset with a lower rate and compare vote weight.
2. Add a per-account cap and prove one whale cannot exceed it.
3. Snapshot total supply at vote open and write a test that minting later does
   not change support.
4. Add local-asset treasury payout and test `payout` failure when underfunded.
5. Replace fixed thresholds with track-based parameters.
6. Add a rate update referendum and explain why rate changes must not affect open
   votes.

## References

- `pallet_treasury` crate docs:
  <https://docs.rs/pallet-treasury/latest/pallet_treasury/>
- `pallet_treasury::Config`, including `AssetKind`, `Paymaster`, and
  `BalanceConverter`:
  <https://docs.rs/pallet-treasury/latest/pallet_treasury/pallet/trait.Config.html>
- `pallet_treasury::spend` and `payout` dispatchables:
  <https://docs.rs/pallet-treasury/latest/pallet_treasury/pallet/struct.Pallet.html#method.spend>
- `pallet_assets` crate docs:
  <https://docs.rs/pallet-assets/latest/pallet_assets/>
- FRAME fungibles token traits:
  <https://docs.rs/frame-support/latest/frame_support/traits/tokens/fungibles/>
- `pallet_referenda` docs for separating referenda execution from voting logic:
  <https://paritytech.github.io/polkadot-sdk/master/pallet_referenda/>

# Implementation Checklist

Use this checklist when turning the course into a working node.

## Runtime Dependencies

- [ ] Start from one Polkadot SDK release family and keep all runtime/node
  dependencies on that release.
- [ ] Add `pallet-balances`.
- [ ] Add `pallet-assets`.
- [ ] Add `pallet-treasury`.
- [ ] Add `pallet-preimage` if proposals are stored by hash.
- [ ] Add a custom `pallet_multi_asset_voting` or equivalent governance adapter.
- [ ] Keep genesis simple enough for Alice and Bob to run every step locally.

## Assets

- [ ] Define `AssetId` and asset `Balance` types.
- [ ] Configure `pallet_assets::Config`.
- [ ] Configure deposits and metadata limits.
- [ ] Configure asset creation and force origins.
- [ ] Wire hold or freeze support for voting locks.
- [ ] Add genesis assets for the demo.
- [ ] Fund Alice and Bob with different voting assets.

## Treasury

- [ ] Define a runtime `TreasuryAssetKind` that includes native and local assets.
- [ ] Configure `pallet_treasury::Config::AssetKind`.
- [ ] Configure a treasury `PalletId` and derive the treasury account from it.
- [ ] Configure a deliberate `SpendOrigin` with a bounded success value.
- [ ] Configure a `Paymaster` for native payout.
- [ ] Configure a `Paymaster` path for local asset payout, if the course enables
  local asset spends.
- [ ] Configure `BalanceConverter` for spend limit checks.
- [ ] Use current `spend`, `payout`, `check_status`, and `void_spend` flow.
- [ ] Avoid old `spend_local`, proposal queue, and approval queue examples except
  when explaining migration from older tutorials.

## Voting Pallet

- [ ] Store voting asset registration with `asset_id`, rate, cap, and enabled
  flag.
- [ ] Restrict voting asset registration to root or governance.
- [ ] Store each treasury vote with asset kind, amount, beneficiary, status, and
  metadata.
- [ ] Snapshot allowed assets, rates, and supply at vote creation or document why
  live values are acceptable for the local demo.
- [ ] Convert chosen asset balance into common voting power.
- [ ] Hold or freeze voted balances until vote completion.
- [ ] Prevent double voting with the same asset on the same referendum unless
  replacement semantics are explicitly implemented.
- [ ] Enforce support and approval thresholds.
- [ ] Dispatch exactly one treasury spend when a vote passes.
- [ ] Release holds through an explicit `unlock` path.

## Genesis

- [ ] Fund Alice and Bob with native balances for fees.
- [ ] Create at least two local assets.
- [ ] Mint different local assets to Alice and Bob.
- [ ] Register both local assets as voting assets.
- [ ] Fund the treasury account with native balance.
- [ ] Fund the treasury account with one local asset if local asset payout is
  part of the demo.
- [ ] Add at least one beneficiary account to observe payout.

## Verification

- [ ] Start the node with `--dev --tmp`.
- [ ] Confirm registered voting assets are visible in storage.
- [ ] Open a native treasury spend vote.
- [ ] Vote aye with asset `100`.
- [ ] Vote aye with asset `200`.
- [ ] Confirm both voted balances are locked or unavailable for transfer.
- [ ] Close the vote and confirm it passes.
- [ ] Confirm a treasury spend index is created.
- [ ] Call `payout(index)` and confirm beneficiary native balance increases.
- [ ] Call `check_status(index)` and confirm the spend is processed or removed.
- [ ] Unlock votes and confirm balances become transferable.
- [ ] Repeat with local asset payout if supported.

## Negative Tests

- [ ] Voting with an unregistered asset fails.
- [ ] Voting with more than free balance fails.
- [ ] Transferring held voting balance fails or reduces only free balance.
- [ ] Closing a vote below threshold does not create a treasury spend.
- [ ] A spend above the origin limit is rejected.
- [ ] Direct local asset payout returns an error when treasury account lacks that
  asset.
- [ ] `check_status` is used for failed payouts only when the Paymaster records
  an attempted payment id.
- [ ] Rate updates do not affect already-open votes if snapshot semantics are
  claimed.

## Documentation

- [ ] Explain that treasury spending and governance voting are separate concerns.
- [ ] Explain why current `pallet_treasury::spend` is preferred over deprecated
  proposal storage.
- [ ] Explain asset allowlisting, rates, caps, and vote locks.
- [ ] Include commands or test steps for native payout and local asset payout.
- [ ] Include troubleshooting for origin, Paymaster, underfunded treasury, and
  balance lock failures.
- [ ] Link to primary Polkadot SDK or docs.rs references.

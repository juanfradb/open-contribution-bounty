# PVM-Based Substrate Blockchain

This module guides learners through building an experimental Polkadot SDK chain
that exposes PolkaVM execution through `pallet_revive`. It also explains the
boundary between today's practical PVM path and the longer-term JAM/PVM runtime
executor direction.

## Learning Outcomes

After completing this module, learners should be able to:

- Explain PVM, PolkaVM, RISC-V, `pallet_revive`, and `revive`.
- Distinguish contract-level PVM execution from full runtime executor
  replacement.
- Add `pallet_revive` to a Substrate runtime for experimental contract
  execution.
- Configure contract deposits, gas/weight limits, account mapping, and upload
  origins.
- Compile a Solidity contract with `resolc` into PolkaVM-compatible output.
- Upload, instantiate, call, and debug a PolkaVM contract.

## Scope

The bounty asks for a PVM-based Substrate blockchain and notes that replacing
the Wasm executor with a PVM executor can be experimental. Current public SDK
material makes one path ready enough for a course:

- use `pallet_revive` for PolkaVM smart contracts;
- explain that it is experimental;
- explain that JAM uses PVM as part of a broader future execution model;
- do not claim the standard Substrate runtime Wasm executor is replaced in
  production today.

This course therefore has two lanes:

- Practical lane: add `pallet_revive` and run PolkaVM contracts.
- Research lane: explain what would be required to replace the runtime executor.

## Architecture

PolkaVM is a RISC-V based virtual machine. In current Polkadot SDK usage, the
main integration point is `pallet_revive`, an experimental FRAME pallet for
deploying and executing PolkaVM smart contracts.

The toolchain is:

1. Solidity source.
2. `solc` frontend support.
3. `resolc` from the `revive` compiler project.
4. RISC-V output and PolkaVM blob.
5. Runtime upload through `pallet_revive`.
6. Contract execution through `pallet_revive` dispatchables.

This is different from `pallet_contracts`, which is the older Wasm smart
contract pallet. It is also different from a full Substrate runtime executor
replacement. Runtime logic still compiles to Wasm unless the learner is doing a
separate executor research project.

## Runtime Setup

Start from a minimal Substrate or parachain template with:

- `frame_system`;
- `pallet_timestamp`;
- `pallet_balances`;
- `pallet_transaction_payment`;
- `pallet_sudo` or local governance for course control;
- `pallet_revive`.

The `pallet_revive::Config` surface is large because it covers native accounts,
Ethereum-style accounts, deposits, gas scaling, storage, precompiles, and memory
limits. Course material should explain each class of configuration rather than
paste a fragile version-specific implementation.

Important configuration groups:

- Currency and balance:
  - `Currency`;
  - `Balance`;
  - `Deposit`;
  - `DepositPerByte`;
  - `DepositPerItem`;
  - `DepositPerChildTrieItem`.
- Contract access:
  - `UploadOrigin`;
  - `InstantiateOrigin`;
  - `AddressMapper`;
  - `AutoMap`.
- EVM compatibility:
  - `AllowEVMBytecode`;
  - `ChainId`;
  - `NativeToEthRatio`;
  - `FeeInfo`;
  - `GasScale`;
  - `MaxEthExtrinsicWeight`.
- Execution limits:
  - `RuntimeMemory`;
  - `PVFMemory`;
  - `CodeHashLockupDepositPercent`;
  - `DebugEnabled`.
- Integration:
  - `RuntimeCall`;
  - `RuntimeEvent`;
  - `RuntimeHoldReason`;
  - `Time`;
  - `FindAuthor`;
  - `Precompiles`;
  - `WeightInfo`.

For a local course runtime, use permissive origins such as signed upload and
signed instantiate. For production-facing notes, make origin policy, code
review, and deposit economics explicit.

## Dispatchables To Teach

The core `pallet_revive` calls for the lesson are:

- `upload_code`: stores a validated VM module and reserves code deposit.
- `instantiate`: creates a contract from an existing code hash.
- `instantiate_with_code`: uploads and instantiates in one step.
- `call`: calls a deployed contract.
- `remove_code`: removes code when refcount rules allow it.
- `map_account` and `unmap_account`: map native accounts when explicit mapping
  is used.
- `eth_transact`: accepts Ethereum-style transaction payloads when EVM
  compatibility is enabled.

The course should start with native `upload_code`, `instantiate`, and `call`.
Add Ethereum-style `eth_transact` only after learners understand native revive
flows.

## Contract Build Flow

Install the contract toolchain:

```sh
solc --version
resolc --version
```

Compile a small Solidity contract:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Counter {
    uint256 public value;

    function increment() public {
        value += 1;
    }
}
```

The course should use the current `resolc` command from the revive docs for the
target release, then produce the artifact consumed by `pallet_revive`. Do not
hard-code an old compiler flag set into the lesson; `revive` and PolkaVM are
moving quickly.

## Execution Flow

1. Start local node with `pallet_revive`.
2. Fund Alice.
3. Compile `Counter.sol` with `resolc`.
4. Upload the PolkaVM code with `upload_code`.
5. Capture the returned code hash.
6. Instantiate `Counter` from the code hash.
7. Call `increment`.
8. Query contract storage or use ABI-compatible tooling to read `value`.
9. Confirm fees and storage deposits were charged.
10. Remove unused code only after no contracts reference it.

## Debugging

For host function tracing, raise runtime revive logs:

```sh
cargo run --release -- --dev -lerror,runtime::revive::strace=trace,runtime::revive=debug
```

Teach these failure classes:

- invalid PolkaVM blob;
- missing account mapping;
- storage deposit too low;
- gas or weight limit too low;
- unsupported EVM bytecode when `AllowEVMBytecode` is false;
- fixed heap or stack limits trapping code that worked on EVM;
- semantic differences between EVM and PVM.

## Runtime Executor Research Lane

A full PVM runtime executor replacement is not the same as adding
`pallet_revive`. A real research implementation would need:

- runtime compiler target from FRAME runtime code to PVM-compatible code;
- deterministic host function ABI for runtime execution;
- state database access model;
- block execution and transaction validation integration;
- benchmarking or metering replacement;
- consensus-critical compatibility tests;
- upgrade path for existing Wasm runtimes;
- validator execution support.

This belongs in an experimental extension section. The course should not present
it as production-ready.

## Tests

1. Runtime wiring:
   - node builds with `pallet_revive`;
   - `construct_runtime!` includes the pallet;
   - metadata exposes revive calls.

2. Contract lifecycle:
   - upload succeeds;
   - instantiate succeeds;
   - call succeeds;
   - storage changes are observable;
   - removal respects code refcount rules.

3. Deposits and fees:
   - upload reserves code deposit;
   - contract storage charges deposits;
   - unused weight is refunded;
   - insufficient deposit fails.

4. Limits:
   - low gas or weight limit fails;
   - oversized code fails;
   - memory limit errors are documented.

5. Compatibility:
   - Solidity contract compiled with `resolc` runs;
   - known EVM semantic differences are documented;
   - EVM bytecode path is tested only if enabled.

## Common Mistakes

- Claiming `pallet_revive` replaces the whole Substrate runtime Wasm executor.
- Presenting PolkaVM as production-stable without the experimental caveat.
- Confusing `pallet_contracts` Wasm contracts with `pallet_revive` PolkaVM
  contracts.
- Ignoring storage deposits and code refcount behavior.
- Setting `DebugEnabled` in a production-facing example without warning.
- Enabling EVM bytecode without testing chain id, gas scale, fee conversion, and
  account mapping.
- Assuming Solidity contracts behave exactly like EVM contracts.
- Hard-coding compiler flags from an old revive release.

## References

- [Polkadot Wiki: JAM chain](https://wiki.polkadot.com/docs/learn-jam-chain)
- [Polkadot Developer Docs: PolkaVM design](https://docs.polkadot.com/polkadot-protocol/smart-contract-basics/polkavm-design/)
- [Polkadot Developer Docs: add smart contract functionality](https://docs.polkadot.com/develop/parachains/customize-parachain/add-smart-contract-functionality/)
- [Polkadot Wiki: smart contracts](https://wiki.polkadot.com/learn/learn-smart-contracts/)
- [pallet-revive docs](https://docs.rs/pallet-revive/latest/pallet_revive/)
- [pallet-revive Config docs](https://docs.rs/pallet-revive/latest/pallet_revive/pallet/trait.Config.html)
- [PolkaVM repository](https://github.com/koute/polkavm)
- [revive compiler repository](https://github.com/paritytech/revive)
- [revive compiler docs](https://paritytech.github.io/revive/)

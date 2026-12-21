# Security Policy and Threat Model

## Status and scope

This repository contains an internal review, not an independent security audit. No external review or Testnet deployment is claimed. Do not treat this implementation as production-ready for real-value use without an independent review and deployment-specific verification.

## Threat model

| Asset | Threat | Mitigation | Test coverage |
| --- | --- | --- | --- |
| Pooled token A and B | Unauthorized transfers, reserve drain, or invalid token direction | Authenticated trader/provider arguments, checked reserves, only the configured token pair is accepted, and state updates precede token calls | `test_swap_failures_and_slippage`, `test_full_user_flow_lifecycle_and_token_conservation` |
| LP claims and pooled reserves | First-depositor share inflation or over-minting | Permanently locked minimum supply; subsequent shares round down; reserve-matched required token rounds up; shares are priced from stored reserves, so tokens sent directly to the pool do not change the share price | `test_first_depositor_share_inflation_via_swaps_is_not_profitable`, `test_first_depositor_share_inflation_via_direct_transfer_is_not_profitable` (`contracts/amm_pool/tests/share_inflation.rs`), `test_add_liquidity_initial_and_subsequent_optimal_matching`, `test_math_unit_edge_cases` |
| User swap/deposit/withdraw intent | Stale execution or unexpectedly poor amounts | Ledger deadlines on all value-moving entrypoints and per-operation minimum amounts | `test_liquidity_minimums_and_deadlines`, `test_swap_failures_and_slippage` |
| Pool accounting | Arithmetic overflow, underflow, or zero reserve | Checked `i128` operations, positive input validation, and output bounds | `test_math_unit_edge_cases`, `test_property_fuzz_invariants_across_random_operations` |
| Pool accounting during token calls | Reentrant token callback | Temporary reentrancy guard and checks-effects-interactions ordering | `test_reentrancy_guard_blocks_callback` |
| Administrative controls | Unauthorized fee, pause, or admin-transfer changes | Auth on each administrative entrypoint, admin identity checks, capped fee, two-step transfer | `test_set_fee_rate_success_bounds_and_permissions`, `test_two_step_admin_transfer_and_authentication`, `test_pause_blocks_adds_and_swaps_but_allows_withdrawals` |
| LP position records | Storage growth or expired active positions | Per-provider persistent entries, active-position TTL extension, and pruning at zero balance | `test_storage_placement_and_ttl_extension` |

These are source-level test mappings, not claims that an external security reviewer has validated the mitigations.

## Liveness notes

Pool availability depends on Soroban storage TTLs. Instance keys share one TTL; each `LiquidityProvider(Address)` entry has its own persistent TTL. The storage layout, TTL constants, day conversions at 5-second ledgers, and the calls that extend those entries are documented in [State & Soroban Storage Layout](ARCHITECTURE.md#2-state--soroban-storage-layout).

Mutating entrypoints extend the instance TTL. Only `add_liquidity` and a partial `remove_liquidity` extend that provider's persistent TTL. Read-only entrypoints do not extend TTLs. Swaps and admin calls can therefore keep the pool instance live while an inactive provider's position ages toward archival.

If an instance or persistent entry expires, Soroban archives it. Archived entries must be restored before they can be read or written; this contract has no restore helper. Restoration does not apply the contract's `3_888_000`-ledger extension. An archived `LiquidityProvider(Address)` record still represents that provider's shares in `lp_token_supply`, but the provider cannot add, remove, or query the position until the entry is restored. Temporary `ReentrancyLock` entries are deleted on expiry and are removed before a successful mutating invocation returns.

## Known limitations and trust assumptions

- Fee-on-transfer, rebasing, and non-standard token contracts are unsupported; reserve accounting assumes exact token transfers.
- Tokens sent directly to the pool contract address (instead of through `add_liquidity` or a swap) raise the pool's token balance but not `reserve_a`/`reserve_b`. Those tokens are credited to nobody, are not included in swap quotes or LP withdrawals, and cannot be recovered by the current code.
- LP shares are internal and non-transferable. There is no factory or duplicate-pair registry.
- The administrator controls fees (within the 10% cap), pause state, and future admin proposal. The pause blocks swaps and additions; withdrawals remain enabled.
- The contract has no in-contract Wasm upgrade entrypoint. The source does not establish who controls any deployment-level upgrade authority; verify this for an actual deployment (`TODO`). See the [Testnet verification procedure](docs/UPGRADE_VERIFICATION.md).
- `deploy-testnet.sh` must not leave a newly deployed pool uninitialized: `initialize` accepts the caller-supplied `admin` and token pair, so an attacker who observes an uninitialized contract ID can front-run initialization and seize admin control. The default script flow requires token/admin parameters before deploy and initializes immediately; `ALLOW_UNINITIALIZED=true` is an explicit unsafe opt-in for manual initialization only.
- No independent security audit, production deployment, CI coverage result, or deployed address is claimed (`TODO` where applicable). Local native coverage is recorded in `REVIEW_CHECKLIST.md` and is not CI coverage.
- The pinned Soroban SDK's native `testutils` graph includes `crypto-bigint 0.5.5` (RUSTSEC-2026-0387) and `curve25519-dalek 4.1.3` (RUSTSEC-2026-0620). `cargo tree --target wasm32-unknown-unknown -e normal -i <crate>` confirms neither is in the contract Wasm dependency graph. CI scopes audit to Wasm; it ignores only RUSTSEC-2026-0387 because `cargo-audit` reads the whole lockfile, including test-only dependencies. Reassess this exception when updating the SDK or test support; this is not a claim that the native dependency graph is vulnerability-free.
- The scoped dependency scan also reports unmaintained-crate warnings for `adler 1.0.2`, `chrono 0.4.45`, and `paste 1.0.15`; the advisory feed reports no fixed upgrades for these versions.
- Soroban protocol behavior, token issuer controls, and off-chain transaction construction remain external trust assumptions.

## Responsible disclosure

Please report vulnerabilities privately to `aesdecodes@blocksmith-forge.com` rather than opening a public issue. Include the affected entrypoint, impact, and a minimal reproduction where possible. Do not include private keys or other secrets in a report.

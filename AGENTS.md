# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **`Dockerfile` builds asicseer-pool from source.** Don't go back to copying binaries out of a prebuilt image: the one this repo used was amd64-only while the manifest claimed aarch64.
- **Keep the `pool_fee` placeholder substitution in `fileModels/asicseer.conf.ts`.** asicseer-pool reads the fee with jansson's `json_is_real`, which rejects a whole number and falls back to 1%, so plain `JSON.stringify` turns a 0% fee into 1%.
- **Don't let `main` throw for a user-fixable problem, and don't reduce the `mining` check to a port probe.** A thrown `main` crash-loops and leaks a mount set each cycle; asicseer-pool holds the stratum port open while it has no block template.
- **Wipe statistics in `main` before the daemons launch, and chain-check the payout address by prefix.** The pool reloads its totals from `pool.status` at start, and Flowee's `validateaddress` calls every CashAddr invalid.

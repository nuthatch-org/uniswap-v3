# uniswap-v3

A [nuthatch](https://github.com/nuthatch-org/nuthatch) nest that indexes **Uniswap V3** — every
pool, discovered automatically from the factory, and its swaps, mints, and burns — into a local SQL
database. One binary, one config file, no graph-node, no gateway, no query fees.

Configured for **Arbitrum One** here (`0x1F98431c8aD98523631AE4a59f267346ea31F984`, shared with
Ethereum, Optimism, and Polygon; re-pointing to those chains is a two-line edit of `chain` and
`chain_id`). **Base** uses a different factory address (`0x33128a8fC17869897dcE68Ed026d694621f6FDfD`,
deployed at block `1371680`); see `nuthatch.base.toml` for a ready-to-run Base config.

## The one interesting line

Uniswap doesn't have a fixed set of contracts — it has a **factory** that spawns a new pool contract
for every token pair + fee tier, thousands of them. nuthatch handles that with a single rule:

```toml
[[factories]]
watch = "factory"        # the factory contract
event = "PoolCreated"    # …emits this when a pool is born
child_param = "pool"     # …carrying the new pool's address
template = "pool"        # …which we index under the shared `pool` ABI
```

That's the whole "dynamic data sources" story. Every pool that has ever existed or ever will is
discovered at runtime and indexed under shared tables (`pool__swap`, `pool__mint`, …), distinguished
by the implicit `address` column. No per-pool configuration.

## The other interesting line

`PoolCreated` carries `token0`, `token1` and `fee` in its topics, so those need no contract call. What
it cannot carry is what those tokens *are*. The Uniswap subgraph's mapping calls `symbol()` and
`decimals()` on each new pool's tokens; this nest declares the same read, and the host schedules it:

```toml
[[calls]]
name = "token0_symbol"
on = "factory__pool_created"   # one call per row of this table
contract_column = "{token0}"   # …against the address that row carries
signature = "symbol()"
```

Four such declarations (symbol and decimals, for each side of the pair) produce four tables, resolved
at each row's own block and deduplicated before the RPC. `decimals` is the one that matters for
correctness: it is what turns a raw `amount` into the decimal-adjusted figure a subgraph reports.

## What you get

Raw event tables (`factory__pool_created`, `pool__swap`, `pool__mint`, `pool__burn`, …) plus authored
SQL **views** — the intended query surface:

| view | what it is |
|------|------------|
| `pools` | the pool registry: token pair, fee tier, tick spacing, creation block |
| `swaps` | every swap, joined to its pair, with the price derived from `sqrtPriceX96` |
| `pool_stats` | per-pool swap/mint/burn counts + latest price |
| `pool_volume` | per-pool gross volume (`sum(abs(amount))`) — the subgraph's `volumeToken0/1` |
| `tokens` | every token, with its symbol and decimals, ranked by how many pools reference it |
| `token_metadata` | `symbol()` / `decimals()` per token, decoded from the declared `[[calls]]` |
| `global` | one-row network summary |

```sh
nuthatch sql --dir . "SELECT * FROM global"
nuthatch sql --dir . "SELECT pool, swaps, volume_token0, volume_token1 FROM pool_volume ORDER BY swaps DESC LIMIT 10"
```

## Run it

```sh
nuthatch init --from https://github.com/nuthatch-org/uniswap-v3   # clone this nest
nuthatch dev --dir uniswap-v3 --backfill 3000000 --seal-direct --window 5000 \
  --rpc "$ARB_RPC" --state-rpc "$ARB_RPC"                          # a recent slice
nuthatch sql --dir uniswap-v3                                      # query away
```

`$ARB_RPC` is an Arbitrum One archive endpoint (a free Alchemy, Infura or dRPC key works; this was measured
with Alchemy). The keyless endpoint in `nuthatch.toml` is only a placeholder default. Check yours first with
`nuthatch doctor --rpc "$ARB_RPC"`, which reports archive depth among other things.

Measured on 2026-12-11 with the `nuthatch` v5.25.5 release binary, from an empty directory:

```console
$ nuthatch init --from https://github.com/nuthatch-org/uniswap-v3
✓ nest 'uniswap-v3' ready - uniswap-v3 on arbitrum-one, 1 contract(s), 12 table(s), 0 anonymous event(s) skipped
$ nuthatch dev --dir uniswap-v3 --backfill 3000000 --seal-direct --window 5000 --rpc "$ARB_RPC" --state-rpc "$ARB_RPC"
INFO factory nest: 1 template(s), 1 rule(s) - children discovered at runtime
INFO seal-direct factory backfill: 529314346..=532311127 (tip 532314346, sequential two-pass)…
INFO ✓ sealing history done - 279 events over blocks 529314346..=532311127 in 26s, 10 ev/s
INFO ✓ caught up to tip at block 532314442 - 0 events in 0s, 0 ev/s; now following
```

27 s from the command to a caught-up nest. In a second terminal:

```console
$ nuthatch sql --dir uniswap-v3 "SELECT * FROM global"
 pools | tokens | swaps | mints | burns | pools_with_swaps
-------+--------+-------+-------+-------+------------------
 20    | 24     | 77    | 41    | 9     | 6
```

(Counts move with the chain.) The window matters: a nest only knows the pools created inside it, so a
100,000-block slice (about 7 hours on Arbitrum) found **no** pool creations at all and indexed 0 events. With
`--backfill 10000000` (about 29 days) the same run took 2 min 5 s of sealing and found 63 pools, 741 swaps,
with symbols and decimals resolved (WETH 18, USDC 6, ...).

**`--state-rpc` is not optional here.** This nest declares `[[calls]]` to read each token's `symbol()`
and `decimals()` (see above), and those are historical `eth_call`s pinned at the block the pool was
created in, so they need an **archive** endpoint. Without the flag the nest refuses to start and says
so. It is deliberately a flag rather than a `nuthatch.toml` field, because an archive URL usually
carries an API key and the config is pinned into the nest's content address.

If port 8288 is taken, add `--listen 127.0.0.1:<port>` to `dev` and `--url http://127.0.0.1:<port>` to `sql`.

A full-history, every-pool-since-launch backfill is a much bigger job: the dominant cost is not the logs
or the calls but one `eth_getBlockByNumber` per block containing a matching log, measured at roughly
99% of the request bill. Budget for it, or run a slice.

## Parity — checked against the canonical Uniswap V3 subgraph

`checks/` pins this nest's decode against the official Uniswap V3 Arbitrum subgraph
(`3V7ZY6muhxaQL5qvntX1CFXJ32W7BxXZTGTwmpH5J4t3`), queried at the **same block**, for the WETH/USDC
0.05% pool (`0xC696…E8D0`). Raw on-chain units — byte-exact, no floating point:

| metric @ block 485,300,000 | nuthatch | subgraph | |
|---|---|---|---|
| `sqrtPriceX96` | `3419540503345272445389517` | `3419540503345272445389517` | exact |
| `tick` | −201022 | −201022 | exact |
| `liquidity` | `2712824308373787012` | `2712824308373787012` | exact |
| windowed vol WETH (base) | `382317931565321634085` | 382.317931566 ×1e18 | exact |
| windowed vol USDC (base) | `711461147736` | 711461.147736 ×1e6 | exact |

Volume is windowed over (485,280,000, 485,300,000] — the subgraph stores cumulative totals, so the
window is its diff between the two blocks (633 swaps). Run with `nuthatch check` once a backfill covers
block 485,300,000 for the pool.

## Honest edges

- **USD pricing** isn't here. Symbols and decimals are (see `token_metadata` and `tokens`), but
  `pool_volume` and `swaps` amounts stay in *raw* units: divide by the token's `decimals` for human values,
  and join an external price source for USD.
- Amounts are the exact on-chain **int256** values (signed: one leg in, one out); `pool_volume` sums
  their absolute value. The `*_dec` columns are `DECIMAL(38,0)`, so arithmetic is exact, not floating.

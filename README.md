# clone-lin-uniswap-v4-liqmath

Experimental LIN clone of Uniswap v4 `LiquidityMath.addDelta` (uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_liqmath/`, `make uniswap-v4-liqmath-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_liqmath.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Liquidity `x` and signed delta `y` are function arguments.

## What this is not

- Not mainnet uint128 / int128 / Uniswap v4 pool parity
- Yul assembly, `signextend`, `shr(128, z)`, `SafeCastOverflow` selector and host uint128/int128 are **not executed**
- LPFeeLibrary, ProtocolFeeLibrary, ParseBytes/BeforeSwapDelta and SwapMath are cloned separately
- Overflow, underflow and `INT64_MIN` delta fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/LiquidityMath.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `ce5cfcd4f63b002ac36017f9e2259da8b5cecabd` SHA-256 `67a39e58732340af4870342ba9230691f35501d89ed8725ca1b338deaa0eb26a`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.

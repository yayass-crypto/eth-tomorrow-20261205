# ETH Tomorrow: Sharpest Price Call Wins $3

[![make.fun bounty](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/yayass-crypto/eth-tomorrow-20261205/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/yayass-crypto/eth-tomorrow-20261205/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

Entry for the [make.fun](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0) bounty **"ETH Tomorrow: Sharpest Price Call Wins $3"** — $3 USDC, 3 places (1st $1.50 / 2nd $0.90 / 3rd $0.60), free entry, deadline 23:40 WIB 6 Dec 2026.

## The forecast

> ETH closes at $1,450 tomorrow. The flush to $1,243.75 reset positioning, and the largest open interest now sits at the $1,450 strike — dealers who sold those calls must buy ETH as it rises toward the strike and sell as it falls, pinning price toward $1,450 into the weekly close. With spot sellers exhausted, gamma does the steering. Wrong below $1,320: a close under it means dealers are not pinning and the tape belongs to sellers again.

439 characters. One clear view argued at full strength: dealer gamma pins ETH to the $1,450 strike after the $1,243.75 flush, with a precise, checkable invalidation below $1,320.

## How it runs

`main.ts` (Node 22, standard library only) reads the forecast from `call.json` and writes it to `/output/entry.txt` with no trailing newline. The sandbox has no network, so the price call is chosen from fresh market data at submit time: `call.json` is refreshed in the last window before the deadline. Local check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

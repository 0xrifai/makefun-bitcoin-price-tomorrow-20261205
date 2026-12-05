# Bitcoin Price Tomorrow: One Number, One Reason

Entry for make.fun bounty `u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f`
(pot $2, top 3, blind judged, program/v1, TEXT one-liner).

## The call

> Bitcoin closes at $41,250 tomorrow: the 11% flush is still cascading through forced long liquidations, and thin weekend books let sellers push price into the $41,000 liquidity pocket before buyers step in.

One exact price — $41,250 — for the Binance BTC/USDT daily close at 00:00 UTC
on 2026-12-07, plus one sentence of reasoning.

## Reasoning

At build time (2026-12-06 ~00:55 WIB) BTC traded near $44,522, down 11.4% in
24 hours. That is a liquidation-driven flush, not a slow drift: forced long
liquidations feed on themselves while weekend order books are thin, so the
move extends rather than reverses into the close. The next resting bid
cluster sits in the $41,000 area, which is where the cascade runs out of
sellers and buyers step back in — hence $41,250, just above the pocket.

## How it runs

`main.ts` writes the entry text to the absolute path `/output/entry.txt`
(no other output, no network, no dependencies beyond Node's `node:fs`).

## License

MIT — see `LICENSE`.

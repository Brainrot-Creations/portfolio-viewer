# Portfolio — deploy your own

Your own live net-worth dashboard on your own Vercel, in about two minutes. You keep
**one file** — `transactions.json`, your holdings. The app itself is served and kept up to
date centrally at [finance.brainrotcreations.com](https://finance.brainrotcreations.com),
so there's **nothing to build, clone, or update**. Live prices (stocks, ETFs, crypto,
metals, mutual funds, FX) come from the public API at `api.finance.brainrotcreations.com`.

**Your holdings never leave your host.** The app reads them from `transactions.json` on
your own site; only the ticker symbols are looked up for prices.

## Quick start

1. **Use this template** (green "Use this template" button on GitHub) to make your own repo
   — or click Deploy below and Vercel forks it for you.

   [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Brainrot-Creations/portfolio-template)

   <!-- ^ Update this repository-url to your published template repo before sharing. -->

2. **Edit `transactions.json`** with your holdings (format below).
3. **Deploy to Vercel** — import your repo at [vercel.com/new](https://vercel.com/new).
   No framework, no build step; it's served as static files. Every push redeploys.

## `transactions.json` format

```json
{
  "baseCurrency": "USD",
  "transactions": [
    {
      "group": "Brokerage",
      "currency": "USD",
      "transactions": [
        {
          "symbol": "AAPL",
          "source": "yahoo",
          "type": "buy",
          "quantity": 15,
          "price": 150.25,
          "date": "2023-02-10",
          "label": "Apple"
        }
      ]
    }
  ]
}
```

Field by field:

- **`baseCurrency`** — everything is converted to this for the totals.
- **`group`** — a platform / account section. `currency` on a group is the default price
  currency for the holdings inside it.
- **`symbol`** — ticker / instrument id (see sources below).
- **`source`** — where the live price comes from (see table).
- **`type`** — `"buy"`, `"sell"`, or `"income"`.
- **`quantity`** / **`price`** — how many units, and your cost per unit (cost basis).
- **`date`** — ISO date of the lot.
- **`label`** (optional) — display-name override. **`currency`** (optional) — per-holding
  currency override.

More:

- **Nest groups** for sub-sections (they render as a labelled left rail), e.g.
  `Brokerage → Roth IRA → VOO`. Use `"subgroup"` on a holding for the second level.
- **Cash**: `"source": "cash"`, `"quantity": 1`, `"price": <balance>`.
- **Fixed / unpriced** (bonds, assets valued at cost): `"source": "fixed"`.
- **Recurring** (a monthly SIP / 401k, etc.): add
  `"recurring": { "amount": 500, "every": "month", "start": "2023-01-01" }` instead of a
  single `quantity`/`price` — it's expanded into one lot per period up to today.
- **Partial ownership**: add `"ownership": 50` (a percentage, default 100) to a holding —
  or a whole group — for a jointly-owned asset. Its value/cost count toward your net worth
  at that share while quantity + price still show the full asset.

> `transactions.json` is plain JSON, so no comments and no trailing commas.

### Supported `source` values

| source | prices from | symbol is |
| --- | --- | --- |
| `yahoo` | Yahoo Finance | ticker (`AAPL`, `VOO`, `BTC-USD`, `INFY.NS`) |
| `commodities` / `safegold` | MoneyControl / SafeGold | `gold` \| `silver` |
| `mf` | AMFI (Indian mutual funds) | AMFI scheme code (`120503`) |
| `property` | Government circle rate | `state/city/locality/type` |
| `cash` | — (valued at balance) | anything, e.g. `cash` |
| `fixed` | — (valued at cost) | anything |
| `hiive` / `forge` / `npm` | private-market marketplaces | company slug |

Multi-currency is automatic — a holding priced in INR is converted to your `baseCurrency`
using live FX.

## Previewing locally

Because browsers block `fetch()` of a local file over `file://`, **double-clicking
`index.html` won't load `transactions.json`.** To preview before deploying, serve the
folder over http from the repo directory:

```bash
npx serve            # then open the printed http://localhost:… URL
# or:  python3 -m http.server 8080   →  http://localhost:8080
```

(Once deployed to Vercel it's served over http, so it just works.)

## How it works

`index.html` is a tiny shell. It loads `https://finance.brainrotcreations.com/embed.js` —
a single self-contained script (the whole app, CSS and fonts inlined) — which mounts into
`<div id="root">` and fetches your `transactions.json` from your own site. Because the app
is hosted centrally, improvements ship to every deployment automatically; your repo only
ever holds your data.

## License

MIT.

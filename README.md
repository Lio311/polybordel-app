# Polybordel

Polybordel is a play-money prediction market in Hebrew, modelled on the look of Polymarket. An admin opens yes/no questions about news, sports, politics and similar topics, visitors bet on an outcome, and winners are credited when the admin settles the question.

**No real money is involved.** A new account receives a virtual balance of $1,000, which is a number in a database column. The code has no payment provider, no deposit or withdrawal, no crypto wallet, and no way to turn a balance into anything of value. The dollar signs in the interface, and the button that says "withdraw" in the "איך זה עובד" tour, are decoration.

**The project is frozen.** Work on it stopped in 2026, the site is no longer online, and the repository is kept for reference. It never got past the prototype stage: its access control and input checks have not been hardened, so do not run it as is for people you don't know.

## How a market works

A market has a title, resolution rules, an image, a category, an end date, and two options, Yes and No. The admin sets the opening chance of Yes, from 1% to 99%, and No gets the rest. These percentages are also the prices, and only the admin can change them. Bets add to a market's volume and do not move its odds.

Pressing כן or לא places a fixed bet of $10. The server takes the amount off the balance, works out how many shares it buys (the stake divided by the chance), stores a row in `transactions`, and adds the stake to the volume. An unlikely outcome therefore buys more shares than a likely one.

The end date does not close or settle anything on its own. After it passes, the market shows up in the admin page under "ממתינים להכרעה", where the admin picks the winning side. Every bet on that side is then credited according to its shares, and the market leaves the home page.

## What is on the site

The home page lists open markets, ordered by volume, or newest first inside a category. The admin can pin a market. Pinned markets come first, and the first of them gets the large featured card.

Beside it is a sidebar with live data that needs no API keys:

| Data | Source | Cached for |
|---|---|---|
| Dollar to shekel rate | Frankfurter | 5 minutes |
| Bitcoin and Ether | CoinGecko | 5 minutes |
| S&P 500 and NASDAQ | Yahoo Finance | 5 minutes |
| Headlines | BBC RSS feeds (world, technology, sport), translated to Hebrew through Google Translate | 10 minutes |

If a price source answers with an error, its values show as a dash; if one cannot be reached at all, the whole price panel does. If a translation fails, the headline stays in English.

The admin page is at `/admin`, behind Clerk sign-in. It creates, edits, pins, deletes and settles markets.

## Built with

Next.js 16 (App Router, server actions) and React 19, in TypeScript, with CSS modules and no UI library. Clerk handles accounts. The data is in Neon Postgres through Drizzle ORM, over Neon's HTTP driver.

That driver has no interactive transactions, so placing a bet is a series of separate updates: balance, transaction row, volume. If one fails in the middle, the earlier ones stay.

All amounts are stored as whole cents. The tables are in [`src/lib/schema.ts`](src/lib/schema.ts):

| Table | Holds |
|---|---|
| `users` | Clerk user id and virtual balance. The row is created the first time the site loads the balance |
| `bets` | Markets: text, image, category, end date, volume, pinned and resolved flags, winning option |
| `bet_options` | The Yes and No options of each market, with their chances |
| `transactions` | Every bet: who, which option, amount, shares |

## Running it locally

You need a Neon database and a Clerk application. Put their values in `.env.local`, which Git ignores:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Neon connection string |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk, browser side |
| `CLERK_SECRET_KEY` | Clerk, server side |

Then create the four tables. The repository has no migration files and no script for this. [`drizzle.config.ts`](drizzle.config.ts) is ready for Drizzle Kit and reads `.env.local`, but `drizzle-kit` is not among the dependencies, so add it to your copy first or create the tables by hand from the schema.

```bash
npm install
npm run dev
```

A new database has no markets, and the home page says so until you create one in `/admin`.

The other scripts are `npm run build`, `npm run start` and `npm run lint`. There are no automated tests. A build does not need the database: the connection opens on the first query, and the pages that read data are rendered per request.

## Known limits

- Settling works correctly only for the first market created. The form sends fixed option ids (1 and 2) and does not look up the ids of the market being settled.
- The payout formula does not match the scale of the stakes, so balances after a settled market are not meaningful yet.
- A market that already has bets cannot be deleted, because `transactions` points at its options.
- There is no selling, no list of your own bets, and no page for a single market. The tour describes selling and moving odds, and the share button links to `/bet/<id>`, but neither exists.
- The search box is not connected to anything.
- The chart and the two news items on the featured card are fixed placeholders.
- The balance in the header loads once per page view. Refresh to see it after a bet.

## Where things are

| Path | Contents |
|---|---|
| `src/app/page.tsx` | Home page: categories, ordering, pinning |
| `src/app/actions.ts` | Placing a bet |
| `src/app/admin/` | The admin page and its actions |
| `src/app/api/balance/route.ts` | Reads the balance, and creates the user on first visit |
| `src/lib/admin.ts` | Creating markets and paying winners |
| `src/lib/liveData.ts` | Sidebar prices and headlines |
| `src/middleware.ts` | Clerk, and sign-in for `/admin` |

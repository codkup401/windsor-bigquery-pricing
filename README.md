# Windsor.ai BigQuery pricing: does BigQuery count as a data source, which tier covers your warehouse syncs, and what you actually pay (full plan table)

BigQuery is included on every Windsor.ai plan, free forever included, and it never counts toward a limit. Two numbers drive the bill: data sources (platform connectors) and accounts (the specific IDs you select inside those platforms). One business pulling Google Ads, Meta Ads and GA4 into BigQuery lands on Basic at $19 a month billed annually, or $23 month to month.

What changes the math for warehouse projects is a separate limit that has nothing to do with BigQuery itself: destination tasks. Basic gives you five per day, and every backfill eats one. Below is the full price list, the counting rules behind it, and the setups where the cheap plan stops working.

> **Quick answer for most readers**
> - 3 platforms or fewer, a handful of tables refreshed daily: **Basic, $19/month annual or $23 monthly** — 3 data sources, 75 accounts, 5 daily destination tasks.
> - More than five tables synced daily, or you need hourly refreshes: **Standard, $99/month annual or $118 monthly** — 7 sources, 75 accounts, unlimited destination tasks.
> - 👉 [Check current Windsor.ai plan prices and start on the no-card free tier](https://windsor.ai/pricing/?fpr=li-353182)

## All six Windsor.ai plans with current prices

| Plan | Price, USD (annual / monthly) | Data sources | Accounts | Destination tasks and sync | Get started |
| --- | --- | --- | --- | --- | --- |
| Free forever | $0 | 1 | 1 | 5 tasks, daily sync, 30-day history | [Open the free plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Basic | $19 / $23 | 3 | 75 | 5 tasks, daily sync | [See Basic pricing](https://windsor.ai/pricing/?fpr=li-353182) |
| Standard | $99 / $118 | 7 | 75 | Unlimited tasks, daily or hourly | [See Standard pricing](https://windsor.ai/pricing/?fpr=li-353182) |
| Plus | $249 / $299 | 10 | 200 | Unlimited tasks, daily or hourly | [See Plus pricing](https://windsor.ai/pricing/?fpr=li-353182) |
| Professional | $499 / $598 | 14 | 500 | Unlimited tasks, down to every 15 minutes | [See Professional pricing](https://windsor.ai/pricing/?fpr=li-353182) |
| Enterprise | Quote | Up to 200 | Up to 50,000 | Unlimited | [Request an Enterprise quote](https://windsor.ai/pricing/?fpr=li-353182) |

Every plan, free included, carries all 350+ connectors and every destination. Paid plans add unlimited users and up to 10 years of data history; the free plan keeps 30 days of history and one user.

## Why BigQuery is never a line item on the invoice

Windsor.ai counts a data source as a platform connector such as Google Ads or Facebook Ads, and an account as one ID inside it, such as one ad account or one GA4 property. Destinations sit outside both counters. The company's counting guide states it directly: "Destinations are not counted: Claude, ChatGPT, Data Studio, Power BI, Google Sheets, BigQuery and every other destination are included on every plan."

A few consequences matter when you scope a warehouse project:

- Sending one connector to two destinations, say Google Ads to BigQuery and to Looker Studio, still uses one data source.
- Campaigns, fields, rows, reports and queries aren't metered. A Google Ads account running 50 campaigns counts as one account.
- Paid plans carry no monthly active row charge or data volume overage; the official FAQ answers the row question with "paid plans include unlimited rows".
- Your Google Cloud bill for BigQuery storage and query processing is separate from anything Windsor.ai charges.

## The limit that actually bites BigQuery users

A Looker Studio or Power BI dashboard pulls data on its own refresh schedule, and those BI syncs are unlimited on every plan, Basic included. A warehouse doesn't work that way. Rows land in BigQuery through destination tasks, which are scheduled writes into tables.

Basic includes five destination tasks, daily. Each backfill counts as one of them too, so re-pulling three months of history for four tables consumes four tasks the moment you run it. Standard removes the cap and adds hourly refreshes; Professional drops to every 15 minutes.

Count the tables you want refreshed daily before you count platforms. Google Ads, Meta Ads, GA4 and one combined table is four tasks and still leaves room on Basic. Five per-channel tables plus a summary table is six, and Basic can't cover that. Windsor.ai's Blended Data connector returns several sources as a single table, which is the cheapest way to stay inside five tasks when you have many connections.

👉 [Compare Basic and Standard limits on the pricing page](https://windsor.ai/pricing/?fpr=li-353182)

## Which plan your setup needs

Windsor.ai publishes worked examples that map cleanly onto warehouse projects.

- **One business on Google Ads, Facebook Ads and GA4:** 3 sources, 3 accounts, Basic. Three tables into BigQuery still leaves two tasks spare.
- **Ecommerce brand on Shopify, Facebook Ads, Google Ads, GA4 and Klaviyo:** 5 sources, 5 accounts, Standard, because Basic stops at three sources.
- **Agency with 20 clients under one Google Ads MCC, plus each client's Facebook Ads and GA4:** 3 sources and 60 accounts, which fits Basic on both counters. In BigQuery terms that only holds if you consolidate to one table per platform; 20 clients × 3 platforms as separate daily tables is 60 tasks and needs Standard.
- **Agency with 25 clients on Google Ads, Facebook Ads and GA4, five of them also on LinkedIn Ads:** 4 sources and 80 accounts, so Plus at $249.
- **Agency with 60 clients on the same 6 platforms:** 6 sources and 360 accounts, Professional.

The 75-account ceiling is where budgets break. Basic and Standard both stop at 75 accounts, so the 76th account costs $249 a month even when you're running only three platforms. Going the other way, unselecting accounts frees slots and stops that data flowing, and for most connectors the authorization survives, so you can re-select later without reconnecting.

👉 [See what Plus costs once you pass 75 accounts](https://windsor.ai/pricing/?fpr=li-353182)

## Costs and rules that aren't on the headline price

**Annual vs monthly.** The yearly discount works out to $4/month on Basic, $19 on Standard, $50 on Plus and $99 on Professional, advertised as up to 17% off.

**No refunds, no pausing.** All sales are final, prepaid monthly fees included. Cancelling an annual plan stops the next renewal but doesn't return the unused months, and there's no pause option. Downgrading converts unused time into account credit rather than money back. Third-party reviews echo this: Windsor.ai scores 3.7 from 88 Trustpilot reviews read in November 2026, and one-star entries describing a cancelled subscription that wasn't refunded are consistent with the published policy.

**The first 30 days.** A new free account gets 10 data sources, 15 accounts and 5 destination tasks with 30 days of history, no credit card required. After 30 days it steps down to 1 source, 1 account and 5 tasks; anything above that is paused rather than deleted, and you choose which connection stays active.

**History depth.** Paid plans reach back up to 10 years. The source platforms set their own ceilings regardless: Meta Ads insights go back 37 months and Search Console keeps 16 months. Backfills to a destination start on Basic, so loading years of history isn't possible on the free plan.

**Counting quirks that hit data teams.** A Google Sheets source counts each selected tab as one account. A Google Ads MCC isn't an account, but every client account selected under it is. Google Business Profile counts in blocks of 10 locations.

**API limits.** The Windsor.ai API allows 600 requests per minute and 10,000 per day. Clearing the cache more often than once every two hours returns a 429, so spread scheduled refreshes instead of stacking them.

## How Windsor.ai's BigQuery cost compares

| Tool | What drives the price | Where BigQuery sits |
| --- | --- | --- |
| Supermetrics | The destination you send to, plus fees for users, sources and accounts | Enterprise plan only, priced on request |
| Coupler.io | The number of destinations | Starter covers 1 destination, Active 3; paid plans from $24/month billed annually |
| Catchr | Platforms and accounts | From the $239 Growth plan |

The Windsor.ai model wins when you have many client accounts on few platforms and several destinations at once, since destinations cost nothing on any plan. It loses when your setup keeps adding platforms while account counts stay small. A brand running eight platforms with eight accounts lands on Windsor.ai's Plus at $249; a comparison published by Coupler.io puts the same setup on its own Active plan at $99. If your channel list grows every quarter and your account count doesn't, per-platform pricing gets expensive.

## FAQ

**Does BigQuery count as a data source in Windsor.ai?**
No. It's a destination, and destinations aren't counted on any plan.

**Can I connect BigQuery on the free plan?**
Yes. Free forever includes every destination, 1 data source, 1 account, 5 daily destination tasks and 30 days of history. What the free plan can't do is backfill history into BigQuery; that starts on Basic.

**What exactly is one destination task?**
One scheduled sync that writes data into a destination. Each backfill also counts as one. Basic caps them at five per day; Standard and above remove the cap.

**Will my data vanish if I cancel?**
Windsor.ai's answer page says connections above your limit are paused, not deleted. It doesn't promise to keep your warehouse history for you, so sync what you need into your own BigQuery and keep it there before cancelling.

**Do write actions touch my live campaigns?**
Read and write actions are listed on every plan, free included, and cover actions such as pausing campaigns and changing budgets. Reporting works without them; they run only when you invoke them.

**Does Windsor.ai charge by rows or data volume?**
No. Paid plans include unlimited rows, with no monthly active row charge or overage. API requests are rate-limited instead.

## What to do with this

Three platforms, few accounts, up to five daily tables: Basic at $19 annual. More than five tables a day or hourly refresh: Standard at $99. More than 75 accounts: Plus at $249, whatever your platform count. Beyond 14 sources or 500 accounts, you're in Enterprise quote territory.

Two things to confirm before paying. Annual plans aren't refunded mid-term, so start monthly if you're unsure the setup holds. And count your daily BigQuery tables against destination tasks, because that's the limit a warehouse project hits first.

👉 [Start on Windsor.ai's free plan, then upgrade to the tier your table count needs](https://windsor.ai/pricing/?fpr=li-353182)

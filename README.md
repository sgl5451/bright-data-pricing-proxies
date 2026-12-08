# Is Bright Data Legit? Yes: Verified Pricing, a $4/GB Rate That Ends After 3 Months, and Why Individuals Can't Buy Residential Proxies (Full Plan Table)

Bright Data is a real, identifiable business: Bright Data Ltd. in Israel, trading since 2014 under the name Luminati Networks until a 2021 rebrand, majority-owned since 2017 by the London private equity firm EMK Capital. It carries 4.3/5 on Trustpilot across 1,042 reviews and 4.7/5 on G2 across 356, and its Trust Center lists ISO 27001, SOC 2, SOC 3 and CSA STAR certificates plus a PwC ISAE 3000 Type II report dated June 30, 2026 (readable only after you accept confidentiality terms). Nothing in the public record suggests a scam.

Whether it suits you is a separate question. On July 7, 2026, Bright Data restricted new residential proxy zones to KYC-verified registered companies, which locks out individuals and anyone signing up with a personal email. The $4/GB figure most reviews quote is also a coupon with a three-month life sitting on an $8/GB list price. Below: what each product costs once that promo expires, what independent tests measured, where the billing can overshoot, and what to do if you only wanted a few gigabytes.

> **Quick version**
> - **Most teams:** start on residential pay-as-you-go at the $8/GB list price, test your own targets, then move to the $999/month plan only if you'll actually burn 300+ GB a month.
> - **The $4/GB rate:** a 50% coupon valid for three months. After it lapses, $999/month buys roughly 166 GB instead of 332 GB.
> - **Don't bother if:** you're an individual, you sign up with a personal email, you need under about 10 GB, or your targets sit behind a login.
> - **Prices below:** checked in November 2026 from third-party reviews of Bright Data's pricing pages, not pulled live today. Confirm current figures before you commit.
>
> 👉 [See the current residential plans and per-GB rates](https://get.brightdata.com/1i6720kvc3fm)

## Every Bright Data product and what it lists at

| Product | Billing unit | Advertised starting price | Fits |
| --- | --- | --- | --- |
| Residential proxies | per GB | $8/GB pay-as-you-go ($4/GB with the 50% coupon) | Multi-country collection on protected retail and ad-tech targets |
| Residential monthly plans | per month | $499 (141 GB), $999 (332 GB), $1,999 (798 GB) at promo rates | Teams that will use hundreds of GB |
| ISP proxies | per IP | from $1.30/IP advertised | Static IPs for account work and ad verification |
| Datacenter proxies | per IP or per GB | from $0.90/IP advertised; $0.60/GB by traffic | High volume on targets that don't fight back |
| Web Unlocker | per 1,000 successful requests | $1.50/1K | Pages where raw proxies get blocked |
| SERP API | per 1,000 requests | from $1/1K | Search results, since the residential network refuses Google |
| Browser API | per GB | from $5/GB | JavaScript-heavy pages needing a full browser |
| Scraper Studio | per 1,000 requests | from $1/1K | Custom scrapers without writing code |
| Scraper APIs | per 1,000 records | from $0.75/1K records (list $1) | Prebuilt scrapers for named sites |
| Datasets | per records | $250 per 100,000 records | Buying finished data instead of scraping it |

Two parameters sit outside that table and change the maths more than the headline rates do.

| Detail | Figure |
| --- | --- |
| Smallest ISP purchase | 10 shared IPs at $1.80/IP, or $8/GB by traffic |
| Smallest datacenter purchase | 10 shared IPs at $1.40/IP |
| Datacenter "unlimited" fair use | 100 GB per IP per month, dedicated and shared alike, overage billed |
| Free tier | 5,000 credits/month, no card required, shared across Unlocker, SERP, Web Scraper, Scraper Studio and Browser API |
| What credits don't cover | Proxy traffic. They also don't roll over, and custom pay-as-you-go or monthly commitment accounts aren't eligible |
| Trial credit | $2 on signup, plus $5 after you attach a payment method; deposits matched up to $500 |
| Refunds | Fees are "non-cancelable and non-refundable" per the Master Service Agreement; unjustified chargebacks carry a $150 fee |

The advertised-per-IP and minimum-purchase numbers differ because they measure different things: $1.30 and $0.90 are entry rates, while $1.80 and $1.40 are what you pay when you buy the smallest block of ten shared IPs. The Browser API figure is also unstable. Several November 2026 checks put it at $5/GB, while a December 3, 2026 check of the pricing page lists $8/GB. Ask before you build a budget on it.

## The $4/GB rate expires, and the plan maths changes with it

The coupon halves the rate for three months. On the $999/month plan that means 332 GB at $3/GB. When the discount ends the effective rate doubles to $6/GB, so the same $999 buys about 166 GB. Keeping 332 GB means stepping up to the $1,999 plan, where the promotional rate reaches $2.50/GB across 798 GB.

Against the wider market, $8/GB pay-as-you-go is expensive for small buyers. Proxyway's 2026 market research puts the median price of a 5 GB residential package at $3.75/GB. A team buying 5 GB a month on list price pays more than double the median for the privilege of access to a 400M+ IP pool and an audited compliance program. That can be a fair trade for an enterprise with a procurement department. It is a poor trade for someone monitoring prices on three regional sites.

One more billing quirk if you join mid-month: Bright Data charges the full commitment on the day you sign up, then prorates the active days, and the remainder sits as credit toward the following month's commitment.

## Three ways the bill outruns the traffic

**Failed requests can be billable.** Web Unlocker charges only for successful requests by default. Enable custom headers or cookies and Bright Data's documentation says you're billed for successes and failures alike. With Instagram returning 72.50% success in independent testing, that distinction decides whether a project costs 30% more than planned.

**Per-record products have no ceiling by default.** In December 2025, StationX's Nathan House ran an uncapped dataset scrape that returned 682,000 records and a $1,023 bill. Bright Data refunded it, though by his account nothing in the terms obliged them to. Set a spend limit before your first large job.

**Spend limits enforce slowly.** Dashboard caps take roughly 15 minutes to apply, which is long enough for a runaway job to add real money. The refund in the case above was goodwill, not policy.

The contract also states that Bright Data may retain data clients collect and use it for its own purposes, and disputes are governed by Israeli law in the Tel Aviv-Jaffa courts. Both matter if your project is sensitive or your legal team is picky.

👉 [Check the free credits and current pay-as-you-go rates before your first job](https://get.brightdata.com/1i6720kvc3fm)

## What independent testing found, versus what the SLA promises

Bright Data advertises 99.99% network uptime. Its own SLA commits to "commercially reasonable efforts" to reach 99.9%, which is a weaker promise than the marketing line implies.

Independent numbers are mixed and dated. Proxyway's March 2024 test, the most recent full run Bright Data hasn't opted out of, recorded 98.96% success globally and 99.14% in the US against a test server, but 96.75% on Amazon and 72.50% on Instagram. Response times ran 1.12 seconds on the test server, 4.51 seconds on Amazon, 12.56 seconds on Instagram. IP fraud scores came in at 44.52 globally and 71.76 for US IPs, where lower is cleaner. A later community benchmark across 90 bot-protected URLs put success at 80.9%.

ProxyPerf's October 2026 tracking ranked Bright Data fifth of 13 providers on residential reliability at 98.3%, and thirteenth of 13 on latency at 3.0 seconds. Broad coverage and fast median performance are different claims.

Google is a special case: the residential network blocks Google targets and directs customers to the SERP API instead. If search results are your use case, you're buying the API, not the proxy pool.

The pricing crossover is worth knowing. At $8/GB against $1.50 per 1,000 successful Web Unlocker requests, raw residential proxies stay cheaper for pages under roughly 190 KB. Above that, the per-success API usually wins, and it moves the failure risk onto Bright Data.

## Who gets rejected, and what you can't do with the traffic

Residential access requires a multi-step KYC with company registration documents and personal details, taking one to two business days, and test accounts are not exempt. PCMag declined to submit its parent company's registration papers and therefore never tested the proxy network at all.

Beyond identity checks, residential traffic is restricted to the use case you declared during KYC. Hitting site categories outside that declaration returns "Access denied". The acceptable use policy bans scraping data behind logins, fake accounts, fake engagement, ticket bots, streaming domains, fake clicks and other SEO manipulation, and blocks government and adult content, with the list subject to change. Crypto and anonymous payment aren't accepted; cards, PayPal, Alipay, bank transfer, Google Pay, Payoneer, AWS Marketplace and Azure are.

Mobile proxies no longer exist for new buyers. They were pulled from the product menu and pricing pages during 2026, old pages redirect to the general proxy page, and there was no blog announcement. Existing customers keep access. Bright Data's own website chatbot was still telling visitors on October 14, 2026 that mobile proxies were available, citing outdated setup docs, so any review quoting "mobile from $3.50/GB" is describing a product you cannot buy.

## The privacy question is separate from the fraud question

PCMag docked Bright Data a star for logging user data and selling publicly available personally identifiable information, and for the mobile proxy discontinuation. Bright Data's response: the data in question is already public online, affected people are notified and can request deletion, and the practice complies with GDPR and CCPA. PCMag also noted that the signup flow collects information about your professional history from public sources, which is unusual even among enterprise vendors.

On IP sourcing, residential addresses come from people who opt in through an SDK. Spur's research found Bright Data's SDK to be the most common proxy SDK on LG and Samsung televisions, and the FBI issued a public warning on March 12, 2026 about consumer devices being recruited into residential proxy networks through exactly that kind of partnership and "passive income" apps. The lineage runs back to Hola VPN's Luminati, which resold free users' bandwidth at up to $20/GB and featured in the 2015 8chan denial-of-service episode.

For buyers, the operative point is narrower than the ethics debate: there's no public no-logs policy, third-party reviews state that customer queries transit and are logged on Bright Data infrastructure tied to a KYC-verified identity, and that record is subpoenaable. If you need anonymity rather than data collection, this is the wrong category of product. If you're a brand running price monitoring and can document your lawful basis, the KYC trail is an asset rather than a liability.

## How the alternatives line up

| Provider | Residential pool | Entry residential price | Where it fits better |
| --- | --- | --- | --- |
| Oxylabs | 175M+ IPs | $6/GB up to 5 GB | Enterprise buyers who want stronger privacy positioning and a lower entry rate; PCMag's enterprise pick |
| Decodo | 115M+ IPs | $4/GB pay-as-you-go | Teams that want a 14-day money-back window instead of a no-refund contract |
| Proxy-Seller | 47M+ IPs, 220+ locations | $3.5/GB | Mid-market budgets with human support |
| DataImpulse | Not verified here | $1/GB | Very small budgets; traffic doesn't expire |

Bright Data's edge over all four is breadth of product: proxies, unblocking APIs, prebuilt scrapers and datasets under one contract, with ISO and SOC paperwork a procurement team can file. Its weakness is the entry price for small volumes and a residential pool that individuals can no longer reach.

## Picking your entry point

Match the product to the job rather than the plan to the budget:

- **A few GB of residential traffic for a side project** → not a fit. The KYC gate requires a registered company, and $8/GB on 5 GB is more than double the market median.
- **195-country coverage plus audit documentation** → residential pay-as-you-go at $8/GB, measured against your own targets before you sign a monthly commitment.
- **Pages that fight scrapers** → Web Unlocker at $1.50 per 1,000 successful requests, where failed attempts don't bill unless you've enabled custom headers or cookies.
- **Search results** → SERP API from $1/1K. The residential network won't touch Google.
- **Datacenter work on tolerant targets** → ten shared IPs at $1.40/IP, with the 100 GB per-IP monthly allowance in mind.

Two things to confirm with sales before you pay. First, the per-GB rate that applies after the three-month coupon, in writing, on the plan you're choosing. Second, whether geo-targeting is billed: the residential page describes targeting as "completely free" while also displaying "$0.42/GB", and those two statements can't both be true.

Everything above is drawn from published terms, pricing pages and third-party reviews as of November 2026. Bright Data changes plan structures and product menus without much notice, so verify the number on screen before your card is charged.

👉 [Start with the free credits, then price your actual volume](https://get.brightdata.com/1i6720kvc3fm)

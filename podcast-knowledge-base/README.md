# Podcast Knowledge Base: Amazon Seller Strategy

A structured knowledge base built from 168 episodes of the Helium 10 "Serious Sellers Podcast," scraped via Apify and distilled into actionable tips, named frameworks, and platform updates. Source data covers episodes published from January 2025 through August 2026, spanning seller interviews, weekly platform news roundups, and workshop/masterclass episodes.

This is a personal reference library, not part of the amz- skills catalog. Use it to look up what experienced sellers and Amazon itself are actually doing, before building a plan, auditing an account, or writing a new amz- skill.

## How this was built

1. All 168 scraped episode pages (title, date, author, full text) were pulled from the Apify dataset.
2. Each episode was read and distilled into concrete, actionable bullets: tactics, numbers, named frameworks, and platform changes. Pure filler and site boilerplate were dropped.
3. Every episode was tagged with 1 to 3 topics from a fixed taxonomy (below).
4. Episodes were grouped into one file per topic, sorted newest first, each entry still linking back to the original episode.

Nothing here is copied verbatim from the transcripts. Every bullet is a compressed, synthesized summary, and every entry links to its source so you can go listen to or read the original if you want the full context.

## Topics

| Topic | Episodes | File |
|---|---|---|
| PPC & Advertising | 53 | [topics/ppc-advertising.md](topics/ppc-advertising.md) |
| Platform Updates & News | 53 | [topics/platform-updates-news.md](topics/platform-updates-news.md) |
| AI Tools & Automation | 50 | [topics/ai-tools-automation.md](topics/ai-tools-automation.md) |
| Listings & SEO | 44 | [topics/listings-seo.md](topics/listings-seo.md) |
| TikTok Shop & Multichannel | 43 | [topics/tiktok-shop-multichannel.md](topics/tiktok-shop-multichannel.md) |
| Product Launch & Ranking | 36 | [topics/product-launch-ranking.md](topics/product-launch-ranking.md) |
| Sourcing, Manufacturing & Tariffs | 31 | [topics/sourcing-manufacturing-tariffs.md](topics/sourcing-manufacturing-tariffs.md) |
| Business Finance, Scaling & Exit | 31 | [topics/business-finance-scaling-exit.md](topics/business-finance-scaling-exit.md) |
| Inventory & Logistics | 27 | [topics/inventory-logistics.md](topics/inventory-logistics.md) |
| Brand Building & Content | 27 | [topics/brand-building-content.md](topics/brand-building-content.md) |
| Pricing & Promotions | 21 | [topics/pricing-promotions.md](topics/pricing-promotions.md) |
| Account Health & Compliance | 16 | [topics/account-health-compliance.md](topics/account-health-compliance.md) |
| Reviews & Ratings | 8 | [topics/reviews-ratings.md](topics/reviews-ratings.md) |

Most episodes carry more than one tag and appear in full under each of their topic files, so you never have to cross-reference between files to get the full picture of one episode.

See [episodes-index.md](episodes-index.md) for every episode in one sortable table, newest first, with links to its topic files and the original source.

## Recurring gaps: a self-check list

Across 168 episodes, certain levers came up again and again as things sellers had simply never turned on, not as failures of effort but as blind spots. This is not a personalized audit of any specific business, just a generic checklist distilled from what repeatedly separated stuck accounts from growing ones. Worth running your own business against it:

- **Stale creative.** Over half of large sellers surveyed on the show had not refreshed main image, secondary images, or A+ content in over a year. Multiple case studies show a single image refresh adding $20,000 to $50,000 a year in revenue with no other change.
- **No Amazon Marketing Cloud (AMC) audiences.** Now available to any advertiser with no SQL required. Layering an audience filter on top of keyword bids has doubled conversion rate and ROAS in several case studies. Treated on the show as close to required infrastructure now, not an advanced-only tactic.
- **No Subscribe & Save.** Repeatedly cited as 20 to 60 percent of revenue for sellers who set it up, and a key reason some brands can absorb a lower first-sale margin.
- **PPC left fully on autopilot or fully to an agency with nobody double-checking.** The single most repeated audit finding: high-click, zero-sale search terms and ASIN targets burning budget for months, unnoticed. A basic weekly check (or a rules-based bid tool) catches this.
- **No B2B/Amazon Business pricing.** A small 2 to 5 percent business-price discount unlocks a badge, materially lower return rates, and often 20 to 30 percent of total revenue at scale, for very little setup effort.
- **Single-channel dependency.** Amazon-only sellers who lost a listing, a supplier, or an account standing had nothing to fall back on. The repeated advice: build a real (even small) owned channel (Shopify, email list) once Amazon revenue clears roughly $10,000/month, and treat TikTok Shop as a second real channel, not an experiment, once it is given a genuine 6-month runway.
- **No patent or IP search before launch.** A one-time check on patents.google.com is free and can prevent a shutdown months after committing inventory.
- **Ignoring Rufus and AI-search visibility (GEO/AEO).** Concretely: check what Rufus tells shoppers about your product versus competitors, fill genuine content gaps it surfaces, and consider a Wikipedia mention, a press release, or structured schema markup on your own domain. Framed repeatedly as "early days," worth a small amount of effort now rather than a lot of effort later.
- **No EU/international compliance check (VAT, EPR).** Missing an EPR registration deadline (batteries, packaging, electronics) can deactivate a listing outright. Cheap to check, expensive to ignore.
- **Not tracking Share of Voice or Amazon Recommended Rank.** Most sellers track keyword rank; few check the underlying relevancy score Amazon assigns their own listing, which is often the actual reason a keyword will not take impressions no matter how high the bid.
- **No inventory-reimbursement audit.** FBA fee and warehouse-damage errors are common and often go unclaimed. A single audit has recovered four figures in a few weeks for small accounts.

## Named frameworks worth knowing

A few frameworks came up repeatedly enough, or were distinctive enough, to be worth remembering by name. Full detail is in the linked topic file.

- **Maldives Honeymoon launch strategy** (Bradley Sutton's annual flagship framework): a full pre-launch, launch, and ranking playbook rebuilt every year. See [product-launch-ranking.md](topics/product-launch-ranking.md).
- **Title Density**: the percent of page-one listings carrying your exact keyword phrase in the title. Low density plus decent search volume signals an easy ranking opportunity. See [listings-seo.md](topics/listings-seo.md).
- **Two-Factor Success Score**: a custom niche-qualification filter combining a revenue threshold and a review-count ceiling across the top 10 competitors. See [product-launch-ranking.md](topics/product-launch-ranking.md).
- **High-Volume Variations / 4-phase CTR-CVR framework**: a repeatable, monthly image and A+ testing cadence, credited with taking one brand from 25 to 50 percent category market share. See [listings-seo.md](topics/listings-seo.md).
- **Profit First for E-Commerce**: a simple 3-bank-account cash flow system (Operating, Inventory, Profit). See [business-finance-scaling-exit.md](topics/business-finance-scaling-exit.md).
- **Five Keys to TikTok-ability**: a 5-point checklist for whether a product actually fits TikTok Shop. See [tiktok-shop-multichannel.md](topics/tiktok-shop-multichannel.md).
- **The HACK formula**: Hook, Attributes, Call to action, Keep testing, for TikTok Shop video structure. See [tiktok-shop-multichannel.md](topics/tiktok-shop-multichannel.md).

## Using this with Claude

Point Claude at a specific topic file (or ask it to search across all of them) before:

- Building or auditing a PPC campaign plan (`topics/ppc-advertising.md`).
- Writing or refreshing a listing (`topics/listings-seo.md`).
- Planning a new product launch (`topics/product-launch-ranking.md`).
- Reacting to a tariff or sourcing-cost change (`topics/sourcing-manufacturing-tariffs.md`).
- Deciding whether to expand into TikTok Shop, Walmart, or international marketplaces (`topics/tiktok-shop-multichannel.md`).
- Running an account or business audit and wanting a checklist of commonly-missed levers (the self-check list above, and `topics/account-health-compliance.md`).

A personalized gap analysis (comparing this knowledge base against your actual store's numbers, category, and current setup) was intentionally deferred when this knowledge base was built. Ask for it directly when you are ready, and bring your current PPC structure, category, and rough revenue so the comparison is grounded in your real business rather than generic advice.

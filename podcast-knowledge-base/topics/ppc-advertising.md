# PPC & Advertising

Tips, tactics, and frameworks tagged PPC & Advertising from the Helium 10 Serious Sellers Podcast knowledge base. 53 episodes.

Back to the [knowledge base index](../README.md).

---

## Million $ Amazon Business Without Selling In The US? (2026-07-13)

Also tagged: Inventory & Logistics, AI Tools & Automation

- Europe-only seller (no US sales, citing capital constraints on scaling to US demand) built a 6-brand, ~900-SKU portfolio via a mix of reselling deals (brand licensing/distribution agreements, e.g. managing Fruit of the Loom in Europe using their GTIN access) plus private label.
- Pan-EU logistics tip ("Golden Triangle"): registering VAT in Poland, Czechia, and Germany lets Amazon redistribute inventory across those 3 countries as if centrally in Germany, giving ~38-hour Prime delivery, sending stock only to your home-country warehouse without also shipping directly to destination-country warehouses can mean 24-hour handling delay per country and meaningfully hurts conversion (this seller saw conversion roughly triple, e.g., 10%→40%, after shipping directly to destination-country FCs instead of relying on Amazon's internal FC-transfer).
- Product-launch pricing ramp: start new listings at 50% off list price, then increase price by ~10% roughly weekly (applied incrementally, effectively daily) up toward 100% of list, alongside Vine, coupons, inserts, and Discord/community channels to generate reviews/social proof during the ramp.
- Uses Cerebro's competitor "sponsored rank filter" (Amazon Recommended Rank) as a unique signal for understanding how Amazon's algorithm actually classifies a product/catalog.
- Bid-rule strategy differs by product type: for B2B/bulk-unit-count keywords with naturally low realistic sales volume, they target being ranked organically in "rest of search" (not page 1) rather than paying up for sponsored rank, decision is based on CPR/expected order volume vs. keyword commercial fit, not blanket "always rank #1."
- Mobile-first listing optimization: ~70-72% of European purchase journeys start on mobile, and category browse-filter attribute structures differ by marketplace, sellers ignoring backend attributes/browse filters risk not appearing in left-side filter navigation at all, hurting discoverability independent of keyword optimization.
- New EU tariff risk flagged: a ~€3/package tax being added on parcels shipped directly from China to EU consumers (impacting Temu/Shein-style direct imports), can roughly 5x landed cost on cheap items, but doesn't directly hit FBA-stocked sellers who already pay full import duty (23% VAT-equivalent) up front.
- Uses Claude/ChatGPT via Helium 10 MCP connected to Advertising API, SP-API, catalog, and internal P&L/COGS data to run natural-language product research (900 products researched in ~40-60 minutes) and generate an "apply" dashboard that pushes bid/campaign changes directly via API.

Source: https://www.helium10.com/podcast/756-million-amazon-business-without-selling-in-the-us/

---

## Reviving an Amazon Brand On Life Support (2026-06-29)

Also tagged: TikTok Shop & Multichannel, Listings & SEO

- Real case-study numbers: an account that generated $1.5M (half from TikTok) across Jan-May 2025 collapsed to ~$100K over the same window in 2026 after a TikTok account suspension/shipping-error metric spiral killed the TikTok-driven halo effect that had been carrying Amazon sales; the walkthrough shows the specific PPC-cleanup sequence used to make Amazon stand on its own.
- Step 1 PPC audit: query search-term and target-level reports for anything with high clicks (e.g., 25+) and zero sales, and negative-match/pause aggressively, found tens of thousands of dollars in spend on zero-conversion search terms and ASIN targets before any other optimization.
- Step 2: split oversized campaigns (some had 300-400+ targets in one campaign) into smaller, purpose-specific campaigns (separate product-targeting buckets, dedicated harvesting-destination campaigns for auto/broad/exact/PT), then set keyword-harvesting rules (e.g., ≥2 orders and <100% ACOS moves a term into the exact-match harvesting campaign) with a "do not suggest search terms that already exist in the same match type elsewhere" setting to avoid duplicate-target suggestions.
- Step 3 bid-rule automation (tiered ACOS bands): >200% ACOS with ≥$1 spend → pause; 100-200% ACOS → auto-adjust bid to bring toward 60% ACOS; 75-100% ACOS → bring toward 45% ACOS; and so on down toward an ~20-22% ACOS target; also a rule to re-enable a paused target if it later shows ≥1 order and <100% ACOS within the attribution window (catches false-negative pauses caused by delayed attribution).
- Step 4: use "dayparting" (bid schedule by hour) after finding abysmal ACOS overnight (midnight-4am), cut those hours' bids by 40% rather than turning ads off completely (preserves some brand visibility), cut middle-of-night spend from ~$300/night to ~$45.
- Step 5: mine Search Query Performance / Brand Analytics (or the new Helium 10 MCP) for historically-converting keywords that have since fallen out of top-10 rank, and build dedicated "ranking campaigns" with rules like "if sponsored rank >5 across 3 consecutive Keyword Tracker/Boost checks, raise bid $0.15" to reclaim lost share of voice automatically instead of manually checking rank all day.
- Result: ACOS dropped from ~60% (Jan-Feb) to ~40% (Mar-Apr) within 2 months, PPC spend dropped from $20K/2 months to $10K/2 months while PPC-attributed sales roughly held/improved (from $35K to $24K spend-to-sales at a much better ratio), framed as the combination of fixes working together, not any single lever.
- Second case study (hemp cream brand): doubled YoY sales (Jan-May) from $50K to $106K with zero new products, driven by (a) new AI-refreshed main images and A+ content tested via Helium 10 Audience/PickFu, and (b) expanded keyword coverage via Search Query Performance/Brand Analytics/historical Cerebro research, worked example shows a conversion-rate lift from 20.39% to 21.86% alone (holding traffic constant) was worth roughly $7,000 in incremental revenue over 5 months, illustrating even a ~1.5-point CVR lift can be materially valuable at scale.
- Listing-image testing methodology detail: when testing main-image options via PickFu/Helium 10 Audience, don't just look at the winning vote count, read the verbatim respondent comments, since they reveal WHY an option won (e.g., shoppers preferred an image showing the product's interior/in-use sample over a cleaner box-only shot) which can contradict the brand owner's own instinct as an insider who already understands the product.

Source: https://www.helium10.com/podcast/754-reviving-an-amazon-brand-on-life-support/

---

## The 6-Figure Amazon Launch Sprint (2026-06-22)

Also tagged: Product Launch & Ranking

- Legacy brand launching fresh on Amazon: start with proven retail bestsellers (top-20 by trade-channel sales) rather than spraying all SKUs; find primary head keyword via Helium 10 (found "greeting card assortment box," ~10,000 searches/month) plus long-tail variants, and run a branded campaign on existing offline brand-name search volume (~1,000/month) as early low-hanging fruit.
- Relevancy-fix tactic for new listings with weak Amazon Recommended Rank: add the target keyword to the title and have one internal person do a manual "search and buy" to send a relevancy signal (explicitly distinguished from the ToS-violating mass search-find-buy tactic).
- Launch cadence: 30-unit Vine review batch on every launch; PPC-only ranking push (no outside traffic) since the team drives higher-margin traffic to their own website instead.
- Non-branded exact-match ranking keywords are chosen with 5+ word count (longer-tail = easier/faster to rank) and must show a non-blank Amazon Recommended Rank in Cerebro before targeting.
- Named framework: automated keyword-rank bid rule, uses 7 consecutive daily Keyword Tracker checks; if sponsored rank is outside top 3, raise bid 10%/day until in range; once organic rank hits top 5, lower bid 10%/day to avoid double-showing (both organic and sponsored) for the same keyword.
- Launch pricing: launch at full price, then start pushing a discount about a month later specifically to trigger strikethrough pricing.
- Main image is treated as the single highest-leverage asset ("Amazon is a knife fight and your only weapon is your main image"), used AI (AMZ One Step) to generate image concepts and Amazon Managed Experiments for A/B testing; recommendation from host: pre-launch test main-image variants in Helium 10 Audience/PickFu rather than only post-launch Managed Experiments, since experiments only run "optimized" a fraction of the time by design.

Source: https://www.helium10.com/podcast/753-the-6-figure-amazon-launch-sprint/

---

## This PPC Launch Strategy Blew My Mind (2026-06-15)

Also tagged: Product Launch & Ranking, AI Tools & Automation

- Product research framework: 23-data-point checklist, with the top signal being reverse-engineering competitor keyword ranking, if top-5-revenue competitors show ZERO sponsored keywords in Cerebro (i.e., they're winning organically with no PPC), that's a strong "smoking gun" signal of an easy market to enter.
- Case study: Japanese egg pan (tamagoyaki pan) launched in 2022 has done $1M+ lifetime sales; found via the "shopping method", physically browsing niche retail stores, photographing every product, then running each through Helium 10 for validation.
- Claim: it's easier to launch profitably in 2026 than a few years ago, because new-seller signups are declining while search volume/demand keeps rising, less competition entering a growing demand pool.
- AI has cut product validation time from 1-2 hours per product down to under 5 minutes by automating the 23-point criteria checklist; AI agents (via Claude Code) can now run bulk product research autonomously, with humans just reviewing/approving flagged winners.
- Named/framework strategy: "50 auto-campaign launch", split a new listing's auto targeting into 4 separate campaigns (close match, loose match, complement, substitute) at a $5/day budget each; after 1-2 days, duplicate whichever converts well into 50 parallel campaigns at incrementally varying bids (e.g. $0.75 down to $0.20 in penny increments) to "carpet bomb" placements and let Amazon's algorithm find profitable keyword/bid combinations at scale, rather than manually researching keywords.
- No negative-matching is done on the 50-campaign auto approach, instead, simply pause underperforming campaigns (ACoS too high) and duplicate/scale the winners 5x further; harvest winning keywords into manual exact/phrase/broad campaigns once patterns emerge.
- Launch keyword strategy: pull the full Cerebro keyword list for the niche, use the top ~50% of keywords in exact match from day one, because those keywords are already proven to convert for competitors, you skip the "auto campaign discovery" period entirely.
- MCP (Model Context Protocol) access to Helium 10 data (coming) would let AI agents auto-generate bundling ideas (via Black Box "frequently bought together" data) and run continuous automated product research.
- Emerging tactic mentioned: sellers using AI to mass-produce ~400 short TikTok videos/day (at ~20-40 cents/video) across multiple TikTok accounts to drive external traffic into Amazon rankings, achieving viral reach at a fraction of PPC CPCs without relying on paid influencer affiliates.

Source: https://www.helium10.com/podcast/752-this-ppc-launch-strategy-blew-my-mind/

---

## 7-Figure Amazon Strategies From Eastern Europe (2026-05-18)

Also tagged: Platform Updates & News, Inventory & Logistics

- Seasonal/cultural-event keyword mining: a Bulgarian workwear brand found unexpected demand around German Carnival season (late February, e.g., "Super Mario costume"-type search terms) via Helium 10, drove thousands of units of sales, though with a 45% return rate specific to that use case (buy-and-return-after-the-event behavior), illustrating that seasonal spikes can carry high-return risk that must be modeled into profitability.
- Managed Refund Services (formerly "Refund Genie") reportedly recovered enough in lost/damaged FBA inventory reimbursements over the years to more than cover the seller's entire Helium 10 subscription cost, a commonly under-used tool.
- Being an early entrant to a marketplace (EU, launched 2016) gave listing "maturity" that newer Chinese copycats can't easily replicate even when undercutting on price, brand/listing tenure is itself a defensible moat when paired with distinguishable product quality.
- Europe Prime Day playbook: use an assigned Amazon Strategic Account Services (SAS) rep to submit "Top Deals" (Prime exclusive discounts) since individual EU sellers often cannot self-submit; build keyword rank ~1 month ahead of the event via increased PPC; and specifically extend Prime Day momentum by running a discrete follow-up discount campaign a few days after the official 2-3 day event window (rather than one continuous 14-day promo) to sustain sales momentum.
- Ranking strategy in a competitive US-focused practice: always enroll in Vine at launch; separate mixed-signal ranking sources across platforms (Facebook, Pinterest, YouTube, Google traffic) rather than relying on any single risky Amazon-manipulation tactic, explicitly avoiding search-find-buy/two-step-URL methods now banned by Amazon ToS.
- Rufus-optimization method: manually click through all the Rufus-generated question buttons on your own PDP and on multiple competitor PDPs to compare how Rufus "understands" each listing, then adjust copy to close visibility gaps, described as simple enough for any seller to do without specialized tools.

Source: https://www.helium10.com/podcast/748-7-figure-amazon-strategies-from-eastern-europe/

---

## 3 Sellers Share What's Working Now on Amazon, Walmart, and TikTok Shop (2026-05-12)

Also tagged: Product Launch & Ranking, AI Tools & Automation

- Toy brand (Quiggly, $850K first full year): found its hero product (a functional toddler "spray mop" toy) by Cerebro-searching a subscription-box competitor's brand name ("Lovevery") to surface long-tail demand for standalone à-la-carte versions of subscription-only products the competitor doesn't sell individually, 80% of brand revenue comes from that one SKU. Lesson: product-market fit from one validated SKU beats a wide catalog of "dart throws."
- Supplement brand strategy: niche down hard and use the "solve the next problem" chain (Hormozi-style), e.g., an immune-support customer's real root issue may be sleep, whose root issue may be anxiety, so build a connected product line addressing the causal chain of problems, not just the surface symptom.
- AEO/GEO tactics for AI-answer visibility: adding a schema markup to the Shopify site produced an overnight jump in LLM-recommendation visibility (an llms.txt file alone had done little); regular topical blog posts answering the target question in the first ~60 words, plus monthly press releases and helpful (non-salesy) Reddit participation, compound into AI-engine citations over weeks; measured 2x+ AI/LLM-attributed traffic to their Shopify site, 66% higher conversion rate, and higher AOV from that traffic vs. traditional organic search traffic.
- 1P vs 3P Vendor Central insight: winning "content contributions" (who controls the listing content) has gotten harder for newly-launched-as-1P brands because established third-party sellers who've been on the ASIN longer tend to win the contribution battle.
- Enterprise/Vendor Central advertising stack mentioned: Pacvue, Amazon Performance Plus and Brand Plus (AI-driven automatic targeting) delivered strong ROAS versus manual campaign management; also testing Sponsored Brands share-of-voice campaigns.
- Using Claude/AI prompts to build better customer personas from actual online buyer demographic data (vs. relying on in-person trade-show attendee demographics, which skew differently from the online buyer).

Source: https://www.helium10.com/podcast/747-3-sellers-share-whats-working-now-on-amazon-walmart-and-tiktok-shop/

---

## An 8-Figure Amazon Seller From China Tells All (2026-04-07)

Also tagged: Sourcing, Manufacturing & Tariffs, AI Tools & Automation

- Grew a cleaning-products brand from launch (2017) to $15M/year primarily via disciplined vendor/logistics partnerships, staying fully compliant (no black-hat tactics, attributes success partly to account stability/never risking suspension), and expanding globally beyond just the US.
- Uses Market Tracker 360 to size niche opportunity and spot expansion/contraction signals: identified an underserved large-size (48-60 inch) artificial Christmas flower niche with low competition and launched into it successfully (~$500K in that SKU's first season); conversely, used the same tool to detect the US e-bike market slowing while the Canadian Amazon e-bike market kept growing, and reallocated resources to Canada.
- Uses Search Query Analyzer (AI-organized Search Query Performance) to segment keywords by conversion rate and decide bid/budget allocation, calling it much faster than manually downloading and analyzing weekly Seller Central Search Query Performance reports (which they'd rarely used before this tool existed).
- New-product research draws from multiple non-Amazon sources: physical retail/supermarket visits for home-category design trends, Etsy for aesthetic/design ideas (e.g., flower products), and customer feedback patterns, alongside e-bike-specific feature trends (dual motors, wider tires).
- Launch playbook: never discount at launch, instead spend heavily during the ~1-month "honeymoon period" (about 70% Sponsored Products / 30% SB+SBV) to harvest as many keywords/traffic as possible, combine with influencer video content and Amazon Creator program promotion, and proactively opt into every available Lightning Deal offered by Amazon during that window.
- Roughly 30% of ad spend is managed by Helium 10's AI Advertising specifically on already-established/growing products (new launches are kept under manual human control); observed AI-managed campaigns sometimes hitting lower ACOS (~25%) than manually managed campaigns (~30%) on comparable products, though manual campaigns still outperform on some accounts.
- CPR (Cerebro's "orders needed in 8 days to reach page-1 for a keyword") is treated as the central metric for allocating PPC budget across keywords ("one keyword after another... it's just like one bet after another"), spending on a keyword that can't realistically reach the CPR threshold is considered wasted spend regardless of resulting sales volume.
- Brazil flagged as an under-tapped expansion market for successful US sellers: large population (300M+), lower competition, but high shipping costs (~$70K/container from China) that the seller is trying to offset by pooling containers with other sellers to roughly halve shipping cost per unit.

Source: https://www.helium10.com/podcast/742-an-8-figure-amazon-seller-from-china-tells-all/

---

## Building Amazon Brands And Buying More Of Them (2026-03-30)

Also tagged: Business Finance, Scaling & Exit

- Launch philosophy: 70-80% auto campaigns / 20-30% exact match at launch (unusual ratio), because auto/broad campaigns adapt faster to how Amazon's shifting semantic algorithm (Rufus-era) actually classifies the product, "we don't want to rank keywords, we want to get ranked for them."
- Cross-channel launch stack for an established multi-SKU brand: run PPC targeting on the brand's own high-traffic existing ASINs (a 9,700-review listing) to funnel new-launch impressions, plus outside traffic via Google Ads (using the same keywords that worked on Amazon, found ~90-95% keyword overlap in search-volume relevance between platforms), Meta funnels, and email blasts that deep-link to the Amazon listing (not Shopify) specifically to get the ranking-boost benefit of Amazon-attributed sales.
- Set launch date ~6 months in the future when creating the listing so it initially 404s until inventory arrives, preserves the "honeymoon phase" algorithm boost for day-1-of-real-launch.
- North Star metric = keyword rank retention, tracked via Keyword Tracker with automated daily emails; when rank drops, first diagnostic step is checking if a competitor raised bids or a new competitor entered on price, then respond via bid modifiers rather than assuming organic/content issues.
- Uses Helium 10 Ads Portal specifically to see ACOS broken out by ad TYPE (sponsored product vs. sponsored brand vs. sponsored brand video vs. sponsored display) at a catalog level, found and scaled a 13% ACOS sponsored-display anomaly on one product that would have been invisible without that per-type breakdown.
- Named framework/rule: applies an internal "80/20" prioritization taught by another 8-figure seller, treat your top 1-2 highest-revenue listings like their own P&L with a dedicated brand manager, dedicated PPC person, and dedicated designer, rather than splitting attention evenly across the whole catalog.
- Primary paid-ads success metric is CTR, not just ACOS or ROAS, "Amazon cares so much about CTR: win the click, you get the conversion," so ad creative (video, product-carousel, sponsored brand hooks) is optimized around click-through first.
- A packaging/manufacturing mistake (wrong ink/Pantone color came back lighter than spec) accidentally created a standout main-image differentiator versus darker competitor products and became a top performer, worth noting before assuming "mistakes" always hurt.
- Bundling all software into one platform (Diamond plan) saved discovering they already had built-in TikTok influencer outreach tooling they were about to pay $150/month elsewhere for.

Source: https://www.helium10.com/podcast/741-building-amazon-brands-and-buying-more-of-them/

---

## 7-Figure Amazon Seller With a Full-Time Job (2026-02-09)

Also tagged: Product Launch & Ranking

- Playbook: watch what's trending in the human product world (with zero existing keyword search volume for the pet version) and build the pet/niche equivalent designed explicitly for TikTok shareability and affiliate virality, a repeatable "human-trend-to-niche-version" product strategy usable in gifting/novelty niches generally.
- Used Helium 10 Search Query Analyzer to compare their own conversion rate vs. the broader market on high-volume/broad search terms; where their CVR beat the market, they added ad budget or pushed organic ranking on those specific terms, attributed at least 10% (six figures) of annual revenue to keyword-target additions sourced this way, concentrated in Q4.
- Target profit margin discipline: aims for 10-15% net overall with hero products at 20%+; checks Helium 10 Profits daily for contribution margin to catch problems fast, especially on low price-point ($9-15) items with thin absolute margins.
- Amazon FBA capacity/storage lesson: Amazon assigns inventory storage capacity limits after ~10-12 months of selling history; missed the first year's Q4 capacity bump and lost holiday revenue sitting in a 3PL. Fix: use Amazon's Capacity Manager to bid for additional cubic-foot space ahead of peak season, bid is only charged if you don't sell through (Amazon issues performance credits as you sell), so bidding to double capacity carries low downside risk.
- Set up Amazon Transparency (5 cents/unit unique ID label) after counterfeiters hijacked the Buy Box on Thanksgiving, result: no other sellers can even appear on the listing anymore, ending race-to-the-bottom price competition for the Buy Box.
- Kept an outsourced ad agency honest by still monitoring Helium 10 Ads dashboards daily/weekly himself rather than fully handing off blind, recommended: run PPC yourself first before handing to an agency so you can evaluate their performance.
- Runs the whole 7-figure brand ~5 hours/week solo (plus spouse) with no employees, aided by Helium 10 Elite community access, which directly led to introductions for a Chewy.com wholesale account and Amazon Transparency guidance.

Source: https://www.helium10.com/podcast/734-7-figure-amazon-seller-with-a-full-time-job/

---

## Go-To-Market Strategy for Amazon Brands (2026-02-02)

Also tagged: Product Launch & Ranking

- Named 5-step go-to-market framework for launches at mid/large brands: (1) keyword research for demand validation, favoring long-tail keywords because they reveal specific shopper intent (color, dimension, use case); (2) define your true addressable market using a tool like Helium 10 Market Tracker 360, filter a huge category down by price range, minimum revenue/units per month, and title include/exclude terms to isolate 10-15 real peer ASINs rather than comparing against the whole category; (3) pull competitor ad-spend/ad-type data (via an Amazon account exec's category reports if available) to benchmark budget needed and spot gaps, e.g., if peers aren't running DSP, that's an open lane; (4) use Amazon Marketing Cloud (AMC) DSP "overlap reports" to find which demographic/lifestyle/behavior audience segments over-index for buyers of similar products (via an affinity score, e.g., 1.46 = 46% more likely than average shopper), use this to drive creative/messaging decisions (age skew, family status, income, shopping habits at Whole Foods, etc.); (5) launch with a "360 strategy" combining sponsored products (narrow, specific long-tail keywords first, not the head term, to build organic rank in ~90 days) with DSP simultaneously, then retarget DSP-exposed shoppers with sponsored ads and vice versa.
- Emphasizes defining "your market" narrowly (e.g., a real $3M addressable niche within a $55M category) so leadership goals ("capture 1% of the market in 12 months") are grounded in the right denominator.
- Practical no-budget version: even on Helium 10's lowest paid plan, sellers can still build a manual keyword-based Market Tracker (not the 360 version) to approximate the same competitive-set definition.
- Advice for solo/smaller sellers: document every test (what worked, what didn't, what iteration came next), most sellers test but don't log results, then can't recall 6 months later why something failed.
- Review-mining tactic (workaround for Amazon removing bulk review downloads): extract real customer language and complaints from reviews and feed to an LLM to surface product development fixes, copywriting angles ("real customer language" for bullets/titles), and creative direction, listings that "speak the way shoppers speak" convert better.

Source: https://www.helium10.com/podcast/733-go-to-market-strategy-for-amazon-brands/

---

## The $3M Amazon Seller Who Still Sells His First Product (2026-01-05)

Also tagged: Business Finance, Scaling & Exit

- Grew Amazon Business (B2B) sales to ~30% of revenue by setting an automated pricing rule of 2% off list price (earns the Amazon Business badge) plus 3% off for multi-unit buys (unlocks further B2B visibility), advice given directly by an Amazon rep at Accelerate's Seller Cafe.
- Ran separate, dedicated Sponsored Brands campaigns just for Amazon Business (not only bid multipliers on regular campaigns) because mixed consumer/business SB campaigns were dragging down ROAS; segregated B2B SB campaigns became some of their best-performing campaigns, run with broad match/auto since business buyers convert at much higher ROAS and volume.
- Switched from full-container ocean freight to LCL (less-than-container-load) shipping for a heavy, low-volume-density product, since they were hitting the container's weight limit long before its volume limit, cut shipping costs meaningfully.
- Used Amazon Marketing Cloud (AMC) in natural language ("write me a custom audience for X") to build a B2B lookalike audience (e.g., general contractors) excluded from anyone who already clicked/viewed/purchased in the last 365 days, feeds low-waste Sponsored Display reach/vCPM campaigns with a "pure reach" top-of-funnel role, then tracks the AMC conversion path to confirm those touches show up as first-touch conversions.
- At Amazon Accelerate's Seller Cafe, got Amazon to manually fix: review consolidation across a parent listing (years-long unresolved issue fixed in a week), referral fee miscategorization (15% dropped to 12% correct category rate), and Subscribe & Save eligibility for B2B products, combined fixes drove immediate conversion rate increases and 10,000+ reviews vs. next competitor's 3-4,000.
- Cautionary lesson: took on debt to fund inventory during a hot streak with no financial stress-testing; a new competitor took half their market share on a core product line right as debt payments came due, advice: track your business debt-to-income ratio, don't scale debt purely on "vibes" or a rosy forecast.

Source: https://www.helium10.com/podcast/the-3m-amazon-seller-who-still-sells-his-first-product/

---

## Scaling to 9 Figures on Amazon (2025-12-29)

Also tagged: Platform Updates & News, Inventory & Logistics

- Amazon Business (B2B) can represent a surprisingly large, underused revenue share, this consumable/disposable-product seller (paint brushes/related) attributes ~30% of gross Amazon US sales to B2B buyers, growing 20-30% annually for several years, driven by repeat business buyers (some ordering monthly).
- B2B tactic: enabling even a small business-price discount (as little as 5 cents, no fixed minimum percentage required) still triggers a visible "business price" discount badge; Amazon's own rep guidance is that business buyers return products at a meaningfully lower rate than consumer buyers, adding margin beyond the discount itself.
- Case-pack/bulk B2B listings (e.g., 48-count case, full pallet) can qualify for reduced per-unit FBA fees and are often better handled via self-fulfillment (seller-fulfilled bulk shipping) rather than FBA, since bulk-shipping economics from a domestic warehouse can beat FBA's per-unit fee structure at scale.
- Amazon's "Remote Fulfillment"/NARF beta expansion for Canada (during this recording): a bulk-import beta program that pre-positions US inventory in bulk into Canadian FBA warehouses (rather than shipping single units cross-border per order) to lower per-unit fees and improve delivery speed, cited as a template likely to extend later to other remote-fulfillment countries (Brazil, EU/UK).
- AWD guidance: don't judge AWD purely on unit cost, timeline reliability matters just as much, since AWD and FBA are technically separate systems even when co-located, and delays (a couple of weeks each way, not counting Amazon's internal replenishment trigger) can create stockouts if you don't carry buffer inventory; recommends a hybrid model, send fast-moving/high-volume SKUs to AWD to reduce internal warehouse labor and reserve owned-warehouse capacity for slower SKUs and buffer stock, extending how long your own warehouse footprint lasts as you scale.
- General operating philosophy ("boring entrepreneur"): consistent execution, understanding your numbers (bookkeeping, per-channel margins), and treating the business seriously from day one rather than chasing hacks, cited eBay listings left untouched for years that nearly doubled/tripled sales with only minor incremental optimization once actually revisited, illustrating how much low-effort upside can sit in neglected secondary channels.

Source: https://www.helium10.com/podcast/scaling-to-9-figures-on-amazon/

---

## New Creative AI Tools For Amazon PPC (2025-12-09)

Also tagged: AI Tools & Automation

- Amazon launched "Creative Agent" (announced at Unboxed 2025), a free, conversational agentic AI tool that only needs your ASIN plus a plain-language goal/vibe (no technical prompting skill needed); it pulls product detail page data automatically and produces polished videos, lifestyle images, and ad creative concepts for Sponsored Products, Sponsored Brands, and Sponsored Display. Available to all US advertisers regardless of size or agency access.
- Best-practice prompting approach for Creative Agent: start with your marketing intent/positioning ("target Gothic-decor shoppers under 30, help them picture this on their shelf") rather than technical creative specs, the agent asks clarifying questions and adapts to how detailed or simple your inputs are.
- Evolution path worth knowing: Image Generator (one-click product-in-context shots) → Video Generator (simple product videos) → Creative Studio (a hub combining generation + editing + animation) → Creative Agent (full conversational agent), each newer tool gives more creative control, so brands with specific brand-direction requirements should use Creative Agent rather than the older one-click tools.
- New ad placement: Sponsored Products Video is rolling out, distinct from Sponsored Brands Video, it segments the video into selectable tiles (e.g., a protein product could show a "workout benefits" tile vs. "nutrition" tile) letting shoppers pick which portion to watch; expected to increase available video ad inventory and potentially lower CPCs since Sponsored Brands Video inventory has been supply-constrained.
- Actionable takeaway: use these free AI creative tools now to refresh existing high-performing sponsored brand/display campaigns with seasonal (e.g., holiday) creative variants rather than reusing static assets year-round, a low-cost way to test new creative without hiring a studio.

Source: https://www.helium10.com/podcast/724-new-creative-ai-tools-for-amazon-ppc/

---

## The Game-plan For When Amazon Sales Are Stuck (2025-12-02)

Also tagged: Listings & SEO

- Real case study (InMotion Hemp brand, Helium 10's "Scale Stories" series): refreshing outdated main/lifestyle images (with pain-point callouts and unique-formula messaging) took click-through rate from 12% to 18% on a hero product doing 15-20 units/day, projected to add ~$20,000/year in revenue from that single change alone; recommendation to refresh professional product photography every 1-2 years given how fast shopper expectations/competitor visuals evolve, now cheaper to do via AI.
- PPC audit red flags found in an underperforming account: auto campaigns left to "explore" indefinitely instead of harvesting converting search terms into exact-match campaigns; converting keywords sitting alongside unprofitable ones in the same campaign with no negative-keyword hygiene; zero retargeting via Sponsored Display despite selling a repeat-purchase consumable, a major missed second-sale opportunity.
- Recommended advertising sequencing for a new ad type: validate winning keywords/ASINs in Sponsored Products for 1-2 months first, then use that data (proven converting keywords, competitor ASINs, review-mined pain points) to inform Sponsored Brands and Sponsored Display content and targeting, rather than launching brand/display blind.
- Main image compliance tactic for "Made in USA" or feature callouts: never Photoshop text onto the white-background portion of a main image (gets rejected/suppressed), instead embed the claim directly into the actual product packaging artwork/file (or use a realistic hang tag/engraving) so it reads as part of the physical product, not an overlay.
- "Rufus-proofing" packaging/imagery: deliberately include visual elements (e.g., a mountain or hiker for a hiking-use water bottle) that Amazon's AI can visually parse to associate the product with a specific use-case/niche for AI-driven recommendations, an emerging complement to keyword optimization.
- A/B testing habit: test main image sequence order (sometimes moving image 5 to image 2 lifts conversion), free and fast to test, no new asset creation required.
- Amazon Marketing Cloud (AMC) increasingly treated as required infrastructure, "most of the brands we work with are doing it," implying non-adopters are falling behind on audience-based retargeting/prospecting.

Source: https://www.helium10.com/podcast/the-game-plan-for-when-amazon-sales-are-stuck/

---

## New Amazon Ads Features & Launch Tactics (2025-11-29)

Also tagged: Product Launch & Ranking

- Sponsored Products Video (new, announced at Unboxed) lets you add up to 5 short videos (recommend 7-10 seconds each, auto-play sequentially) directly to existing Sponsored Products campaigns/ad groups, no new campaign needed. Tactic: source video content ideas from Product Opportunity Explorer's top customer-desired features/questions, then create one short video per feature (e.g., for an ankle brace: "adjustable fit," "support level," etc.).
- Amazon's Creative Agent (from Unboxed) can now generate realistic lifestyle/in-use video from just an ASIN, including specific human-use-case scenes, and supports "first shot / last shot" prompting (give it a starting image and ending image, describe the transition) to build a coherent before/after or use-case video without a studio shoot.
- Vine "pre-release" review program judgment call: if a new product's expected sales velocity is low, use Vine pre-release to front-load early reviews before launch. If a product is high-demand (e.g., 60-70 units/day expected), skip pre-release since Vine's 30-unit review cap becomes irrelevant to ranking velocity at that volume.
- Launch pricing approach for supplements/CPG: launch priced roughly 20% below the category average (lowers price sensitivity/critical reviews from early buyers), then incrementally raise price by $1-2 every 3-5 days once ranking stabilizes, watching for conversion rate drop-off, sometimes ending up priced above category average once organically ranked.
- Aggressive, uncapped early PPC spend during launch (was willing to spend up to $2,000/day on a single new product) once profitable products elsewhere in the portfolio can subsidize short-term losses to secure ranking, but caution: only viable once you have other profitable SKUs funding the loss.
- Contrarian Black Friday/Cyber Monday tip: for products that already rank well organically, don't automatically increase ad spend during deal events, test holding or even lowering ad spend, since organic visibility plus the deal badge often converts without added ad cost; Amazon reportedly still surfaces well-performing organic products in premium placements even at lower bids.
- Price Discount ($250, all-Prime-only) vs. Deals ($1,000/parent ASIN, visible to all customers including non-Prime), recommended hybrid: run full-price Deals only on true hero products where the $1,000 cost is justified by volume, and use cheaper Price Discounts for slower-moving SKUs.
- New Amazon reporting tools to know: an economics/profitability dashboard forecasting per-product costs and 6-month sales forecasts; Custom Analytics with 80-100 available metrics (not yet including ad data) via drag-and-drop report building; a new advertising Reports dashboard providing up to 15 months of daily granular ad data across all ad types combined (vs. the old 60-day search term report limit).
- AMC accuracy correction: AMC audience data reflects only interactions with your own brand/category, it cannot be used to build audiences of people who bought a named competitor's product (a common misconception being spread online).

Source: https://www.helium10.com/podcast/new-amazon-ads-features-launch-tactics/

---

## Amazon unBoxed 2025 Announcements (2025-11-13)

Also tagged: Platform Updates & News

- Amazon Ads Agent (new at Unboxed): a conversational AI agent inside the Ads console that can build DSP campaign structures/ad groups from an uploaded media plan, recommend relevant audience segments and keywords at scale via natural language, and, notably, translate plain-language requests into AMC SQL queries, removing the need to hand-write SQL for audience-insight queries.
- Unified reporting: Amazon merged the Sponsored Ads console and DSP console into one reporting experience, cutting report-generation time from hours to minutes, and extended historical data access to 15 months of daily/weekly granularity and up to 6 years of monthly/yearly summary data, enabling real year-over-year seasonal analysis that wasn't previously possible in one place.
- TikTok Shop shipping policy change effective January 2026: all USPS shipping labels must be purchased/generated directly through TikTok Shipping, externally-sourced USPS tracking numbers will no longer be accepted. Sellers using third-party logistics (3PLs) or tools like Shopify/ShipStation need to confirm those integrations support TikTok Shipping before the cutover, and should complete setup by December 31, 2025 to avoid disruption.
- New Amazon "Returns and Recovery Insights and Opportunities" dashboard consolidates ASIN-level return metrics, Grade & Resell recovery metrics (net recovery, sold units, total sales of graded returns), and FBA/FBM return settings management into a single view.
- Helium 10 Insights Dashboard (Platinum+): automated 24/7 monitoring that alerts on your own account issues (PPC campaigns maxing out budget for consecutive days, a target burning spend with zero sales, organic keyword rank drops, listing suppression, rising refund rates or storage fees) and, notably, on tracked competitors (price changes, coupon starts/stops, title/image changes, new keyword rankings, sales spikes/drops), positioned as a way to react to competitor moves (e.g., a competitor stockout or price hike) fast enough to capture their lost demand.
- EU Extended Producer Responsibility (EPR) compliance update: Amazon's "EPR Pay on Behalf" service (auto-enrolls, pays, and reports eco-contribution fees, debited from seller payouts) expanded to France, Spain, Italy, UK, and Belgium; Italy's WEEE (electronics) compliance deadline was December 31, 2025, with batteries/oils/tires/packaging/polyethylene deadline March 31, 2026, sellers with EU-bound EPR-applicable products (batteries, oils, tires, packaging, electronics) need to confirm enrollment before these deadlines to avoid disruption.

Source: https://www.helium10.com/podcast/weekly-buzz-11-13-25/

---

## AI-Generated Amazon Product Videos (2025-11-08)

Also tagged: Brand Building & Content, AI Tools & Automation

- Positions AI video generation as a "studio," not a UGC-influencer replacement, best used to turn existing static lifestyle photography into cinematic 10-15 second motion clips, not to fake human testimonials.
- Practical prompt-writing rule: replace vague terms ("cinematic look," "camera moves") with specific framing language (wide establishing shot, medium close-up, slow dolly in) and precise motion beats (e.g., "cyclist pedals three times, brakes, stops at crosswalk" instead of "cyclist moves quickly"), modeled on OpenAI's own Sora prompting guide.
- Iteration is essential, first-generation video output is rarely usable; budgeting an hour of repeated generation attempts on one product image can yield 50+ short clips to cut together in editing software.
- Free option inside Amazon: Campaign Manager → Creative Studio → generate images/video directly from product photos for Sponsored Brand/Display ad use, though you cannot yet fully custom-prompt within Amazon's own generator.
- Google Gemini "Create videos with Veo" workflow: generate a still image, use prompts like "make the bottle blue" to alter color/attributes without changing anything else, then start a NEW chat to convert that still into video (can't go image→video in the same chat).
- Recommended tools ranked: Sora 2 (currently invite-only, apply via sora.com) and Google VO3/Veo for best quality; Runway good but needs much shorter prompts; Kling decent; Grok "not there yet."
- Best current use case identified: Sponsored Brand video ads, since full product-video-length generation (2+ minutes) is technically possible via Google's "Flow" storyboard tool but takes far longer than traditional filming.

Source: https://www.helium10.com/podcast/ai-generated-amazon-product-videos/

---

## How to Double Your Amazon Sales in 2025 (2025-11-04)

Also tagged: Business Finance, Scaling & Exit

- Named framework via a live "Scale Stories" case study: identify low-hanging-fruit fixes first, before advanced tactics, like getting all SKUs into FBA/Prime eligibility (a brand hand-manufacturing everything had only 300 units in stock, capping scalability), adding A+ content where missing, and fixing branded-keyword PPC waste.
- Common early-stage PPC mistake found in the case study: an agency running the account on "autopilot" was bidding heavily on the brand's own branded keyword (an inefficient use of limited budget since branded searchers already intend to buy) and competing head-on for generic head terms (e.g., "hard candy") against category giants they had no realistic chance of winning, reallocating that spend to winnable long-tail/differentiated terms was an immediate fix.
- Perfume/flavor/scent-category-specific tactic: since taste/scent can't be conveyed by images alone, offer a small multi-flavor sample pack so a customer who dislikes one variant can still like another, converting what would otherwise be a lost customer (and one negative review) into a retained one.
- With Amazon's crackdown removing bulk review-scraping tools (including Helium 10's old Review Insights), the sanctioned replacement is Amazon's own free Product Opportunity Explorer > "Customer Review Insights", surfaces positive/negative topic clusters and can be run on a competitor's ASIN (useful pre-launch to identify unmet needs/complaints before you enter a niche) even without Brand Registry.
- AMC targeting example: retarget shoppers who added-to-cart but didn't purchase, an advanced tactic explicitly framed as a "get the basics right first" layer, not a starting point for underdeveloped listings/ad accounts.
- Amazon Marketing Cloud (AMC) 1P Demographic Report and Brand Analytics Customer Demographics report can profile buyers of products you've actually sold, but neither can be used for pure market research on a niche you haven't sold in yet (a common misconception).
- Multi-marketplace/multi-channel expansion guidance: TikTok Shop launched a desktop version (previously mobile-only) in July 2025, broadening its reach beyond mobile-native shoppers; for English-language sellers, launching in UK/other English-speaking Amazon marketplaces is treated as a "no-brainer"; the EU's pan-EU FBA program lets one country's inventory fulfill orders across multiple EU marketplaces without separate stock.

Source: https://www.helium10.com/podcast/how-to-double-your-amazon-sales-in-2025/

---

## Amazon Marketing Cloud Made Easy! (2025-10-25)

Also tagged: AI Tools & Automation

- Core AMC audience mechanic: AMC lets you layer an audience filter on top of keyword targeting (e.g., only bid aggressively on "dog food" for shoppers who've already added your product to cart, or already purchased it), this raises conversion rate on that segment, which lowers effective ACOS even though CPC may rise, because fewer wasted clicks are counted against fewer completed sales.
- Concrete before/after example: applying an AMC audience to a campaign took conversion rate from 7% to 13% and ROAS from 1.0 to 2.42, CPC actually increased (to $10.54) but was justified by the conversion lift.
- Three pre-built, zero-setup AMC audiences now live directly in Ad Console under Campaign > "Bid Adjustments" (renamed from "Placements"): shoppers highly likely to purchase based on recent shopping activity, shoppers who clicked/added-to-cart but didn't purchase, and past purchasers of your brand (useful for upsell/cross-sell). Custom audiences (via SQL query editor, or copy-pasted templates) take about 2-3 days to populate after creation before appearing in the campaign dropdown.
- Critical scaling caution repeated multiple times: don't apply AMC audiences to every campaign, audience pools need roughly 2,000+ people minimum to run, and applying niche audiences broadly shrinks your total addressable buyer pool, which can tank total sales and hurt organic/BSR rank (a small conversion-rate win on a tiny volume isn't a strong enough signal to move organic rank). Best practice: duplicate high-traffic campaigns into a separate "AMC" labeled campaign with the audience applied, while leaving the original broad campaign untouched, so performance is comparably trackable and total sales aren't put at risk.
- Analytics side of AMC (distinct from audiences) includes "path to conversion," "time to conversion," and "overlap by campaign group" reports, useful for proving ROI of upper-funnel ad types (Sponsored Brands, DSP, streaming TV) to leadership, since customers exposed to multiple ad types convert 2-3x higher than single-touchpoint customers, and this is invisible in default per-campaign reporting.
- Amazon has partnered with Nielsen to pull in ~65,000 retail stores and hundreds of millions of households' offline purchase data into AMC, relevant for brands also selling in physical retail (Walmart, grocery) wanting to measure ad-driven offline sales lift, not just Amazon.com attribution.
- Unboxed 2025 announcement: AMC audience/analytics capability, previously requiring DSP spend or special access request, is now available to every Sponsored Ads advertiser directly in Ad Console (Measurement & Reporting > Amazon Marketing Cloud) with no SQL knowledge required, described by Amazon's AMC product director as the most significant recent update to Amazon advertising infrastructure.

Source: https://www.helium10.com/podcast/amazon-marketing-cloud-made-easy/

---

## Amazon to TikTok: Tomer's Magic Launch Formula (2025-10-09)

Also tagged: Business Finance, Scaling & Exit, TikTok Shop & Multichannel, Product Launch & Ranking

- Multi-channel structuring: treat Amazon, Shopify/Meta, and TikTok Shop as three separate "companies" each with a dedicated owner, rather than one generalist team, product type dictates best channel (commodity items → Amazon; LTV/AOV plays → Shopify; discovery/impulse (supplements, beauty) → TikTok).
- Amazon launch approach for a new supplement brand: minimal PPC + a few hundred units to start, relying primarily on TikTok-driven traffic to seed initial sales rather than aggressive day-one ad spend.
- TikTok launch tactic: create novelty/"surprise" packaging (unique unboxing moment) specifically to make it easy for creators to produce viral content, send special gift-box SKUs to target creators after they've proven they can generate GMV with the standard SKU via cold outreach.
- Free 30-day "challenge" funnel: build an educational mini-course (e.g. productivity challenge) distributed via Meta ads, then upsell/downsell products at signup, doubles as free organic content for TikTok/YouTube Shorts.
- Framework: "impossible/barrier product" strategy, deliberately choose or engineer products with real defensive moats (patents, FDA-regulated categories, ad-restricted categories) so competitors can't easily copy; use AI (ChatGPT/Perplexity) to brainstorm "barrier strategies" for big, competitive niches.
- PPC allocation rule of thumb: ~90% of spend on Sponsored Products, ~7-8% Sponsored Brands (AI-generated brand videos are now cheap to make), ~2-3% Sponsored Display (target competitor ASINs with zero reviews for easy wins).
- Strong opinion: PPC should be managed in-house (not outsourced to an agency) once Amazon is your core revenue channel, you wouldn't let an agency decide inventory reorder quantities, so don't let them fully own bid/budget decisions either; agencies are fine only if Amazon is a small % of total revenue.
- KPI framework: track only 3 metrics, profit per day (PPD), unit sales volume (more market share/reviews even at flat profit), and market share/ranking. Benchmarks: 15%+ net margin is healthy (target 20-25%), minimum 50% ROI on COGS invested, keep refund rate under ~7% (except apparel ~20%). TACoS is a lever to pull, not a goal, driving TACoS to zero just means spending zero on ads, which isn't automatically good.
- Team-building framework: hire one "creative" generalist manager and one "analytical" generalist manager (opposite of your own strength) before hiring narrow specialists, generalist managers scale better and provide redundancy vs. siloed single-function hires.

Source: https://www.helium10.com/podcast/amazon-to-tiktok-tomers-magic-launch-formula/

---

## Amazon Conversion Strategies (2025-09-27)

Also tagged: AI Tools & Automation, Listings & SEO

- Framework/named strategy: "High-volume variations", create 4 versions each of main images, secondary images, and A+ content (not just one "final" set), then roll them through Manager Experiments monthly over 12 months; low probability current assets are already optimal.
- Framework: 4-phase CTR/CVR optimization process, (1) Categorization: catalog competitor images by type AND purpose (~20 secondary image types, e.g. product anatomy graphic, inclusions graphic, applications graphic); (2) Generation: AI-generate shot lists/images (ChatGPT, Midjourney, "Nano Banana"); (3) Validation: baseline test variants against each other, then competitive test against top competitors, then Manager Experiments; (4) Execution: roll out one test/month per asset class, then port winning formulas across the rest of the brand portfolio.
- PickFu/Helium 10 Audience should be used before Manager Experiments (fast, private, iterative), Manager Experiments is the final on-platform validation step, not the first.
- 50%+ of large sellers surveyed hadn't updated main/secondary/A+ images in over a year, stale images are a common, correctable growth lever.
- Case study: Pink Miracle shoe cleaner brand went from ~$250K/month to $1M+/month after a full image refresh even while already ranked #1 organically, because market share was capped at ~25% by weak assets despite being top-ranked; conversion rate rose from ~20% to 25%, market share ~25% to ~50%.
- Named metric: VCTR/VCVR, the visuals-attributable portion of CTR/CVR (isolating image impact from price, reviews, placement, and brand recognition) to estimate how much upside image optimization alone can unlock.
- Price testing lever: even 2-3 tests/product on price (via tools like Prophecy/Flash Pricer) can move sales velocity meaningfully; a product priced far above niche average (e.g. $150 vs. $25-30 niche avg) may simply be a poor Amazon fit regardless of image quality.
- Multi-marketplace note: expanding into Walmart/Target/Home Depot and DTC is now much faster with AI-generated, platform-specific image sets (different aspect ratios/configurations), no longer requires months of separate photo/design work.

Source: https://www.helium10.com/podcast/amazon-conversion-strategies/

---

## Amazon Advertising: AI vs. Rules (2025-09-16)

Also tagged: AI Tools & Automation

- Three factors that determine whether you should run PPC with AI, rules, or manually: Time (can you spend 30+ min/week minimum, regardless of account size?), Context (are your campaign goals simple/single-objective, e.g. just ACoS, or complex/multi-objective?), and Performance risk tolerance.
- Key limitation of full AI PPC management: it lacks context for differing campaign objectives (e.g. a brand-new-product launch campaign needs high bids/high traffic for scalability, while a mature-product campaign needs low ACoS/profitability), AI applied uniformly across both will underperform on at least one.
- Rules-based bid templates (e.g. Helium 10's) are positioned as the best middle ground for most brand owners: pre-built rule templates (profit-max, launch, sales-max for BFCM, etc.) show recommendations for approval rather than fully automating changes.
- Rule of thumb on agency vs. in-house: agencies tend to outperform in-house management above ~$100K-200K/month in ad spend due to operational efficiency at scale; below that, rules-based tools plus a human typically beat agencies.
- Sponsored Brands ads reportedly drive an extra ~20% of ad sales at similar ROAS/ACoS to Sponsored Products, an underused lever because building creative assets takes more effort; customers exposed to an SB ad convert better on subsequent SP ads (multi-touch effect).
- As reviews and low pricing become table stakes/leveled across a category, the real remaining differentiators are pre-click awareness (external traffic, DSP) and superior creative that drives CTR/CVR, not price or review count alone.
- AMC (Amazon Marketing Cloud) is described as the single biggest advantage recently released for small brands, works even at $500/month spend, lets you combine keyword targeting with audience conditions (e.g. bid on "water bottle" only for people already familiar with your brand) to justify higher bids on expensive head terms by shrinking the targeted pool to higher-intent shoppers. AMC audience layering reportedly doubled conversion rate on some campaigns.
- Practical AMC access: create an AMC instance in Helium 10 Ads (Settings > AMC tab), then contact Amazon customer service to enable actual ad-running access (manual, not automatic).
- AMC is not yet available for full sponsored-product automation, but IS already available for sponsored brands custom audiences.

Source: https://www.helium10.com/podcast/amazon-advertising-ai-vs-rules/

---

## The Maldives Honeymoon Amazon Launch Strategy Version 8.0 (2025-09-13)

Also tagged: Product Launch & Ranking, Reviews & Ratings, Listings & SEO

- Framework: "Maldives Honeymoon" launch strategy, the "honeymoon period" (a new listing needs very little data to rank because Amazon has nothing else to go on) is still fully real in 2025/26; a couple of early sales on a brand-new keyword can push a new listing to page one, something that would never happen on a mature listing.
- Pre-launch checks: use "Title Density" (see above) to find near-zero-competition keywords; use Listing Analyzer to gauge whether competitors on page one are actually well-optimized (weak competitor SEO = easier path even in a crowded niche); mine "Frequently Bought Together" data in Black Box for unique bundle ideas with built-in exclusivity.
- Use X-Ray's child-level (not just parent-level) sales estimates to pick the correct variation to launch first.
- Pre-launch "test listing" process: build a fully optimized dummy listing to check (1) keyword indexing via Index Checker, (2) what PPC bid gets you to top-of-search, and (3) what price converts buyers despite zero reviews, this de-risks these unknowns before the real, permanent listing goes live.
- Relevancy-signal technique: if Cerebro's "Amazon Recommended Rank" doesn't show your target keyword, generate the ASIN-specific Index Checker URL and have 2-3 people purchase through it to send Amazon a relevancy signal, case study nearly quadrupled ad impressions (900→3,200 in 2 days) after doing this.
- New-for-2025 tactic: set your listing's public launch date in the future (weeks ahead) while inventory is already in FBA, enabling Vine pre-launch reviews (10-30 reviews before public launch) without customers seeing the live listing yet.
- Launch PPC structure: single-keyword campaigns for your 5-10 core launch keywords plus 2-3 supplementary "root" long-tail keywords that reinforce the same root term; separately run broad/auto/low-bid manual campaigns to let Amazon surface additional convertible keywords.
- Use Keyword Tracker's "Boost" feature (24x/day rank checks) to monitor sponsored rank progress to page one, and monitor the "CPR" number (est. purchases needed over 8 days to rank) per keyword to avoid over-ordering unnecessary discounted sales once you've hit the threshold.
- Day-one tactic: get 3-5 purchases at full list price before applying your big launch discount, to establish a strike-through reference price.
- Rufus is NOT the same as SEO, a listing can be understood correctly by Rufus (via AI inference) while still failing to rank in traditional search if the exact keyword phrase isn't in the listing; demonstrated via a trademark-safe "Demon Slayer"-adjacent product that Rufus correctly identified thematically but that struggled to rank without the literal keyword phrase present.
- Cross-channel tactic: simultaneously launch on TikTok Shop (via Helium 10's one-click Amazon-to-TikTok listing conversion + MCF fulfillment) using a higher price point than the Amazon launch-discount price, and recruit 20-40 influencers, viewers who see TikTok content often go search and buy directly on Amazon, driving off-platform-traffic conversion signals Amazon rewards during launch.

Source: https://www.helium10.com/podcast/the-maldives-honeymoon-amazon-launch-strategy-version-8-0/

---

## Weekly Buzz 9/11/25: Amazon AWD Full? (2025-09-11)

Also tagged: Platform Updates & News, Inventory & Logistics, Listings & SEO

- Multiple sellers reported being unable to ship inventory into Amazon Warehousing & Distribution (AWD) due to "no capacity" errors; Seller Support reportedly told some to wait 7 days, a logistics risk to watch heading into peak season.
- Major new feature: Helium 10 Listing Builder now consolidates keyword research from 8 unique sources in one workflow, Brand Analytics converting keywords (yours), competitor Brand Analytics converting keywords, Search Query Performance (min. purchases), Cerebro top keywords, Cerebro opportunity keywords, historical top keywords (24/12/6 months back), top organic-rank keywords, and top sponsored-rank keywords, replacing what used to require separate manual pulls from 4+ tools.
- Netflix is opening ad inventory to Amazon's DSP starting Q4 2025 (US, UK, Germany, Japan, +8 more markets), pairs Amazon's first-party commerce data with Netflix's ad-supported-tier reach; relevant for larger sellers with DSP access, including potential contextual/product-placement-style targeting.
- New Helium 10/TikTok MCF integration lets sellers map TikTok Shop SKUs to Amazon SKUs, set safety stock, and auto-fulfill TikTok orders via Amazon FBA inventory (no manual order creation/tracking needed).
- Amazon is beta-testing "Virtual Multi-Packs" (VMP-prefixed SKUs), auto-creates 2/3/4-pack "variations" of a single product without needing separate inventory, though no pick/pack fee discount is offered for the bundle.
- No new fee types confirmed elsewhere, but sellers should watch for VMP SKU prefixes in their inventory to know if they're opted into the pilot (can't self opt-in).

Source: https://www.helium10.com/podcast/weekly-buzz-9-11-25/

---

## Tips For Smarter Amazon Advertising (2025-08-30)

Also tagged: AI Tools & Automation

- New Helium 10 Ads keyword-harvesting toggle: prevents suggesting a search term as a new keyword if it already exists in that same match type elsewhere in the same rule group, solves the common problem of automated keyword harvesting bloating campaigns to 30-40+ keywords (best practice: max ~5 for high-search-volume keywords, ~20 for lower-volume).
- Sponsored Brand "New-to-Brand" bid adjustments (up to +100%) let you raise bids specifically to reach shoppers who haven't purchased from your brand in the past 12 months, one client's new-customer orders "nearly doubled" after applying a 100% new-to-brand boost; track results via the new-to-brand metrics report.
- Sponsored Brands "version 3" campaigns are being deactivated by end of October 2025, must migrate to version 4 (via the Recommendations panel, one-click) to access new-to-brand and AMC audience bid adjustments; note migrated campaigns restart performance history from scratch.
- New "Business Only" Sponsored Products campaign type excludes regular consumer shoppers entirely, targeting only Amazon Business (B2B) buyers, best tested first by adding a bid adjustment for "Amazon business placements" inside an existing campaign before committing to a dedicated business-only campaign.
- AMC now has an AI-powered natural-language "audience query generator", type plain-English prompts (e.g. "parents shopping for newborns") to get AI-recommended audience segments without needing SQL/AMC technical expertise.
- New AI Video Generator inside Amazon Ads Console auto-creates up to ~20-second polished video ads (with music, text overlays, animations) directly from existing product images/A+ content, distinct from the older manual "Video Builder"; watch for AI hallucinations (e.g. a demonstrated video accidentally detached a product's wheel from its frame).
- New Long-Term Sales (LTS) and forecasted ROAS metrics (currently Sponsored Brands/Display only) let you evaluate campaigns on 12-month delayed-conversion/repeat-purchase impact rather than just short-term ACoS/ROAS, can reveal that a campaign with mediocre short-term ROAS is actually a strong long-term customer-acquisition driver.
- Video ads reportedly deliver higher engagement across Sponsored Brands and DSP placements than static images, a growing priority area even for smaller sellers now that AI tools make video production fast/cheap.

Source: https://www.helium10.com/podcast/tips-for-smarter-amazon-advertising/

---

## Weekly Buzz 8/15/25: Accelerate Discount (2025-08-15)

Also tagged: Platform Updates & News

- Amazon Accelerate 2025 (Sept 16-18, Seattle): register by Aug 22 with code HELIUM1050OFF for $50 off; buy 3 tickets get 1 free; book "seller cafe" 1:1 appointments with Amazon specialists.
- Amazon launched same-day perishable grocery delivery in 1,000+ cities, doubling to 2,300 by year end (free on Prime orders $25+), signals Amazon competing harder with Walmart/Instacart in grocery, which could drive more Prime signups/platform traffic.
- Q4 FBA inventory deadlines: AWD by Aug 29, FBA minimal shipment splits by Sept 10, FBA optimized splits by Sept 19 (earlier fall event); for Black Friday/Cyber Monday: AWD Oct 9, FBA minimal splits Oct 20, FBA optimized splits Oct 30.
- Amazon Vine now allows enrollment of heavy and bulky FBA items for early reviews.
- Tactic: use keyword-harvesting rules that block suggesting a keyword/ASIN target into a new campaign if it already exists elsewhere with the same match type, prevents duplicate targets/wasted spend across auto, broad, and manual campaigns.
- Tactic: Keyword rank history tools can show historical ranking data (e.g., vs. last Prime Day/Q4) even before you started tracking, useful for competitive/seasonal benchmarking.

Source: https://www.helium10.com/podcast/weekly-buzz-8-15-25/

---

## $20K More Sales with One Image Change (2025-08-12)

Also tagged: Brand Building & Content, Listings & SEO

- Core distinction: Manager Experiments (Amazon's native A/B test) uses real live traffic and sales data but takes weeks and, by definition, half your traffic sees the "losing" variant during the test, risking real revenue; PickFu/Helium 10 Audience is off-platform, private, fast (15-30 min turnaround), unlimited-iteration, and should be used BEFORE going live to Manager Experiments, not as a replacement for it.
- Recommended process: baseline-test your current asset against your own new variations first, pick the best, THEN test that winner head-to-head against your top competitors' actual main images, winning against your old self doesn't guarantee you're winning the category; only competitive testing proves real market advantage.
- Real case study: a hemp-cream product refreshed its main image + A+ content via 2 rounds of PickFu testing (once for internal variant selection, once vs. the prior image) and saw conversion/CTR improve ~3-4%, translating to roughly $20,000/year in incremental revenue for a product selling only ~10-30 units/day at ~$30, illustrating that even "boring" percentage gains compound meaningfully at modest volume.
- Non-obvious testing categories beyond main image: dog/model selection in pet product photos (surprisingly high-impact and rarely tested), simply flipping product orientation left-to-right, showing/emphasizing actual packaging (if it's well-designed), ingredient/certification badges, and pricing/bundle configuration tests (mocked up with adjustable star ratings and price points to simulate different competitive positioning before committing).
- Qualitative "why" feedback (not just win/loss %) is described as the most valuable part of split testing, e.g. discovering shoppers specifically wanted to see "the cap off" to view the applicator, an insight that wouldn't surface from click-data alone.
- Recommended low-cost, high-value test for any live listing: run an open-ended PickFu survey simply asking "what questions do you still have about this product after reading the listing?", surfaces unaddressed objections/gaps in your existing copy/images that are likely hurting conversion.
- PickFu now supports 13+ international marketplaces with native-language survey delivery/auto-translation (question and responses), useful for sellers expanding into non-US Amazon marketplaces.
- New PickFu features: an Amazon SERP "mock-up" tool (renders your image/title/price/rating inside a realistic search-results frame for click-preference testing) and support for testing full multi-image secondary image sets side-by-side (not just single images).

Source: https://www.helium10.com/podcast/691-20k-more-sales-with-one-image-change/

---

## Top 10 Completely Unique Amazon Strategies to Part 3 (2025-08-05)

Also tagged: Sourcing, Manufacturing & Tariffs, Listings & SEO

- "Title density" metric: percent of page-one listings containing your exact keyword phrase in the title; a highly-searched keyword with very low title density (e.g., "1" out of 50) signals an easy, low-competition ranking opportunity.
- Amazon is ending its own barcode-labeling/prep service for FBA in the US starting January 2026, sellers must label FN SKUs themselves or via factory before shipping in; design custom barcode labels (with logo) yourself rather than paying ~$0.60/unit to Amazon.
- Split-test main images and other listing elements (price, title, brand name) with real Prime shoppers before/after launch, one seller doubled conversion rate (11% to 18%) simply by switching the main image based on poll data.
- Set up automated "insights"/alert monitoring on your own and competitors' ASINs: get notified of competitor price/coupon changes, sales spikes/drops, listing/image/title changes, budget-maxed PPC campaigns, targets with spend but zero sales, listing suppression, or rising storage fees, turns manual daily checks into passive alerts.
- Check an eBay price-checker tool on your own and competitors' listings to catch unauthorized resellers/dropshippers undercutting your price (which can trigger Amazon price-matching issues or buy-box loss).
- "Share of Voice" (organic + paid combined real-estate on page one for a keyword/brand, broken down by sponsored product/brand/brand-video share) is a more advanced competitive metric than simple keyword rank tracking.
- Use an auto-complete/keyword-expansion tool ("smart complete") to surface 30-200+ long-tail variations of a seed keyword (plurals, words inserted before/middle/after) for both new product ideas and PPC phrase-match coverage.
- A listing-builder tool that can push/sync edits directly to the live Amazon listing via API can be more reliable than manual Seller Central edits, which sometimes silently fail to update.

Source: https://www.helium10.com/podcast/top-10-completely-unique-amazon-strategies-part-3/

---

## Amazon Audience Targeting with AMC (2025-07-29)

Also tagged: AI Tools & Automation

- AMC (Amazon Marketing Cloud) audience targeting is now accessible to any seller directly in Ad Console (no AMC instance required) with 3 built-in audiences: high likelihood to purchase (recent shopping activity), viewed/added to cart but not purchased, and purchased your brand before (good for repeat/consumable categories).
- Core math: raising conversion rate on the same clicks directly lowers ACoS, e.g., going from 15% to 50% conversion rate on the same 20 clicks turns a 100% ACoS into 30% ACoS, which is the value case for audience targeting on expensive top-of-search keywords.
- Tactic: set an ultra-low base bid (e.g., $0.10) so you don't win impressions from the general/unqualified audience, then stack a large bid modifier (e.g., +100%) only for the AMC audience segment plus a top-of-search placement modifier, this concentrates spend on high-intent shoppers.
- Case study: applying a "viewed but did not purchase" AMC audience to a $200 product's top keywords nearly doubled conversion rate and ROAS; a $200 bird feeder scaled bids to $8-10 CPC profitably by targeting only shoppers already likely to convert.
- Run a separate non-audience "general" campaign at normal bids alongside the AMC-audience campaign on the same keywords, since audience segments cap out at a limited number of impressions, this maintains overall visibility once the qualified audience is exhausted.
- With an AMC instance (available via a few providers, free to set up, ~24hr to activate) you can build custom audiences from a 5-year data lookback: e.g., people exposed to your TV/streaming ads, cart abandoners, high-value new-to-brand shoppers, deal-seekers, or those who saw one campaign but not another.
- Best practice: apply audience modifiers on exact-match campaigns (not broad/auto) for precision, broad/auto scales reach but dilutes exactly which audience/keyword combo triggered the sale.
- Prefer product targeting on lower-priced or higher-rated ASINs in separate campaigns from audience modifiers, to isolate performance and control bidding cleanly.

Source: https://www.helium10.com/podcast/687-amazon-audience-targeting-with-amc/

---

## Weekly Buzz 7/24/25: Amazon PPC Targeting Hack (2025-07-24)

Also tagged: Reviews & Ratings

- Tactic (~99% of sellers don't use it): find historical "frequently bought together" pairings (not just the current on-listing widget) via a product-targeting research tool, then run Sponsored Display/ASIN-targeting ads against thematically complementary (not identical) products, you stand out more against dissimilar competing ads than by targeting identical products.
- Amazon quietly raised prices on ~1,200 of 2,500 reviewed budget household products post-tariffs (per a WSJ analysis Amazon disputed); Walmart reportedly lowered prices on many of the same SKUs by ~2% in the same period, a competitive pricing signal worth monitoring via competitor-tracking alerts.
- New Amazon Fee Explainer tool in Seller Central payments dashboard breaks down any deducted fee (referral, closing, refund admin, etc.) into what it is, what variables affected it, and how it was calculated.
- "Share of Voice" tool (migrated from ads suite to main Analytics menu) tracks brand/keyword visibility on page one across organic, sponsored product, sponsored brand, and sponsored brand video placements over time, useful for tracking overall digital-shelf dominance, not just single-keyword rank.
- Influencer-finder update: run X-Ray/keyword-based influencer search directly on a search-results page to surface ASINs with existing influencer video carousels, then bulk-pull those creators (with contact info/social links) into an influencer outreach tool, works for both Amazon and TikTok influencer discovery.

Source: https://www.helium10.com/podcast/weekly-buzz-7-24-25/

---

## Weekly Buzz 7/18/25: Prime Day 2025 Results (2025-07-18)

Also tagged: Platform Updates & News, AI Tools & Automation

- Prime Day 2025 expanded from 2 to 4 days ("Prime Week"); day 1 saw the highest ad spend and a strong morning sales surge, spend dropped ~22% on day 2, hit its weakest point day 3, then day 4 (a Friday) delivered the event's second-highest hourly sales spike, front-load ad spend/budget on day 1 but don't fully abandon later days.
- Brands are shifting Prime Day advertising strategy toward front-loading spend heavily on day 1 rather than increasing total budgets, per Pacvue data.
- Gen AI traffic to US retail sites increased 3,300% YoY around Prime Day, and social media influencers drove ~19% of Prime Day sales, signals growing importance of being visible to AI shopping assistants (ChatGPT, Perplexity), not just Amazon search.
- Actionable AI-visibility tactic: ask ChatGPT directly "what do I need to do to get my brand visible in your sources/recommendations", it will outline steps like getting into editorial coverage and uploading brand info.
- OpenAI is reportedly building a checkout/commerce layer into ChatGPT and has a Shopify partnership, reinforces the need to optimize brand presence for AI assistants as a new discovery channel.
- Strategy of the week: bulk-convert Amazon listings to TikTok Shop format via AI-powered listing converter tool, turns a multi-day manual TikTok listing process into minutes.
- Amazon rolled out bulk image-upload improvements (previously stopped at first error; now processes all valid images and gives one consolidated error report) and a new AI brand-name generator "personality field" plus a new Brand Registry enrollment guide.
- FBA Inventory page reporting changes (on-hand vs. reserved category redefinitions) will create temporary discrepancies between the inventory overview and inventory reports through mid-2026, be aware when reconciling.
- Reminder: enable "vacation mode" on FBM listings before extended time off to avoid missed-shipment penalties hurting account health metrics.

Source: https://www.helium10.com/podcast/weekly-buzz-7-18-25/

---

## I Manage 300 Amazon PPC Campaigns 10 Minutes A Week? (2025-07-15)

Also tagged: AI Tools & Automation

- Day-one PPC audit (works even without special software): filter search terms/targets by "0 orders but 20+ clicks" (or your own threshold) over a 60-90 day lookback and immediately negative-match or pause them, one small account found $93-$200+ in instant wasted spend to cut.
- Second audit step: filter targets by ACoS above your pain threshold (e.g., >100%) even if they have some sales, and manually reduce bids on the worst offenders before setting up any automation.
- Structure campaigns so auto/broad campaigns "talk to" manual/exact campaigns: set keyword/ASIN harvesting rules that surface a keyword or ASIN converting well in auto (e.g., 2+ orders at <60% ACoS) as a suggestion to add to the matching manual campaign, video-ASIN campaign, and Sponsored Display ASIN campaign, avoids constant manual search-term-report cross-referencing.
- Bid-rule ladder approach: instead of jumping straight to target ACoS, create graduated bid-decrease rules (e.g., >250% ACoS = pause; 150-250% = target 100%; 100-150% = target 80%; 80-100% = target 70%, etc.) so visibility isn't lost from one drastic cut.
- Always include a rule that pauses a target after a set number of clicks (e.g., 20-40) with zero sales, described as the single most important bid rule to have.
- Dayparting/scheduling: check ACoS by hour of day, one account had 300% ACoS between 11pm-1am; adding a rule to cut bids ~60% during that window brought ACoS down from ~100% to ~32% (near 0% at the worst hour) without losing daytime visibility.
- Don't negative-match a keyword out of your auto campaign into isolation just because you moved it to manual, you risk losing the impression volume the auto campaign was getting; instead add it to multiple manual campaigns and let it compete in both.
- Before negative-matching a relevant keyword with clicks but no sales, investigate why (listing mismatch, wrong image, pricing) rather than auto-negating, only auto-negate genuinely irrelevant matches (e.g., wrong product model).
- New-product launch campaign structure suggested: manual exact, broad, auto, ASIN product-targeting, Sponsored Display ASIN targeting, plus (if video assets exist) video-keyword and video-ASIN campaigns, 5-7 campaigns from day one, budget concentrated on a small "launch" keyword set before scaling out.

Source: https://www.helium10.com/podcast/i-manage-300-amazon-ppc-campaigns-10-minutes-a-week/

---

## Last Second Prime Day Tips + Amazon Pricing Strategies (2025-07-08)

Also tagged: Pricing & Promotions, Listings & SEO

- Prime Day deal math check: running a discount requires selling proportionally more units just to match prior profit (e.g., cutting a $10/unit margin to $5/unit via a 20% discount requires selling 2x the units to break even on total profit), always ask if a deal has a long-term ranking payoff, not just short-term volume.
- Deal prioritization ranked by effectiveness: (1) get a "Deal of the Day" placement if inventory/margin allow, described as the single best-performing lever; (2) run Prime Exclusive discounts; (3) use "frequently bought together" deal pairings to boost a newer product alongside an already-trafficked one.
- Contrarian tactic: run deals on the LAST day of a multi-day Prime event (not just day one), theory is that shoppers who delayed buying waiting for "a better deal to come" convert once they realize no more deals are coming, and competitor ad budgets/deals are more likely exhausted by then, effectively lowering CPCs.
- Post-event tactics: run DSP retargeting against Prime Day traffic (cart abandoners), and run coupons the following week to "clean up" pending/abandoned sales from shoppers who missed the deal window.
- B2B advertising underused: one client's typical Sponsored Ads ACoS was ~36%, but B2B-targeted ads on the same catalog ran at ~7% ACoS due to multi-unit business purchases and far less advertiser competition on Amazon Business pages.
- Listing copy shift ("semantic SEO"): write differentiation around competitor-specific reasons to choose you (e.g., "why my bowl beats other bowls") rather than generic category benefits, and frame features as solving specific emotional/functional needs rather than just listing specs.
- "Trigger word" differentiation tactic: a claim doesn't need to have keyword search volume to drive conversion, e.g., adding "BPA free" to a straw listing's opening title characters drove conversion even though nobody searches "BPA free straws," because it created a perceived point of difference at a glance.
- Day-parting: analyze performance hour-by-hour per day of week (not just blanket day-parting) since "Sunday 6pm" and "Monday 6pm" can have very different conversion economics for the same product, also test bidding UP during typically weak overnight hours if data shows top-of-search isn't being won, since competitors may be dayparting down at the same time.
- Pricing test: products priced between $9.99-$11.99 may be better set exactly at $9.99 to fall into a lower FBA "small and light"-type fee tier, saving ~$0.74/unit in fees with minimal perceived price difference to the customer.
- Case study: pure price testing (no other changes) across a $650K/month revenue account generated an additional $18,000 in monthly profit by finding the right price bracket per SKU (some raised, some lowered).

Source: https://www.helium10.com/podcast/last-second-prime-day-tips-amazon-pricing-strategies/

---

## Top 10 Completely Unique Amazon Strategies (Part 2) (2025-07-01)

Also tagged: TikTok Shop & Multichannel, Listings & SEO

- "Frequently Bought Together" history (Black Box Product Targeting on a competitor ASIN) surfaces bundling/product-line ideas and complementary ASINs worth Sponsored Display targeting that you'd never find by only targeting direct competitors, Amazon has already confirmed these customers buy both in the same session.
- Helium 10's TikTok Listing Converter uses AI to bulk-convert Amazon listings to TikTok Shop format (title/description/category) in seconds, since TikTok has no bullet-point structure and manual reformatting was previously the biggest onboarding friction.
- Automated keyword harvesting (Insights Dashboard / Keyword Tracker "suggested keywords") sets rule-based alerts (e.g., competitor ranks page 1 for a keyword you're not tracking) so you no longer manually re-run Cerebro on competitors every 2 weeks.
- Inventory Heat Maps show current FBA warehouse distribution by date, use before activating a new/replenished listing to avoid inflated "2-week shipping" estimates showing to shoppers in regions without local inventory (which tanks conversion rate).
- Amazon MCF ↔ TikTok Shop SKU mapping (Helium 10) lets FBA inventory auto-fulfill TikTok Shop orders with a "safety stock" buffer setting so a viral TikTok moment doesn't drain your Amazon-available inventory.
- "Poor man's Search Query Performance", Black Box ABA Top Search Terms across many weeks + filtering for competitor ASINs with >1% conversion share = Amazon-confirmed (not estimated) proof a keyword generated sales, even for competitor products you have no SQP access to.
- Keyword Tracker retains full historical rank data going back years even for keywords you just started tracking today (useful for migrating from an inferior tracker without losing history, or benchmarking "where was I ranking last Prime Day").
- Search-results widget shows the top-3 "most clicked" products (from Brand Analytics) and their conversion share directly on the Amazon SERP with the Chrome extension, no need to run a report to spot a keyword where you convert well but rank far down the page (a signal to raise bids).
- Rules-based PPC management (Helium 10 Ads) lets sellers encode their own bid/budget logic (e.g., dayparting cuts, ACOS-tier bid adjustments) instead of manually cross-referencing spreadsheets weekly, cited as saving ~5-10 hours/week across 250 campaigns.

Source: https://www.helium10.com/podcast/top-10-completely-unique-amazon-strategies-part-2/

---

## TikTok Shop Advertising Guide (2025-06-27)

Also tagged: TikTok Shop & Multichannel

- Key mindset shift: "on Amazon you can brute-force a sale with an aggressive PPC bid; on TikTok Shop you cannot brute-force sales", product-market fit for the platform matters more than ad spend alone.
- Not every Amazon-winning product will work on TikTok (e.g., boring/utilitarian products like screws or windshield wipers often underperform), while unexpected niche products can surprise (e.g., a $200 premium sunflower-seed pack sold well to an older gardening-focused TikTok demographic), always test rather than assume.
- Realistic benchmark: most brands that properly invest can reach 25-50% of their Amazon revenue on TikTok Shop within about 6 months, but most Amazon sellers underperform this because they try to run TikTok in-house with Amazon-seller instincts that don't transfer directly.
- GMV Max is TikTok's automated ad algorithm that boosts your best-performing organic creator content based only on a daily budget and target ROAS, described as consistently outperforming manually built ad campaigns; typical accounts see 4-5x ROI once past the launch phase.
- Four newer GMV Max features: ROI protection (TikTok refunds you if a day's spend misses your target ROAS), promotional boosts (auto-increases budget around key retail dates), max delivery (forces spend even if it can't hit target ROAS, useful for cold launches), and creative boost (lets you manually push extra budget behind specific top-performing videos).
- Affiliate selection: don't filter by follower count (a "vanity metric"), top agencies see the best results from creators with 10,000-20,000 followers; pick a mix of proven high-GMV creators and smaller/coachable ones, since new creators are more receptive to content feedback.
- Core TikTok Shop flywheel: work with 50+ affiliates → feed their best content into GMV Max ad campaigns → use the resulting sales/reviews to attract more (and better) affiliates → repeat; affiliates are more willing to work with a brand once ad spend is visibly behind their content (a trust/incentive signal).
- Fulfillment tactic: use Amazon FBA inventory via Multi-Channel Fulfillment (MCF) to fulfill TikTok Shop orders instead of holding separate TikTok-only inventory, a listing-converter tool can bulk-migrate Amazon listings to TikTok in seconds and map TikTok SKUs to Amazon SKUs with a configurable safety-stock buffer.

Source: https://www.helium10.com/podcast/tiktok-shop-advertising-guide/

---

## Prime Day 2025 PPC Bootcamp (2025-06-21)

Also tagged: Pricing & Promotions

- Prime Day drives broader, more exploratory search intent (people "window shopping" for deals across categories) vs. Black Friday/Cyber Monday's more gift/holiday-specific intent, expect detail-page views and spend to rise even before the event as shoppers add to cart/build wishlists in the lead-in period.
- Deal badging (bright, prominent visual treatment) directly increases CTR and conversion rate, prioritize getting your Prime Day deal/discount approved and badged over just running ads.
- The three PPC levers to optimize specifically for Prime Day: targeting (which keywords/ASINs/categories you're bidding on), bid (where on the page you show up), and budget (how often your ad is seen, i.e., don't run out mid-event).
- Bid on long-tail keywords (e.g., "vanilla protein with collagen" instead of just "protein") for higher conversion rate at lower competition, run all three match types (exact for precision, broad for keyword discovery, phrase as a middle ground) rather than relying only on 4-5 core exact-match terms.
- Use Search Term Report analysis to find top-order keywords, worst-converting terms to pause, and best-converting new terms to promote into a dedicated exact-match campaign, described as the intermediate-level PPC skill beyond basic auto/keyword-group targeting.
- Search Query Performance (SQP) report (Seller Central, Brand Analytics, now API-accessible) reveals total category purchase counts per search query vs. your own, use it to find high-search-volume terms where your brand underperforms the category conversion rate (an untapped ranking/ad opportunity) or overperforms (double down with ad spend).
- Real-estate framing for bid strategy: highest visibility placements (top of search) can drive 70%+ of click share but come at higher CPC, segment campaigns into "efficiency" (lower bid, protect margin) vs. "ranking/branded" (higher bid, accept lower ROAS short-term) rather than one blended bid strategy.
- Layer AMC/audience bid modifiers (e.g., high-likelihood-to-purchase, cart-abandoners) onto keyword campaigns during Prime Day for extra conversion lift on top of the keyword targeting itself.
- Use a Budget Manager tool to pre-schedule daily/weekly budget increases by calendar date ahead of Prime Week rather than manually adjusting campaigns the week of the event.

Source: https://www.helium10.com/podcast/prime-day-2025-ppc-bootcamp/

---

## Zero to $3M: Her Amazon Seller Story (2025-06-17)

Also tagged: Business Finance, Scaling & Exit, Listings & SEO

- Grew from a failed $500 first-product launch (silicone AirPod case) to a projected €3M in annual revenue within ~6 years, in a highly saturated niche (phone accessories), by positioning as a premium (higher-priced) product and reinvesting the higher margin into more aggressive PPC.
- Localize listings fully (images and text) per country/language for EU marketplaces rather than relying on English or generic translated copy, cited as her single biggest conversion-rate lever, discovered partly by noticing 90% of Swedish search-term-report queries were in Swedish, not English.
- Amazon lets sellers upload country-specific images per marketplace via a "country-specific images" feature under image upload settings in Seller Central, a relatively hidden but important localization tool.
- For fast-refresh categories (phone cases per new iPhone model), always launch a brand-new listing/ASIN for each new device rather than adding variations to an old parent listing, described as the only compliant approach, though some old ASINs (e.g., iPhone XR cases) can keep selling steadily for years after launch.
- PPC "plus modifier" tactic for exact-match-adjacent broad targeting on numbered product variants (e.g., "+16 iPhone case") prevents Amazon's broad-match substitution engine from serving irrelevant adjacent numbers (e.g., 14, 15), noted that even "exact match" targeting has started leaking into adjacent model numbers, making this modifier increasingly necessary.
- With this modifier approach, phrase match added no incremental value over broad+modifier and exact+modifier combined, so phrase match was dropped from the PPC mix entirely.
- Sponsored Brand video and headline ads (not just Sponsored Products) were the primary launch and scaling driver for new ASINs, cited as driving traffic "for a lower cost than sponsored product" in this seller's testing.
- Package design doubling as a marketing asset: printing key product benefits directly on premium packaging (alongside a strong main image showing the product+package together) improved conversion and was cited as a factor in a successful US product launch.
- Facebook/community groups were used repeatedly to solve account-suspension and Amazon support escalation issues (e.g., getting a direct escalation-team email from group members), reinforces community networking as a practical account-health resource, not just inspiration.

Source: https://www.helium10.com/podcast/zero-to-3m-her-amazon-seller-story/

---

## Inventory Based Ads Rules (2025-06-11)

Also tagged: Platform Updates & News, Inventory & Logistics

- Amazon's Posts API/feature was fully deprecated: new post creation ended June 16, 2025, full shutdown July 31, 2025, archive any assets/content built for Posts before it disappears; Amazon's stated direction is toward sponsored ads and unspecified new creative formats.
- New Seller Central bulk coupon uploader creates up to 100 coupons at once (covering standard, Subscribe & Save, and reorder coupons) via a single template, useful for sellers with large catalogs running frequent promotions.
- New inventory-based ad automation: set PPC rules keyed to unit inventory level, e.g., pause targeting entirely at 0 (or near-0) stock to avoid resuming ads with degraded delivery-time visibility once a few units trickle back in, decrease bids by a % below a low-inventory threshold to slow sales velocity, or increase bids by a % above a high-inventory threshold to push through overstock and avoid storage fees; inventory-based rules take priority over other rule types (e.g., ACoS-based rules) when both are configured.
- Caution voiced against slowing ads purely to avoid running out of stock, deliberately throttling visibility/conversion rate can do more lasting keyword-rank damage than a temporary stockout; treat this as one tool among several, not a default strategy.
- Amazon Partnered Carrier program now supports "floor loaded" shipments for full truckload/intermodal inbound (load directly onto trailer, no pallets/forklifts), can lower prep costs for bulky/oddly-shaped/high-volume products.
- The 5% MCF surcharge for shipments delivered via non-Amazon carriers to fulfill Walmart orders is waived through January 14, 2026 (requires selecting "ship with blank boxes" and "block Amazon logistics" in MCF settings), makes using Amazon FBA inventory to fulfill Walmart orders more cost-effective.
- "Keyword Tracker with Boost" tracks organic and sponsored keyword rank up to 24 times per day (hourly) rather than once daily, surfacing intraday "search shuffle" swings (e.g., page-1 position 5 for one shopper vs. page-3 position 150 for another at the same time) that a once-daily check would miss, important when validating PPC bid sufficiency or launch visibility in real time.
- Temu's US daily user base dropped 48% between March-May 2025 after the de minimis exemption ended (May 2); Temu is now pushing tariff/customs compliance burden onto merchants shipping to US warehouses, a temporary reduction in low-price China-direct competitive pressure worth monitoring.
- New EU battery/EPR (Extended Producer Responsibility) compliance deadline (Aug 18, 2025) affects anyone selling battery-powered products or products containing batteries in Germany, Sweden, Poland, Ireland, and the Netherlands, missing registration deactivates listings; applies even if you're not the battery's direct producer (supplier info/declaration still required).

Source: https://www.helium10.com/podcast/rip-amazon-posts-inventory-based-ads-rules-weekly-buzz-6-11-25/

---

## #665 to China Tariffs SLASHED! and De Minimis Cut? (2025-05-13)

Also tagged: Sourcing, Manufacturing & Tariffs, Platform Updates & News

- US-China reached a 90-day tariff pause (effective May 14, 2025): US tariffs on Chinese exports dropped from 145% to 30%; Chinese tariffs on US goods dropped to 10% (still includes a separate 20% fentanyl-related tariff layer).
- De minimis tariff on China parcels cut from 120% to 54%, but a new flat $100 minimum fee per parcel was imposed, this, not the percentage cut, is why Temu/Shein paused direct-from-China shipping (a $30 product would still cost $100 min tariff).
- Amazon Remote Fulfillment with FBA now available from UK to Ireland, sellers with UK inventory can fulfill Ireland orders without shipping inventory there.
- New Amazon fee-adjustment policy (effective June 12, 2025): partnered-carrier (UPS/LTL) shipments now get measured, and dimension mismatches vs. declared measurements trigger fee adjustments (charges, or in theory credits), under-declaring box size to save money will now get caught.
- Amazon signed FedEx for residential last-mile delivery (previously mostly USPS/UPS), following UPS cutting less-profitable Amazon deliveries and 20,000 jobs.
- New Sponsored TV / Prime Video ad formats announced: contextually relevant "pause ads," shoppable ads on-Amazon, and shoppable ads off-Amazon (send-to-phone), Prime Video ads reach 130M viewers/month, becoming more accessible to smaller sellers.
- Helium 10 tip: "Amazon Recommended Rank" (via Cerebro) shows Amazon's own internal relevancy score per keyword for your listing, critical for diagnosing why PPC gets low impressions (often a category/relevancy mismatch, e.g., a coffee-themed sock product Amazon associates only with generic "sock" keywords because it's categorized as clothing).

Source: https://www.helium10.com/podcast/china-tariffs-slashed-and-de-minimis-cut-weekly-buzz-5-13-25/

---

## Amazon Search Query Performance & Split Testing Workshop (2025-04-26)

Also tagged: Product Launch & Ranking, Listings & SEO

- Framework: even a 4-percentage-point conversion-rate lift (e.g., 10%→14%) on 1,000 monthly page clicks at a $30 product = +$1,200/month in sales, small optimization gains scale meaningfully at volume.
- Niching down a listing (e.g., mason jars for "canning" vs. "barn wedding decor" vs. general kitchen use) dramatically raises conversion by targeting a specific buyer intent rather than trying to serve every audience with one generic listing.
- Amazon Advertising Console → Insights and Planning → Brand Metrics shows YOUR conversion rate and click-through rate vs. the CATEGORY MEDIAN, start optimization here before drilling into keyword-level Search Query Performance (SQP) data.
- Category conversion benchmarks cited: supplements ~40% CVR is normal; apparel/high-price categories often only 4-7% CVR, don't judge your CVR in a vacuum.
- SQP/Search Query Analyzer reveals, per keyword: your CTR/CVR vs. market CTR/CVR, impression share, click share, purchase share, if your CVR beats the market on a keyword, bid aggressively for top-of-search immediately (this is proven, not speculative, opportunity).
- Real example: doubling down on ad spend for a keyword where conversion beat market average and impression share was under 50% took monthly sales on that keyword from 3 to 10+ units (~300% increase) within ~4 months, without any change in underlying search volume.
- SQP counts sales attributed within 24 hours of a search-click and represents only ~20-30% of total sales (not all sales originate from a keyword search), use it as an apples-to-apples comparative tool, not a total-sales report.
- Use Amazon Brand Analytics → Consumer Behavior Analytics → Demographics to identify your buyer age/gender skew, then use Helium 10 Audience (PickFu-powered) to test creative/images against that SPECIFIC demographic rather than a random general audience.
- Practical free-tier version: Seller Central → Brands → Brand Analytics → Search Analytics → Search Query Performance, download monthly and build your own pivot table across 9+ months to find every keyword that historically drove sales (tedious but free; Helium 10's tool automates the multi-month, multi-ASIN filtering).

Source: https://www.helium10.com/podcast/amazon-search-query-performance-split-testing-workshop/

---

## How to Rank Faster with Amazon PPC (2025-04-12)

Also tagged: Product Launch & Ranking

- Launch philosophy: "no day without sales", use small-scale "product testing" campaigns from day one (even just 1-3 sales/day) rather than waiting for organic traction, layered with PPC.
- Funnel-based launch sequencing: start with Awareness (impressions, low aggression, minimal spend since reviews are thin) → Consideration (clicks/page views) → Conversion → Loyalty; don't run all campaign types/budget simultaneously from day one.
- Keyword-tier launch strategy: begin targeting long-tail keywords with at least 5,000 monthly views to build foundational rank/reviews before scaling into competitive head terms once you have ~10-20 reviews.
- Leverage free tools alongside PPC: Amazon Posts (despite Inspire's retirement) and Amazon Experiments (A/B testing images/content) rather than relying purely on personal bias about what "looks good."
- Sponsored Display audience targeting: isolate each audience into its own campaign (don't mix multiple audiences in one) so you can measure and adjust bid per audience type; give tests 7-14 days before judging.
- Use Black Box "Product Targeting" (frequently-bought-together data) to find complementary (not just competing) ASINs for Sponsored Display targeting, often cheaper CPCs than head-to-head competitor targeting.
- Target recently-launched competitor ASINs (via Helium 10) with Sponsored Product ASIN targeting, new listings are heavily advertised but lack reviews/organic rank, making them vulnerable to a better-reviewed/priced offer.
- Search Query Performance funnel-drop analysis: if impression→click is fine but click→purchase drops sharply, competitors may be attacking your PDP with Sponsored Display/Product ads (defend that placement); if conversion is strong but impressions are low, you're under-investing in traffic.
- Localize both keywords and creative/messaging by country, don't assume a keyword or Sponsored Brand image style that works in the US will translate directly to UK/Japan/etc.; branding perception differs by culture.

Source: https://www.helium10.com/podcast/how-to-rank-faster-with-amazon-ppc/

---

## Strategies from 10 E-Commerce Pros! (2025-03-29)

Also tagged: Business Finance, Scaling & Exit, TikTok Shop & Multichannel, Product Launch & Ranking

- Seller Michael Shaffa grew from ~3-5 units/month per SKU to $1.2M/year by focusing on keyword indexing research and niching from a broad "moms/grandparents" stuffed-animal audience to a more specialized buyer segment discovered via X-Ray data.
- "Maldives Honeymoon" launch strategy (referenced repeatedly across episodes as Bradley Sutton's named launch framework) was credited by Michael as the turning point for his best product, which now sells so consistently the factory keeps it on standing production.
- Kevin King prediction: within ~5 years, AI agents will handle sequential parts of the Amazon business chain, product opportunity research agent → sourcing/Alibaba negotiation agent → design agent → PPC/launch agent, each triggering the next automatically (early crude versions already exist via Make.com/n8n automations).
- Shein Marketplace (distinct from Shein's own D2C business) charges a flat 10% referral fee (8% for electronics/3C), supports all categories now (beauty, home, food/supplements, electronics), and allows self-fulfillment via 3PL or Amazon MCF, an underused expansion channel most Amazon sellers don't know exists.
- PPC tactic from an agency owner: run "nickel autos", auto campaigns bid at $0.05 across all 4 auto-targeting types, works best in less-crowded/higher-priced niches (worked well in home-improvement tools, did NOT work in a crowded category) to surface incremental, cheap impressions/clicks over time.
- A newer seller (started ~1 year prior) was already projected to hit $1.5M in sales in 2025, countering the "it's too late" narrative, but the agency owner noted realistic new-seller capital needs have risen from ~$5K (viable in 2015) to $50K-$100K in 2025 for a real chance at success.
- Underused first-party data tip repeated by multiple guests: use Brand Analytics + Search Query Performance to track per-keyword market share and know precisely when you're "maxed out" on a keyword (no more market share available) vs. when to keep increasing spend.

Source: https://www.helium10.com/podcast/strategies-from-10-e-commerce-pros/

---

## #651 to ANOTHER Amazon Fee Increase? and Big Spring Sale Live (2025-03-25)

Also tagged: Platform Updates & News, Pricing & Promotions

- Amazon overhauled deals/coupon fees (effective June 2, 2025): Best Deals/Lightning Deals moved from a flat fee (e.g., $300 flat) to $70/day + 1% of deal sales (capped at $2,000); Coupons moved from $0.60/unit to a $5 flat fee + 2.5% of coupon sales.
- Net effect is nuanced: for LOW-volume, SHORT deals (e.g., 10 units on a 1-day lightning deal), the new system is often CHEAPER ($73 vs $150); but for HIGH-volume or LONG-duration deals (7-14 days), costs can more than double or triple versus the old flat-fee system, model your specific product's typical redemption volume before assuming either "better" or "worse."
- Deal durations became more flexible: Best Deals can now run 1-14 days on any day of week (previously fixed schedule), except during peak events (Prime Day, BFCM) which remain fixed-date.
- Prime Day exclusive-discount fee doubling from $50 to $100 was framed by Amazon as reflecting a LONGER 2025 Prime Day event, not a pure fee hike.
- New Black Box filters: search products by UPC/EAN/GTIN codes, including bulk upload of 200-300+ codes at once, directly aimed at wholesale/arbitrage sellers vetting supplier product lists for Amazon sales potential.
- New Black Box "Influencer Mode": filter products by category/price/reviews/carousel-video-count specifically to find high-ROI video opportunities for Amazon Influencer commission income.
- Keyword Sales Estimate (Helium 10 exclusive) shows actual estimated SALES per keyword, not just search volume, example: two keywords with identical 15,900 monthly searches ("floating shelves bathroom" vs. "gothic decor") had 233 vs. 95 actual sales because one reflects clearer purchase intent, prioritize ad spend by sales estimate, not raw volume.

Source: https://www.helium10.com/podcast/another-amazon-fee-increase-and-big-spring-sale-live-weekly-buzz-3-25-25/

---

## Launching New Products with Amazon Ads (2025-03-22)

Also tagged: Product Launch & Ranking, Listings & SEO

- "Getting retail ready" before advertising requires 3 legs: keyword research, customer research, and listing optimization, sellers often skip straight to ads without this foundation.
- Free keyword research starting point: Amazon Seller Central's Opportunity Explorer surfaces "niches" of related keywords with one click, even without any paid tool.
- Named framework: Cerebro's "Top Keywords" (one-click) surfaces the core keywords driving most competitor sales in a niche; "Opportunity Keywords" surfaces lower-competition keywords only 1-2 top listings rank for, good early-stage ranking targets for new sellers.
- "Historical keywords" (time-machine Cerebro) is essential for seasonal products, researching a July 4th product's keywords in February (in-season data for that period a year prior) rather than in-month, since off-season search volume is near zero and would be invisible to real-time-only tools.
- Amazon Recommended Keywords/Rank (Helium 10-exclusive API tie-in) reveals what Amazon's own algorithm believes is most relevant to a product, populating your new listing with a competitor's top-relevant-phrase list from day one helps Amazon correctly categorize and start surfacing your brand-new ASIN in auto-campaigns faster.
- Bid strategy for launch: start with a manual campaign (or low-bid auto campaign) using pre-researched priority keywords rather than defaulting straight to auto/broad, auto campaigns with no historical data can go irrelevantly broad, especially for a brand-new zero-review listing.
- Match type framework: Exact match = maximum precision but most competitive/expensive; Phrase match = broader reach with less precision; Broad match = widest reach but riskiest for irrelevant impressions, start Exact + Phrase only during early launch, add Broad once data validates relevance.
- Bid-management insight: Amazon's "suggested bid" is an AVERAGE across all placements (top-of-search can be 10x a lower-placement bid), don't dismiss suggested bids as "wrong," understand they blend a wide range.
- The organic-to-paid sales mix has shifted from roughly 70/30 (organic/paid) in 2020-21 to roughly 30/70 or 50/50 by 2025 for brands not ranked top-4, advertising now drives the majority of sales for most sellers, a major strategic shift sellers need to plan budgets around.
- Small life-hack diagnostic: if Amazon's own Suggested Keywords for a new campaign look irrelevant to your product, that's a signal your LISTING has a relevancy/categorization problem, fix the listing before running an auto campaign.

Source: https://www.helium10.com/podcast/launching-new-products-with-amazon-ads/

---

## #649 to Amazon Spring Deal Days & New Search Query Performance Tool (2025-03-19)

Also tagged: Platform Updates & News, Inventory & Logistics, Pricing & Promotions

- Amazon Spring Deal Days (March 25-31) and Walmart's competing spring event (March 24-April 1) both ran concurrently, Amazon featured Samsung/Hydro Flask/Bumble; Walmart featured Apple/Vizio/Bissell with discounts up to 55%.
- AWD inventory deadline for Prime Day readiness: send inventory by May 15 to avoid stockouts/delayed replenishment during peak Prime Day demand.
- Amazon Ads announced a new Adobe Photoshop/Adobe Express integration (beta) letting sellers design, validate, and publish Amazon ad creatives directly inside Adobe tools without manual re-uploading.
- Walmart launched "Wally," a GenAI merchant assistant (parallel to Amazon's Rufus but for internal Walmart merchant decision-making) that surfaces sales trends and over/underperformance explanations instantly.
- Amazon launched Amazon.ie (Ireland) with a dedicated "Brands of Ireland" promotional page and 100% recyclable packaging commitment, Irish small businesses generated €170M+ in exports via Amazon in 2023.
- Meltable FBA inventory (chocolate, gummies, wax products, anything that melts above 155°F) must be removed by April 15, 2025 or Amazon will dispose of it AND charge disposal fees starting May 1, check the "Meltable ASIN list" in Seller Central.
- New Search Query Performance Analyzer tool (Helium 10): unlike Seller Central (one week/one ASIN at a time), it lets you select MULTIPLE weeks/months and MULTIPLE ASINs simultaneously, and surfaces extra metrics not in native Seller Central like click-through rate and impression share vs. search volume.
- Historical Cerebro "monthly comparison" strategy: compare a competitor's keyword ranks month-over-month (e.g., June vs. July) to pinpoint exactly which keywords jumped in rank right before a sales spike, reverse-engineers what drove a competitor's growth or decline.

Source: https://www.helium10.com/podcast/amazon-spring-deal-days-new-search-query-performance-tool-weekly-buzz-3-19-25/

---

## Amazon Conversion Rate Strategies (2025-02-18)

Also tagged: Brand Building & Content, Listings & SEO

- SERP layout varies by category, "5-by" grid categories (most standard search results) reward strong main-image branding since you compete against 4 neighbors visually; "1-by" categories (e.g., electronics) are stacked vertically, making the single hero image even more make-or-break since there's no side-by-side visual competition to exploit with layout tricks.
- In "Wild West" categories (supplements, craft kits, hardware/tool kits), most competitors use RENDERED mockup packaging (not actual photographed product) with bold on-image callouts (flavor, piece-count, "sugar-free," "made in USA") stacked directly on the main image, products without this get lost in the visual noise even if genuinely differentiated.
- "Dead pixel real estate": empty background space around a product photo (jars, boxes) should be used for a key value-prop callout (piece count, key benefit) rather than left blank.
- Apparel, footwear, media/books are explicit exceptions to the "load up the main image with callouts" rule, these categories penalize post-edit callouts visually and reward clean, realistic model/product shots.
- PickFu click-testing case study: an identical-shape hairbrush sold as "2-for-$5.99" in bright colors got FEWER clicks than the same brush sold as "1-for-$9.99" in basic black, testers said bright/multi-pack packaging "looked cheaper/for kids" despite being the better per-unit deal, illustrating that professional/simple color choices can outperform cheaper bright options even at a price disadvantage.
- Named diagnostic concept: distinguish "want" items (aesthetic/luxury) from "need" items in your image stack, even a want-category product converts better when the imagery frames a relatable PAIN POINT it solves (e.g., "tired of a screwdriver hurting your wrist during assembly?") rather than just showing the product in isolation.
- Practical AI use: prompt a research-capable AI (the guest recommends Perplexity for its live-source grounding, over plain ChatGPT) with "who is the customer avatar for [product]?" to surface a data-backed demographic/pain-point profile, then audit whether your existing image stack actually speaks to those identified pain points.
- CTR math reinforcement: at constant conversion rate, CTR improvements alone compound sales linearly (100,000 impressions at 0.4% CTR/10% CVR = 4 sales; the same impressions at a higher CTR of ~0.6% = 6 sales, a 50% lift), but emphasizes CTR alone doesn't make sales; conversion on the product detail page (clear info, addressing the "how many/how much" questions, avoiding illustrations over real photos) is what actually closes the sale once the click happens.
- Practical Canva technique described: build custom mockup packaging call-outs (text overlays, subtle "wrinkle" texture frames layered over renders) to make rendered packaging graphics look more authentic and add missing value-prop text (e.g., piece count, material type) directly onto a hero image.

Source: https://www.helium10.com/podcast/amazon-conversion-rate-strategies/

---

## Helium 10 Buzz 2/13/25: Amazon Big Spring Sale 2025 (2025-02-13)

Also tagged: TikTok Shop & Multichannel, Pricing & Promotions

- Amazon's 2nd annual "Big Spring Sale" runs March 25-31, 2025; deals must be submitted by March 17, Prime Exclusive Discounts open until the event's last day.
- TikTok Shop expanding into Mexico this week (restricted categories: jewelry, healthcare, maternity/baby products).
- Amazon testing a feature that shows off-platform brand products in search results with a "leaving Amazon" click-through to the brand's own website, a notable reversal of Amazon's usual anti-external-traffic stance (currently mobile-app beta only).
- New "order handling capacity" setting for FBM sellers lets you cap daily order volume so a viral spike doesn't blow your late-shipment metrics.
- Framework: Amazon Recommended Rank, Helium 10's Cerebro exposes Amazon's own relevancy score (1-999) per keyword; sort ascending and check your top 20-30 keywords to verify Amazon "understands" what your product is (crucial for new listings with low/no PPC impressions).

Source: https://www.helium10.com/podcast/weekly-buzz-2-13-25/

---

## Strategies For Launching A Brand In 2025 (2025-02-08)

Also tagged: Product Launch & Ranking, Brand Building & Content

- Amazon Marketing Cloud (AMC) now supports lookalike audiences for Sponsored Products (not just DSP), build a lookalike of top-spending customers and increase bids specifically for that audience segment.
- New B2B audience bidding: increase bids specifically for Amazon Business customers if you sell bulk/commercial products (e.g., contractor supplies).
- AMC data window extended from 18 months to 5 years; long-term sales reporting now shows ROAS beyond the standard 7/14-day attribution window.
- Amazon is opening its ad tech to other retailers (e.g., running Amazon-console ads on iHerb.com), an emerging channel for brands already fluent in Amazon Ads.
- Pulling back PPC bids and letting organic take more of the sales load lowered one brand's TACoS from 23% (2023) to 18% (2024) on $30-38M revenue, test bid reduction rather than assuming more spend = more profit.
- Recommend TikTok Shop over Walmart as the "obvious second channel" in 2025, Walmart typically adds only 5-20% of Amazon revenue, TikTok has viral upside.
- Build off-Amazon brand equity (influencers, branded search) before launching on Amazon, one case built 6-figure pre-order sales via influencers before ever going on Amazon, arriving with existing branded search demand ("pushing downhill, not uphill").
- Framework mentioned: Creator Connections (Amazon's built-in influencer program, 20% commission, "no risk to test").

Source: https://www.helium10.com/podcast/strategies-for-launching-a-brand-in-2025/

---

## How To Track Amazon Share Of Voice (2025-02-04)

Also tagged: Listings & SEO

- Day-parting myth: click time ≠ purchase time (Amazon has a 14-day attribution window), don't cut spend during hours with "high clicks, no visible sales" without checking Amazon Marketing Stream data on delayed conversions first.
- Multi-touch conversion data (AMC): conversion rate jumps from <1% (Sponsored Product only) to 0.39% (SP+SB) to 3.27% (SP+SB+SD) when a customer sees multiple ad types before buying, argues for running all ad types together, not just Sponsored Products.
- Sponsored Brand/Video ROAS often performs within ~$1 of Sponsored Product ROAS when bid-managed correctly (data from $60M+ agency spend), don't assume video/brand ads are inherently less profitable.
- Typical ad-type sales split: Sponsored Products 70-80%, Sponsored Brands 15-20%, SB Video 5-10%, Sponsored Display 0-5%.
- Layer seasonal creative into Sponsored Brand custom images (e.g., beach background in summer, snow in winter) to lift CTR.
- Framework: Share of Voice (Helium 10 Ads), measures brand's total "shelf" ownership (organic + all paid placements) per keyword vs. competitors, distinct from simple keyword rank; recommended to track 5-15 of your most important keywords.
- Fixed bids are preferred over "up-and-down" or "down-only" dynamic bids when using automation software, since they give predictable auction behavior for rules-based tools to optimize against.
- Campaign-level budgets (not shared/ASIN-level) give the most granular profitability control.

Source: https://www.helium10.com/podcast/how-to-track-amazon-share-of-voice/

---

## Top 10 Completely Unique Amazon Strategies (2025-01-25)

Also tagged: Inventory & Logistics, Listings & SEO

- Historical Cerebro (keyword rank going back in time) lets you find keywords that drove sales to a seasonal or now-out-of-stock product during its peak/in-stock period, regular tools show "0 keywords" for out-of-stock or off-season ASINs.
- Compare month-over-month keyword rank shifts (Cerebro's "monthly comparison") against a competitor's BSR history to pinpoint exactly which keywords caused a sales spike or drop, actionable for reverse-engineering competitor wins/losses.
- Framework: Amazon Recommended Rank, Amazon's own relevancy score per keyword (translated 1-900+); sort a product's top 20 keywords to catch relevancy/indexing confusion before it tanks PPC impressions (real example: a coffee-themed sock listing was scored relevant only to "coffee" keywords, not "socks").
- Sales estimates at the child-variation level (not just parent-level aggregate), see exactly which color/size variation is driving units, something most tools can't show.
- Cerebro checks all ~306 organic + ~110 sponsored positions across all 7 search pages (most tools only check page 1-2), so keywords that "search-shuffle" off page 1 briefly aren't missed.
- Index Checker (originally "5K Checker") distinguishes indexed (searchable) vs. ranked (visible in results), critical before running PPC on a keyword: if not indexed, no bid amount will generate impressions; can isolate which single word in a phrase is blocking indexing.
- Keyword-level sales estimates (not just search volume) reveal that two keywords with identical search volume can have very different actual sales, prioritize by keyword sales, not raw volume.
- Keyword Tracker "Boost" checks rank 24x/day across rotating browser/location scenarios to catch "search shuffle" variance invisible to once-daily trackers.
- Framework: reducing product dimensions by even half an inch to drop a size tier saved one seller $3.75/unit → $5,600/year on a low-volume (5 units/day) product, check Helium 10's "size tier optimization" alerts.

Source: https://www.helium10.com/podcast/top-10-completely-unique-amazon-strategies/

---

## 20 Top Amazon PPC Questions Answered (2025-01-21)

- Both Amazon's and Helium 10's "suggested bid" figures are rough starting points only, better to launch a keyword at a bid, then use Keyword Tracker's "Boost" (checks rank 24x/day) to see actual placement within hours and adjust incrementally.
- Standard campaign structure per product/category: 4 campaign types, Auto, Branded, Category, and Competitor (ASIN) targeting; consolidate rather than running hundreds of fragmented campaigns.
- Segment by match type at the campaign level (not just ad group) if you want independent budget control per match type (phrase vs. exact vs. broad).
- Seasonal categories (perfume, chocolate, gift/décor) can see bids 10x higher in peak months (Nov-Dec) vs. off months, build a "micro-season calendar" mapping expected demand peaks and adjust budget/bids ahead of time.
- Optimize campaigns on your own cadence: daily if managing manually with no automation, weekly if using automated rules/AI bidding software.
- Don't pull PPC just because you rank #1 organically for a keyword, ad placements sit above organic and most shoppers click the first thing regardless of "Sponsored" label; you're ceding clicks to competitors below you if you stop advertising a top organic keyword you can afford.
- Use Helium 10's "Product Targeting" (frequently-bought-together data) in Black Box to find complementary ASINs, not just direct competitors, for Sponsored Display targeting.
- Search Query Performance: compare your own conversion rate to the "market conversion rate" for a keyword, if you're above market and under-indexed on impressions vs. search volume, increase bids; if below market, consider pulling back rather than fighting a losing battle.

Source: https://www.helium10.com/podcast/20-top-amazon-ppc-questions-answered/

---

## Helium 10 Buzz 1/10/25: Amazon Retail Ad Service (2025-01-10)

Also tagged: Platform Updates & News, Listings & SEO

- Amazon announced (at CES) it will let other retailers use Amazon's ad tech to run sponsored ads on their own websites, you don't need to sell on Amazon to use this ad tooling.
- New title-policy clarifications: a word may appear up to 2x in a title without violating the "no duplicate words" rule (not "2 or more" as some initially read); plurals count as duplicates of singular forms (e.g., "pan"/"pans"); brand-name instances of a word don't count toward the duplicate limit; allowed punctuation = hyphen, colon, brackets (not tilde, angle brackets, semicolon).
- TikTok stat: 70% of users discover new brands/products on TikTok; 83% say it influences purchase decisions; ~3 in 4 users likely to buy something while using the app, argues strongly for TikTok Shop presence.
- New "Conversion Path Reporting" (beta, sponsored ads + DSP) shows the sequence of ad touchpoints in a customer's 30-day path to purchase, though it lacks per-touchpoint ACOS.
- TikTok Shop launching in Mexico Feb 2025; local Mexican business entity may allow foreign sellers to register (unlike the stricter US TikTok Shop entity/SSN requirement); first 90 days zero commission.
- Magnet/Cerebro added built-in keyword translation (e.g., English↔Spanish↔Chinese↔Japanese) for researching foreign marketplaces without copy-pasting into Google Translate.
- Framework: Amazon Recommended Rank, use to sanity-check whether Amazon "understands" your product, especially before/during a launch, by sorting the top 20-30 keywords for relevancy confusion.

Source: https://www.helium10.com/podcast/weekly-buzz-1-10-25/

---

## Top 20 Amazon Seller Strategies Of The Year (2025-01-04)

Also tagged: Sourcing, Manufacturing & Tariffs, Business Finance, Scaling & Exit

- Alibaba sourcing checklist: prioritize "Verified" (3rd-party-audited claims), "Trade Assurance" (payment protection), and management certifications BSCI (social compliance/factory conditions) and ISO (quality standard); factory name prefix often indicates the specialized manufacturing region.
- Measure PPC's "halo impact" beyond direct ACOS, track whether aggressive ad spend around key tentpole events (Prime Day, BFCM, category-specific peak season) improved organic keyword rank and total sales, not just ad-attributed sales.
- Narrow focus to "A" products for outsized ad spend, content investment (title/bullets/A+), and reporting automation rather than spreading resources evenly across a large catalog.
- Weekly Cerebro export + simple page-bucket classification (page 1/2/3/4, organic+paid) tracked over time in a pivot table gives a DIY visibility dashboard for catalog-wide rank trends.
- Japan Amazon: PPC costs are dramatically cheaper (ACOS ~8-9%, TACoS ~3-4%) than the US, and no consumption tax below ~¥10M (~$60-70K) in sales, attractive margin profile for expansion, though absolute volume is lower.
- Framework: Index Image, the 2nd product image should be an odd-numbered (3, 5, 7, 9), numbered list of top benefits (not a generic infographic), numbering helps shoppers process and retain the value props faster.
- Patent-expiry product research: once a utility patent (20 yr) or design patent (15 yr) expires, the product idea is fair game, many patented ideas were never commercialized and can be mined from patent archives.
- Sourcing US manufacturers: skip Thomasnet-style directories (often high MOQ, inflexible); instead Google-search deep into pages 5-8+ (using a VPN if abroad) to find smaller/older manufacturers not optimized for SEO, then call them directly rather than emailing.
- Target Plus marketplace can be a strong secondary channel, some sellers have used strong Target.com sales performance to earn physical in-store shelf placement, which can outsell a mid-tier Amazon listing.
- Getting indexed on Google matters even for Amazon-only sellers: helps attribution tracking for two-step URL traffic and surfaces your product in Google Image search.
- Use ChatGPT on competitor 5-star reviews to extract the actual customer-perceived benefits (not just features) to use in your own image/bullet copy.
- HTS code accuracy: ~70% of sellers reportedly use an incorrect tariff/HTS code (often set by the Chinese supplier by default), overpaying import duties, one example dropped from 17% to 0% tariff on a correctly classified Castile soap; average identified savings per corrected order was ~$7,800.

Source: https://www.helium10.com/podcast/top-20-amazon-seller-strategies-of-the-year/

---


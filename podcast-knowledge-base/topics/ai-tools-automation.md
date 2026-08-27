# AI Tools & Automation

Tips, tactics, and frameworks tagged AI Tools & Automation from the Helium 10 Serious Sellers Podcast knowledge base. 50 episodes.

Back to the [knowledge base index](../README.md).

---

## Million $ Amazon Business Without Selling In The US? (2026-07-13)

Also tagged: Inventory & Logistics, PPC & Advertising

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

## This PPC Launch Strategy Blew My Mind (2026-06-15)

Also tagged: Product Launch & Ranking, PPC & Advertising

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

## From $100K To $7M On Amazon (2026-05-25)

Also tagged: Platform Updates & News, Listings & SEO

- Grew a legacy home-decor brand's Amazon Vendor/Seller sales from ~$100K to ~$7M/year by systematically running Cerebro/Magnet keyword research across every one of ~4,000 unlaunched-on-Amazon ASINs, none of the unoptimized launches performed well; optimized launches saw "organics bounce" and an "explosion of traffic" attributed almost entirely to keyword-driven optimization.
- Brand Store as an SEO channel: treated the Amazon Brand Store page like a content/blog site (comparison guides, "top 10" style content, embedded manufacturer how-it's-made video) and got Brand Store pages ranking in Google search, generated roughly $1M in sales attributable to that Brand Store traffic in a single year, illustrating Amazon Brand Stores can carry Google SEO authority separate from Amazon's own search.
- Amazon Choice badges and keyword-level sales data (via Keyword Tracker) were used both to prioritize investment in specific keywords and as tangible proof points in internal reporting/leadership presentations.
- SEO/PPC symbiosis framework: PPC before optimization tends to show organic decline alongside PPC performing fine; once listing SEO/relevance is fixed, PPC and organic reinforce each other, treat SEO and PPC as inseparable, not sequential.
- Rufus/A9 relationship claim (per a patent + the guest's own research): Rufus is believed to construct search-query plans and pull results largely from the same underlying Search API/A9 algorithm rather than being a fully separate personalized system, meaning listing optimization for traditional search and Rufus optimization substantially overlap, and relevancy-signal actions (e.g., driving a small amount of purchase traffic on a keyword) can shift both Rufus answers and organic/PPC visibility within about an hour.
- Practical AI workflow for Rufus/A9 optimization: write listing copy around "feature → benefit" use-case framing (e.g., "long mirror" feature → "see yourself fully" or "small mirror" → "check makeup on the go" benefit) rather than raw keyword stuffing; use ChatGPT-5-thinking or Claude-Opus-with-extended-thinking to organize a Helium 10 keyword export by customer intent type, feeding in product details first so keyword matching stays grounded in what's actually true about the product.
- Practical Rufus pricing-transparency implication: because Rufus can now reference historical pricing (including outside the standard 30/90-day windows), Amazon sellers should treat pricing strategy as an ethics/trust issue, customers (via Rufus) can surface "was this ever actually cheaper" history, so avoid opportunistic price gouging around discount events.

Source: https://www.helium10.com/podcast/749-from-100k-to-7m-on-amazon/

---

## 3 Sellers Share What's Working Now on Amazon, Walmart, and TikTok Shop (2026-05-12)

Also tagged: Product Launch & Ranking, PPC & Advertising

- Toy brand (Quiggly, $850K first full year): found its hero product (a functional toddler "spray mop" toy) by Cerebro-searching a subscription-box competitor's brand name ("Lovevery") to surface long-tail demand for standalone à-la-carte versions of subscription-only products the competitor doesn't sell individually, 80% of brand revenue comes from that one SKU. Lesson: product-market fit from one validated SKU beats a wide catalog of "dart throws."
- Supplement brand strategy: niche down hard and use the "solve the next problem" chain (Hormozi-style), e.g., an immune-support customer's real root issue may be sleep, whose root issue may be anxiety, so build a connected product line addressing the causal chain of problems, not just the surface symptom.
- AEO/GEO tactics for AI-answer visibility: adding a schema markup to the Shopify site produced an overnight jump in LLM-recommendation visibility (an llms.txt file alone had done little); regular topical blog posts answering the target question in the first ~60 words, plus monthly press releases and helpful (non-salesy) Reddit participation, compound into AI-engine citations over weeks; measured 2x+ AI/LLM-attributed traffic to their Shopify site, 66% higher conversion rate, and higher AOV from that traffic vs. traditional organic search traffic.
- 1P vs 3P Vendor Central insight: winning "content contributions" (who controls the listing content) has gotten harder for newly-launched-as-1P brands because established third-party sellers who've been on the ASIN longer tend to win the contribution battle.
- Enterprise/Vendor Central advertising stack mentioned: Pacvue, Amazon Performance Plus and Brand Plus (AI-driven automatic targeting) delivered strong ROAS versus manual campaign management; also testing Sponsored Brands share-of-voice campaigns.
- Using Claude/AI prompts to build better customer personas from actual online buyer demographic data (vs. relying on in-person trade-show attendee demographics, which skew differently from the online buyer).

Source: https://www.helium10.com/podcast/747-3-sellers-share-whats-working-now-on-amazon-walmart-and-tiktok-shop/

---

## TikTok Live, Shopify, & Reddit Playbook for Amazon Brands (2026-05-04)

Also tagged: TikTok Shop & Multichannel, Brand Building & Content

- Entering a category dominated by billion-dollar brands (men's underwear vs. Hanes/Calvin Klein): win by identifying a specific underserved customer segment (an "ABCD pouch classification" sizing gap) via Amazon review-mining rather than competing on the head keyword; even the #1 seller for "men's underwear" only converts ~5-6%, so extreme competition on head terms may not be worth chasing.
- 40% returning-customer rate was a major compounding growth driver; a distinctive, memorable brand name/logo (searched by logo nickname like "RM underwear") drove branded search even before formal brand recognition existed.
- TikTok Live became a genuine cash-flow rescue tool during a Q4 cash crunch (Amazon reserve holdbacks): started livestreaming out of desperation with just an iPhone + ring lights; within a Black Friday week it produced enough revenue to "save the business," then created a durable halo effect lifting Amazon branded search. Content mix evolved to roughly 1/3 live, 1/3 product-card, 1/3 branded posts over time.
- Live-selling tactical tips: engagement signals (comments, shares, purchases, watch duration) drive the algorithm, trolls/controversy in comments can actually help by boosting comment volume; keep visual novelty in the background (a "boring" $10K studio setup underperforms a "dirty garage" stream that's more engaging); a simple iPhone + ring light + USB mic is sufficient gear.
- Built an affiliate "mercenaries and missionaries" program with 2,000+ affiliates; moves creators off TikTok DMs (a "black hole") into WhatsApp groups to build durable relationships, mindset coaching, and proven-hook sharing, loyal brand evangelists outperform one-off influencer posts.
- Deliberately built a broad (not brand-only) subreddit reviewing the whole men's underwear category, including inviting competitor founders as moderators, counterintuitively this builds long-term credibility, high-intent traffic, and (as a stated bet) improves the brand's odds of being cited by LLMs/AI recommendation engines, since Reddit content is heavily ingested by AI training/citation pipelines.
- Uses weekly limited-quantity full-price product "drops" (FOMO-driven, no discounting) for margin protection and repeat engagement, largely on Shopify and TikTok.

Source: https://www.helium10.com/podcast/746-tiktok-live-shopify-reddit-playbook-for-amazon-brands/

---

## An 8-Figure Amazon Seller From China Tells All (2026-04-07)

Also tagged: Sourcing, Manufacturing & Tariffs, PPC & Advertising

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

## From Face Masks To 7-Figure Fashion Brand Success (2026-03-24)

Also tagged: Product Launch & Ranking, Inventory & Logistics

- Volume-based launch strategy: launched ~30 clothing products simultaneously knowing only ~20% (80/20 rule) would succeed, rather than launching 3-4 products and giving up when none hit, explicitly cited as why many new sellers quit too early.
- Bootstrapped low-budget product validation: spent only ~$50 per launch on PPC to get statistically useful ranking/demand signal rather than the thousands some competitors spend, proving small budgets can still validate winners.
- For multi-variation product lines (clothing/color/size), use X-Ray/child-ASIN-level data to identify which specific color/size variant is actually the top seller before ordering inventory, avoids evenly-split factory orders (e.g., 100/100/100/100/100) when real demand is skewed (e.g., 300/100/20/30).
- Seasonal-product cash-flow management: because sales are highly seasonal (spikes at Valentine's/Halloween, tanks after), buy inventory once a year and only need financing for ~3 months around each seasonal event rather than carrying revolving short-term debt year-round.
- Used PickFu (Helium 10 Audience) for main-image and full-image-set testing pre-launch (choosing among options, testing product-set variations) filtered to female Amazon shoppers, plus for early product-concept validation (testing which of several product ideas people would buy).
- AI image workflow: photograph the product once yourself for a clean input photo, then use an AI image tool (Nano Banana) to generate variant angles/poses/lighting for a fraction of the cost/time of new photo shoots, used to rescue underperforming listings by testing new main images, sometimes turning around a "dying" product.
- PPC automation rule example: auto-negate any keyword after ~7 clicks with zero sales, run via Helium 10 Ads bid rules to manage 100+ SKUs without manually reviewing every campaign daily.
- Framework/named line: "Amazon is the game, Helium 10 is the guide", used as the seller's own pitch for why even successful non-Helium-10 sellers benefit from adopting tooling.

Source: https://www.helium10.com/podcast/740-from-face-masks-to-7-figure-fashion-brand-success/

---

## How to Get Your Amazon Product Recommended By AI (2026-01-12)

Also tagged: Platform Updates & News, Listings & SEO

- Named framework: GEO (Generative Engine Optimization) / AEO (Answer Engine Optimization), treated as the new front-page discovery layer across Google AI Overviews, ChatGPT/Gemini, and Amazon's own Rufus.
- Core GEO playbook: (1) secure/build a domain-owned brand website before even finalizing a brand name if possible; (2) publish AI-crawlable assets on that domain, spec-sheet PDFs, schema markup, and an llms.txt file (schema markup specifically produced a fast visibility jump on generative engines; llms.txt alone showed limited effect); (3) earn off-site mentions where AI systems pull "real-world" trust signals, Reddit, Wikipedia (paid services exist to help get a listing), and press releases (found press releases currently the easiest/most effective route into Google AI Overview visibility).
- Rationale: getting cited in AI answers can create direct-brand-name search demand on Amazon that doesn't require paid ads, since AI-recommended products still tend to get looked up and purchased on Amazon.
- Amazon-specific AI-readiness basics: mine "what does Rufus ask about competitor products" (competitor PDP Rufus Q&A) to identify content gaps in your own listing; be aware Amazon actively blocks generative-engine scraping of amazon.com pages themselves, so on-site GEO efforts should focus on your own domain and off-Amazon mentions rather than trying to get the ASIN page itself indexed by LLMs.
- Practical differentiation tactic for saturated niches: launched new products (card/board games) purely via PPC with zero giveaways/review-manipulation tactics and sold ~3,000 units in the first weeks of a late launch, direct evidence that "PPC-only, no giveaways" ranking is still viable in 2026 if execution/strategy is sound.
- Advanced competitive-research tip: search the Facebook Ad Library for the keyword "Amazon" and filter to ads that have been running 30+ days (a proxy for profitability) to find Amazon sellers (especially supplement brands) running outside Meta traffic to advertorial-style landing pages that redirect to their Amazon PDP, some pages deceptively mimic Amazon branding/URLs (a gray-hat tactic flagged as ethically questionable but revealing of what's working).
- Image-metadata SEO: embeds target keywords into image file metadata (via Photoshop) across all listing images and A+ content modules, found via a past client project that Google Image search specifically picked up and ranked an image because a competitor had embedded the target keyword in that image's metadata/main-banner text; low-effort, no confirmed downside.
- AI image-generation workflow: generate large batches (~40) of listing-image variations using AI Studio (no watermark) then GenSpark, enabling continuous cheap A/B image testing (including seasonal/holiday background variants) without a photo team.
- Rufus vs. other Amazon crawlers may parse different signals: the guest's recent testing suggested Rufus does not read on-image text the same way Cosmo and A9 reportedly do, worth testing keyword placement across all image/A+ assets rather than assuming uniform crawl behavior across Amazon's different AI systems.
- Strategic guidance: avoid overextending into every new channel simultaneously (stayed Amazon-focused rather than rushing multi-marketplace) but did pursue a physical retail (Target) buyer relationship in 2026 specifically because in-store review-count/brand-credibility gaps versus a competitor (12-15K reviews vs. their own) were limiting Q4 unit volume (70K units for the competitor vs. 15K for them).

Source: https://www.helium10.com/podcast/how-to-get-your-amazon-product-recommended-by-ai/

---

## New Creative AI Tools For Amazon PPC (2025-12-09)

Also tagged: PPC & Advertising

- Amazon launched "Creative Agent" (announced at Unboxed 2025), a free, conversational agentic AI tool that only needs your ASIN plus a plain-language goal/vibe (no technical prompting skill needed); it pulls product detail page data automatically and produces polished videos, lifestyle images, and ad creative concepts for Sponsored Products, Sponsored Brands, and Sponsored Display. Available to all US advertisers regardless of size or agency access.
- Best-practice prompting approach for Creative Agent: start with your marketing intent/positioning ("target Gothic-decor shoppers under 30, help them picture this on their shelf") rather than technical creative specs, the agent asks clarifying questions and adapts to how detailed or simple your inputs are.
- Evolution path worth knowing: Image Generator (one-click product-in-context shots) → Video Generator (simple product videos) → Creative Studio (a hub combining generation + editing + animation) → Creative Agent (full conversational agent), each newer tool gives more creative control, so brands with specific brand-direction requirements should use Creative Agent rather than the older one-click tools.
- New ad placement: Sponsored Products Video is rolling out, distinct from Sponsored Brands Video, it segments the video into selectable tiles (e.g., a protein product could show a "workout benefits" tile vs. "nutrition" tile) letting shoppers pick which portion to watch; expected to increase available video ad inventory and potentially lower CPCs since Sponsored Brands Video inventory has been supply-constrained.
- Actionable takeaway: use these free AI creative tools now to refresh existing high-performing sponsored brand/display campaigns with seasonal (e.g., holiday) creative variants rather than reusing static assets year-round, a low-cost way to test new creative without hiring a studio.

Source: https://www.helium10.com/podcast/724-new-creative-ai-tools-for-amazon-ppc/

---

## Kevin King's Latest AI & Email Marketing Strategies (2025-11-22)

Also tagged: Business Finance, Scaling & Exit

- Named/quantified tactic: proper "Tier 1" press releases ($700-1,000 each, picked up by outlets like the New York Times/Forbes) can get a product ranking in LLM answers (ChatGPT, Google AI Overviews) within hours to a couple of days, because AI models weight high-trust news sources heavily and favor recency, recommends alternating a Tier 1 release with cheaper Tier 2 releases on an ongoing cadence to keep content "fresh" for AI engines, since a single old press release fades in AI relevance over time. Real example: a Vine/Market Masters attendee's niche product ranked #1 across nearly all LLMs within hours of a press release plus ~3 million backlinks pointed at it.
- Framing: AI/answer-engine optimization (AEO/GEO) today is compared to "Amazon in 2013", an early-mover moat opportunity, since search volume is small now but compounding, and sellers who build presence now will "ride the wave" as AI shopping search grows; contrasted with PPC as "day trading" (immediate but not compounding) vs. AEO as a long-term investment.
- Email marketing framed as the most underused growth channel: claims his own newsletter personally nets him $700K+/year in profit; recommends any Amazon seller doing $2M/year on Amazon should be capable of doing comparable revenue via owned email, using triggered/timed sends (e.g., an email within 15-30 minutes of a known behavior signal) and AI-personalized (not mass-blast) messaging, warning that most sellers either don't build a list or are afraid to email it beyond occasional sale blasts.
- Simple recommendation for solo sellers not ready for a full newsletter: a basic automated 5-email sequence to sell and educate is enough to start capturing owned-audience value, doesn't require newsletter-level commitment.
- Brand mentions across social platforms (LinkedIn, etc.) are becoming the new "backlinks" for AI-engine trust signals, traditional SEO backlinks still matter but are declining in relative importance versus brand-mention frequency for AI visibility.

Source: https://www.helium10.com/podcast/kevin-kings-latest-ai-email-marketing-strategies/

---

## The AI Playbook for Amazon Sellers (2025-11-15)

Also tagged: Listings & SEO

- Framing shift: AI has collapsed the team/budget needed to run a 7-8 figure Amazon brand from a full VA team down to 2-3 people, by outsourcing image/creative generation, listing copywriting, keyword translation for international expansion, and initial product/market research (all previously requiring a paid team) to AI tools for a few hundred dollars.
- Concrete Scale Stories case: found a new product ("Healing Forks," sound/frequency wellness tool) and built a full go-to-market plan (audience, positioning, differentiation) in one day using ChatGPT + Helium 10 Cerebro keyword data, versus what would traditionally take a couple of weeks.
- AI listing-writing method: feed ChatGPT your Cerebro keyword list plus explicit brand-story context (e.g., "we donate a % of profit to charity") and instruct it to act as a category expert, generic prompts without brand context produce generic listings; specificity in the prompt is what prevents a bland output.
- Rufus/intent-based SEO tactic: rewrite listing copy so it still reads naturally as an answer to a spoken question if you removed the raw keywords (e.g., "winter coat with goose feathers that keeps you warm in the coldest winter" instead of just "winter coat, goose feather insulated"), test this by asking ChatGPT to rewrite your title/bullets in semantic/non-keyword-stuffed form and checking it's still clearly the right product category. Estimated 80-90% of Amazon purchases likely still originate from traditional search rather than Rufus, so don't abandon keyword-stuffed optimization entirely, layer intent-based phrasing on top of keyword coverage rather than replacing it.
- Underused Rufus tactic: ask Rufus direct competitive-analysis questions about your product vs. competitors ("why do you recommend X over Y") to learn why Amazon's AI favors competitor listings, then adjust copy to close that gap; also ask Rufus review-sentiment questions as a free alternative to older review-analysis tools.
- Wishlist feature (not yet built): an AI recommendation engine that would suggest real-time bid changes based on market signals (e.g., "increase this keyword bid because a competitor just went out of stock"), currently sellers must notice and react to such signals manually.
- Practical channel-expansion tip: use Helium 10 to bulk-convert existing Amazon listings to TikTok Shop (AI-optimized rewrite, not a straight copy since TikTok doesn't support Amazon-style bullet points) and link TikTok orders to Amazon FBA inventory via Multi-Channel Fulfillment (MCF) with a settable safety-stock buffer, lets a seller test TikTok Shop without holding separate inventory or a warehouse, capturing a "halo effect" back to the Amazon listing.

Source: https://www.helium10.com/podcast/the-ai-playbook-for-amazon-sellers/

---

## AI-Generated Amazon Product Videos (2025-11-08)

Also tagged: Brand Building & Content, PPC & Advertising

- Positions AI video generation as a "studio," not a UGC-influencer replacement, best used to turn existing static lifestyle photography into cinematic 10-15 second motion clips, not to fake human testimonials.
- Practical prompt-writing rule: replace vague terms ("cinematic look," "camera moves") with specific framing language (wide establishing shot, medium close-up, slow dolly in) and precise motion beats (e.g., "cyclist pedals three times, brakes, stops at crosswalk" instead of "cyclist moves quickly"), modeled on OpenAI's own Sora prompting guide.
- Iteration is essential, first-generation video output is rarely usable; budgeting an hour of repeated generation attempts on one product image can yield 50+ short clips to cut together in editing software.
- Free option inside Amazon: Campaign Manager → Creative Studio → generate images/video directly from product photos for Sponsored Brand/Display ad use, though you cannot yet fully custom-prompt within Amazon's own generator.
- Google Gemini "Create videos with Veo" workflow: generate a still image, use prompts like "make the bottle blue" to alter color/attributes without changing anything else, then start a NEW chat to convert that still into video (can't go image→video in the same chat).
- Recommended tools ranked: Sora 2 (currently invite-only, apply via sora.com) and Google VO3/Veo for best quality; Runway good but needs much shorter prompts; Kling decent; Grok "not there yet."
- Best current use case identified: Sponsored Brand video ads, since full product-video-length generation (2+ minutes) is technically possible via Google's "Flow" storyboard tool but takes far longer than traditional filming.

Source: https://www.helium10.com/podcast/ai-generated-amazon-product-videos/

---

## Amazon Rufus Has 250 Million Users? New KDP Translation (2025-11-07)

Also tagged: Platform Updates & News

- Amazon Q3 2025 earnings: total sales up 13% YoY to $180B ($106B North America, $40B international, $33B AWS); Amazon also claimed Rufus has 250 million customers and that Rufus users are 60% more likely to complete a purchase, figures treated with some skepticism on the podcast (unclear methodology) but still read as directional confirmation that Rufus usage/impact is real and concentrated on product detail pages (for review summarization, price history, feature Q&A) rather than search.
- Amazon is suing Perplexity over its agentic "Comet" browser's ability to autonomously shop/checkout on Amazon.com, citing degraded shopping experience, widely read as Amazon protecting its advertising revenue model from agentic browsers that could bypass sponsored placements/ad clicks entirely; signals a broader coming conflict between AI browser agents and retail ad-funded business models worth watching.
- Amazon Kindle Translate: new AI-powered translation tool for KDP authors (initially English<->Spanish, English<->German), notable stat: less than 5% of KDP titles are currently available in more than one language, so translating an existing book is a low-effort way to multiply addressable audience size.
- New Sponsored Brands metric: "Brand Store page views" now tracked directly in ad reporting, letting brand-awareness-focused advertisers (not just conversion-focused ones) measure how many ad clicks are driving store visits.
- Helium 10 TikTok Product Finder (now Platinum+, not just Diamond) lets you filter TikTok Shop USA products by category/keyword/date-listed/price/units-sold/video-count to spot opportunity signals, e.g., high units sold with very few videos (an underexploited winning product) or many videos with low sales (saturated/low-interest); also surfaces which influencers promoted a given product and their individual sales attribution, letting sellers directly identify and recruit proven-performing creators in their exact niche.
- Helium 10 Audience (an in-house PickFu-style split-testing tool) lets sellers poll 50-100 real Amazon Prime shoppers on main image variants, pricing, titles, or brand names before launch; a real example took conversion rate from 11% to 18% by switching to the crowd-preferred main image (which won 72% of votes), testing pre-launch avoids leaving thousands of dollars on the table from an underperforming default image.
- TikTok Hot Videos tool: surfaces top-performing TikTok Shop videos by category/timeframe with sales attribution (e.g., one video generated ~40,000 units / ~$484K in GMV in 14 days), sellers can pull the transcript/hook style of a proven viral video in their niche and adapt the format/hook for their own similar product.
- New Helium 10 Profit & Loss (P&L) dashboard upgrade (rolling out from Elite to Diamond/Platinum): graphable custom metrics (e.g., Amazon fees vs. ad spend, TACoS vs. ROI), multi-marketplace/multi-brand/multi-currency filtering and aggregation, and period-over-period comparison (day/week/quarter/year), positioned as replacing the need for separate third-party P&L subscription tools.

Source: https://www.helium10.com/podcast/weekly-buzz-11-7-25/

---

## Amazon Marketing Cloud Made Easy! (2025-10-25)

Also tagged: PPC & Advertising

- Core AMC audience mechanic: AMC lets you layer an audience filter on top of keyword targeting (e.g., only bid aggressively on "dog food" for shoppers who've already added your product to cart, or already purchased it), this raises conversion rate on that segment, which lowers effective ACOS even though CPC may rise, because fewer wasted clicks are counted against fewer completed sales.
- Concrete before/after example: applying an AMC audience to a campaign took conversion rate from 7% to 13% and ROAS from 1.0 to 2.42, CPC actually increased (to $10.54) but was justified by the conversion lift.
- Three pre-built, zero-setup AMC audiences now live directly in Ad Console under Campaign > "Bid Adjustments" (renamed from "Placements"): shoppers highly likely to purchase based on recent shopping activity, shoppers who clicked/added-to-cart but didn't purchase, and past purchasers of your brand (useful for upsell/cross-sell). Custom audiences (via SQL query editor, or copy-pasted templates) take about 2-3 days to populate after creation before appearing in the campaign dropdown.
- Critical scaling caution repeated multiple times: don't apply AMC audiences to every campaign, audience pools need roughly 2,000+ people minimum to run, and applying niche audiences broadly shrinks your total addressable buyer pool, which can tank total sales and hurt organic/BSR rank (a small conversion-rate win on a tiny volume isn't a strong enough signal to move organic rank). Best practice: duplicate high-traffic campaigns into a separate "AMC" labeled campaign with the audience applied, while leaving the original broad campaign untouched, so performance is comparably trackable and total sales aren't put at risk.
- Analytics side of AMC (distinct from audiences) includes "path to conversion," "time to conversion," and "overlap by campaign group" reports, useful for proving ROI of upper-funnel ad types (Sponsored Brands, DSP, streaming TV) to leadership, since customers exposed to multiple ad types convert 2-3x higher than single-touchpoint customers, and this is invisible in default per-campaign reporting.
- Amazon has partnered with Nielsen to pull in ~65,000 retail stores and hundreds of millions of households' offline purchase data into AMC, relevant for brands also selling in physical retail (Walmart, grocery) wanting to measure ad-driven offline sales lift, not just Amazon.com attribution.
- Unboxed 2025 announcement: AMC audience/analytics capability, previously requiring DSP spend or special access request, is now available to every Sponsored Ads advertiser directly in Ad Console (Measurement & Reporting > Amazon Marketing Cloud) with no SQL knowledge required, described by Amazon's AMC product director as the most significant recent update to Amazon advertising infrastructure.

Source: https://www.helium10.com/podcast/amazon-marketing-cloud-made-easy/

---

## Weekly Buzz 10/23/25: ChatGPT New Browser Can Shop Amazon? (2025-10-23)

Also tagged: Platform Updates & News

- OpenAI launched the "ChatGPT Atlas" browser (Mac-only at launch), built around ChatGPT, that can take over browsing sessions to shop (demoed live buying a phone case), raises an open question of whether Amazon will allow this kind of AI-agent browsing/checkout on its site, given Amazon's existing crackdown on tools that scrape/aggregate its review data.
- A cited study found ChatGPT accounts for ~90% of all e-commerce traffic originating from LLMs (vs. Gemini, Perplexity, etc.), but that traffic is still ~200x smaller than Google organic search (only ~0.2% of total e-commerce traffic in the dataset studied), and affiliate links convert 86% better than ChatGPT referral traffic, meaning AI-chat referral traffic today converts poorly relative to established channels, though the trend is improving over time and worth monitoring rather than dismissing.
- The AWS outage in October 2025 reportedly caused Amazon delivery delays; sellers were advised to check whether their own sales/seller feedback took a hit during that window, since delivery-delay-caused negative feedback tied to FBA orders can be manually requested for removal now, and Amazon reportedly plans to eventually auto-remove such feedback.
- New Amazon Ads capability in beta: "Reserve Share of Voice" for Sponsored Brands lets you pay a fixed upfront price to guarantee top-of-search placement for your own branded keywords, removing competitor bidding risk on your brand name.
- New DSP/AMC "Geographic Optimization" feature: visualizes regional performance benchmarks and lets you set "smart location groups" that automatically adjust bids up in higher-propensity geographic regions.
- Helium 10's Black Box "Product Targeting" tab can pull the historical "Frequently Bought Together" / "Customers Also Bought" list for any ASIN (yours or a competitor's), useful for (1) spotting bundle or new-product-line ideas from what's actually purchased alongside a given product, and (2) finding underexploited product-targeting ASINs for Sponsored Display, since FBT relationships change over time and most sellers only ever target obvious close-substitute competitors rather than adjacent complementary products that share the exact same buyer.
- New Amazon Multi-Channel Fulfillment (MCF) performance dashboard tracks units/order, MCF fees, and on-time delivery rate with period-over-period comparison, relevant for sellers fulfilling TikTok Shop or other non-Amazon orders via FBA/MCF.

Source: https://www.helium10.com/podcast/weekly-buzz-10-23-25/

---

## Amazon's AMC Updates + AI Personas (2025-10-18)

Also tagged: Listings & SEO

- Named concept from an Amazon Customer Success Manager: the "operational trap", sellers get so consumed by day-to-day inventory/logistics/accounting firefighting that they never step back to analyze customer data, even though Seller Central gives every seller free access to four underused customer-insight sources from day one: the Demographics Dashboard, Repeat Purchase Behavior, Market Basket Analysis, and Order Reports (zip code-level).
- AI-persona-building method ("build your Josh/Sally"): feed an LLM your demographics, market basket, and order-location data plus review text, and prompt it to build a full psychographic profile, values, aspirations, daily routines, what car they drive, what keeps them up at night, then literally print a representative photo and put it on your office wall as a forcing function to write listing copy "to" that specific person rather than generically.
- Two concrete reusable AI prompts: (1) "Analyze up to 1,000 of my competitor's reviews and tell me their value proposition" (to find gaps/differentiation, not to copy), and (2) "Analyze these reviews and tell me the top 3 questions customers ask right before opening the box" (to pre-answer objections in A+ content).
- Real case study: a seed/plant-seller's A+ content was factually complete (sourcing, non-GMO certifications) but underperformed; review analysis revealed customers' actual emotional payoff was pride in seeing the first sprout and bragging about a homegrown harvest, rewriting A+ content around that emotional narrative (rather than the certification facts) measurably increased the funnel from consideration to add-to-cart.
- Market Basket Analysis tactic: don't just look at what's bought with your product, feed the AI the full basket list and ask it to infer buyer intent/use-case (e.g., a lamp bought alongside books implies a "reading nook" use case), then reflect that inferred use-case back in A+ content messaging.
- Real-people imagery tip: A+ content using ordinary-looking real people (even a seller's own family members) rather than polished stock/AI models tends to feel more relatable and drives more engagement, since shoppers subconsciously respond better to people who look like them.
- AMC (Amazon Marketing Cloud) newly opened to every Sponsored Ads advertiser directly in Ad Console with no SQL required (announced at Accelerate), "automated signal curation" means impression/click/purchase signals from any campaign you already run are automatically ingested into AMC without manual setup; pre-built audience templates (e.g., cart-abandoners) and 100+ analytics templates are available out of the box, with more built by partners like Helium 10.
- Helium 10 cross-reference: use Inventory Heat Maps (originally built for FBA stock-placement decisions) as a source of geographic customer-location data to feed into an AI persona-building prompt, and use Helium 10 Audience to poll a demographically-matched panel (e.g., a specific age/income cohort inferred from Amazon data) when deciding between image or listing variants.

Source: https://www.helium10.com/podcast/710-amazons-amc-updates-ai-personas/

---

## Weekly Buzz 10/2/25: Chat GPT Taking Over E-Commerce? (2025-10-02)

Also tagged: Account Health & Compliance, Platform Updates & News

- OpenAI/ChatGPT "instant checkout" (with Stripe) launched for Etsy first, Shopify next, Bradley argues impact on Amazon sellers is currently minimal since Prime shoppers stay loyal to Amazon for fast shipping; but optimizing for AI search/discovery matters regardless, even for small % gains.
- Washington State's new law (Senate Bill 5814) reclassifies online advertising as a taxable retail sale, Amazon has begun charging WA state sales tax on ad purchases (sponsored display/products) for accounts with a WA business address, effective Oct 1, 2025; risk this could spread to other states.
- Helium 10 Chrome Extension TikTok Influencer Finder upgrade uses AI to match influencers by analyzing hashtags/video content/products promoted (not just profile text), found 1,000+ relevant influencers for a niche keyword vs. ~5-6 with old text-matching search.
- Amazon is waiving all FBA logistics fees (inbound storage, last-mile, take rate) for newly onboarded merchants in Brazil through peak season, aggressive land-grab vs. MercadoLibre; existing US sellers can use remote fulfillment to serve Amazon Brazil orders from US FBA inventory for free.
- Helium 10 Chrome Extension shows "ABA Most Clicked" data directly in Amazon search results (top 3 clicked products + % of sales for that keyword) without needing brand analytics deep-dives, use it to spot underpriced ranking opportunities.
- Amazon's next-gen Echo devices are built around Alexa+, expect voice/conversational shopping to grow; sellers should start thinking about optimizing listings for voice/Alexa+ discovery.

Source: https://www.helium10.com/podcast/weekly-buzz-10-2-25-chat-gpt-taking-over-e-commerce-new-amazon-advertising-tax/

---

## AI Search Optimization for Amazon Sellers (2025-09-30)

Also tagged: Brand Building & Content, Listings & SEO

- Stat: AI-referred traffic is up 527% (Ahrefs), and while it's a small % of overall traffic, it converts at very high intent, <1% of AI-search visitors drove 12%+ of signups in one study.
- ChatGPT is already ~20% of Walmart's referral traffic; OpenAI is building native checkout, the AI shopping funnel is arriving faster than most sellers expect.
- ChatGPT/AI search engines source citations heavily from Wikipedia (esp. ChatGPT) and Reddit (esp. Google AI Overviews/Perplexity), brand visibility strategy should target both.
- Framework/named strategy: Reddit "seed and amplify" approach, find relevant threads (via SparkToro or Gummy Search filtered by volume), post as an authentic human (not a brand pitch), match the thread's tone (feed comments into ChatGPT to analyze tone first), provide real value, never include links, post consistently but spaced 2-3 weeks apart, and use a "micro narrative" (a specific believable personal anecdote) to hook readers.
- For Wikipedia/press mentions: use HARO (Help A Reporter Out, free) to pitch journalists twice-daily requests; use a two-stage ChatGPT/Claude prompt (clarifying questions, then draft pitch) to respond fast. Paid alternative: Prestex, pay-per-click placement in premium publications (e.g. Marie Claire) validated via SparkToro audience research + asking ChatGPT to score likely LLM-training-data sources.
- Website/listing optimization for AI: add TL;DR summaries and Q&A blocks to top pages, AI crawlers favor concise, structured, citable content; include dates/authors/methodology on blog content for credibility signals.
- Process for optimizing for Amazon's Rufus: pull 300-1,000 reviews via Helium 10, feed into Claude (better than ChatGPT for review-text semantics) with a prompt that quantifies frequency of benefits/USPs/complaints, then build a Q&A content framework from that data mapped to real customer questions.

Source: https://www.helium10.com/podcast/ai-search-optimization-for-amazon-sellers/

---

## Amazon Conversion Strategies (2025-09-27)

Also tagged: PPC & Advertising, Listings & SEO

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

## Amazon Accelerate 2025 Recap (2025-09-19)

Also tagged: Account Health & Compliance, Brand Building & Content, Platform Updates & News

- "Commingled inventory" fix: Amazon announced a way to trace UPC-shared/commingled FBA inventory back to the actual sending seller, addressing the long-standing problem of bad actors mixing inferior products under a shared barcode and causing untraceable bad reviews/buy-box theft, got a spontaneous standing ovation at the event.
- New flexible returns: partial refunds and the ability to send just a missing/replacement piece (rather than a full replacement or full refund) reduce return-related losses for multi-part products.
- 2025 marked Amazon's 25th year of independent sellers program.
- New "AI Creative Studio" generates ad-ready video/graphic assets automatically from existing product images, lowers the cost/skill barrier for smaller sellers to compete visually with big-budget brands.
- "Amelia" AI seller assistant is evolving from a reporting tool into an execution tool inside Seller Central, theoretically will let sellers give it commands (e.g. "lower my ad budget") rather than just viewing data.
- Regional/isolated product test-launches (mentioned above) confirmed as a major new Accelerate announcement, aimed at avoiding the "3-week shipping estimate" problem when inventory isn't yet nationally distributed.
- A+ Content is becoming shoppable with in-module add-to-cart buttons for cross-promoting other products in your catalog, framed as "advertising without advertising" (no CPC cost).
- Amazon Marketing Cloud (AMC) audience targeting is being democratized for smaller sellers (no SQL knowledge needed), a portion already rolled out weeks before Accelerate.
- "Sellers Force for Good" awards recognize brands balancing profitability with community/charitable impact, a positioning/branding angle worth considering for PR.

Source: https://www.helium10.com/podcast/weekly-buzz-9-19-25-amazon-accelerate-2025-recap/

---

## Amazon Advertising: AI vs. Rules (2025-09-16)

Also tagged: PPC & Advertising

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

## Amazon Keyword Research Masterclass (2025-09-09)

Also tagged: Product Launch & Ranking, Listings & SEO

- Rufus/AI has NOT meaningfully changed core keyword research needs: Helium 10's own Search Query Performance data analysis showed search volume up only ~1.4% YoY, click-through rate up ~5%, and while product-page conversion tracking dipped noticeably right when Rufus launched (July 2024, from ~28% to ~15%), likely because Rufus interactions on the PDP aren't counted as "clicks" in SQP, this normalized in following months, suggesting no lasting shift in buyer behavior toward AI-first shopping.
- Small internal PickFu/Audience survey (50 Prime members): 76% never use Rufus; only 8% use it for search, 16% use it on the product page, reinforcing that Rufus optimization matters for PDP-level engagement, not as a search-replacement strategy.
- Key indexing principle (re-confirmed with a live "winter coat" test): Amazon eventually infers relevance for keywords not literally in your listing via AI/behavioral signals, but this can take 6+ months to a year, don't rely on it; put important keywords in your listing text from day one to be indexed immediately.
- 14-step keyword research checklist (many Helium10-exclusive): (1) Cerebro "Top Keywords" one-click competitor keyword pull, (2) Cerebro "Opportunity Keywords" (only 1-2 of your inputted competitors rank), (3) Black Box Brand Analytics filtered to competitor ASINs with 1%+ conversion share (proof of real competitor sales per keyword, unavailable elsewhere), (4) Etsy's "Explore Related Searches" for off-Amazon keyword ideas when Amazon data is sparse, (5) Cerebro Historical Trends to find what ranked/converted in a prior seasonal period (e.g. last Valentine's Day), (6) Search Query Performance filtered to 12+ months / min. 1 purchase to surface unexpectedly converting keywords, (7) reverse-engineering competitor PPC strategy via Cerebro's paid-keyword and top-5/top-10-rank filters (checking beyond just 2 pages of results, unlike most tools), (8) Amazon's free Product Opportunity Explorer niche keyword lists, (9) expanding Cerebro rank searches out to pages 3-4+ (150-250+ rank), (10) "Amazon Recommended Rank" cross-referenced across multiple competitor ASINs for algorithm-endorsed relevance, (11) Magnet long-tail/root-keyword expansion, (12) mining top "Frequently Bought Together" complementary products' own top keywords for cross-relevance, (13) verifying Spanish-market auto-translated keywords are in phrase form (petition Amazon to fix mistranslations), (14) once written, score/optimize via Listing Builder.
- One real-account example: increasing a single keyword's PPC bid to win top-of-page placement lifted purchases 300% (3→10 sales in 2 weeks) even though search volume stayed flat, impressions share, not just keyword coverage, drives incremental sales.

Source: https://www.helium10.com/podcast/amazon-keyword-research-masterclass/

---

## Weekly Buzz 9/4/25: Amazon's Prime Big Deal Days Deadline (2025-09-04)

Also tagged: Platform Updates & News, Pricing & Promotions

- Prime Big Deal Days submission deadline: Sept 12, 2025; discount tiers/costs, Best Deal ($1,000 flat, 15%+ off), Lightning Deal ($500 flat, 20%+ off), Prime Exclusive Discount ($100/campaign, can bundle multiple ASINs into ONE campaign for one fee, 15%+ off), Coupons ($5/coupon flat + 2.5% of sales, only 5%+ off required).
- Amazon variation-theme deprecation gets a firm date: Sept 2 to Nov 30, 2025 removal window; if you fail to update a deprecated-theme listing, Amazon states child ASINs will remain active but become standalone (i.e. break apart from the parent/variation family), a meaningful risk for anyone with obscure variation types.
- Alexa+ is now testing sponsored product integration directly into conversational shopping ("give me more info on #3"), in a live test, the top 3 products Alexa surfaced for a query matched exactly the top-3-most-clicked products per Amazon Brand Analytics for that keyword, suggesting Alexa+ recommendations may be drawing on the same click-share signals; unclear if these interactions register in standard search-term/PPC reporting.
- New Helium 10 feature: inventory/sales heat maps now available for Amazon Europe marketplaces (beta), visualize inventory distribution and state/region-level sales concentration to inform launch timing and restock decisions.
- TikTok Shop confirmed making GMV Max ads MANDATORY starting early September, sellers lose manual campaign control (bid/negative-match/optimization) entirely, only budget and target ROAS remain adjustable.
- Amazon trademark compliance reminder: branded/compatible-product titles must follow the exact format "[Brand] [Product] compatible with/fits/intended for [Trademarked Brand]", deviating from this formula risks suspension.
- New "Outlet Deals" mechanism: discount excess/overstock inventory 15%+ to get placement on Amazon's Outlet landing page plus targeted push notifications/email campaigns during major sales events (e.g. Labor Day).
- Minor promo policy change: percentage-off promotions WITHOUT a claim code now require a minimum 2-unit purchase (previously 1 unit).

Source: https://www.helium10.com/podcast/weekly-buzz-9-4-25/

---

## Tips For Smarter Amazon Advertising (2025-08-30)

Also tagged: PPC & Advertising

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

## Weekly Buzz 8/28/25: Amazon Kills Variations? (2025-08-28)

Also tagged: Platform Updates & News, Listings & SEO

- Deep dive into the variation-theme deprecation: deleting a parent ASIN → removing parentage/theme attributes from children → creating a new parent → reassigning children is Amazon's official fix path; sellers must proceed carefully since it involves ASIN deletion.
- Amazon resumed Google Shopping ads on ALL international domains but deliberately excluded the US, theorized as Amazon "stress testing" its dependence on Google traffic (a prior month-long pause reportedly raised competitor CPCs/clicks industry-wide per an Optmyzr study), suggesting Amazon may be testing reduced reliance on Google in the US specifically.
- Black Box "Simple Mode" redesigned into a guided 5-question flow (category, price range, competition tolerance, product size, target monthly revenue) that auto-translates into advanced filters, lowers the barrier for new/non-technical sellers doing product research.
- Walmart's "Let's Grow" conference announcements: in-store QR codes linking to expanded online marketplace assortment (piloted in a Cypress, TX Supercenter), expanded next-day delivery via Walmart Fulfillment Services to 5 major metro areas (LA, NYC, Chicago, Houston, Atlanta), new AI listing tools, and 0% referral fee for qualifying toy sellers ahead of peak season.
- Meltable inventory restrictions lift Sept 22, 2025 (orders resume fulfilling Oct 13), relevant for chocolate/gummy/wax-based sellers who paused shipments earlier in the year.
- FBA Liquidation becomes the DEFAULT setting for unsold inventory (opt-out still available); FBA Donations becomes MANDATORY as of Sept 30, 2025 (no opt-out), check your automated fulfillable/unfulfillable settings now.
- New Helium 10 Ads "custom rules" feature: set your own bid-adjustment rules (e.g., auto-lower bids if ACoS is 50-60%, raise if conversion is 3-5%, pause targets with 25+ clicks/0 orders in 60 days) plus day-parting rules (e.g., cut bids 75% during historically unprofitable hours), one case example eliminated ~$170 of wasted spend in a previously unprofitable 10-11pm time slot.

Source: https://www.helium10.com/podcast/weekly-buzz-8-28-25/

---

## Amazon Image Generation with Chat GPT-5 (2025-08-23)

Also tagged: Brand Building & Content, Listings & SEO

- ChatGPT-5 combines the strengths of prior specialized models (GPT-4.5's creative writing, GPT-4.1's instruction-following, GPT-4o's visual reasoning, o3's reasoning) into one model, meaningfully better at following detailed, structured image-generation prompts.
- Key prompting tip: explicitly include "maximum quality" in image prompts, ChatGPT otherwise may silently default to lower rendering quality.
- Key prompting tip #2: when uploading a reference product photo, instruct the model to use it ONLY as a visual reference (never re-describe the product itself in the prompt), describing the product tends to cause it to alter/distort the actual product in the generated image; focus prompt language on environment, mood, styling, and composition instead.
- Custom GPT workflow demonstrated: (1) a "prompt generator" GPT takes an uploaded product photo and outputs 5 ready-to-use cinematic prompts across use cases (lifestyle, infographic, A+, sponsored brand, brand store); (2) paste those prompts into Sora's built-in image generator (inside the $20/month ChatGPT plan) to batch-generate up to 4 images at once per prompt, faster than one-at-a-time in ChatGPT directly.
- A separate "Amazon Premium A+ Content" custom GPT can auto-render finished A+ modules (headline text, bullet callouts, layout) styled to Amazon's premium A+ format directly from a product photo, output may still need manual correction (e.g. observed a typo, "push butt" instead of "push button").
- For quick post-generation touch-ups (fixing typos, swapping copy) use Canva's free Magic Eraser tool rather than re-prompting the entire image from scratch.
- Main image guidance: do NOT fully AI-generate your literal main image, Amazon expects an actual photograph of the product; AI/background-cleanup editing of a real photo is fine, but AI-generated main images are not advised. Use AI generation for secondary/lifestyle/A+ images instead.
- Case study: a photo refresh (informed by this kind of AI-assisted generation) increased click-through/conversion by roughly 3-4% on a hemp cream product selling ~30 units/day at $30, worth about $20,000/year in incremental revenue from image changes alone, without any $1,500 professional photo shoot.
- Recommended validation step: after generating multiple candidate images, run them through Helium 10 Audience (PickFu) with ~50 targeted Prime shoppers asking which image they'd click first, costs ~$50-70 and reliably surfaces a clear winner before committing to a listing update.

Source: https://www.helium10.com/podcast/amazon-image-generation-with-chat-gpt-5/

---

## Ezra Firestone talks Shopify, Sumo, Amazon, & More! (2025-08-20)

Also tagged: Business Finance, Scaling & Exit, TikTok Shop & Multichannel

- Rule of thumb on when to expand from Amazon to Shopify: don't bother below ~$10K/month in Amazon revenue; once you clear roughly $120K/year (10K/month) in Amazon revenue with healthy margin, a basic branded Shopify site (even with zero paid traffic) will organically capture roughly an additional 5% of your Amazon sales just from brand-name search, "feed your stallions, starve your ponies": focus first on doubling your Amazon "stallion" before diversifying.
- Building a Shopify presence: set up a simple branded site (landing-page builder is fine) optimized for your own brand name + long-tail brand keywords, connect ShopPay, then run Google Ads specifically on your brand name (people will search for it once Amazon sales create brand awareness), treat 10% of Amazon profit as an "expansion budget" for 3-5 years even if it's not immediately profitable, because it compounds an email list, social following, and customer database that increases the eventual sale multiple of the whole brand.
- Selling framework: think of your target customer as a "media audience" sharing a life experience; content/marketing strategy should mix (a) free value/education content, (b) direct-response selling with an incentive + deadline + ownership-benefit explanation, and (c) storytelling that taps nostalgia/relatable emotion, "the best promise wins, not the best product" off-Amazon (though the product then has to live up to that promise).
- Reason to be on Amazon even for an already-huge DTC brand: launched on Amazon specifically to defend brand position from 7-8 existing knockoff sellers who were ranking for his branded keywords, did $6M in year one on Amazon purely from pre-existing demand/brand search, without any other marketing.
- Portfolio structuring insight: across his companies, Amazon typically represents 20-40% of total revenue (never the majority) in DTC-first brands, but he's separately building an "Amazon-only" portfolio of brands targeting $50M/year, because Amazon-only businesses have a leaner cost structure (no Meta/influencer ad spend, no email/SMS team), COGS should stay in the 10-20% of revenue range regardless of channel mix.
- AI is displacing a meaningful amount of low/mid-level knowledge work: he uses AI bots for influencer outreach, customer support triage, and creative production (ad copy, email, video); flags a real concern about entry-level white-collar job displacement broadly, and notes AI is making it economically viable to shift customer support to lower-cost countries by giving non-native-English agents fluent AI assistance, accelerating outsourcing trends.
- Zipify (his Shopify app) uses AI to dynamically decide in real time what upsell/cross-sell offer to show a given shopper based on browsing behavior, outperforming static, human-designed merchandising plans.

Source: https://www.helium10.com/podcast/693-ezra-firestone-talks-shopify-sumo-amazon-more/

---

## Amazon KDP Money Making Strategies (2025-08-16)

Also tagged: Listings & SEO

- KDP (Kindle Direct Publishing) lets Amazon sellers create a secondary, low-effort income stream using skills they already have (keyword research, listing optimization); can be set up in 5-20 minutes and pays recurring royalties for years.
- Royalties: 35-70% on eBooks, 50-60% on paperbacks/hardcovers based on list price; KDP Select gives Kindle Unlimited page-read royalties plus 5 free-promo days per 90 days and Kindle Countdown Deals.
- Product research process: search the Kindle Store (not general Books) for true KDP competitors; use a keyword/product research tool filtered to Books/Kindle Store with filters like page length, min ASIN revenue, and review count to find underserved niches.
- "Title density" (how many top-10 organic listings contain your exact keyword phrase in the title) is a fast filter for keyword opportunity in book titles, low title density + decent search volume = fast-rank opportunity.
- Use reverse-ASIN keyword tools (Cerebro-style) on competitor book ASINs with filters like relative rank, search volume, and word frequency to build a keyword list for title, chapters, backend keywords, and ad campaigns.
- AI workflow for book creation while staying compliant: use AI for research/outlining (not fully AI-generated content, since AI-generated content must be disclosed to KDP, while "AI-assisted" does not), e.g., deep-research tools for topic outlines, then organize keyword data into chapters via AI, and grammar tools to edit/humanize.
- KDP books can serve as lead magnets for existing physical-product brands (own your customer data, bundle with physical products, use custom GPTs trained on your brand to draft lead-magnet book content).

Source: https://www.helium10.com/podcast/amazon-kdp-money-making-strategies/

---

## Amazon Audience Targeting with AMC (2025-07-29)

Also tagged: PPC & Advertising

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

## 15 New Features to Level Up Your Amazon + TikTok Shop Selling (2025-07-26)

Also tagged: TikTok Shop & Multichannel, Inventory & Logistics

- Set up an "adult product" classification alert on all ASINs, if a product gets misclassified as adult, all advertising and keyword indexing stops instantly; catching this fast avoids extended revenue loss.
- Rules-based advertising tied to inventory levels: automatically lower PPC bids when inventory drops below a threshold (e.g., under 45 days of stock) to avoid running out, or raise bids to move excess inventory faster, Amazon deprioritizes visibility for low/out-of-stock listings.
- Amazon Influencer program: use a purchase-history scanner (Chrome extension) to find products you've already bought that qualify for influencer video reviews and earn commission on placements; product-research filters can also identify products with low existing influencer-video coverage (opportunity) before buying to review.
- Multi-marketplace keyword-translation feature (Cerebro/Magnet/Keyword Tracker) lets non-native speakers do keyword research and build listings in languages they don't speak (English, Spanish, German, Chinese, Japanese, French, Italian), critical for global expansion.
- TikTok listing-converter tools can bulk-migrate Amazon listings to TikTok Shop format using AI (retitling/reformatting since TikTok has no bullet points) in minutes instead of days, then map TikTok SKUs to Amazon inventory for fulfillment via Amazon MCF with a configurable safety-stock buffer to avoid stockouts if a product goes viral.
- Search Query Performance / Brand Analytics data (hard to filter/sort natively in Seller Central) can be pulled into a filterable tool to see top click-share and conversion-share keywords vs. competitors, keyword sales, and title density, helps prioritize PPC and listing optimization by real demand data, not guesswork.
- AI analysis on Search Query Performance surfaces preset segments: "SGK" (sales-generating keywords), "LPC" (low-performing converters, conversion below market, signals a listing problem), "EI" (impressions above search volume, multiple placements on page), and "outperforming converters" (CTR above market) to prioritize where to invest ad spend vs. fix the listing.

Source: https://www.helium10.com/podcast/15-new-features-to-level-up-your-amazon-tiktok-shop-selling/

---

## Your Listings But Smarter: AI-Ready Content That Converts (2025-07-22)

Also tagged: Listings & SEO

- Shopper behavior is shifting from keyword search to conversational search via Amazon's Rufus AI assistant; ~13.7% of Amazon searches were estimated to go through Rufus as of last year and growing fast, with heavy Amazon investment expanding it to more markets and surfaces.
- Rufus reads and indexes your entire listing holistically (title, bullets, A+ content, attributes, Q&A, reviews) and now also reads text-in-images and understands visual context (e.g., "gamer setup" vs. "office desk"), keyword stuffing alone no longer works; content must actually answer real shopper intent.
- Actionable workflow: manually or via a tool repeatedly query Rufus on your own listing to surface the auto-generated FAQ questions it shows shoppers; where Rufus answers "the listing doesn't say" (a red flag/gap), add that missing info directly into bullet points or a dedicated FAQ image, changes can get picked up within ~10 minutes to a few hours.
- Turn negative-review objections into proactive image content (e.g., "care instructions" for a delicate product) rather than ignoring them, since Rufus surfaces negative review themes directly to shoppers when asked.
- Maximize image slots (aim for the category max, sometimes 10-11+) with different use-case scenarios, an "us vs. them" comparison slide, and detailed spec/technical images placed later in the gallery, every image is indexable content real estate for Rufus.
- Video is not yet indexed by Rufus but is expected to be, future-proof by creating multiple videos per ASIN (comparison, testimonial, how-to) up to the ~10-video limit.
- Expand keyword lists beyond top search-volume terms into natural-language synonyms/phrases (via a keyword-expansion tool) since shoppers increasingly type full conversational queries rather than terse keywords.
- Check Rufus questions/answers roughly monthly, the underlying Rufus index updates far more slowly than traditional SEO indexing, so patience plus early optimization matters more than frequent re-checks.

Source: https://www.helium10.com/podcast/your-listings-but-smarter-ai-ready-content-that-converts/

---

## Weekly Buzz 7/18/25: Prime Day 2025 Results (2025-07-18)

Also tagged: Platform Updates & News, PPC & Advertising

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

Also tagged: PPC & Advertising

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

## AI Toolkit for Amazon Sellers (2025-07-05)

Also tagged: Listings & SEO

- The "Amazon A10 algorithm" is an AI hallucination, a term some marketers invented for SEO purposes years ago that got picked up in enough articles that LLMs now confidently repeat it as fact; always verify AI-cited "Amazon algorithm" terminology.
- AI hallucinates less when you (a) feed it real proprietary data (e.g., a downloaded keyword-research CSV) rather than asking it to guess, and (b) mimic a real, industry-standard workflow/methodology in your prompt rather than a vague open-ended ask, tested example: asking ChatGPT for "top selling wooden egg trays" without data returned irrelevant/wrong products, while feeding it real sales-data CSV produced accurate rankings.
- Use reasoning-model-based custom GPTs (e.g., OpenAI's o3-style reasoning) for product research: a well-built custom GPT can run 10 structured research dimensions (market size, competitor landscape, customer pain points from review-mining, pricing elasticity, future trends) each with multiple sourced web searches, producing a much deeper report than a single prompt.
- Optimize for Rufus (Amazon's AI shopping assistant) practically: Rufus indexes everything on the page including bullet points and text on images; when a Rufus Q&A reveals a gap (e.g., "the listing doesn't say if it's durable"), edit a bullet point to directly address it, one seller saw the fix reflected in Rufus's answer within ~10 minutes.
- "Visual label tagging", put explanatory text directly on product images (not just in bullets) since Rufus reads and can surface specific images in its chat responses when they visually + textually answer a shopper's question.
- Amazon's "customers also ask" search-results-page feature is reportedly powered by the same Rufus click-training data, the most-clicked Rufus questions for your brand/category now surface as a visible FAQ bar in search results (check by typing your brand into the mobile app).
- A price-tracking Rufus feature lets shoppers set a target discount percentage and get notified (mobile app only) when a product's price drops to that level, relevant for anticipating deal-driven purchase timing around Prime Day/BFCM.
- No AI tool can replace proprietary marketplace data (Amazon Brand Analytics/Search Query Performance is not crawlable by outside AI), the durable strategy is pairing AI reasoning/prompting skill with real platform data, not either alone.

Source: https://www.helium10.com/podcast/ai-toolkit-for-amazon-sellers/

---

## New Alibaba Sourcing Strategies for 2025 (2025-06-29)

Also tagged: Sourcing, Manufacturing & Tariffs

- US/North America-based manufacturers and wholesalers can become suppliers on Alibaba.com (not just sourcing from China), open a storefront, pay ~$1,999/year membership, and get access to B2B buyers (retailers/resellers) looking to bulk-buy and resell at a markup, no minimum customization/OEM required.
- ~60% of Alibaba.com buyers are online/offline retailers and resellers looking to buy in bulk and resell for margin (not necessarily building their own brand), a viable lower-capital business model distinct from private-label Amazon selling.
- Alibaba's "local stock" tag identifies US-warehouse inventory that ships in 48 business hours and arrives within 7 business days (currently ~300K products, targeting 2M by year-end), useful for quickly testing trending TikTok Shop products without waiting on China shipping times.
- Trade Assurance program protects buyer payments/transactions when sourcing from unfamiliar overseas suppliers, reducing fraud risk vs. wiring money blind.
- Accio (Alibaba's AI sourcing platform, accio.com) allows conversational/natural-language product sourcing (e.g., "find me all products under $100 with MOQ under 5") instead of rigid keyword search, and pulls from B2B sources beyond just Alibaba; also supports image-based search.
- HTS code and country-of-origin caution: some suppliers claiming secondary factories in Vietnam/Cambodia/Thailand may just be relabeling China-made goods to appear tariff-exempt, verify true country-of-origin cost breakdowns before trusting "Made in Vietnam" claims for tariff purposes.
- Diversify supplier country risk given tariff volatility, but understand no country has China's decades of built industrial infrastructure, expect a longer, harder ramp-up when qualifying suppliers in emerging manufacturing hubs.

Source: https://www.helium10.com/podcast/new-alibaba-sourcing-strategies-for-2025/

---

## TikTok Shop Seller Tools Masterclass (2025-06-14)

Also tagged: TikTok Shop & Multichannel, Inventory & Logistics

- Helium 10's Chrome Extension Profitability Calculator has a dedicated TikTok Shop tab importing your Amazon listing data (size, price) so you can model affiliate commission %, fulfillment type (FBT/MCF/self-ship), and freight costs before launching.
- Listing Converter (Diamond plan) migrates Amazon listings to TikTok Shop in seconds using AI to shorten titles and convert bullet points into TikTok's single-text-box description format; beta capped at ~100 listings/conversion batch.
- TikTok Shop requires answering product-compliance questions (Prop 65, flammable, dangerous goods) for every converted listing.
- TikTok Influencer Finder lets you filter creators by follower count, average shoppable video views, engagement rate, live-stream metrics, GMV generated for other TikTok sellers, commission rate expectations, and category fit, then bulk-invite with AI-drafted outreach messages offering free product + commission (suggest minimum 10%).
- Sellers reportedly send 50-100 influencer outreach messages/month; expect most who accept free product to actually post, but only a few clips go viral, that's what drives outsized reach.
- Amazon MCF can fulfill TikTok Shop orders: map TikTok SKUs to Amazon FBA SKUs, set a "safety stock" buffer so a TikTok viral spike doesn't drain Amazon inventory, and choose MCF "expedited" shipping to hit TikTok's ~72-hour tracking-activity and ~6-day delivery window requirements (standard shipping risks failing TikTok's on-time metrics).
- In TikTok Seller Center, "Shipping Settings" must be set to "Seller Shipping" (not "TikTok Shipping") for Helium 10's MCF integration to work at all.

Source: https://www.helium10.com/podcast/tiktok-shop-seller-tools-masterclass/

---

## #671 to Helium 10's Big TikTok Launch (2025-06-05)

Also tagged: TikTok Shop & Multichannel, Platform Updates & News

- Helium 10 launched a full TikTok Shop tool suite: AI-powered bulk listing converter (Amazon→TikTok), TikTok profitability calculator (factors influencer commission %, FBT/MCF/self-ship fulfillment costs), MCF-to-TikTok SKU mapping with safety stock, and an AI-assisted Influencer Finder (with AI-drafted outreach messages), positioned as replacing ~$300/month third-party tools.
- TikTok Shop Seller Center now has an AI "Seller Assistant" giving real-time performance insights and listing/marketing recommendations (context-aware, not just a chatbot).
- BookTok (#BookTok) drove 782M+ print books sold in the US in 2024; the hashtag saw an 80% YoY increase in posts in Q1 2025, TikTok Shop is positioning itself as a book-sales channel; relevant for publishers/KDP sellers.
- Prime Day 2025 Prime Exclusive Discount campaigns cost a flat $100 fee (only charged if at least one sale occurs), cover up to 500 SKUs, good vehicle to sell through excess/aging inventory, especially when paired with AWD (Amazon Warehouse Distribution) to avoid stockout risk during the event.
- Influencer Finder filter options include follower count, follower age/gender, average GMV, commission rate, and video engagement rate, enables highly targeted outreach (e.g., only micro-influencers under a max commission threshold).
- Framework reiterated: Historical Cerebro monthly comparison to tie specific keyword rank increases/decreases directly to a competitor's (or your own) sales spikes/drops.

Source: https://www.helium10.com/podcast/helium-10s-big-tiktok-launch-tiktok-boosts-book-sales-prime-day-prep-weekly-buzz-6-4-25/

---

## #667 to Amazon's $2.5 Trillion Seller Report, TikTok Shop Shifts, & Audio AI Hits Your Listings (2025-05-22)

Also tagged: TikTok Shop & Multichannel, Platform Updates & News

- Amazon's 2024 Small Business Empowerment Report: independent sellers surpassed $2.5 trillion in cumulative lifetime sales; 55,000+ sellers exceeded $1M in 2024 sales; average seller revenue ~$290K (+16% YoY); small-town/rural seller sales grew 30% YoY, outpacing big-city sellers.
- TikTok Shop US buyer survey: 30% of TikTok users have purchased via TikTok Shop in the past 12 months, surprisingly, the most active buying demographic is 35-54, not Gen Z. Top categories: fashion (38%), electronics (35%), home goods (33%); discounts/promos drove purchases more than celebrity endorsement (only 12%).
- Amazon quietly issuing surprise refunds for unresolved returns dating back to 2018 (one Reddit user got $1,800 back for a 2018 TV), no confirmed seller-side clawback mechanism announced yet, but worth monitoring for 3P order implications.
- EU proposed a €2 handling fee per low-value parcel (plus a smaller 50-cent fee for EU-warehoused parcels) targeting Temu/Shein, ahead of the full 2028 de minimis removal, signals accelerating pressure on ultra-cheap direct-ship competitors.
- Amazon testing AI-generated audio product summaries ("Hear the Highlights") in the Shopping app, a conversational audio breakdown pulled from descriptions, reviews, and third-party data; live only on select products/subset of US customers currently; raises a future "audio SEO" consideration for sellers.
- Memorial Day Outlet merchandising: sellers offering 30%+ discount deals could get featured homepage placement/banner visibility through May 26, 2025, a lever for moving aging/excess inventory.
- New Helium 10 Ads feature: Sponsored Display Audience Targeting now supports optimizing for impressions/visits/conversions with expanded audience segments (remarketing, contextual, in-market, lifestyle) and video ad formats.

Source: https://www.helium10.com/podcast/667-amazons-2-5-trillion-seller-report-tiktok-shop-shifts-audio-ai-hits-your-listings-weekly-buzz-5-22-25/

---

## #655 to 104% TARIFFS??!! and Amazon "Buy For ME" AI (2025-04-09)

Also tagged: Sourcing, Manufacturing & Tariffs, Platform Updates & News

- Trump raised cumulative tariffs on Chinese imports to 104% (50% new retaliatory + 34% reciprocal + existing 20% fentanyl-related tariff), effective the day of recording, later escalated further with a 90-day pause announced for non-China countries.
- De minimis exemption (products under $800 tax-free from China) set to close May 2, 2025, with duties jumping to 90% or $75 flat fee (whichever higher), directly targets Temu/Shein/Amazon Haul's ultra-cheap direct-ship model.
- Amazon quietly beta-testing "Buy For Me", an agentic AI feature that lets Amazon complete a purchase on a THIRD-PARTY brand's own website using the customer's Amazon account/payment info, when Amazon doesn't carry the branded item. Raises concern for sellers competing against brands with off-Amazon D2C sites.
- Amazon restructuring "Haul", introducing a "Brand Faves" section with recognizable brands (Adidas, Levi's) and warehousing Haul inventory domestically in the US to get ahead of de minimis tariff changes; some Haul items no longer under $20.
- Amazon submitted a last-minute bid to acquire TikTok ahead of the forced-sale deadline (competing against Oracle, other bidders).
- Amazon Accelerate 2025 dates announced: September 16-18, Seattle.
- Helium 10 tip: Cerebro is the only reverse-ASIN tool showing all 7 pages of Amazon search (306 organic + 110 sponsored positions), plus sponsored brand video ad and "Amazon's Choice"-style widget placements, critical because Amazon's "search shuffle" can move a keyword rank across pages day to day, and tools checking only page 1-2 will miss it.

Source: https://www.helium10.com/podcast/104-tariffs-and-amazon-buy-for-me-ai-weekly-buzz-4-9-25/

---

## Sourcing & Tariff Tips for Amazon Sellers (2025-04-05)

Also tagged: Sourcing, Manufacturing & Tariffs

- When tariffs hit, negotiate with your EXISTING factory first (they see the same news and know reduced orders are coming), ask for a 5-10% cost-of-goods discount before jumping ship to a new country.
- Request a Bill of Materials (BOM) from your manufacturer to identify cheaper material substitutions that don't sacrifice quality (e.g., aluminum→steel saves ~20%, nylon→polyester saves ~30% on certain components).
- Chinese factories are actively opening production lines in Vietnam, Cambodia, Bangladesh (importing materials and running production themselves), ask your existing supplier directly if they're expanding to other countries, since you can source from the same manufacturer at a lower-tariff origin.
- "China Plus One" strategy: pick your second country based on which raw material that country is abundant in (e.g., India for cotton/canvas/leather) rather than picking randomly.
- Use publicly available US customs bill-of-lading data (via free tools referencing this) to see which countries/suppliers make products for known brands, plus check HTS code alternatives that might carry lower base tariffs for your exact product.
- Before switching countries: get a sample, compare quality/price directly to your China sample, then place a small trial order (a few hundred units) and evaluate production timing, customs clearance, and return rates before scaling.
- Canton Fair (largest import/export exhibition, twice yearly in April/October, 26,000+ vetted exhibitors) lets you meet actual factory decision-makers (not junior sales reps), compare pricing hall-to-hall in person for maximum negotiating leverage, and preview new products before they hit Alibaba.
- AI caution: don't use AI to auto-match/select suppliers (it's a relationship/trust decision, not a data problem), but DO use AI for product development ideation, e.g., "what are the top 5 complaints about tripods" to identify differentiation angles.

Source: https://www.helium10.com/podcast/sourcing-tariff-tips-for-amazon-sellers/

---

## # 653 to New AI Amazon Search, Prime Day Deals Details, and AI Images for E-commerce Sellers (2025-04-02)

Also tagged: Platform Updates & News, Pricing & Promotions

- Amazon's new AI "Interests" feature lets shoppers create standing prompts (in natural language) for products matching hobbies/passions; Amazon proactively notifies them of new matches, restocks, deals, optimize listings around target-customer interests/language, not just keywords.
- Prime Day 2025 will be a 4-day event; deal types and minimum discount thresholds: Best Deals (15% min), Lightning Deals (20% min, 12-hr window), Prime Exclusive Price Discounts (15% min, open through event), Prime Member Coupons (5% min). Best Deals/Lightning Deals must be scheduled by May 23; inventory ship-in deadlines June 9 (minimal splits) / June 18 (Amazon optimized splits).
- AI image-prompting tips shared: "prompt like a director", specify scene, emotion, lighting, backdrop, exact logo placement (e.g., "upper third"), and include human-use context (half-open packaging, hand-holding) rather than generic "realistic" prompts.
- New Amazon B2B pricing action panel: shows competitive intelligence (your price vs. featured offer/lowest/business-badge price) and quantity-discount recommendations to grow B2B sales.
- Temu now open to Australian domestic sellers (previously Chinese-seller only) in Australia.
- New Helium 10 Search Query Analyzer supports multiple marketplaces, saved filter presets, and integrated PPC metrics (ACOS/ROAS/CTR) alongside SQP data, lets you sort by highest-converting keywords and compare your conversion rate to market average directly.

Source: https://www.helium10.com/podcast/new-ai-amazon-search-prime-day-deals-details-and-ai-images-for-e-commerce-sellers-weekly-buzz-4-2-25/

---

## Is AI Ruining Amazon? (2025-03-15)

Also tagged: Product Launch & Ranking, Listings & SEO

- Core thesis: AI is not inherently harmful, but using ChatGPT/generic AI WITHOUT feeding it Amazon-specific data (search volume, sales data, indexed keywords) produces generic, low-performing keyword research and listings.
- Demonstrated test: asking raw ChatGPT for top keywords for a "bat-shaped bath mat" produced mostly generic terms; Amazon's actual Search Query Performance data showed different, higher-converting real search terms, ChatGPT even recommended using "Helium 10 Cerebro" unprompted for better data.
- Listing indexing rule reinforced: the #1 way to get indexed for a keyword is having that keyword literally in your listing text, AI-written copy without keyword-list input will not naturally include the specific high-value phrases needed for indexing.
- Head-to-head test results (measured via Helium 10 Listing Builder score and % of 85 relevant keywords indexed): raw ChatGPT with no data input indexed only ~21/85 relevant keywords; a specialized "Amazon-optimized" custom GPT (Andrew Bell's) indexed ~25/85; Helium 10's built-in AI (fed the actual keyword list) indexed 72/85; feeding the SAME keyword list back into a custom GPT with a follow-up prompt got to ~60/85, the deciding factor was always whether real keyword data was supplied, not which AI tool was used.
- Practical workflow: do Amazon-data-driven keyword research FIRST (Cerebro/Black Box/Brand Analytics), THEN feed that keyword list explicitly into any AI listing writer (ChatGPT, custom GPT, or Helium 10 AI) and ask it to maximize keyword inclusion, never just ask an AI to "write me a listing" with no supporting data.
- AI can also fail badly at product research prompts without real data, a raw ChatGPT product-opportunity prompt surfaced ideas with zero actual Amazon search volume, versus Helium 10 Black Box (using real search-volume/review-count/title-density filters) surfacing a genuinely viable, lower-competition niche (snack bar organizer).

Source: https://www.helium10.com/podcast/is-ai-ruining-amazon/

---

## Amazon Seller Account Health & Security (2025-03-08)

Also tagged: Account Health & Compliance

- Never share your Seller Central password with anyone (including "free audit" providers), instead grant a unique admin sub-user permission and revoke it once the audit/engagement ends.
- Never use the same email for your Amazon BUYER account and SELLER account, if your buyer account gets flagged/closed, it can pull down seller account access too; and never permanently CLOSE (terminate) a buyer account sharing an email with a seller account, since Amazon reportedly cannot reverse that.
- Keep your seller account's primary email address completely private (not used for customer service, personal use, or known to staff broadly), this prevents phishing/spoofing since attackers can't spoof an email they don't know is your Amazon primary.
- If your account is compromised, email an appeal from the account's PRIMARY email address directly (not calling generic support lines), properly routed appeals typically resolve in 24-48 hours; sellers going in circles via generic support channels have taken 2+ weeks.
- AI-generated ("ChatGPT") suspension appeals are reportedly backfiring, they often don't map to how actual Amazon reviewers evaluate appeals and can create more confusion; human-authored, specific appeals are recommended.
- VPN usage should be CONSISTENT (always on or always off), inconsistent VPN use looks suspicious to Amazon's fraud detection relative to location data.
- Use a remote/virtual server (e.g., Atlantic.net) for admin-level account access instead of your personal computer, separates admin credentials from personal devices and reduces "related account" false-flagging risk if multiple sellers share a home network.
- Real example: a seller's account was hacked and prices were dropped across the board in the middle of the night; Helium 10 Alerts' price-change notifications woke the seller (in a different time zone) immediately, allowing fast intervention, always keep all Helium 10 Alerts toggled ON regardless of plan.
- Product research tip: use Black Box's ABA (Amazon Brand Analytics) Top Search Terms filtered to a specific historical week (e.g., pre-July 4th of a prior year) to find seasonal top sellers and their driving keywords even for products currently out of stock, combine with Historical Cerebro's time-machine feature on that ASIN to extract the exact keywords that drove its seasonal sales.

Source: https://www.helium10.com/podcast/646-amazon-seller-account-health-security/

---

## #645 - New Solution Provider Portal, New AI Alexa, & Amazon Lens Features (2025-03-06)

Also tagged: Account Health & Compliance, Platform Updates & News

- Major compliance deadline: starting April 10, 2025, any third-party software/service provider accessing Seller Central/Vendor Central MUST register via Amazon's Solution Provider Portal (SPP); by August 31, 2025 non-compliant tools/providers lose access entirely, with no workaround, sellers should confirm their agencies/software vendors have migrated.
- Walmart Marketplace now accepts credit cards (Visa, Mastercard, Amex, Discover, JCB, UnionPay) for billing fees (fulfillment, advertising, SEM programs), enables travel/cash-back rewards points accumulation on Walmart ad spend (seller recommends Amex Business Gold or Chase Ink Business for 3-4x points).
- FBA inventory reimbursement policy shift (effective March 31, 2025, delayed from March 10): Amazon now reimburses lost/damaged inventory based on seller-declared COST rather than retail price, sellers must populate the "Manage Your Sourcing Costs" page or risk lower reimbursements.
- New "Track and Prevent Product Return Badges" dashboard (Voice of the Customer): shows ASINs with the frequently-returned badge, ASINs AT RISK of getting it, 3-month/12-month return rate data, and Amazon's suggested target return rate to avoid/remove the badge.
- TikTok Shop expanding merchant registration to Germany, France, Italy (following Spain's earlier launch), a wave of new-market TikTok Shop opportunity for EU sellers.
- Amazon Haul (Temu/Shein competitor) is eyeing a European expansion later in 2025, though EU's stricter packaging/sustainability rules may force different (non-plastic) packaging than the US version uses.
- Alexa+ launched, a generative-AI-powered Alexa overhaul with smart home control, appointment booking (OpenTable), food delivery ordering (Uber Eats/Grubhub), and more conversational capability; free with Prime.
- Amazon Lens got 4 new shop-faster features: search via photo library images, live camera search (including from lock screen widget), and barcode scan-to-match.
- New Helium 10 features: eBay Price Checker (compare Amazon vs eBay pricing to catch unauthorized resellers/Buy Box risk) and Keyword Tracker with "Boost" (checks rank 24x/day across rotating browsers/locations, critical during launches or PPC bid testing since a single daily check can miss major regional/browser rank fluctuation).

Source: https://www.helium10.com/podcast/new-solution-provider-portal-new-ai-alexa-amazon-lens-features-weekly-buzz-3-5-25/

---

## Viral Content Creation For TikTok (2025-03-01)

Also tagged: TikTok Shop & Multichannel, Brand Building & Content

- Named framework: guest recommends the "shotgun approach" for TikTok ads, put multiple videos with 2-3 organic sales already into one ad set, let the algorithm find which one "rips" (takes off), then isolate the winner into its own ad set and repeat with new content.
- TikTok gives every new video a baseline ~200 free views regardless of quality, meaning pure VOLUME of content posted matters more than perfecting any single video; the same video can be reposted multiple times (with minor modifications) even on one account without penalty.
- Multiple-account strategy: create dozens/hundreds of TikTok accounts (not obviously branded, presented as "fan accounts" rather than corporate accounts) and post repurposed content across all of them; treat each account like a lottery ticket, most will be duds, but the ones that catch algorithmic favor get amplified and should be doubled down on.
- Only 7% of a TikTok account's followers ever see more than one post, meaning 93% of any given post's audience is seeing that creator/brand for the first time, which is why repetitive/similar content doesn't fatigue an audience the way it would on other platforms.
- Live streaming builds algorithmic favor through consistency: recommend going live once daily for 1-2 hours (not the 8-10+ hour marathons some big accounts do), TikTok rewards showing up and engaging with commenters consistently over stream length.
- For outreach to in-demand creators, personalize the FIRST message referencing a specific video they made (not a templated pitch) and consider emailing instead of DMing, since top creators are flooded with hundreds of TikTok DMs but get comparatively few personalized emails.
- Named framework: "AI with green screen", placing an AI-generated avatar/presenter in front of a green screen background to mass-produce hundreds of low-cost promotional videos across many accounts; presenter argues this converts well despite skepticism about AI-driven sales content.
- Case study cited: a client generated $1.5M in e-commerce sales in a single 4-day span, driven by TikTok-grown traffic and an email list built entirely from TikTok fame/reach (not TikTok Shop specifically), illustrates TikTok's use as a broader traffic/audience-building engine beyond its native shop feature.

Source: https://www.helium10.com/podcast/644-viral-content-creation-for-tiktok/

---

## #643 - Walmart Catching Amazon & TikTok Growth Goals (2025-02-26)

Also tagged: TikTok Shop & Multichannel, Platform Updates & News, Inventory & Logistics

- Walmart reported 93% of US households now have access to same-day shipping, with deliveries in 3 hours or less up 180% YoY, challenging the assumption that Amazon has an unassailable logistics-speed lead, leveraging its thousands of physical stores as micro-fulfillment points.
- TikTok Shop targeting 100% overall growth in 2025, with the US market specifically targeted at 200% growth, alongside new-market launches (Brazil, Japan, France, Italy), signals continued aggressive platform investment despite ongoing US ownership uncertainty.
- Amazon quietly hiring for LTL (less-than-truckload) product manager/network design roles under Amazon Freight, potential future in-house LTL freight option for replenishment shipping that could undercut current UPS/SPD costs.
- Temu opened its platform to Canadian sellers (previously Chinese-seller-only for the Canadian market), mirroring an earlier US shift toward local sellers.
- Amazon Sponsored Products/Sponsored Brands ads for AUTHORS (Kindle/book sellers) expanded to India, Japan, Mexico, Netherlands marketplaces.
- New Black Box filters: "Exact Seller Country/Region" and "Exclude Seller Country/Region" let you filter product search results by the Buy Box seller's country (e.g., exclude Chinese-seller-dominated products), previously only available in the Chrome Extension, not bulk product search.
- New Helium 10 Ads keyword-harvesting rule feature: set MULTIPLE harvest criteria simultaneously, and set harvested keyword bids as the auto-campaign's actual cost-per-click PLUS a percentage buffer (rather than a flat bid), useful for scaling proven low-ACOS auto-campaign search terms into manual campaigns without under-bidding them.
- Named strategy: size-tier optimization via Helium 10 Alerts, a notification flagged that shaving 1 inch off one product dimension would drop it from "large bulky" to "large standard" size tier, cutting fulfillment fee from $10.75 to $7/unit; applied across ~1,500 annual units, this single packaging tweak saved $5,600/year.
- "Hot take" segment: Rufus (Amazon's shopping AI) can meaningfully influence search-answer content in near real-time (a listing update reflected in a Rufus Q&A answer within minutes), and IS reading text embedded in product images, but as of this recording, buyer adoption is low (informal PickFu poll: only 16% of Prime members used Rufus for search ideas), and many Rufus-suggested search phrases showed literally zero measurable search volume in Brand Analytics/SQP, caution against over-indexing optimization effort on Rufus at the expense of proven tactics like SQP-driven PPC and keyword harvesting.

Source: https://www.helium10.com/podcast/643-walmart-catching-amazon-tiktok-growth-goals-weekly-buzz-2-26-25/

---

## How to Make a Podcast (2025-02-22)

Also tagged: Brand Building & Content

- Podcasting can build a topically-engaged community that converts into brand advocates without feeling like advertising, Helium 10 itself began as the "AM/PM Podcast" (2015), and its free tools (5K Checker, Scribbles) were originally just content to grow the podcast audience before becoming the core business.
- Framework for launching a podcast: pick a name/tagline that signals topic and vibe, decide a consistent theme (solo vs. guest-based, scripted vs. organic), set a fixed episode length target (30-45 min recommended) and a strict, unbreaking release cadence (consistency matters more than frequency).
- Recommended gear: Rodecaster Pro (~$700-800, multi-guest audio mixer) or Elgato Wave XLR (~$139, single input) plus a Shure SM7B mic (~$300-400) or budget Rode PodMic (~$129); for on-the-go recording, the Shure MV88+ (~$200) condenser mic plugs directly into a laptop.
- Use a cloud-syncing recording service (Zencastr or Riverside/StreamYard) instead of Zoom, these record locally on each participant's device and upload afterward, so a bad internet connection doesn't degrade final audio/video quality like a live Zoom stream would.
- Room acoustics matter as much as gear, rugs, curtains, and sound-absorbing panels reduce echo; avoid recording in rooms with hardwood floors/bare walls.
- Distribution: use a podcast hosting/distribution service (e.g., Podbean, ~$9-79/month) that auto-publishes to 30-40 platforms (Apple, Spotify, etc.) from one upload, and provides analytics (downloads by country, device, retention, top episodes) to guide release timing and content strategy.
- Repurpose every episode into multiple short (60-90 second) clips ("audiograms") distributed across Instagram, YouTube Shorts, TikTok, Facebook Reels, X, LinkedIn, Helium 10 gets 10-15 pieces of derivative content per episode, driving far more cumulative reach than the full episode alone.
- Growing reach organically works best via guesting on OTHER podcasts in your niche (not paid ads), podcasts in adjacent/similar niches are generally not viewed as competitors and cross-promotion is common practice.

Source: https://www.helium10.com/podcast/how-to-make-a-podcast/

---

## Amazon Mompreneur Stories (2025-02-11)

Also tagged: Product Launch & Ranking, Reviews & Ratings

- Buying an existing profitable Amazon brand (rather than starting from zero) can be a fast-track path, one seller bought a 4-SKU brand in 2022 and grew sales past the prior owner's each year since.
- Watch product dimensions before launch, one seller's product accidentally fell into the "oversized" fee tier, killing margins; had to redesign packaging to fold smaller.
- Use a China-based 3PL to drip-feed FBA inventory instead of shipping everything at once, saves money and keeps manufacturer identity hidden from Amazon.
- On competitive/kit products with many components, chase "low-hanging fruit" long-tail keywords rather than fighting for the single top head term, since buyers search granular contents.
- Amazon Influencer Program is a low-barrier income stream, just need 3 videos to get approved, and everyday household items you already own qualify (don't need to buy anything new); some monetize $1,000+/month.
- KDP (low-content books) and digital products are viable ways to build initial capital before affording private label inventory; one student reportedly made "a couple hundred thousand dollars" on a single KDP book.
- Community/mastermind membership frequently surfaces tactical fixes (e.g., services for removing irrelevant 1-star reviews) faster than solo research.

Source: https://www.helium10.com/podcast/amazon-mompreneur-stories/

---

## Put 3D Images on Amazon for Free! (2025-02-01)

Also tagged: Brand Building & Content, Listings & SEO

- Amazon's 360° spin-image feature is being discontinued; replaced by full interactive 3D models (View in 3D, View in Your Room AR, Virtual Try-On for eyewear/shoes).
- Amazon data: products using AR/3D see 1.5x-3.5x higher conversion rate, and View in Your Room usage cuts style-related returns by ~20%.
- Sellers can now self-create 3D models for free using the mobile scanning tool inside the Amazon Seller App (iOS only, works best with LiDAR on iPhone Pro/Pro Max), walk around the product ~3 times, takes 2-3 minutes.
- Requirements: must be brand registered for that specific ASIN; average turnaround from scan to live model is ~2 weeks (up to 4).
- No product in hand yet? Use a certified 3D content-creation agency via Seller Central's Service Provider Network, just send a few phone photos plus dimensions.
- Already have a 3D CAD file from product design/manufacturing? Upload directly via Seller Central > Catalog > Upload Images > Image Manager > 3D Models tab (GLB/GLTF format required).
- Only one main 3D model per ASIN, for bundles, scan the primary/core item, not add-ons.

Source: https://www.helium10.com/podcast/put-3d-images-on-amazon-for-free/

---

## Helium 10 Buzz 1/31/25: Microsoft Buying TikTok? (2025-01-31)

Also tagged: TikTok Shop & Multichannel, Platform Updates & News

- Microsoft reportedly in talks to buy TikTok (unconfirmed); other bidders rumored include Frank McCourt, Kevin O'Leary, MrBeast.
- Amazon Ads launched "Brand+" (beta, DSP), AI-driven optimization for brand-awareness/video campaigns combining advertiser + Amazon shopping/entertainment signals; early adopter (shoe retailer) reported 11% sales lift.
- UPS announced it will cut its Amazon delivery volume by 50%+ by H2 2026, could significantly raise costs/change carrier options for sellers doing small-parcel (SPD) replenishment shipments to FBA (most currently rely heavily on UPS for this).
- Flip (TikTok Shop rival) launched a $100M creator equity fund, paying $6K-$100K grants; creators need 4,000 followers + 10 videos/30 days, or 20,000 followers elsewhere.
- Framework: Indexing vs. Ranking, indexed means potentially searchable (shown in "X of Y results" count), ranked means actually appearing in the visible 7-page search results; you can be indexed without ranking, but must be indexed to rank at all. Use Cerebro to find keywords a competitor ranks for that you don't, then Index Checker to see if you're even indexed for those terms before wasting PPC spend.
- Amazon Influencer Program tools: Helium 10 added video-placement tracking (top vs. bottom carousel) and an "influencer mode" Chrome extension view showing commission rates and competitive video saturation per listing.

Source: https://www.helium10.com/podcast/weekly-buzz-1-31-25/

---


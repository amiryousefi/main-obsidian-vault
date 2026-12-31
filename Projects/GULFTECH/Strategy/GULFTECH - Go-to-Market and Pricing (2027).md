---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags: [gulftech, strategy, marketing, pricing]
---

# GULFTECH — Go-to-Market and Pricing (2027)

> **Draft for Amir's review.** Every price in the packaging sections is a **suggestion for Amir to sign off**, not a decided price. The founding-partner prices from the 2027 strategy are still marked *Proposed* in [[Decision Log]].
>
> Built on: [[GULFTECH - Product Portfolio Overview]], [[GULFTECH - Website Product Pages Plan]], the three product market notes ([[Agentic Commerce - Market and Audience]], [[VenueOps - Market and Audience]], [[GULFTECH Media - Market and Audience]]), the product audits, and the July 2026 planning notes ([[Target Audiences]], [[Products and Services]], [[Revenue Strategy]], [[Reality Check]], [[Gap Analysis]], [[Company Structure]]).
>
> Competitor prices were checked on **2026-12-31** unless a source gives its own check date.

## 1. Summary

**Positioning, one line per product**

| Product | Positioning line | Built today | Planned for v2 (2027) |
|---|---|---|---|
| **Agentic Commerce** | An owned, full-featured e-commerce platform for brands that want to run their store with AI, with no GMV fee and the option to own the code. | Full shop: catalog with variations and specs, orders, invoices, coupons, supplier panel, 3D model uploads, REST API. Live at oxintech.com (about 1,810 SKUs). | Built-in admin AI agents, bring-your-own-AI and an MCP server. **There is no AI inside the product today.** An external AI operator does catalog, campaign and reporting work on the live store. |
| **VenueOps** | One system for multi-branch gaming and entertainment venues that mixes consoles, PCs, simulators and tables, priced per branch, not per PC. | Stations, sessions, memberships, wallets, bookings, queue and SMS CRM, iCafe Cloud PC sync. Live at 5 OxinGame branches (385 stations, 112K+ members). | AI insights, churn scoring and dynamic pricing (Q2 2027), guest mobile app (Q3 2027). |
| **GULFTECH Media** | An owned, white-label multi-creator video network with a creator studio, direct ad sales and creator payouts, with no per-subscriber fee. | Viewer app, creator studio (chapters, subtitles, overlays), YouTube import, ads manager with advertiser CRM, Stripe memberships and creator payouts. Originally the TodaysCrypto build. | AI studio, and an optional Web3 add-on. **The current code has no Web3**; it was removed in June 2026. |

**How the three fit the studio model**

- GULFTECH (Gulftech Pioneer L.L.C-FZ, Dubai) stays a founder-led studio. The products are sold as **studio deployments**: a setup and migration fee plus a monthly managed-platform fee, delivered by Amir and a small contractor team ([[Company Structure]]).
- This keeps the July rules: value-based pricing, never hourly, projects from $25,000, and warm high-ticket sales rather than cold traffic ([[Revenue Strategy]], [[Reality Check]]).
- The $5,000 Technical Diagnostic from the portfolio overview is the paid first step. It leads into a product deployment or a custom studio project.
- Each product has a live "Client Zero" deployment that Amir can show: oxintech.com, the OxinGame branches, and the TodaysCrypto build.
- The portfolio overview splits the $500K goal roughly as: Commerce $150K–$220K, VenueOps $120K–$160K, Media $90K–$150K, studio services $100K–$150K. This note follows that split and the same priority order: Commerce first, VenueOps second, Media sold as client-funded pre-sales.

**The main recommendation in one paragraph:** sell what is built now as a managed, owned deployment, and sell v2 as a dated roadmap that founding partners help shape. Keep the proposed founding-partner prices, with two changes: make the VenueOps $25K founding offer a multi-branch deployment (at least 3 branches), because $25K is far above what venue software normally costs; and add a lower-upfront VenueOps pilot for 1–2 branch venues. Do not publish the low self-serve SaaS tiers from the product market notes until v2 ships.

## 2. What is built vs planned (keep this honest in every sales conversation)

| Product | Safe to say today | Say as "planned / early access 2027" | Do not say |
|---|---|---|---|
| Agentic Commerce | Full e-commerce platform, live on a real store; an external AI operator already runs daily catalog, campaign and reporting work on it. | In-admin AI agents, bring-your-own-AI, MCP server (Q1–Q2 2027), storefront agent protocols (Q3 2027). | "Built-in AI agents", "MCP-ready today". Also note: production is still on Laravel 8 until the Laravel 13 upgrade passes QA, and checkout does not lock stock yet ([[Agentic Commerce - Operations and Known Issues (2026-12-31)]]). |
| VenueOps | Multi-branch station, session, wallet, queue, booking and SMS CRM system running 5 branches. | AI insights, churn, dynamic pricing (Q2 2027); guest mobile app (Q3 2027). | "AI CRM", "VR/stream rooms supported". Known issues (stuck queue jobs, disabled production scheduler, duplicate sessions possible) should be fixed before a new client goes live ([[VenueOps - Operations and Known Issues (2026-12-31)]]). |
| GULFTECH Media | Multi-creator video platform with creator studio, ads manager and creator payouts. | AI studio (Q2 2027), optional Web3 add-on (Q4 2027), mobile/TV apps. | "Web3 platform today". The studio edits chapters, subtitles and overlays, not video cuts. Viewer revenue share is off-chain points. The Sweden client and Bybit sponsorship are Amir's account only ([[GULFTECH Media - Sweden Case Study]]). |

## 3. Agentic Commerce

### 3.1 Ideal customer profiles

| | ICP A: Scaling specialty or electronics retailer (primary) | ICP B: GCC retail group modernizing | ICP C: Mid-market brand tired of app sprawl |
|---|---|---|---|
| Firmographics | $2M–$15M/yr online sales, 1,000+ SKUs, several suppliers sending price lists | Family-group or multi-brand retailer in UAE/KSA, legacy Magento/WooCommerce, wants data control | $2M–$10M/yr D2C brand on Shopify/Shopify Plus with many paid apps |
| Buyer | Founder/CEO or Operations Manager | CTO, Digital Transformation Lead, Head of E-commerce | Head of E-commerce, Digital Director |
| Pains | Hours lost updating supplier prices and stock; manual campaign pages | Old platform, agency dependence, wants ownership | Monthly app and platform fees; limited custom workflows |
| Triggers | New supplier, seasonal sale, catalog growth, a pricing mistake | Replatform decision, new market launch, AI strategy from the board | Renewal of Shopify Plus, rising app costs, interest in AI shopping agents |
| Fit with July notes | Same as July "Profile 2: Scaling E-Commerce / Retail Brand" ($2M–$10M, [[Target Audiences]]) | Overlaps July "Profile 3: Enterprise Innovator" | New for the worldwide English market |

Anti-targets stay as in [[Target Audiences]]: unfunded idea-stage founders, price shoppers, and micro-businesses that need a $1,000 template.

### 3.2 Market size (as cited in the strategy notes)

- Agentic commerce technology market: $5.7B in 2025, $7.7B in 2026, projected $65.5B by 2033 ([[Agentic Commerce - Market and Audience]], citing Grand View Research).
- Agentic commerce GMV forecasts for 2030 range from $1.5T (Juniper Research) to $3T–$5T (McKinsey), as cited in the same note.
- These are category figures, not a count of buyers GULFTECH can reach. No sourced count of GCC mid-market retailers was found.

### 3.3 Competitors and pricing

| Competitor | Published pricing | Positioning | Source (checked) |
|---|---|---|---|
| Shopify | Basic $39/mo monthly or $29/mo yearly; Grow $105 or $89; Advanced $399 or $359 | Self-serve store platform; Sidekick AI assistant | [shopify.com/plus/pricing](https://www.shopify.com/plus/pricing) (2026-12-31) |
| Shopify Plus | Starts at $2,300 USD/mo | Enterprise tier of Shopify | [shopify.com/plus/pricing](https://www.shopify.com/plus/pricing) (2026-12-31) |
| Shopify Agentic plan | "No monthly fee. Only pay when your products sell." Card rates from 1.9% + €0.25 | Selling through AI channels without a Shopify online store | [shopify.com/agentic-plan](https://www.shopify.com/agentic-plan) (2026-12-31) |
| BigCommerce | Core $39/mo, Growth $105/mo, Scale $399/mo (0.9% on GMV over cap), Performance custom from $1,499/mo billed annually | Hosted platform, mid-market to enterprise | [bigcommerce.com/pricing](https://www.bigcommerce.com/pricing/) (2026-12-31) |
| commercetools | No price published; order-based pricing, "no hidden fees" | Composable enterprise commerce | [commercetools.com/pricing](https://commercetools.com/pricing) (2026-12-31). The strategy note's "typically $100K+/yr TCO" comes from a third-party blog and was not confirmed. |
| Adobe Commerce | Not checked on the vendor page | Enterprise | Price not verified for this note |
| Saleor | Select $1,599/mo, Volume $3,999/mo (third-party source) | Headless, API-first | Cited in [[Agentic Commerce - Market and Audience]] ([YNS](https://yournextstore.com/blog/shopify-plus-alternatives)); not re-checked |
| AI commerce add-on tools (ecentic, LovedByAI, UCP Hub, UCPtools) | From $9/mo to $499/mo; ecentic Enterprise "from about $25,000 a year" | Make product data readable by AI shopping assistants | [Eli comparison](https://www.hireeli.io/agentic-commerce-tools-pricing), vendor pages read 2026-12-16 by Eli |

**What this means:** hosted platforms charge a few hundred to about $2,300 a month, and AI add-ons are cheap monthly tools. A $25K setup only makes sense when it includes migration, custom work and ownership. It competes with agency replatform projects, not with a monthly subscription. The July note priced a Commerce Architecture Migration at $30K–$60K ([[Products and Services]]), which supports a setup fee in this range.

### 3.4 Packaging and pricing suggestions (for Amir to sign off)

| Package | Setup | Monthly | Includes | Compared with proposed price |
|---|---|---|---|---|
| **Diagnostic** (entry) | $5,000 fixed | — | Store, catalog and operations review; AI-readiness plan; credited toward setup if signed within 30 days | New; matches the portfolio overview's $5K Technical Diagnostic |
| **Founding Partner** (5 slots, Q1–Q2 2027) | $25,000 | $1,200/mo, locked 24 months | Migration, English LTR storefront, Stripe setup, managed hosting and support; v2 AI agents and MCP added as they ship, at no extra fee | **Same as proposed** |
| **Enterprise / Dedicated** | From $45,000, up to about $120,000 | $2,500–$5,000/mo | Dedicated deployment, integrations (ERP, regional payments), source-code license option, SLA | Same as the ranges in [[Agentic Commerce - Market and Audience]] |
| Growth Cloud (after v2 GA) | $15,000 onboarding | $799/mo | Self-serve SaaS tier | In the market note. **Suggestion: do not offer before v2 ships**, because it undercuts the $25K floor and needs support capacity the studio does not have yet. |

Year-1 cost comparison (setup + 12 months):
- Founding Partner: $25,000 + $14,400 = **$39,400**.
- Shopify Plus at $2,300/mo: **$27,600** before apps and payment fees.
- BigCommerce Performance from $1,499/mo: **from $17,988**.

So Agentic Commerce is more expensive in year 1 than the hosted platforms. The pitch has to be ownership, custom workflows, no GMV fee, and the AI operations roadmap, not a lower monthly bill. From year 2 the monthly fee ($14,400/yr) is below Shopify Plus ($27,600/yr).

## 4. VenueOps

### 4.1 Ideal customer profiles

| | ICP A: Multi-branch gaming / entertainment group (primary) | ICP B: New premium venue in the GCC | ICP C: Franchise or investor group |
|---|---|---|---|
| Firmographics | 3–15 branches, mixed station types (consoles, PCs, sim racing, board games) | 1–2 new high-end lounges or sim-racing venues opening in Dubai, Abu Dhabi, Riyadh or Jeddah | Groups planning 10+ sites or franchising |
| Buyer | Founder/owner, Ops Director | Owner, General Manager | Franchise Director, investor |
| Pains | No single view across branches; separate tools for PCs and consoles; per-PC software fees that grow with every rig | Needs booking, memberships, wallets and SMS from day one | Needs standard reporting and central member wallets |
| Triggers | Opening a new branch, software renewal, revenue leakage, slow weekday afternoons | Fit-out and launch planning | Expansion or franchise launch |

### 4.2 Market size (as cited in the strategy notes)

- Global gaming cafe market: $16.19B in 2026, $17.07B in 2027 ([[VenueOps - Market and Audience]], citing Mordor Intelligence).
- Global esports venue market: $6.87B in 2026 (Dataintelo, cited there).
- Venue management software: $5.96B in 2026 (PW Consulting, cited there).
- No sourced count of gaming venues in the GCC was found.

### 4.3 Competitors and pricing

| Competitor | Published pricing | Positioning | Source (checked) |
|---|---|---|---|
| SENET | Site title: "from $3/Device"; minimum 20 devices per location. G2 lists Base $100, Business $150, Premium $225 per 50 devices per month | PC and console gaming centers, multi-location | [senet.cloud/pricing](https://senet.cloud/pricing), [G2](https://www.g2.com/products/senet/pricing) (2026-12-31) |
| Smartlaunch | $7, $12 or $15 per PC per month; 10-PC minimum ($70–$150/mo) | Esports venues and PC centers | [smartlaunch.com/pricing](https://smartlaunch.com/pricing) (2026-12-31) |
| iCafeCloud | $2.50 per PC per month monthly, $2.00 annual; with CCBoot $6.00 monthly, $4.80 annual; no setup fee | Internet cafes and gaming centers | [icafecloud.com/pricing](https://www.icafecloud.com/pricing.htm) (2026-12-31) |
| ggLeap (ggCircuit) | No published price; quote only. Capterra shows "Starting price $5 per month" without a unit | Esports venue management, PC-focused | [Spotsaas](https://www.spotsaas.com/product/ggleap/pricing) (data checked 21 Oct 2026), [Capterra](https://www.capterra.com/p/234256/ggLeap/) (2026-12-31) |
| Nexudus (coworking, for comparison) | Coworking starter $239/mo per location (up to 75 active users); growth from $349/mo per location; white-label add-on $150/mo | Per-location pricing for member-based spaces | [PulseSignal](https://getpulsesignal.com/pricing/nexudus) (read from nexudus.com, last checked 2026-12-28) |
| "Pandora" | Not found | — | Searches returned Pandora FMS (IT monitoring) and other unrelated products. No gaming-center product called Pandora with public pricing was identified. |
| ROLLER, VenueSumo, CenterEdge | Custom quote (per the strategy note) | Family entertainment centers | [[VenueOps - Market and Audience]] |

**What this means:** venue software is cheap. A 40-PC center pays about $100/mo on iCafeCloud ($2.50 × 40) or $280/mo on Smartlaunch base ($7 × 40). Per-location tools like Nexudus charge $239–$349/mo. So $299 per branch per month is in line with per-location pricing, but a **$25,000 setup fee is roughly 7 years of a $299/mo subscription** and far above normal setup costs. It can only be justified as a custom deployment for a multi-branch group.

### 4.4 Packaging and pricing suggestions (for Amir to sign off)

| Package | Setup | Monthly | Includes | Compared with proposed price |
|---|---|---|---|---|
| **Founding Venue Partner** (multi-branch, 3+ branches; 5 slots) | $25,000 | $299/branch/mo, locked 24 months | Deployment across branches, data migration, branding, staff training, priority on v2 AI features | **Same price as proposed, but limited to groups with 3+ branches** |
| **Branch Pilot** (1–2 branches) | $5,000 onboarding | $299/branch/mo | Standard deployment of the current product; upgrade path to founding terms if they add branches | New. Below the July $25K floor, so Amir needs to decide if that floor applies to product onboarding |
| **Enterprise / Franchise** | From $40,000, up to about $95,000 | About $2,000/mo SLA | White-label, custom POS/ERP integration, franchise reporting | Same as [[VenueOps - Market and Audience]] |
| AI Yield & Retention add-on | — | +$199/branch/mo | v2 AI features | Only once v2 AI ships (Q2 2027) |

Example year-1 cost for a 5-branch group: $25,000 + 5 × $299 × 12 = **$42,940**. The same group on Smartlaunch at $7/PC, assuming about 77 stations per branch (385 ÷ 5), would pay about 385 × $7 × 12 = **$32,340**. On iCafeCloud at $2.50/PC it would be about **$11,550**. VenueOps wins on mixed station types, multi-branch wallets and SMS CRM, not on price.

## 5. GULFTECH Media

### 5.1 Ideal customer profiles

| | ICP A: Niche or B2B media network (primary) | ICP B: Creator collective or multi-creator brand | ICP C: Association or academy |
|---|---|---|---|
| Firmographics | Media company or publisher with several shows or channels, sponsors, 50K+ audience | Group of creators who want one owned destination | Professional body or training provider with many instructors |
| Buyer | Founder/CEO, Head of Content, Digital Media Director | Collective lead, community lead | Head of education or membership |
| Pains | Depends on YouTube reach and monetization; per-subscriber OTT fees; no direct sponsor sales tools | Revenue split between creators is manual | Needs owned video, memberships and sponsor placements |
| Triggers | Demonetization, sponsor deal, funding round, platform migration | Growth beyond one platform | Moving courses or events online |

### 5.2 Market size (as cited in the strategy notes)

- Global OTT video market: $333.92B in 2026 ([[GULFTECH Media - Market and Audience]], citing Mordor Intelligence). This is the whole streaming market, not the white-label platform segment. No sourced figure for white-label OTT platform spend was found.

### 5.3 Competitors and pricing

| Competitor | Published pricing | Positioning | Source (checked) |
|---|---|---|---|
| Uscreen | $49/mo (100 subscriber limit, no subscriber fee); $149/mo + $1.99 per subscriber; $449/mo + $0.99 per subscriber | Membership platform for creators | [uscreen.tv/pricing](https://www.uscreen.tv/pricing/) (2026-12-31) |
| Vimeo OTT | Starter: $1 per subscriber/month + 10% of one-time purchases; Enterprise: annual agreement, price not published | Subscription video for creators and brands | [vimeo.com/ott/pricing](https://vimeo.com/ott/pricing), [Vimeo Help Center](https://help.vimeo.com/hc/en-us/articles/12425768622481-Vimeo-OTT-pricing-breakdown) (2026-12-31) |
| Muvi One | Yearly billing: Standard $299/mo, Professional $1,099/mo, Enterprise $2,900/mo, Ultimate on request. Monthly billing: $339, $1,274, $3,315 | White-label OTT with apps | [muvi.com/pricing](https://www.muvi.com/pricing/) (2026-12-31) |
| Brightcove | Quote-based. AWS Marketplace 12-month listings reported by Muvi: Video Cloud $12,000, Beacon $50,000, Video Marketing Suite $105,000 | Enterprise video | [Muvi on Brightcove pricing](https://www.muvi.com/blogs/brightcove-pricing-and-alternatives/) (2026-12-31; third-party report of the AWS listing) |
| Kaltura | Media Services $20 annual base fee plus usage; Video Portal and enterprise products by quote | Enterprise and education video | [Muvi on Kaltura pricing](https://www.muvi.com/blogs/kaltura-pricing-explained/) (2026-12-31) |

**What this means:** self-serve OTT tools cost $49 to about $3,300 a month. Enterprise platforms run from about $12K to $105K a year. A $35K setup plus $1,500/mo (**$53,000 in year 1**) sits at the enterprise end. It fits funded media networks that want ownership and multi-creator features, not solo creators.

### 5.4 Packaging and pricing suggestions (for Amir to sign off)

| Package | Setup | Monthly | Includes | Compared with proposed price |
|---|---|---|---|---|
| **Founding Network** (3 slots, client-funded) | $35,000 | $1,500/mo | White-label setup, branding, catalog and YouTube migration, managed hosting; v2 AI studio added when shipped | **Same as proposed** |
| **Founding Network, staged payment** | $35,000 split: deposit at signing, rest at milestones (for example Laravel 12 upgrade, migration, launch) | $1,500/mo from launch | Same scope; lets the deposit fund the modernization work | Same total; payment timing only |
| **Enterprise full ownership** | $65,000–$150,000 | $3,000–$5,000/mo | Source license, custom apps, SLA | Same as [[GULFTECH Media - Market and Audience]] |
| Optional Web3 add-on | +$15,000 | — | Re-enable wallet login, token and governance features | Same as the market note. Sell only as a future add-on. |
| Revenue-share hybrid | $25,000 | 5% of net platform revenue for 24 months | Lower upfront for early media startups | From the market note. Optional; adds collection and reporting work. |

Year-1 comparison: Muvi Enterprise on yearly billing is $2,900 × 12 = **$34,800**. Uscreen at $449/mo + $0.99 per subscriber reaches about **$17,268/yr at 1,000 subscribers** and about **$64,788/yr at 5,000 subscribers**. GULFTECH Media's flat fee becomes cheaper than per-subscriber pricing only at larger audiences, and its real advantage is multi-creator support, the ads manager and ownership.

## 6. How to sell

### 6.1 Channels, in priority order

1. **Warm network.** Start with the July "Warm Network Audit": list the 50 most successful people Amir knows and ask each for introductions ([[Target Audiences]]). [[Reality Check]] concludes warm, relationship-based sales are the only realistic path to $500K.
2. **Amir's personal brand as "Client Zero".** Publish build-in-public posts and teardowns on LinkedIn: how an external AI operator runs the oxintech.com catalog, and what running 5 branches and 385 stations taught about venue operations. [[Gap Analysis]] names visibility avoidance as a gap and recommends the "Client Zero" strategy.
3. **Case studies.** OxinGame for VenueOps, oxintech.com for Agentic Commerce, TodaysCrypto for GULFTECH Media. Use aggregate numbers only, no customer personal data. For TodaysCrypto, do not name channels or sponsors publicly until Amir confirms permission ([[GULFTECH Media - Sweden Case Study]]).
4. **Partnerships.** E-commerce agencies and ERP/payment integrators (Commerce); sim-racing hardware resellers and venue fit-out firms (VenueOps); podcast and video production studios, Dubai Media City and twofour54 (Media).
5. **Dubai/GCC events.** Industry events, founder communities (DIFC Innovation Hub, Hub71) and gaming/esports events named in the product notes. Use them for meetings, not booths.
6. **Targeted outbound** to named accounts, with a specific observation about their business. Treat this as a support channel, not the main one.

### 6.2 Sales motion and steps

1. **Intro or referral** from the warm network.
2. **30-minute discovery call**: current tools, manual work, branches or SKUs, budget, timeline.
3. **Demo** using the live deployment plus the concept screens (see 6.3).
4. **Paid Diagnostic ($5,000)** for larger or less certain buyers; optional for warm referrals.
5. **Three-option proposal** ([[Products and Services]]): a base option, the recommended package, and a premium option. Never discount; reduce scope instead ([[Revenue Strategy]]).
6. **Founding-partner agreement**: setup fee, monthly fee locked for 24 months, roadmap commitments with dates, and what happens if a v2 feature slips.
7. **Delivery and case study**, then ask for referrals.

### 6.3 Demo strategy

- Show the **real product first**: the live admin of oxintech.com, the VenueOps dashboard at OxinGame, and the Media viewer, studio and ads manager.
- Show the **15 concept screens** (the site-demo JPG files in Projects/GULFTECH/Demos/assets/) second, clearly labeled "Concept — planned for 2027". Several of them show AI features (admin copilot, AI insights, AI creator studio) and the Web3 module that are not built.
- For Agentic Commerce, a recorded walkthrough of the external AI operator doing catalog or campaign work shows the workflow without claiming the AI is built in.
- Record one 3-minute narrated demo per product.

### 6.4 Selling the built product now while pre-selling v2

- Lead with what works today and the proof numbers. Present v2 as a roadmap with quarters, taken from the product roadmaps.
- Founding partners get v2 features included as they ship, a locked monthly rate, and input on priorities. That is the reason to buy early.
- Put roadmap dates and remedies in the contract, so a delay does not become a refund dispute.
- Fix the known production issues before onboarding outside clients, especially the VenueOps stuck jobs and disabled scheduler, and the Commerce stock lock and Laravel upgrade.

### 6.5 Objections and answers

| Objection | Answer |
|---|---|
| "Is the AI live today?" | "The core product is live in production. The AI features are planned for 2027 and are included for founding partners as they ship." Then show the roadmap. |
| "Shopify / Uscreen / iCafeCloud is cheaper." | "Yes, on monthly fees alone. You are paying for migration, custom work, ownership and no per-unit fees. Here is the 3-year comparison." Show the numbers honestly. |
| "Why pay $25K setup for venue software?" | Offer the Branch Pilot for small venues. For groups, show multi-branch migration, branding and training included. |
| "Can we own the code?" | Offer the Enterprise license. Define what "ownership" includes before quoting. |
| "You're a small team." | "I'm a 15-year CTO and I architect your system myself, with vetted specialists under my supervision" ([[Company Structure]]). |
| "Can you show references?" | Show Client Zero deployments and aggregate metrics. Name clients only with permission. |
| "What if AI makes mistakes?" (v2) | Approval gates, guardrails and rollback are part of the v2 plan; say they are planned, not built. |

### 6.6 Proof assets to build

1. Three one-page case studies: oxintech.com, OxinGame VenueOps, TodaysCrypto (anonymized where needed).
2. One 3-minute demo video per product.
3. A 3-year cost comparison sheet per product against the competitors above.
4. A founding-partner one-pager per product with scope, price, roadmap dates and slots.
5. A proposal template with three options.
6. A simple CRM or pipeline sheet ([[Gap Analysis]]).

## 7. First 90 days (January–March 2027)

Targets are suggestions. They follow the July funnel ratios: about 100 conversations → 50 proposals → 10 deals ([[Revenue Strategy]]), adjusted for product deployments.

| Period | Actions | Numbers |
|---|---|---|
| Days 1–30 | Warm Network Audit messages; publish 3 Client Zero posts; finish the 3 case studies and 3 demo videos; fix blocking production issues; set up the pipeline sheet | 50 warm messages; 15 discovery calls; 3 Diagnostics sold or offered |
| Days 31–60 | Demos for qualified leads; partner conversations; one small Dubai roundtable or meetup talk | 10 demos; 5 proposals; 3 partner conversations |
| Days 61–90 | Close founding partners; ask every closed client for 2 referrals | 2–3 founding deals signed |

**Revenue math for the first 90 days (suggested target):**

| Deal | Count | Setup revenue | Notes |
|---|---|---|---|
| Agentic Commerce Founding Partner | 1–2 | $25,000–$50,000 | Priority #1 |
| VenueOps Founding Venue Partner (3+ branches) | 1 | $25,000 | Or 1–2 Branch Pilots at $5,000 |
| GULFTECH Media founding deposit | 0–1 | about $10,000–$17,500 | Deposit only; full $35K over milestones |
| Diagnostics | 2–3 | $10,000–$15,000 | Credited toward setup if converted |
| **Total signed in 90 days** | | **about $70,000–$110,000** | About 14–22% of $500K |

Monthly fees add roughly $1,200–$4,000/mo once clients launch.

**Path to $500K over 2027 (illustrative, setup fees plus first-year monthly fees):**

| Source | Deals | Approx. revenue |
|---|---|---|
| Agentic Commerce ($25K + $1.2K/mo) | 4 | about $157,600 |
| VenueOps founding groups ($25K + $299/branch/mo, assume 4 branches) | 4 | about $157,400 |
| GULFTECH Media ($35K + $1.5K/mo) | 2 | about $106,000 |
| Studio services and diagnostics | 3–4 | about $80,000–$100,000 |
| **Total** | | **about $500K–$520K** |

This needs about 11–14 closed deals in the year. At a 20% close rate on proposals, that means about 55–70 proposals and a steady flow of discovery calls. It is ambitious; [[Reality Check]] calls even mid-ticket volume "highly unlikely" without warm relationships.

## 8. Open questions for Amir

1. Do you approve the founding-partner prices (Commerce $25K + $1.2K/mo, VenueOps $25K + $299/branch/mo, Media $35K + $1.5K/mo)?
2. Should the VenueOps $25K founding offer be limited to groups with 3+ branches, with a $5K Branch Pilot for smaller venues?
3. Does the July "$25,000 minimum project" rule apply to product onboarding fees, or only to custom projects?
4. Should the lower SaaS tiers (Commerce $799/mo, VenueOps $299/mo single venue) stay unpublished until v2 ships?
5. What does "code ownership" include in each package, and what does the source license cost?
6. Can OxinGame, oxintech.com and TodaysCrypto be named publicly as case studies? Can any TodaysCrypto channels or sponsors be named?
7. Which product pages and concept screens go live first, and will every AI concept screen carry a "planned for 2027" label?
8. What delivery capacity (contractors) is available if two or three deployments run at the same time?
9. Is the $500K target for calendar 2027, or for a six-month window as in the July plan?
10. Who hosts client deployments, and are hosting and video bandwidth passed through at cost?

## Sources

- Strategy notes: [[GULFTECH - Product Portfolio Overview]], [[GULFTECH - Website Product Pages Plan]], [[Agentic Commerce - Market and Audience]], [[Agentic Commerce - Roadmap]], [[VenueOps - Market and Audience]], [[VenueOps - Roadmap]], [[GULFTECH Media - Market and Audience]], [[GULFTECH Media - Roadmap]], and the website presentation notes.
- Audits: [[Agentic Commerce - Operations and Known Issues (2026-12-31)]], [[VenueOps - Metrics Snapshot (2026-12-31)]], [[VenueOps - Operations and Known Issues (2026-12-31)]], [[GULFTECH Media - Sweden Case Study]], [[GULFTECH Media - Web3 and Revenue Model]].
- July 2026 plan: [[Target Audiences]], [[Products and Services]], [[Revenue Strategy]], [[Reality Check]], [[Gap Analysis]], [[Company Structure]].
- Competitor pages are linked in the tables above.

---
Back to [[GULFTECH]]

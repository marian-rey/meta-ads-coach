# The 2026 Rulebook — Meta's Ad Stack, Creative, CAPI, Learning Phase

The opinions baked into this skill. Each rule has a *why* and a *what changes if you ignore it*.

For a dated changelog of recent updates (GEM, ARM, Advantage+ defaults, engage-through attribution, AEM removal, etc.), see `2026-updates.md`.

---

## 1. Meta's ad stack — four named systems

When the skill says "Andromeda," it's shorthand for the whole 2026 stack. The systems and what each one does:

| System | Shipped | Role |
| --- | --- | --- |
| **GEM** | Nov 10, 2025 | LLM-scale foundation model. Distills knowledge into downstream rankers. The "brain." |
| **Lattice** | Mar 2025 | Unified ranker across objectives. |
| **Andromeda** | Full Oct 2025 (announced Dec 2024) | Retrieval engine. Reads creative via computer vision + semantic analysis. |
| **ARM** | Mar 31, 2026 (rolling) | Adaptive inference. Moves user evaluation from per-ad to per-request (one user evaluation per scroll). |

Meta announced **Andromeda** on its Engineering Blog on December 2, 2024, then rolled it out gradually through 2025, with full global deployment across most objectives and placements by October 2025. **GEM** layered on top in November 2025. **ARM** began rollout March 2026.

**No "Andromeda 2" exists.** GEM + ARM are the named successors.

Before this stack, targeting controls (interests, lookalikes, narrow segments) carried most of the decision. After it, **the creative carries most of the decision** and targeting is largely a starting hint. Audience signal that's too narrow now actively starves the model — ARM in particular penalizes it.

**What changes operationally:**
- Creative diversity drives performance more than audience setup.
- Andromeda assigns each creative an **Entity ID** based on semantic + visual similarity. Creatives that score > ~60% similarity collapse into one Entity, so near-duplicates compete with themselves and suppress retrieval.
- Effective ad lifespan compressed from 6–8 weeks (pre-Andromeda) to **2–4 weeks**.
- One ad set with 25 diverse creatives outperforms five ad sets with 5 each by ~17% on conversions (per agency case studies).
- Server-side tracking (CAPI) directly affects retrieval quality. Pixel-only setups now get a quality-score penalty.
- Conversion event *quality* now feeds back into GEM. Optimizing on an ambiguous event ("MessageSent" with no qualification, "Lead" with no `LeadQualified` follow-up) makes the algo extremely efficient at the wrong thing.

**What it means for diagnostics:**
- "Why isn't my ad spending?" — increasingly answered by "your creative is too similar to existing high-performing ads and Andromeda collapsed it."
- "Why is my ROAS dropping?" — increasingly answered by "your audience pool is fine, your creative pool got stale and Andromeda has nothing fresh to retrieve."
- "Why are my interest-stacked ad sets dying?" — increasingly answered by "ARM optimizes globally per user per scroll; your narrow stack starves it."

---

## 2. Creative rules (post-Andromeda / GEM / ARM)

- **Volume:** 8–12 distinct concepts per campaign minimum. Active rotation, not "make one and pray."
- **Variation must be meaningful.** Visual, audio, or structural. Not "same image, new headline." Andromeda flattens those into a single entity.
- **Lifespan:** plan a 2-week refresh cadence. Build a 4-week pipeline of concepts in advance.
- **Format diversity:** mix UGC + studio + motion graphics + still + carousel. Single-format accounts get punished as creative ages.
- **Native-to-placement:** Reels-native vertical creative outperforms repurposed horizontal in Reels by a large margin. CPC ~26% cheaper on Reels in 2026, and that gap is creative-fit-driven.
- **First 3 seconds:** highest leverage. Open with face / product / hook line. Logo and slow B-roll openings are CTR-killers.
- **UGC consistently outperforms polished studio** for performance objectives — 43% of top-performing Meta ads in 2026 feature UGC (vs 31% in 2024). Polished studio still wins for awareness.
- **AI vs human creative:** AI-generated creative runs ~12–18% higher CTR than human-made in tested cohorts, but **loses ~8% CVR above ~$100 AOV** — keep human creative on high-AOV products. Below $100 AOV, AI iteration wins on volume + CPA.
- **AI disclosure is mandatory (June 1 2026).** Meta now runs proactive AI classifiers; "Undisclosed AI Content" is the #3 rejection category. Toggle the label in Ads Manager.

**Anti-patterns that look like diversity but aren't:**
- Same hero image, different headlines → one entity.
- Same video, different captions → one entity.
- Same talent, same outfit, same setting, different script → close enough to collapse.

**Real diversity:**
- Same offer expressed via UGC review + studio explainer + carousel + motion-graphic data viz + meme-format = 5 distinct entities, all eligible for retrieval.

---

## 3. Learning phase math

Meta needs **~50 optimization events per ad set per 7 days** to exit the learning phase. Until then, performance is unstable and CPAs run 20–50% higher than post-learning.

**The budget floor formula:** `daily_budget ≥ 7 × target_CPA`.

Examples:
- Target CPA = $25 → daily budget ≥ $175 per ad set.
- Target CPA = $80 → daily budget ≥ $560 per ad set.

If the math doesn't work, three options:
1. **Raise the budget** to clear the floor.
2. **Lower the CPA target** (and accept lower-quality / higher-volume conversions).
3. **Optimize for an earlier funnel event** (e.g. Add-to-Cart instead of Purchase) where event volume is naturally higher, then attribute back to Purchase via CAPI.

**Anti-patterns:**
- 6 ad sets with $30/day each, target CPA $40 → none can hit 50 events/week. Always Learning Limited. Consolidate into 1–2 ad sets at $90–180/day.
- Significant edits every few days → constantly restarts learning. Batch edits; let ad sets run 7+ days untouched.

**What counts as a "significant edit":**
- Budget change > 20%
- Bid strategy change
- New / removed audiences
- New / removed creative
- Schedule change

What does *not* trigger relearning: ad name, ad copy text changes (small), tracking parameter changes.

---

## 4. CAPI is mandatory in 2026

- Browser-based pixel tracking misses **15–30% of conversions** in 2026 due to iOS, ad blockers, and consent banners. Up from "10–20%" we cited in 2024.
- CAPI sends events server-side and is now the baseline. Pixel-only accounts get a quality penalty in retrieval.
- **CAPI Easy Button** (Apr 2026) — one-click implementation inside Events Manager. No server, no developer. Use this if user has no engineering resources.
- For custom events / offline conversions / multi-platform routing, use server-side implementation (CAPI Gateway, server-side GTM, custom).

**Event Match Quality (EMQ) — 2026 floors:**
- Score from 0–10. Reflects how much hashed identifying data accompanies each event.
- **6.0 = acceptable floor.** Below this, retrieval suffers materially.
- **8.0 = great.** The target.
- **9+ = elite.** Moving from 7 → 9+ correlates with **−18 to −25% CPA and +20 to +30% ROAS** in DTC accounts.
- Improve by sending: hashed email, hashed phone, hashed first + last name, gender, DOB, city, state, ZIP, IP, user agent, FBP/FBC cookies, external ID. Pixel-only typically scores 3.5–5.0; enriched CAPI 7.5–9.0.
- Each unique identifier adds roughly 1 EMQ point (rough heuristic).

**Deduplication:**
- Send the same `event_id` from both pixel and CAPI.
- Same `event_name`, same `event_time` (within 5 min tolerance).
- Without dedup, Meta double-counts and reported conversions become unusable.

---

## 5. Campaign structure (2026 defaults)

**Advantage+ is now the default for Sales, App, and Leads.** Meta is removing the manual toggle through 2026. Default in, opt out if you have a specific reason.

- **Advantage+ Sales** (renamed from Advantage+ Shopping) — for ecom prospecting + retargeting.
- **Advantage+ Leads** — −14% CPL, −10% qualified CPL vs manual per Meta. Use it.
- **ABO for testing.** Equal-budget ad sets isolate variables for clean comparison. Still useful for creative tests.
- **Advantage+ Campaign Budget for scaling.** Reallocates between proven ad sets faster than a human can. Tolerates **+30–50%** budget jumps because cross-ad-set reallocation absorbs the shock.
- **Fewer broader ad sets.** Andromeda + ARM need concentrated signal. 2–3 well-funded ad sets > 10 small ones.
- **Existing Customer cap 10–20%** on Advantage+ campaigns to prevent over-targeting your existing list and force prospecting.
- **Audience overlap** between ad sets inflates CPM 15–35%. Use the Audience Overlap tool monthly.

**The standard rollout:**
1. Start with **Advantage+ Sales** (ecom) or **Advantage+ Leads** (lead gen) for prospecting.
2. Add a **dedicated retargeting campaign** with frequency caps (don't let it eat the warm pool).
3. Run a **creative testing campaign** in ABO with $50–100/day per ad set, $50/day per concept.
4. Move winners into the scaling Advantage+ campaign.

---

## 6. Scaling rules

**Vertical (increase the budget on a working campaign):**
- **+20% every 48–72 hours** on standard ad sets. Larger jumps reset learning.
- **+30–50% tolerated on Advantage+ Campaign Budget** — cross-ad-set reallocation absorbs the shock.
- Sustainable up to ~3× starting daily budget. Beyond that, audience saturation kicks in; switch to horizontal scale or invest in creative.

**Horizontal (duplicate the winner):**
- Duplicate the ad set; change **one variable** (typically targeting).
- The duplicate is a fresh learning phase — budget it to hit 50 events/week from day 1.
- Don't duplicate "to spend more." That's vertical scaling in disguise.

**The new dominant scaling lever:** **creative volume**, not budget pump. Shipping 15+ new creatives per week beats +20% budget at the same spend in ~70% of 2026 case studies.

**Bid strategy ladder:**
1. **Lowest Cost** while testing and during the learning phase. Default.
2. **Cost Cap** once you have 50–100 conversions. Set cap 10–20% above current average CPA. Holds CPA stable while scaling.
3. **Bid Cap** only for high-competition verticals (finance, real estate, SaaS) where individual auction prices need a hard ceiling.

---

## 7. The kill rule

Spend reaches 3× target CPA on a single ad/ad set with zero conversions → **kill it**. The funnel has a structural problem (creative, offer, LP, audience). No additional learning time changes that.

Secondary rules:
- Day 1–2: ignore the numbers.
- Day 3–5: if CTR < 50% of account average AND link clicks > 50 with 0 conversions → it's the LP / offer.
- Day 5–7: if CPA > 150% of target with ≥ 10 conversions and not trending down → reassess.
- Day 7+: if still Learning Limited with < 50 events/week → math doesn't work.

---

## 8. Common rejections + how to avoid them

In order of frequency in 2026:

1. **Undisclosed AI content.** Up to #3 rejection category (~14%) post the June 2026 enforcement update. Toggle AI disclosure in Ads Manager.
2. **Personal attributes.** "You" + reference to age, weight, health condition, ethnicity. Use "people who…" instead of "you who…"
3. **Before/after imagery** in health, fitness, finance, beauty. Often disallowed even with disclaimers.
4. **HEC (Housing, Employment, Credit) miscategorization.** Real estate, fin-services, BNPL must use Special Ad Categories. Meta's AI classifiers scan pre-impression; miscategorized ads cause account restriction.
5. **Unrealistic / misleading claims.** "Lose 20 lbs in a week" → reject. Be conservative.
6. **Restricted categories without certification** (financial products, alcohol, gambling, etc.).
7. **Landing page mismatches.** Ad says X, LP doesn't show X within 3 seconds → reject.

When an ad is rejected, request manual review with a polite, factual appeal. Track the appeal trail per account. Consistent rejections in a category = bring in a Meta rep.

---

## 9. What's overrated in 2026

Things you don't need to obsess over post-Andromeda / GEM / ARM:

- **Lookalike audience stacking.** Mostly noise. Use Advantage+ Audience or 1–2% LAL on your highest-value seed.
- **Interest layering.** Andromeda + ARM decode intent from creative; layered interests now actively constrain learning.
- **Manual AEM event prioritization.** **The tab is gone** (removed June 2025). Stop trying to reorder. Focus on EMQ instead.
- **Dayparting** for most consumer accounts. Meta's pacing handles this better than manual rules.
- **A/B testing minor copy variations.** Variation must be structural to register.
- **"Best time to post"** logic on paid. Not relevant for paid amplification.

Don't waste the user's time on these. Reroute to creative + measurement.

---

## 10. The user's own account is the only real benchmark

External benchmarks (CPM, CPC, ROAS by industry) are sanity checks. The real comparison is the same account 28 days ago, 90 days ago, same period last year. Frame every finding against the user's history first; only reach for industry benchmarks when needed to anchor "is this normal?"

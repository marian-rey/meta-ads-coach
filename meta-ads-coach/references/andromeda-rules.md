# The 2026 Rulebook — Andromeda, Advantage+, CAPI, Learning Phase

The opinions baked into this skill. Each rule has a *why* and a *what changes if you ignore it*.

---

## 1. Andromeda has changed the job

In March 2026 Meta rolled out **Andromeda**, an AI-driven ad retrieval system that reads creative with computer vision + semantic analysis to predict user-creative match. Before Andromeda, targeting controls (interests, lookalikes, narrow segments) carried most of the decision. After Andromeda, **the creative carries most of the decision** and targeting is largely a starting hint.

**What changes:**
- Creative diversity now drives performance more than audience setup.
- Andromeda assigns each creative an **Entity ID** based on semantic + visual similarity. Creatives that score > ~60% similarity collapse into one Entity, so near-duplicates compete with themselves and suppress retrieval.
- Effective ad lifespan compressed from 6–8 weeks (pre-Andromeda) to **2–4 weeks**.
- One ad set with 25 diverse creatives outperforms five ad sets with 5 each by ~17% on conversions (per agency case studies).
- Server-side tracking (CAPI) directly affects retrieval quality. Pixel-only setups now get a quality-score penalty.

**What it means for diagnostics:**
- "Why isn't my ad spending?" — increasingly answered by "your creative is too similar to existing high-performing ads and Andromeda collapsed it."
- "Why is my ROAS dropping?" — increasingly answered by "your audience pool is fine, your creative pool got stale and Andromeda has nothing fresh to retrieve."

---

## 2. Creative rules (post-Andromeda)

- **Volume:** 8–12 distinct concepts per campaign minimum. Active rotation, not "make one and pray."
- **Variation must be meaningful.** Visual, audio, or structural. Not "same image, new headline." Andromeda flattens those into a single entity.
- **Lifespan:** plan a 2-week refresh cadence. Build a 4-week pipeline of concepts in advance.
- **Format diversity:** mix UGC + studio + motion graphics + still + carousel. Single-format accounts get punished as creative ages.
- **Native-to-placement:** Reels-native vertical creative outperforms repurposed horizontal in Reels by a large margin. CPC ~26% cheaper on Reels in 2026, and that gap is creative-fit-driven.
- **First 3 seconds:** highest leverage. Open with face / product / hook line. Logo and slow B-roll openings are CTR-killers.
- **UGC consistently outperforms polished studio** for performance objectives. Polished studio still wins for awareness.
- **AI-generated content must be disclosed** (since March 2026). Undisclosed AI-modified content is one of Meta's top rejection reasons in 2026.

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

- Browser-based pixel tracking misses > 50% of conversions due to iOS, ad blockers, and consent banners.
- CAPI sends events server-side and is now the baseline. Pixel-only accounts get a quality penalty in Andromeda's retrieval.
- **One-click CAPI** (released April 2026) — zero-config option in Events Manager. No server, no developer. Use this if user has no engineering resources.
- For custom events / offline conversions / multi-platform routing, use server-side implementation (CAPI Gateway, Stape, custom server).

**Event Match Quality (EMQ):**
- Score from 0–10. Reflects how much hashed identifying data accompanies each event.
- Improve EMQ by sending: hashed email, hashed phone, hashed first name + last name, IP, user agent, FBP/FBC cookies, external ID.
- **EMQ ≥ 8.0 = 15–25% more attributed conversions** than EMQ < 6.0.
- Each unique identifier added is worth roughly 1 EMQ point (rough heuristic).

**Deduplication:**
- Send the same `event_id` from both pixel and CAPI.
- Same `event_name`, same `event_time` (within 5 min tolerance).
- Without dedup, Meta double-counts and reported conversions become unusable.

---

## 5. Campaign structure (2026 defaults)

- **ABO for testing.** Equal-budget ad sets isolate variables for clean comparison.
- **CBO / Advantage+ Campaign Budget for scaling.** Meta's algorithm reallocates between proven ad sets faster than a human can.
- **Fewer broader ad sets.** Andromeda needs concentrated signal. 2–3 well-funded ad sets > 10 small ones.
- **Existing Customer cap 10–20%** on Advantage+ campaigns to prevent over-targeting your existing list and force prospecting.
- **Audience overlap** between ad sets inflates CPM 15–35%. Use the Audience Overlap tool monthly.

**The standard rollout:**
1. Start with **Advantage+ Shopping Campaign (ASC)** or Advantage+ Audience for prospecting.
2. Add a **dedicated retargeting campaign** with frequency caps (don't let it eat the warm pool).
3. Run a **creative testing campaign** in ABO with $50–100/day per ad set, $50/day per concept.
4. Move winners into the scaling ASC.

---

## 6. Scaling rules

**Vertical (increase the budget on a working campaign):**
- **+20% every 48–72 hours.** Larger jumps reset learning.
- Sustainable up to ~3× starting daily budget. Beyond that, audience saturation kicks in.

**Horizontal (duplicate the winner):**
- Duplicate the ad set; change **one variable** (typically targeting).
- The duplicate is a fresh learning phase — budget it to hit 50 events/week from day 1.
- Don't duplicate "to spend more." That's vertical scaling in disguise.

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

1. **Undisclosed AI content.** Add the AI disclosure in Ads Manager.
2. **Personal attributes.** "You" + reference to age, weight, health condition, ethnicity. Use "people who…" instead of "you who…"
3. **Before/after imagery** in health, fitness, finance, beauty. Often disallowed even with disclaimers.
4. **Unrealistic / misleading claims.** "Lose 20 lbs in a week" → reject. Be conservative.
5. **Restricted categories without certification** (financial products, alcohol, gambling, etc.).
6. **Landing page mismatches.** Ad says X, LP doesn't show X within 3 seconds → reject.

When an ad is rejected, request manual review with a polite, factual appeal. Track the appeal trail per account. Consistent rejections in a category = bring in a Meta rep.

---

## 9. What's overrated in 2026

Things you don't need to obsess over post-Andromeda:

- **Lookalike audience stacking.** Mostly noise. Use Advantage+ Audience or 1–2% LAL on your highest-value seed.
- **Interest layering.** Andromeda decodes intent from creative; layered interests now constrain learning.
- **Dayparting** for most consumer accounts. Meta's pacing handles this better than manual rules.
- **A/B testing minor copy variations.** Variation must be structural to register with Andromeda.
- **"Best time to post"** logic on paid. Not relevant for paid amplification.

Don't waste the user's time on these. Reroute to creative + measurement.

---

## 10. The user's own account is the only real benchmark

External benchmarks (CPM, CPC, ROAS by industry) are sanity checks. The real comparison is the same account 28 days ago, 90 days ago, same period last year. Frame every finding against the user's history first; only reach for industry benchmarks when needed to anchor "is this normal?"

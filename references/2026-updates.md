# 2026 Updates — what Meta shipped after Andromeda

Dated changelog of changes between **November 2025** and **June 2026** that affect how you run accounts. Read this when the user references a recent change, or when something feels "different from last quarter."

The skill's core operating principles (CAPI mandatory, creative is targeting, learning phase = 50 events/week, +20% scaling, kill rule at 3× CPA) are unchanged. The updates below add to them.

---

## Nov 10, 2025 — GEM (Generative Ads Recommendation Model)

Meta Engineering published "Meta's Generative Ads Model (GEM): The Central Brain Accelerating Ads Recommendation AI Innovation."

- **What it is:** LLM-scale foundation model that sits *above* the ranking stack and distills knowledge into downstream models (Lattice, Andromeda, vertical rankers). Think of it as the "brain" Meta now uses to teach everything below it.
- **Reported impact:** +5% conversions on Instagram, +3% on Facebook Feed. Meta says Q3 2025 improvements doubled those gains.
- **What this changes for you:** GEM consumes more contextual signal per impression than Andromeda did alone. **Conversion event quality matters more than ever** — ambiguous events ("MessageSent" without qualification, "Lead" with no `LeadQualified` follow-up) actively slow the brain's learning.
- **What it doesn't change:** the operational rules. Same kill rule, same learning-phase math, same creative volume.

Source: [engineering.fb.com — GEM](https://engineering.fb.com/2025/11/10/ml-applications/metas-generative-ads-model-gem-the-central-brain-accelerating-ads-recommendation-ai-innovation/)

---

## Mar 31, 2026 — ARM (Adaptive Ranking Model)

Meta Engineering published "Meta Adaptive Ranking Model: Bending the inference scaling curve."

- **What it is:** new ranking architecture that replaces "one-size-fits-all" inference with dynamic request routing. Critically, it moves user profiling **from per-ad to per-request** — one user evaluation per scroll, not per candidate ad.
- **Reported impact:** +3% conversions, +5% CTR on early Instagram tests. Meta calls Instagram launch "the first milestone" — phased rollout through 2026.
- **What this changes for you:** narrow detailed-targeting now hurts more than it did under Andromeda alone. ARM optimizes globally per user per scroll; over-constraining the audience starves the model. **Broad + Advantage+ Audience beats stacked interests in >90% of DTC accounts.**

Source: [engineering.fb.com — ARM](https://engineering.fb.com/2026/03/31/ml-applications/meta-adaptive-ranking-model-bending-the-inference-scaling-curve-to-serve-llm-scale-models-for-ads/)

---

## The 2026 stack — what's actually running under the hood

```
GEM        (Nov 2025) — foundation / brain
Lattice    (Mar 2025) — unified ranker
Andromeda  (full Oct 2025) — retrieval
ARM        (Mar 2026, rolling) — adaptive inference
```

When the skill says "Andromeda," it's shorthand for the whole stack. The operational implications are the same: creative carries most of the decision, signal quality drives retrieval, narrow targeting starves the model.

**No "Andromeda 2" exists.** Anyone calling GEM or ARM that is using informal shorthand.

---

## Rolling 2026 — Advantage+ is becoming the default

Meta is removing the manual-vs-Advantage+ toggle for **Sales, App, and Leads** objectives. Advantage+ is on by default with an on/off switch — not mandatory yet, but the visual real estate flipped. Began as a test, expanding through 2026.

- **Advantage+ Sales** — renamed from Advantage+ Shopping. Same product, broader advertiser base.
- **Advantage+ Leads** — globally available. Meta reports −14% CPL and −10% cost per qualified lead vs manual setup. SMS/email lead verification now included.
- **Advantage+ Creative** — Llama 3-powered text generation; image-to-video animation with text/music overlays in select-brand testing; auto-application of logos/brand colors/fonts.
- **Advantage+ Audience** — continues consolidating; manual detailed targeting keeps shrinking.

**What this changes for you:** if you're still defaulting to manual ad-set construction, you're swimming against the current. Default to Advantage+ for Sales / App / Leads. Use manual when you have specific reasons (geo testing, custom audience isolation, regulated category constraint).

Sources:
- [Search Engine Land — Advantage+ default consolidation](https://searchengineland.com/meta-advantage-campaign-setup-leads-campaigns-451713)
- [AdWeek — streamlined Advantage+ campaign setup](https://www.adweek.com/media/meta-tests-streamlined-advantage-campaign-setup/)

---

## March 2026 — click-through vs engage-through attribution split

Meta split click-based attribution into two columns:

- **Click-through attribution** — direct link clicks (the historical default).
- **Engage-through attribution** — social engagements that preceded a conversion: likes, shares, saves, comments.

Reporting in Ads Manager changed. Billing did not. **Many practitioners are misreading the new column split as a CTR drop.** It isn't — it's a reclassification.

**How to read the new columns:**
- If CTR dropped after March 2026 but engage-through conversions filled in the gap → **measurement re-shuffle, not a media problem.**
- If both click-through and engage-through conversions dropped → real performance issue. Run F2 (CPA spike) or F3 (ROAS decay).

Source: [Search Engine Land — engage-through attribution](https://searchengineland.com/meta-introduces-click-and-engage-through-attribution-updates-470629)

---

## April 2026 — CAPI "Easy Button"

Meta shipped one-click CAPI implementation inside Events Manager — no server config, no developer needed. Plus AI-powered pixel enrichment that auto-infers page metadata + product attributes.

- **When to use:** any account on pixel-only. The bar to fix it is now ~5 minutes.
- **When NOT enough:** custom events, offline conversions, multi-platform routing, high-EMQ pursuits — those still need server-side (CAPI Gateway, Stape, custom).
- **EMQ floor:** **6.0 is the new "acceptable" — 8.0 is "great," 9+ is "elite."** Moving from 7→9+ correlates with −18 to −25% CPA.

Source: [AdExchanger — Meta's Easy Button for CAPI](https://www.adexchanger.com/platforms/meta-is-launching-an-easy-button-for-capi/)

---

## June 2025 — AEM event prioritization removed (still surfacing in 2026)

Meta **removed manual AEM event prioritization in June 2025**. The 8-event cap is gone; all eligible events aggregate automatically.

- **Stop:** manually re-ranking AEM events. The tab doesn't exist.
- **Start:** trusting Meta's auto-aggregation. Focus your time on event quality (EMQ, deduplication) instead.

If a user mentions reordering AEM events, gently correct them — this is one of the most common stale-playbook calls in 2026.

Source: [Conversios — AEM removal](https://www.conversios.io/blog/meta-aggregated-event-measurement/)

---

## June 1, 2026 — mandatory AI disclosure label

Any AI-generated visual, synthetic voiceover, AI-modified face/body, or AI-generated video must carry the AI-info label. Meta now runs proactive AI classifiers scanning every ad pre-impression.

**"Undisclosed AI Content" is now the #3 ad rejection category at ~14%.**

- **What to do:** if any frame, voice, or text was AI-generated or AI-modified, toggle the AI disclosure in Ads Manager. The label appears adjacent to "Sponsored," not behind the three-dot menu.
- **Photorealistic humans generated by Meta's AI** must carry the label even when generated inside Meta's own creative tools.

Source: [about.fb.com — GenAI transparency for ads (updated June 1 2026)](https://about.fb.com/news/2025/02/gen-ai-transparency-metas-ads-products/)

---

## March 2026 — health/wellness category tightening

Stricter limits on supplements, weight-loss claims, and diabetes ads. EU and APAC enforcement particularly aggressive.

**HEC (Housing, Employment, Credit) categories** — including all BNPL — must use Special Ad Categories. Meta's AI classifiers proactively scan pre-impression; miscategorized ads cause account restriction.

If the user is in real estate or fin-services, run the Special Ad Categories check in F6/F8 / audit checklist.

Sources:
- [GrowthHQ — 2026 advertising policy overhaul](https://www.growthhq.io/our-thinking/metas-2026-advertising-policy-overhaul-what-global-brands-need-to-know-about-new-ai-disclosure-and-health-content-rules)
- [1ClickReport — 2026 compliance guide](https://www.1clickreport.com/blog/meta-ad-policy-changes-2026-compliance-guide)

---

## Anti-patterns that worked in 2024 but don't work in 2026

Things to stop doing, ranked by how often they show up in audits:

1. **Pixel-only tracking.** Under-reports 15–30% of conversions in 2026. Non-viable as a primary setup.
2. **Manual AEM event prioritization.** Tab is gone. Stop trying to reorder.
3. **Manual interest stacking** (e.g. interest A + interest B + behavior C). ARM penalizes narrow signal harder than Andromeda did. Broad + Advantage+ Audience wins ~90% of comparisons.
4. **Manual lookalike laddering** (1% → 2% → 3% / 5% / 10%). With 30–50% conversion-signal loss, source seeds are skewed. Advantage+ Custom Audience outperforms.
5. **Adding interests to Advantage+ App Campaigns (AAC).** Explicitly discouraged by Meta. Degrades performance.
6. **Frequent budget edits > 20%/day on standard ad sets.** Still resets learning, especially outside Advantage+ Campaign Budget.
7. **Dayparting** for most consumer accounts. Meta's pacing handles this better than manual rules.
8. **A/B testing minor copy variations.** Andromeda + GEM collapse near-duplicates into one entity. Variation must be structural.

---

## What hasn't changed — keep doing this

For reassurance when the user asks "is X still true?":

- **Default attribution window: 7-day click + 1-day view.** No change.
- **Kill rule: 3× target CPA spent with 0 conversions = kill.** Still consensus.
- **Learning phase: 50 events / 7 days / ad set.** Still the threshold.
- **Budget floor: `daily ≥ 7 × target CPA`.** Still the math.
- **Vertical scaling: +20% every 48–72h on standard ad sets.** Advantage+ Campaign Budget tolerates +30–50% jumps because cross-ad-set reallocation absorbs the shock.
- **Creative volume: 8–12 distinct concepts per campaign, 2–4 week lifespan.** Floor raised slightly under GEM but the rule of thumb holds.

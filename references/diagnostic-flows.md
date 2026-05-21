# Diagnostic Flows

Decision trees for the nine most common Meta Ads symptoms. Read the flow that matches the user's complaint, then walk through it with their data.

Notation:
- **→** = ask the user / check the data
- **=>** = conclusion
- *italics* = teaching aside (use when in beginner / intermediate mode)

---

## F1. Learning phase — "Stuck in Learning" / "Learning Limited"

> *Goal: figure out whether the math allows escape, or whether structure is preventing it.*

1. **What's the daily budget on this ad set, and what's the target CPA?**
   - If `daily_budget < 7 × target_CPA` → **structural underfunding**. The ad set physically cannot hit 50 events/week at the desired efficiency. Either raise the budget, lower the CPA target, or consolidate ad sets.
   - If math works, continue.

2. **How many days since the ad set was created or significantly edited?**
   - < 7 days → too early to diagnose. Don't touch.
   - 7–14 days → suspect, continue.
   - 14+ days still in Learning Limited → almost certainly a structural problem.

3. **What does the conversion event volume look like at the campaign / account level?**
   - If account has < 50 conversions/week across all ad sets → the **campaign objective** may be the bottleneck. Consider moving up the funnel (e.g. optimize for Add-to-Cart instead of Purchase) to feed the algorithm more signal, then map back to Purchase via CAPI.
   - If account has plenty of conversions but this ad set has none → audience or creative mismatch.

4. **CAPI status + EMQ?**
   - No CAPI → install one-click CAPI (April 2026 release, zero config). Expect ~17% more attributed conversions, which can be the difference between Learning Limited and Active.
   - CAPI present but EMQ < 6 → improve match quality (hash email + phone + IP + user agent).

5. **Audience size?**
   - < 500k → too narrow. Andromeda needs room to find pockets. Broaden or switch to Advantage+ Audience.
   - > 50M → too broad with no signal-rich creative. The algorithm can't narrow effectively. Tighten or add creative variety.

6. **Edits per week?**
   - More than 1–2 significant edits per week → user is restarting the learning phase on themselves. Stop editing for 14 days. Plan changes in batches.

**Common fix order:** CAPI → budget floor → consolidate ad sets → broaden audience → batch edits.

---

## F2. CPA spike — "Costs are going up"

> *Goal: separate auction pressure (CPM up) from conversion-rate decay (CVR down) from attribution shift.*

1. **Pull last 28 days at daily granularity. What changed first?**
   - CPM rising → auction pressure (creative fatigue, audience saturation, competitor pressure, vertical seasonality).
   - CTR dropping with stable CPM → creative fatigue specifically. Run F4.
   - CVR (purchases / link clicks) dropping with stable CTR → landing page, offer, or attribution problem (not a Meta problem). Investigate LP and CAPI.
   - Everything stable but CPA still up → attribution window shift (Meta moved a default? Check Ads Manager notice. Or iOS users became a larger share — check by-platform breakdown).

2. **Frequency check.**
   - Frequency > 3.0 in a 7-day window AND first-time impression % < 50% → audience saturated. Refresh creative OR broaden audience. Run F4.

3. **Recent changes.**
   - Did the user increase budget > 20% recently? → learning phase reset; expect 5–7 days of elevated CPA. Wait.
   - Did Meta release a major algo update (March 2026 Andromeda was the most recent big one — check release notes)? → recovery typically takes 14 days.

4. **Competitive pressure.**
   - In Q4 (Oct–Dec) and high-CPM verticals (Beauty, Health, Finance), CPM typically rises 15–30%. Adjust expectations rather than fight the auction.

**Output to user:** Show them which of CPM / CTR / CVR / attribution moved first, in numbers. That immediately points at the right fix.

---

## F3. ROAS decay — "ROAS dropping"

> *Goal: distinguish creative decay from cohort decay from attribution change.*

1. **Compute revenue per purchaser over the same window.** (`total_revenue / purchases`)
   - Down → cohort issue (you're attracting lower-AOV buyers). Often happens when scaling — broader audiences include more bargain hunters. Tighten with high-AOV custom audiences or shift creative to qualify buyers.
   - Stable → continue.

2. **Compute CPA over same window.**
   - Up → it's the front-end (acquisition). Run F2 (CPA spike).
   - Stable → it's the back-end (AOV / repeat rate). Look at on-site.

3. **Attribution shift?**
   - Did Meta change the default attribution window (e.g. 7-day click + 1-day view → 7-day click only)? → checkAttribution Settings in Events Manager.
   - Did iOS share of impressions rise? → iOS users have weaker attribution, so apparent ROAS drops while actual ROAS may be flat.
   - Comparing to MMM or post-purchase survey numbers? → those tend to give 1.3–1.7× higher Meta-attributed revenue than Ads Manager. The "drop" may be measurement, not media.

4. **Andromeda Entity ID collapse.**
   - If the user added several creatives that are visually + tonally very similar, Andromeda may be collapsing them into a single entity, reducing inventory. Variety check: are at least 3 of the active creatives visually + structurally distinct?

**Output:** "Your ROAS dropped from X to Y over [window]. Of that, ~A was AOV decline, ~B was CPA inflation, and ~C is unexplained / probably attribution. Address the biggest piece first."

---

## F4. Creative fatigue — "Ad fatigue" / "frequency too high"

> *Goal: confirm fatigue is the cause (vs. saturation or competitive pressure), then prescribe refresh.*

1. **Fatigue signals (need at least 2 to confirm):**
   - Frequency > 3.0 in trailing 7 days.
   - First-time impression ratio < 50%.
   - CTR (link) on the worst ad < 0.7× its 14-day peak.
   - CPA on this ad > 1.4× campaign average.

2. **Is it the ad or the audience?**
   - Check the same ad in a different ad set / audience — if it performs there, it's the audience that's saturated, not the creative. Broaden or rotate audience.
   - If the ad underperforms across audiences → it's the creative. Pause it.

3. **Refresh, don't iterate.**
   - Andromeda penalizes near-duplicates. "Same hero image, new headline" → does not count. Refresh means a genuinely different visual concept, format, hook, or audio.
   - Refresh cadence in 2026: every 2 weeks at minimum. Build a 4-week pipeline of concepts in advance.

4. **Concept volume check.**
   - How many distinct concepts are active? < 4 = under-diversified. Aim for 8–12 active concepts per campaign.

**Output:** "Pause [ad X] and [ad Y] (both at frequency 3.4, CTR collapsed). Launch 4 new concepts this week: [vary on format / hook / format / audience]."

---

## F5. Scaling ceiling — "Every time I increase the budget, CPA spikes"

> *Goal: distinguish learning-phase reset from genuine audience saturation from bidding-strategy mismatch.*

1. **Size of increase.**
   - > 20% in 72 hours → learning-phase reset. That's the cause. Roll back, increase by ≤ 20% every 2–3 days.
   - ≤ 20% but CPA still spikes → continue.

2. **Audience saturation check (F4 signals).**
   - High frequency, low FTI → you've shown your ad to most of the audience. Need new audience (horizontal scale: duplicate + change targeting) or more creative.

3. **Bid strategy mismatch.**
   - On Lowest Cost? → switch to Cost Cap when budgets get large; Lowest Cost amplifies volatility at scale.
   - On Cost Cap with cap set too tight? → Meta starves the ad set. Loosen the cap by 10–15%.

4. **Campaign structure.**
   - Multiple campaigns / ad sets targeting overlapping audiences → auction overlap inflates CPM. Consolidate into Advantage+ Campaign Budget.

5. **Creative pipeline keeping up?**
   - At higher spend, creative burns faster (more impressions per concept per day). If you're adding $5k/day of spend but no new creatives, fatigue will hit in 7–10 days.

**Scaling rules of thumb in 2026:**
- Vertical: **+20% every 48–72h**. Sustainable up to ~3× starting budget. Beyond that, audience saturation usually kicks in.
- Horizontal: duplicate winners, **change one variable** (usually targeting, sometimes creative). Each duplicate is a fresh learning phase, so budget it to hit 50 events/week from day 1.

---

## F6. Low CTR — "No one's clicking"

> *Goal: separate hook from format from placement from audience.*

1. **Get the baseline.**
   - 2026 median CTR (link) = 2.19% across industries. Lead Gen objective = 2.59%. Compare to vertical norms in `benchmarks-2026.md`.
   - If user is at 1.0% in a vertical where 2.5% is median → confirmed problem.
   - If user is at 0.8% but their vertical median is 1.1% → less urgent; focus elsewhere.

2. **First 3 seconds.**
   - Pull the video's first 3 seconds. Does it open with a visible product, a face, or a hook line? → Meta's own data shows 3-second video views correlate strongly with link CTR. If first 3 seconds are a logo or slow-build B-roll, that's the fix.

3. **Format check.**
   - Reels vs Feed CTR differ — Reels in 2026 has ~26% lower CPC and often higher CTR for short-form-native creative. If user is forcing 16:9 horizontal creative into Reels, CTR will suck.
   - Check delivery breakdown by placement.

4. **Copy / hook.**
   - First 125 characters of primary text shown above the fold. Is there a benefit or a curiosity gap in that range?
   - Headline (40 chars) — does it answer "what is this?"

5. **Audience fit.**
   - If creative tests fine elsewhere but not here → audience isn't the right fit for the message.

---

## F7. High CPM — "Why is it so expensive to reach people?"

> *Goal: separate vertical norm from account-level quality issues.*

1. **Vertical benchmark.**
   - Compare to industry CPM in `benchmarks-2026.md`. Beauty/Health is ~$12.46, Finance is high, Apparel is mid, B2B is high. If user is in vertical-norm range, the answer is "this is just what reach costs in your industry."

2. **Audience overlap.**
   - Multiple ad sets targeting overlapping audiences → CPM inflated 15–35%. Use Audience Overlap tool in Ads Manager.

3. **Quality + relevance.**
   - Pull the ad's Quality / Engagement / Conversion rankings (Ads Manager column).
   - Any "Below average" → CPM penalty. Above-average creative gets discounts.

4. **Narrow targeting + low signal.**
   - Audience < 500k + few events/week → Andromeda can't optimize, defaults to a wider auction price.

5. **Seasonality + competition.**
   - Q4 (Oct–Dec) and major sale events lift CPM 15–40%. The fix is partly waiting, partly increasing creative quality to defend share.

---

## F8. Underdelivery — "My campaign isn't spending"

> *Goal: figure out why the auction is rejecting the ad set's bid.*

1. **Bid strategy + cap.**
   - On Cost Cap or Bid Cap with cap below market price → Meta won't bid into the auction. Loosen by 15–20% or switch to Lowest Cost temporarily.

2. **Audience size.**
   - Too narrow → not enough auctions to fill the budget. Broaden, or use Advantage+ Audience.

3. **Creative status.**
   - Ad rejected or in review → check the ad's Delivery column. If "In Review" for > 24 hours, contact support. If "Rejected" for AI-generated content without disclosure → fix and resubmit.

4. **Recent edits.**
   - Edits within last 12–24 hours can pause delivery while Meta re-reviews.

5. **Payment / account status.**
   - Billing threshold hit? Account flagged? → check the Billing tab. (Sounds obvious; check anyway.)

6. **Pixel firing.**
   - If the ad is optimizing for a conversion event Meta hasn't seen recently (e.g. Purchase, but no Purchases in 7 days), Meta throttles delivery. Fix the pixel / CAPI before relaunching.

---

## F9. Attribution mismatch — "Meta says X, my CRM/GA4/Shopify says Y"

> *Goal: explain the gap, avoid wasting time chasing 1:1 reconciliation, install the right downstream measurement.*

1. **The gap is normal.** Meta's reported conversions are almost always higher than Shopify or GA4 last-click for two reasons: (a) Meta uses view-through + cross-device attribution that other tools don't, (b) Meta uses modeled conversions to fill iOS / consent gaps.

2. **Order of operations.**
   - Make sure CAPI is installed. Without CAPI, the gap can be 2–3× and tracking is unusable.
   - Make sure pixel + CAPI use the same Event ID for deduplication. Mismatched IDs double-count.
   - Hash high-quality first-party data (email + phone + IP + UA). Target EMQ ≥ 8.0.

3. **Reconcile, don't match.**
   - Establish a **reconciliation ratio**: Shopify revenue / Meta-reported revenue over a 30-day window. Track it weekly. As long as it's stable, you can use either source.
   - If the ratio shifts > 15% in a week, something changed (attribution setting, pixel break, new traffic source).

4. **For brands that want truth at the channel level:** suggest geo holdout tests or MMM. Note this is outside the scope of Meta-only diagnosis.

---

## Priority order for multi-symptom diagnoses

When the user reports multiple issues, fix in this order — each one can mask the next:

1. **Tracking** (CAPI, EMQ, dedup). No point optimizing what you can't measure.
2. **Learning phase math.** No point fixing creative if the ad set can't escape learning.
3. **Creative.** The biggest lever post-Andromeda.
4. **Audience structure.** Consolidate, broaden, respect overlap.
5. **Budget structure** (ABO vs CBO, scaling cadence).
6. **Bid strategy.** Last resort — most "bidding problems" are actually creative or audience problems.

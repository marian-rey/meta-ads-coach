# Diagnostic Flows

Decision trees for the most common Meta Ads symptoms. Read the flow that matches the user's complaint, then walk through it with their data.

Notation:
- **→** = ask the user / check the data
- **=>** = conclusion
- *italics* = teaching aside (use when in beginner / intermediate mode)

Flows available: **F1** learning phase · **F2** CPA spike · **F3** ROAS decay · **F4** creative fatigue · **F5** scaling ceiling · **F6** low CTR · **F7** high CPM · **F8** underdelivery · **F9** attribution mismatch · **F10** CTWA / WhatsApp underperforming · **F11** creative diagnostic reading.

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
   - Did Meta release a major algo update recently? (Andromeda's full rollout completed in October 2025 — accounts that hadn't adapted creative volume + CAPI took 14–30 days to recover ROAS.) Check Meta's release notes for newer changes.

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

2. **March 2026 attribution split — check this first.** Meta split click-based attribution into two columns: **click-through** (direct link clicks) and **engage-through** (likes/shares/saves/comments that preceded conversion).
   - If the user is reporting "CTR dropped after March 2026" but conversions are flat → it's the column split, not a media problem. Engage-through conversions filled in.
   - Pull both columns side-by-side. Sum them. Compare to pre-March 2026 click-through-only numbers. The total is the apples-to-apples figure.
   - If both click-through and engage-through dropped → real performance issue. Run F2 or F3.

3. **Order of operations.**
   - Make sure CAPI is installed. Pixel-only setups in 2026 under-report by 15–30%, and the gap can be 2–3× without CAPI.
   - Make sure pixel + CAPI use the same Event ID for deduplication. Mismatched IDs double-count.
   - Hash high-quality first-party data (email + phone + IP + UA). **EMQ floor: 6.0 acceptable, 8.0 great, 9+ elite.** Moving 7 → 9+ correlates with −18 to −25% CPA.

4. **Reconcile, don't match.**
   - Establish a **reconciliation ratio**: Shopify revenue / Meta-reported revenue over a 30-day window. Track it weekly. As long as it's stable, you can use either source.
   - If the ratio shifts > 15% in a week, something changed (attribution setting, pixel break, new traffic source).
   - **Don't manually reorder AEM events.** The tab was removed in June 2025; all eligible events aggregate automatically. If a user mentions doing this, correct them.

5. **For brands that want truth at the channel level:** suggest geo holdout tests (Meta's open-source **GeoLift** framework — synthetic control method) or MMM (Meta's open-source **Robyn**, v3.12.0 Dec 2025, now has a Meta MMM API connector). Note this is outside the scope of Meta-only diagnosis.

---

## F10. CTWA / WhatsApp underperforming — "My click-to-WhatsApp ads aren't converting"

> *Goal: separate the four canonical CTWA failure modes (attribution loss, wrong objective, slow response, weak greeting) before anything else. Skip if the user isn't running CTWA.*

CTWA (Click-to-WhatsApp) ads are the dominant lead-gen format in LATAM. Well-implemented, they deliver ~92% lower CPL and 3–5× higher reply rates than landing-page traffic. Implemented badly, they look mysteriously expensive. The four common failure modes:

1. **Is `ctwa_clid` being captured and fired into CAPI?**
   - When a user clicks a WhatsApp ad, Meta passes a `ctwa_clid` referral payload to the WhatsApp Business API.
   - **A CAPI event without `ctwa_clid` cannot be tied back to the originating ad.**
   - This is the #1 reason "9 of 10 advertisers lose CTWA attribution." If the user can't confirm `ctwa_clid` is being captured at the start of the conversation and passed into every downstream CAPI event, this is the root cause. Fix here first, everything else is downstream.
   - Verify: check the user's WhatsApp Business webhook payload for `referral.ctwa_clid` on the first inbound message; check that this value is sent in subsequent `Lead` / `LeadQualified` / `Purchase` CAPI calls.

2. **Is the campaign objective wrong for the funnel stage?**
   - **Engagement → "Conversations Started"** = default. Cheapest CPM, broadest reach. Use for awareness + low-AOV ecommerce.
   - **Sales → CAPI-fired downstream event** (Purchase, Schedule). Use when LTV > CAC and you have ≥ 50 CAPI events/week.
   - **Leads → `LeadQualified` / `Contacted`** event. Use for real estate, fin-services, B2B SaaS where the chat *is* the qualifier.
   - Common error: optimizing on `MessageSent` produces tire-kickers. **Optimize on a qualified downstream event** (`LeadQualified` after a BANT-style answer, not just "they replied to the welcome message").
   - The standard ladder: start on Engagement → graduate to Sales once CAPI has enough conversion volume.

3. **What's the response time SLA?**
   - There's no published SLA, but Meta's quality system penalizes slow responses. The practical SLA: **<30 seconds for the welcome message, <3 minutes to a human or AI agent.**
   - Responding within 5 minutes lifts conversion ~80% vs >30 minutes.
   - Phone-number **Quality Rating (Green/Yellow/Red)** is computed off rolling 7-day signals. Red rating freezes messaging limits, tightens template approval, can suspend the number.
   - At scale, the only stable solution is a bot firing the greeting in <10 seconds. Human-only inboxes break this SLA on the first traffic spike.

4. **What does the greeting + qualification flow look like?**
   - Match the welcome to the ad promise — same offer wording, same CTA.
   - **One primary goal per flow.** Qualify OR book OR catalog, never all three.
   - Use the user's name (Meta passes it in the referral payload). Trigger inside 10 seconds.
   - Run BANT-style qualification questions inside **WhatsApp Flows** (Meta's native form component) rather than free-text — gives structured data + faster classification.
   - **Fire `LeadQualified` to CAPI only after a qualifying answer**, not on first message.
   - Exploit the **72-hour free marketing window**: all automated and marketing messages inside it are free of per-message pricing. Schedule follow-ups inside this window.

5. **Audience size.**
   - < 500k → too narrow. The 2026 stack (Andromeda + GEM + ARM) can't find enough conversation-likely users. Broaden or switch to Advantage+ Audience.

6. **CTWA vs Landing→WhatsApp — when each wins.**
   - **CTWA wins:** low-friction intent, mobile-first, high WhatsApp penetration (LATAM/India/MENA), conversation-led sales, bot/agent can close inside 72h.
   - **Landing→WhatsApp wins:** you need cookies for retargeting outside CAPI, product needs visual configurators or pricing tables, compliance demands a consent checkpoint.
   - Brazilian and Mexican advertisers report CPL 50–70% lower on CTWA vs equivalent web campaigns.

**Vertical defaults:**
- Real estate → CTWA + optimize to `Schedule` event.
- Auto → carousel inventory + WhatsApp Flow capturing model + city + optimize to `LeadQualified`.
- Education → Engagement during enrollment windows; Sales with `CompleteRegistration` thereafter.
- Healthcare → appointment bookings; the 72h window is the lever.

**Output:** lead with the `ctwa_clid` check. If broken, fix that first — every other lever is downstream of attribution.

---

## F11. Creative diagnostic reading — "How do I know if my creative is the problem?"

> *Goal: walk down the creative funnel (Hook → Hold → Click → LPV) to localize where attention is breaking.*

Pull these columns in Ads Manager: **3-Second Video Plays**, **ThruPlays**, **video plays at 25/50/75/100%**, **Link Clicks**, **Landing Page Views**, **Outbound CTR**, **Quality / Engagement / Conversion Rankings**.

Compute the diagnostic ratios:

| Metric | How to compute | 2026 benchmark (Reels) |
| --- | --- | --- |
| **Hook rate** | 3s plays / impressions | 25–35% healthy, <20% weak |
| **Hold rate** | ThruPlays / 3s plays (or 15s/3s for short Reels) | ≥70% on 15s Reels = scale-ready |
| **Outbound CTR** | clicks / impressions | Industry-dependent — see `benchmarks-2026.md` |
| **LPV / Link-Click ratio** | landing page views / link clicks | 80–90% healthy. <70% = page or load problem |

Then walk the tree:

1. **Hook rate < benchmark?**
   - => **Opening frame problem.** First 1–3 seconds aren't holding. Test: face on screen by frame 1, value prop by second 2, motion every <1.5s.
   - On Feed: aim 18–22% average, <15% weak. On Stories: 20–25%, <18% weak. On Reels: 25–35%, <20% weak.

2. **Hook rate OK + hold rate low?**
   - => **Mid-video pacing problem.** Viewers stop. Test: shorten to 15–20s, add a turn at ~second 7 on Reels, ambient product sound + talking-head outperforms music-bed-only.

3. **Hook + hold OK + outbound CTR low?**
   - => **Offer / CTA problem.** Creative is being watched but not clicked. Test: stronger CTA, clearer offer in last 3 seconds, on-screen text matching the link copy.

4. **CTR OK + LPV / Link-Click ratio < 70%?**
   - => **Landing page or page-load problem.** Not a creative problem. Strip Audience Network from the mix first (accidental clicks). Then check page load time on 4G mobile (target <2.5s).

5. **Everything healthy but CVR low?**
   - => **Offer or LP problem, not creative.** Route to CRO or LP optimization.

**The cross-cut diagnosis:**
- Low CTR + low CVR → **creative problem** (hook/offer).
- Strong CTR + low LPV ratio → **page-load / redirect problem.**
- Strong CTR + healthy LPV + low CVR → **landing page / offer problem.**

**Quality / Engagement / Conversion Rankings (Ads Manager column):**
- Any "Below Average" → CPM penalty. Above Average gets discounts. This is the most underrated diagnostic column — pull it on top spenders weekly.

**Pattern interrupts working in 2026:**
- Visual: zoom-in, color flash, screen fill.
- Format: result-first / before-after (show outcome by second 2).
- Verbal: direct-question hooks ("Did you know…", "What if…"), controversy / contrarian framing.

**Hooks fatigued in 2026:**
- "I just discovered…" — overplayed.
- "Stop scrolling if…" — saturated.
- AI face-swap hooks — declining (consumer fatigue, detection).

**UGC vs polished:** 43% of top-performing Meta ads in 2026 feature UGC (vs 31% in 2024). UGC outperforms brand creative by +48% CTR and −26% CPA in tested cohorts.

**AI vs human creative:**
- AI UGC matches human UGC CTR (1.5–3% on Meta) with good scripts.
- AI's edge is volume — 20 variants vs 3 → mechanical CPA reduction up to −31%.
- **AI loses ~8% CVR above ~$100 AOV** — keep human creative on high-AOV products.
- Practical 2026 split: ~20% budget on human "hero" UGC, ~80% on AI iteration variants of validated angles.

---

## Priority order for multi-symptom diagnoses

When the user reports multiple issues, fix in this order — each one can mask the next:

1. **Tracking** (CAPI, EMQ, dedup). No point optimizing what you can't measure.
2. **Learning phase math.** No point fixing creative if the ad set can't escape learning.
3. **Creative.** The biggest lever post-Andromeda.
4. **Audience structure.** Consolidate, broaden, respect overlap.
5. **Budget structure** (ABO vs CBO, scaling cadence).
6. **Bid strategy.** Last resort — most "bidding problems" are actually creative or audience problems.

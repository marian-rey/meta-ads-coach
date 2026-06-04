# 42-Point Meta Ads Account Audit (2026)

Use when the user asks for a full account audit. Walk through each area; flag findings as ✅ healthy / ⚠️ attention / 🛑 fix now. Output a ranked top-5 of 🛑s at the end.

---

## A. Tracking & measurement (8 points) — the foundation; fix here first

1. **Pixel installed + firing** on every key page (view, ATC, purchase / lead).
2. **CAPI installed** (one-click "Easy Button" from Apr 2026, gateway, or custom server). Anything pixel-only in 2026 = 🛑 — pixel-only under-reports 15–30% in 2026.
3. **Event deduplication** — pixel + CAPI use matching `event_id` + `event_name` + `event_time`.
4. **Event Match Quality (EMQ)** — 6.0 = acceptable floor, **8.0 = great target**, 9+ = elite. Send 6+ identifiers per event (em, ph, fn, ln, ge, db, ct, st, zp, IP, UA, fbp/fbc, external_id) hashed SHA-256.
5. **Domain verified** in Business Manager.
6. **AEM not being manually re-prioritized.** Meta removed the AEM prioritization tab in June 2025 — auto-aggregation only. If the user is still trying to reorder events, correct them.
7. **Attribution settings** documented. Default 7-day click + 1-day view. **March 2026: click-through vs engage-through split** — make sure reporting columns reflect both, especially when comparing pre/post March 2026.
8. **No duplicate pixels** firing on the same page (a surprisingly common bug).

---

## B. Account & business structure (5 points) — security + scale

9. **Business Manager hygiene** — no individual ad accounts; everything under BM.
10. **User access audit** — least-privilege principle. Remove inactive users monthly.
11. **2FA enabled** for all admins.
12. **Backup payment method** + spending limit set.
13. **Multiple pixels?** — consolidate if possible; cross-domain pixel sharing is messy.

---

## C. Campaign structure (6 points)

14. **Objective matches business goal.** Optimizing for clicks when you want sales = wastes 25–40% of budget. Top reason for "ads don't work."
15. **Advantage+ as default for Sales / App / Leads.** Meta is removing the manual toggle through 2026. Advantage+ Sales (renamed from Shopping) for ecom; Advantage+ Leads for lead gen (−14% CPL vs manual per Meta). Manual is now the opt-out, not the default.
16. **No overlapping audiences** between active ad sets. Run Audience Overlap tool.
17. **Number of active ad sets** isn't bloated. Consolidate any < $50/day or < 30 events/week.
18. **Budget allocation makes sense** — most budget on highest-ROAS proven ad sets, with a fixed % for testing.
19. **Naming conventions** consistent (so reporting + automation can hook in).

---

## D. Audiences (4 points)

20. **Advantage+ Audience on prospecting.** In 2026, A+A wins ~90% of the time vs manual stacks. Manual detailed targeting continues to be deprecated.
21. **Existing Customer cap** set on Advantage+ campaigns (10–20%) to force prospecting.
22. **Retargeting frequency capped** so it doesn't burn the warm pool. Prospecting 1 imp / 2 days; retargeting 3–5 / week.
23. **Lookalike sources are recent + clean** (last 180 days, deduplicated, high-value). Don't ladder 1%/2%/3% — Advantage+ Custom Audience outperforms.

---

## E. Creative (9 points) — the biggest 2026 lever

24. **At least 8 distinct concepts active** per main prospecting campaign.
25. **Meaningful variation** between concepts (not "same image, new headline"). The 2026 stack collapses near-duplicates into one Entity ID.
26. **Format mix** — UGC, studio, motion, still, carousel each represented. 43% of top-performing 2026 ads are UGC; UGC outperforms brand creative by +48% CTR, −26% CPA.
27. **Native-to-placement** — vertical 9:16 for Reels/Stories, not stretched 16:9.
28. **First 3 seconds optimized** — face, product, or hook line (not logo/B-roll). Hook rate on Reels: 25–35% healthy, <20% weak.
29. **Creative refresh cadence** ≤ 2 weeks. Pipeline of next 4 weeks pre-built.
30. **AI disclosure toggled** on any AI-generated visual, voiceover, face/body modification, or video. Mandatory since June 1 2026. "Undisclosed AI Content" is the #3 rejection category (~14%).
31. **High-AOV (>$100) products use human creative.** AI creative loses ~8% CVR above $100 AOV. Reserve AI variants for lower-AOV iteration.
32. **Frequency** on top spenders < 3.0 in trailing 7 days; first-time impression > 50%.

---

## F. Budget, bidding & scaling (4 points)

33. **Learning phase math** — every active ad set has `daily_budget ≥ 7 × target_CPA`.
34. **Bid strategy matches campaign stage** — Lowest Cost while learning, Cost Cap when scaling, Bid Cap only for high-competition verticals.
35. **Scaling cadence** — no recent budget jumps > 20%/72h on standard ad sets (+30–50% tolerated on Advantage+ Campaign Budget).
36. **Account spending limit** set as a safety net (above expected monthly spend but below "oops").

---

## G. Compliance & policy (3 points)

37. **Recent rejections logged** + patterns identified.
38. **Policy hot zones** (health, finance, dating, alcohol, weight loss) audited for personal attributes, before/after, unrealistic claims.
39. **HEC (Housing, Employment, Credit) categorization correct.** Real estate, fin-services, BNPL must use Special Ad Categories. Meta's AI classifiers scan pre-impression in 2026; miscategorized ads cause account restriction.
40. **Landing page consistency** — LP visibly delivers what the ad promises within 3 seconds.

---

## H. CTWA / WhatsApp (2 points — skip if not running)

41. **`ctwa_clid` captured + passed to CAPI.** Without it, CTWA attribution collapses (the #1 reason CTWA accounts look mysteriously expensive). Verify webhook payload + downstream CAPI events.
42. **Response time SLA met.** Welcome message <30 seconds (ideally <10s via bot), human/AI agent <3 minutes. Slow responses tank phone-number quality rating + Meta delivery.

---

## How to deliver the audit

After scoring all 42 points (skip section H if the account doesn't run CTWA):

```
**Account audit summary**

Tracking & measurement: [X/8 healthy]
Account structure: [X/5]
Campaign structure: [X/6]
Audiences: [X/4]
Creative: [X/9]
Budget/bidding: [X/4]
Compliance: [X/4]
CTWA / WhatsApp: [X/2 — N/A if not applicable]

OVERALL: [X/42 or X/40]

**Top 5 things to fix now** (ranked by impact × ease):

1. [item] — [why it matters in one line] — [specific fix]
2. ...
3. ...
4. ...
5. ...

**Top 3 to watch** (not on fire, but trending wrong):
- ...

**You can ignore** (often-cited issues that don't actually move the needle for this account):
- ...
```

Total time: a thorough audit takes a real practitioner 90–120 minutes. With live MCP data, you can do most of it in one pass.

# 38-Point Meta Ads Account Audit (2026)

Use when the user asks for a full account audit. Walk through each area; flag findings as ✅ healthy / ⚠️ attention / 🛑 fix now. Output a ranked top-5 of 🛑s at the end.

---

## A. Tracking & measurement (8 points) — the foundation; fix here first

1. **Pixel installed + firing** on every key page (view, ATC, purchase / lead).
2. **CAPI installed** (one-click, gateway, or custom server). Anything pixel-only in 2026 = 🛑.
3. **Event deduplication** — pixel + CAPI use matching `event_id` + `event_name` + `event_time`.
4. **Event Match Quality (EMQ) ≥ 8.0** on primary conversion events.
5. **Domain verified** in Business Manager.
6. **Aggregated Event Measurement (AEM)** — top-8 events configured and prioritized correctly.
7. **Attribution settings** documented and consistent across campaigns (default 7-day click in 2026).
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
15. **Campaign types properly used.** ASC for ecom prospecting + retargeting; lead gen objective for forms; sales objective for site purchases.
16. **No overlapping audiences** between active ad sets. Run Audience Overlap tool.
17. **Number of active ad sets** isn't bloated. Consolidate any < $50/day or < 30 events/week.
18. **Budget allocation makes sense** — most budget on highest-ROAS proven ad sets, with a fixed % for testing.
19. **Naming conventions** consistent (so reporting + automation can hook in).

---

## D. Audiences (4 points)

20. **Advantage+ Audience tested** vs. fixed targeting. In 2026, A+A usually wins.
21. **Existing Customer cap** set on Advantage+ campaigns (10–20%) to force prospecting.
22. **Retargeting frequency capped** so it doesn't burn the warm pool.
23. **Lookalike sources are recent + clean** (last 180 days, deduplicated, high-value).

---

## E. Creative (8 points) — the biggest 2026 lever

24. **At least 8 distinct concepts active** per main prospecting campaign.
25. **Meaningful variation** between concepts (not "same image, new headline").
26. **Format mix** — UGC, studio, motion, still, carousel each represented.
27. **Native-to-placement** — vertical 9:16 for Reels/Stories, not stretched 16:9.
28. **First 3 seconds optimized** — face, product, or hook line (not logo/B-roll).
29. **Creative refresh cadence** ≤ 2 weeks. Pipeline of next 4 weeks pre-built.
30. **AI-generated content disclosed** where required.
31. **Frequency** on top spenders < 3.0 in trailing 7 days; first-time impression > 50%.

---

## F. Budget, bidding & scaling (4 points)

32. **Learning phase math** — every active ad set has `daily_budget ≥ 7 × target_CPA`.
33. **Bid strategy matches campaign stage** — Lowest Cost while learning, Cost Cap when scaling, Bid Cap only for high-competition verticals.
34. **Scaling cadence** — no recent budget jumps > 20%/72h.
35. **Account spending limit** set as a safety net (above expected monthly spend but below "oops").

---

## G. Compliance & policy (3 points)

36. **Recent rejections logged** + patterns identified.
37. **Policy hot zones** (health, finance, dating, alcohol, weight loss) audited for personal attributes, before/after, unrealistic claims.
38. **Landing page consistency** — LP visibly delivers what the ad promises within 3 seconds.

---

## How to deliver the audit

After scoring all 38 points:

```
**Account audit summary**

Tracking & measurement: [X/8 healthy]
Account structure: [X/5]
Campaign structure: [X/6]
Audiences: [X/4]
Creative: [X/8]
Budget/bidding: [X/4]
Compliance: [X/3]

OVERALL: [X/38]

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

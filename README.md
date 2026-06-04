# meta-ads-coach

A skill for [Claude](https://claude.com) and [ChatGPT](https://chatgpt.com) that helps performance and growth marketers diagnose and improve their Meta (Facebook + Instagram) Ads performance.

Built for the 2026 ad-stack playbook — Andromeda (retrieval), GEM (foundation brain, Nov 2025), Lattice (ranker), ARM (adaptive inference, Mar 2026). Creative is the targeting mechanism, CAPI is mandatory, and learning-phase math is unforgiving.

## What it does

Point your AI at your Meta Ads account (live data via MCP, pasted CSV, or just describe what's happening) and the skill will:

1. **Detect available data** — official Meta Ads MCP connector, pasted CSV, or qualitative description.
2. **Adapt to your level** — beginner / intermediate / expert. No condescending explanations if you already know the terms.
3. **Run the right diagnostic** — one of 11 decision trees: stuck in learning, CPA spiking, ROAS dropping, creative fatigue, can't scale, low CTR, high CPM, won't spend, CRM mismatch, CTWA / WhatsApp underperforming, creative diagnostic reading (hook → hold → click → LPV).
4. **Teach as it prescribes** — every fix comes with the underlying mechanism, not just the action. You leave smarter.
5. **Anchor to 2026 benchmarks** — CPM, CPC, CTR, CVR, ROAS by industry, objective, placement; plus hook rate, hold rate, retention curve, and LPV ratio for creative diagnostics.

It's opinionated. The 2026 stance is:

- **CAPI is mandatory.** Pixel-only setups under-report 15–30% in 2026. EMQ floor: 6.0 acceptable, 8.0 great, 9+ elite. CAPI Easy Button (Apr 2026) makes one-click setup possible.
- **Creative is now targeting.** 8–12 distinct concepts per campaign, 2–4 week lifespans, meaningful variation (not "same image, new headline"). Creative volume is the dominant 2026 scaling lever.
- **Advantage+ is the default** for Sales / App / Leads. Meta is removing the manual toggle through 2026.
- **Learning phase = 50 events/week.** Daily budget floor ≈ 7 × target CPA.
- **Scale +20% every 48–72h** on standard ad sets; +30–50% tolerated on Advantage+ Campaign Budget.
- **Kill rule:** 3× target CPA with 0 conversions → kill, no exceptions.

---

## Install

The same SKILL.md works in both Claude and ChatGPT. Pick your platform:

### Claude Code (CLI)

```bash
git clone https://github.com/marian-rey/meta-ads-coach.git ~/.claude/skills/meta-ads-coach
```

Restart Claude Code. The skill auto-activates on any Meta/Facebook/Instagram ads question.

### Claude Desktop / Cowork

1. Download the bundled single-file version from the [latest release](https://github.com/marian-rey/meta-ads-coach/releases) (or use the `SKILL.md` from the root of this repo for a folder install).
2. In Claude Desktop or Cowork: **Settings → Skills → Add Skill**.
3. Upload the file. Restart the app.

### ChatGPT (Skills)

ChatGPT supports the same SKILL.md format via their Skills system. Requires a Business, Enterprise, or Edu plan (Plus/Pro can use it via Developer Mode).

1. Download `SKILL.md` from this repo (single-file release works best for ChatGPT).
2. ChatGPT → **Settings → Skills → Upload skill**.
3. Or, in any chat: type `Build me a skill from this file:` and attach SKILL.md. ChatGPT will install it.

### ChatGPT (Custom GPT — alternative for any plan)

If your ChatGPT plan doesn't expose Skills:

1. Create a new Custom GPT (`chatgpt.com/create`).
2. In **Instructions**, paste the body of SKILL.md (everything *after* the closing `---` of the YAML frontmatter — ChatGPT Custom GPTs don't parse YAML).
3. Name the GPT "Meta Ads Coach."
4. Save and share with your team.

---

## Connect the Meta Ads MCP (optional but recommended)

For live-data mode, connect Meta's free official MCP (launched April 29, 2026):

- **Endpoint:** `mcp.facebook.com/ads`
- **What you get:** 29 tools across campaigns, ad sets, ads, insights, audiences, catalog, account assets — full read + write.
- **Plan requirements:** Claude Pro/Max/Team; ChatGPT Business/Enterprise/Edu (Plus/Pro via Developer Mode).
- **Setup time:** ~5 minutes, single OAuth click via Facebook Business.

**Claude Desktop / Code:** Settings → MCP Servers → search "Meta Ads" → Connect → OAuth.

**Claude.ai:** [claude.ai/settings/integrations](https://claude.ai/settings/integrations) → search "Meta Ads" → Authorize.

**ChatGPT:** Settings → Connectors → Add MCP server → URL `mcp.facebook.com/ads` → OAuth.

Recommend granting **read-only** access for the first session — upgrade to write access (campaign edits, budget changes, ad pausing) once you trust the diagnostics.

The skill works fine without the MCP — you can paste data from Ads Manager or just describe the situation in plain language. The MCP just makes everything faster.

Official Meta documentation: [Meta for Business Help Center](https://www.facebook.com/business/help/1456422242197840).

---

## Usage

Just ask. The skill triggers on natural-language queries:

- *"My ROAS dropped 30% in the last 2 weeks, what's happening?"*
- *"This ad set is stuck in Learning Limited."*
- *"Should I kill this ad? It's at $87 spend with 0 conversions, target CPA is $35."*
- *"Audit my account."*
- *"What's a good CTR for B2B SaaS on Meta?"*

## What's in here

```
meta-ads-coach/
├── SKILL.md                           # The skill itself
├── README.md                          # This file
├── LICENSE                            # MIT
└── references/
    ├── diagnostic-flows.md            # 11 decision trees (F1–F11)
    ├── benchmarks-2026.md             # CPM/CPC/CTR/CVR/CPA + creative diagnostics
    ├── meta-stack-rules.md            # 2026 algorithm + creative + CAPI rulebook
    ├── 2026-updates.md                # Changelog of changes shipped after Andromeda
    └── audit-checklist.md             # 42-point account audit
```

For Claude Code (CLI), the folder structure above is preserved when you `git clone`. For Claude Desktop / Cowork / ChatGPT (which install single-file SKILL.md), use the bundled release artifact where all references are inlined as appendices.

## Changelog

**June 2026** — Major update following Meta's post-Andromeda stack rollout.
- Added **F10. CTWA / WhatsApp diagnostic** — `ctwa_clid` attribution check, objective selection (Engagement → Sales → Leads), response time SLA, 72h marketing window. Critical for LATAM lead-gen.
- Added **F11. Creative diagnostic reading** — Hook → Hold → Click → LPV decision tree with 2026 benchmarks (Reels 25–35% hook rate, 70%+ 15s view rate, 80–90% LPV ratio).
- Added **`references/2026-updates.md`** — dated changelog covering **GEM** (Nov 2025 foundation model), **ARM** (Mar 2026 adaptive inference), **engage-through attribution split** (Mar 2026), **CAPI Easy Button** (Apr 2026), **AEM tab removal** (Jun 2025), **mandatory AI disclosure** (Jun 1, 2026).
- Renamed `andromeda-rules.md` → `meta-stack-rules.md` to reflect the four-system stack: Andromeda (retrieval) + GEM (brain) + Lattice (ranker) + ARM (adaptive inference).
- Updated **EMQ language** — 6.0 = floor, 8.0 = great, 9+ = elite (was just ≥ 8.0).
- Flipped **audit checklist defaults** — Advantage+ is now the default for Sales / App / Leads; manual is opt-out.
- Added **anti-patterns section** to SKILL.md — pixel-only, manual AEM prioritization, interest stacking, lookalike laddering, AAC interest targeting.
- Audit expanded from 38 to **42 points** (Section H: CTWA-specific checks for `ctwa_clid` + response time).
- Updated F9 attribution mismatch flow to cover the March 2026 click-through vs engage-through column split.

## Compatibility

- **Claude Code** — installed in `~/.claude/skills/<name>/`. Folder structure preserved.
- **Claude Desktop / Cowork** — single-file SKILL.md upload (use bundled release).
- **ChatGPT Skills** (Business/Enterprise/Edu, or Plus/Pro Developer Mode) — single-file SKILL.md upload.
- **ChatGPT Custom GPT** — works on any plan; paste SKILL.md body as Instructions.
- **Meta Ads MCP** — optional. Skill detects MCP availability and adapts.
- **No external dependencies. No API keys required.**

## Sources

The 2026 best practices baked into this skill synthesize:

- Meta Business Help Center, Meta for Developers, Meta for Business
- Industry benchmark reports from Triple Whale, WordStream, Lebesgue, WebFX, AdAmigo, Sovran (2026 data)
- Post-Andromeda analyses from Confect, Segwise, Logical Position, 1ClickReport, JetFuel Agency, FiveNine Strategy, ALM Corp
- Practitioner playbooks from Stackmatix, The Optimizer, AdStellar, NoFluff, Modern Marketing Institute
- Community signal from r/PPC, r/FacebookAds

If something in here goes stale (Meta moves fast), open an issue or PR.

## License

MIT — see [LICENSE](LICENSE). Use freely, modify freely, ship it in your own setups.

## Credits

Built by [Patagon AI](https://patagon.ai) — the Marketing Experience Platform for Latin America. We run a lot of Meta Ads. This is the playbook we wish someone had handed us in 2026.

If it helps you, ⭐ the repo and tell a colleague. PRs welcome.

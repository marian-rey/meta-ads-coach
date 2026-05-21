# meta-ads-coach

A [Claude Code](https://claude.com/claude-code) skill that helps performance and growth marketers diagnose and improve their Meta (Facebook + Instagram) Ads performance.

Built for the 2026 post-Andromeda playbook — where creative is the targeting mechanism, CAPI is mandatory, and learning-phase math is unforgiving.

## What it does

Point Claude at your Meta Ads account (live data via MCP, pasted CSV, or just describe what's happening) and the skill will:

1. **Detect available data** — Meta Marketing API MCP connector, pasted CSV, or qualitative description.
2. **Adapt to your level** — beginner / intermediate / expert. No condescending explanations if you already know the terms.
3. **Run the right diagnostic** — one of 9 decision trees mapped to the symptoms marketers actually report: stuck in learning, CPA spiking, ROAS dropping, creative fatigue, can't scale, low CTR, high CPM, won't spend, CRM mismatch.
4. **Teach as it prescribes** — every fix comes with the underlying mechanism, not just the action. You leave smarter.
5. **Anchor to 2026 benchmarks** — CPM, CPC, CTR, CVR, ROAS by industry, objective, and placement.

It's opinionated. The 2026 stance is:

- **CAPI is mandatory.** Pixel-only setups miss 50%+ of conversions and degrade Andromeda's retrieval.
- **Creative is now targeting.** 8–12 distinct concepts per campaign, 2–4 week lifespans, meaningful variation (not "same image, new headline").
- **Learning phase = 50 events/week.** Daily budget floor ≈ 7 × target CPA.
- **ABO to test, CBO to scale.** +20% every 48–72h, never more.
- **Kill rule:** 3× target CPA with 0 conversions → kill, no exceptions.

## Install

```bash
git clone https://github.com/marian-rey/meta-ads-coach.git ~/.claude/skills/meta-ads-coach
```

Restart Claude Code. The skill will auto-activate on any Meta/Facebook/Instagram ads question.

## Usage

Just ask. The skill triggers on natural-language queries:

- *"My ROAS dropped 30% in the last 2 weeks, what's happening?"*
- *"This ad set is stuck in Learning Limited."*
- *"Should I kill this ad? It's at $87 spend with 0 conversions, target CPA is $35."*
- *"Audit my account."*
- *"What's a good CTR for B2B SaaS on Meta?"*

With the Meta Marketing API MCP connector installed, the skill can pull live data and run automated audits. Without it, paste a CSV export or just describe the situation in plain language.

## What's in here

```
meta-ads-coach/
├── SKILL.md                           # The skill itself
├── README.md                          # This file
├── LICENSE                            # MIT
└── references/
    ├── diagnostic-flows.md            # 9 decision trees for the most common symptoms
    ├── benchmarks-2026.md             # CPM/CPC/CTR/CVR/CPA by industry, objective, placement
    ├── andromeda-rules.md             # The 2026 algorithm + creative + CAPI rulebook
    └── audit-checklist.md             # 38-point account audit
```

## Compatibility

- Works as a Claude Code skill (installed in `~/.claude/skills/`).
- Works inside Cowork as a user skill.
- Works with or without the Meta Marketing API MCP connector.
- No external dependencies. No API keys required (unless you want live-data mode).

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

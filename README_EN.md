# stop-slop-zh

**Remove AI writing patterns from Chinese prose.**

AI writing has patterns — predictable phrases, mechanical structures, inhuman cadence. Chinese AI writing is no different. This project provides platform-specific rules to identify and eliminate them.

Inspired by [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) (5900+ stars), rebuilt for Chinese writing contexts.

---

## Platforms Covered

| Platform | Typical AI tells | Status |
|----------|-----------------|--------|
| [WeChat Official Accounts](platforms/wechat-official/) | Background-first openings, mechanical three-part structure, grand summaries | ✅ Complete |
| [XiaoHongShu / RED](platforms/xiaohongshu/) | Fake relatability, emoji stacking, hollow tip lists | ✅ Complete |
| [Weibo](platforms/weibo/) | Trend-chasing without opinion, fake anger, stacked pivots | ✅ Complete |
| [Podcast scripts](platforms/podcast/) | Written-voice tone, mechanical transitions, flawless sentences | ✅ Complete |
| [Business documents / Word](platforms/business-doc/) | Passive voice evasion, noun-ified verbs, buried conclusions | ✅ Complete |

Common rules shared across all platforms: [shared/](shared/)

---

## Usage

### As a Claude Code Skill

```bash
cp -r platforms/wechat-official ~/.claude/skills/stop-slop-wechat
```

Say "去AI味" or "审查这篇文章" to trigger.

### In Claude Projects

Upload `SKILL.md` and the `references/` folder to your project knowledge.

### As a system prompt

Copy the core rules from any platform's `SKILL.md` into your LLM system prompt.

---

## What Chinese AI writing sounds like

**The five universal tells** (regardless of platform):

1. **Preamble filler** — Announcing you're about to say something instead of saying it
2. **Lifeless subjects** — "Data shows," "Trends drive," "Reality tells us" — no person is doing anything
3. **Adverb dependence** — "Comprehensively," "Systematically," "Deeply" — replace with a stronger verb
4. **Mechanical structure** — First/Second/Finally, Not-A-but-B, In conclusion
5. **Prescriptive tone** — "You should," "Readers are advised" — state facts, don't prescribe

Each platform has additional specific patterns on top of these.

---

## Scoring

Rate 1–10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements or preambles? |
| Rhythm | Varied sentence length or metronomic? |
| Trust | Respects reader intelligence? |
| Authenticity | Sounds human? |
| Density | Anything cuttable? |

Below 35/50: revise.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Most valuable: real before/after examples from actual AI-generated text you've encountered.

---

## Author

**Frank Shen** · CIO / AI practitioner · [公众号「F哥漫谈」](https://mp.weixin.qq.com)

---

MIT License

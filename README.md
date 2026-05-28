# stop-slop-zh

**去掉中文写作里的 AI 味。**

AI 写作有固定模式——可预测的短语、机械的结构、没有人味的腔调。中文 AI 写作尤其如此。这个项目给每个常见中文写作场景提供一套规则，帮你识别并消除它们。

灵感来自 [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)（英文版，5900+ stars），针对中文各平台重写。

---

## 覆盖平台

| 平台 | 典型 AI 味 | 规则文件 |
|------|-----------|---------|
| [微信公众号](platforms/wechat-official/) | 大背景起手、三段式、综上所述 | ✅ 完整 |
| [小红书](platforms/xiaohongshu/) | 假接地气、emoji 堆砌、伪干货清单 | ✅ 完整 |
| [微博](platforms/weibo/) | 热点蹭词、假愤怒、转折句堆砌 | ✅ 完整 |
| [播客脚本](platforms/podcast/) | 书面腔、机械过渡词、没有停顿节奏 | ✅ 完整 |
| [商业文档 / Word](platforms/business-doc/) | 被动语态、动宾堆砌、结论埋在最后 | ✅ 完整 |

通用规则（各平台共用）见 [shared/](shared/)。

---

## 如何使用

### 方式一：Claude Code Skill

把任意平台目录作为 Skill 加入 Claude Code：

```bash
cp -r platforms/wechat-official ~/.claude/skills/stop-slop-wechat
```

对话时说"去AI味"或"审查这篇文章"触发。

### 方式二：Claude Projects

把对应平台的 `SKILL.md` 和 `references/` 目录上传到 Claude Project 知识库。

### 方式三：直接读规则

打开对应平台的 `SKILL.md`，复制核心规则粘贴进任意 LLM 的 system prompt。

---

## 项目结构

```
stop-slop-zh/
├── platforms/
│   ├── wechat-official/        微信公众号
│   │   ├── SKILL.md            核心规则 + 快速审查清单 + 评分
│   │   └── references/
│   │       ├── phrases.md      禁词表
│   │       ├── structures.md   结构陋习
│   │       └── examples.md     前后对比案例
│   ├── xiaohongshu/            小红书
│   ├── weibo/                  微博
│   ├── podcast/                播客脚本
│   └── business-doc/           商业文档
└── shared/
    ├── phrases-common.md       通用禁词（各平台共用）
    └── structures-common.md    通用结构陋习
```

---

## 核心原则

无论哪个平台，AI 味的根源是相同的：

1. **废话铺垫**——说正题之前先宣告说正题
2. **假无生命主语**——数据不会"表明"，趋势不会"推动"，背后有人在做决定
3. **副词依赖**——"深入地""全面地""系统性地"——替换成更强的动词
4. **机械结构**——首先/其次/最后、不是A而是B、综上所述
5. **处方语气**——"你应该""建议读者"——陈述事实，不开处方

具体到每个平台，还有各自的额外规则。

---

## 贡献

欢迎 PR：
- 补充各平台的禁词/结构案例
- 新增平台（知乎 / 抖音文案 / B站简介 / 招聘 JD / 邮件）
- 更好的前后对比案例

---

## 作者

**Frank Shen** · [公众号「F哥漫谈」](https://mp.weixin.qq.com) · CIO / AI 实践者

---

MIT License

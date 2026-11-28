# 创始人使命愿景探索

Kayli 创始人使命愿景探索技能，一份 Agent Skill。让 AI 以教练 Kayli 的身份访谈创始人，帮本人用自己的话说清：公司为谁创造了什么价值、这份价值为什么对客户重要、长远希望公司成为什么样。最后得到一份可修订的使命与愿景 V0.1。价值观由本人决定聊不聊，正式战略留待以后。

不需要 API 密钥，也不用装任何程序。

## 怎么用

技能就是一个文件夹 `founder-mission-vision/`，核心是其中的 `SKILL.md`（Agent Skills 通用格式：开头写 name 和 description，后面是说明正文）。不依赖任何一家的专有功能，放进对应工具的技能目录即可。

| 工具 | 放在哪里 | 怎么开始 |
|---|---|---|
| Claude Code | 全局 `~/.claude/skills/founder-mission-vision/`；单个项目 `.claude/skills/founder-mission-vision/` | 直接说「请用使命愿景访谈技能访谈我」 |
| OpenAI Codex | 全局 `~/.agents/skills/founder-mission-vision/`；单个仓库 `.agents/skills/founder-mission-vision/` | 输入 `/skills` 选择，或用 `$founder-mission-vision` 点名 |
| WorkBuddy | 在对话框说「导入技能」，再拖入 `SKILL.md`；或放到 `~/.workbuddy/skills/founder-mission-vision/` 后重启（路径来自社区资料，尚未与官方文档核对） | 说「请用使命愿景访谈技能访谈我」 |
| 其他支持 Agent Skills 的工具（如 Cursor） | 放进该工具的技能目录 | 按该工具的方式调用 |
| 普通对话界面（不支持技能） | 不用安装 | 把 `SKILL.md` 全文粘贴给模型，再开始对话 |

macOS 或 Linux 上安装到 Codex（全局）：

```sh
mkdir -p ~/.agents/skills
cp -R founder-mission-vision ~/.agents/skills/
```

换成 `~/.claude/skills` 或 `~/.workbuddy/skills` 就是另外两个工具。各工具的目录以它们的官方文档为准，WorkBuddy 的路径尚未与官方文档核对。

开场时可以先告诉 Kayli 这几项，都可以不填：怎么称呼你、公司主要做什么、行业和规模、想要直接还是温和的风格、今天想从哪里聊起（创业初心、客户价值、公司未来、眼前的经营决定或其他）。

## 它会怎么做

- 每轮至多问一个问题，已经说过的不再问；你要结束或暂停时，它只收尾、不提问。
- 「客户很信任我们」这类笼统的话，会请你讲一次实际发生的事。
- 引用客户原话时逐字照抄，不替客户补情绪、动机或原因。客户只说过一句，就只保留这一句，改问这件事对你或公司为什么重要。
- 写使命前，至少把一处「为什么重要」问到底，免得使命写成功能描述；你没答上时换个角度再问一次，还答不上就在初稿里写明这一层先留空。
- 你说出一个取舍的两头时，它会先问一次「如果只能守住一头，你守哪个」；写下愿景后，再用同一个决定问一次：按这个愿景，你会怎么选。
- 愿景画面已经很具体时，它改问公司要长期做好哪件事。
- 承接时只复述你的话，不加「很实在」这类评语，也不用记录腔。
- 你给出的时间跨度（比如十五年）会一直沿用，不会擅自改成三到五年。
- 你要换题、拒答、暂停或结束，它当轮照办。
- 收尾时每一句标出来源（客户原话、你的判断或未来期待），使命能对上客户原话时附上依据；待讨论清单点出还没定的具体事项，包括你跳过的话题；结束时说一句下次从哪接着聊。只有你明确确认过的表述才算定稿，其余标为待讨论。

## 测试用例

`founder-mission-vision/evals/` 里有 13 个场景，覆盖长期愿景、客户原话的两种情况、取舍先问守哪个、写使命前问为什么重要、用经营决定检验愿景、使命挂客户证据、收尾与结束、跨行业和防泄露。每个场景一个文件夹：

- `prompt.md`：开场资料、对话片段和任务。
- `case.yaml`：好的回复应该是什么样。
- `graders/`：每个文件一条能判对错的检查。

手动复跑：在装好技能的智能体里，把某个 `prompt.md` 的正文发过去，拿回复对照 `graders/` 逐条判断。

这些文件采用 Claude Code `claude plugin eval` 的用例格式（需 v2.1.269 及以上，见[官方说明](https://code.claude.com/docs/en/plugin-evals)）。对这个独立技能目录直接运行的命令写法还没在本仓库实测过，所以这里先不给命令。运行评测会真实调用模型并产生费用。

## 隐私

访谈内容由你所用的 AI 工具处理，本技能不收集、不上传任何数据。请用匿名方式描述客户。

## 版本

- v0.2.2：取舍先问守哪个；愿景画面具体时改问公司要长期做好什么；「为什么重要」换角度再问、答不上就标留空；使命初稿附客户原话依据；待讨论清单含跳过的话题，结束时点出下次起点；承接去掉记录腔。Gemini 同版实测：单轮 49/49，全局无评语、无记录腔各 13/13，整场访谈 16/16，顶级创始人教练视角评分 97/100，无否决项。
- v0.2.1：写使命前把「为什么重要」问到底；用开场的经营决定检验愿景；承接不评价；收尾每句标来源并点出具体待讨论事项；切换到直接风格时不丢掉还没答的问题；结束时不复读初稿。Gemini 同版实测：单轮 42/42，整场访谈 15/15，顶级创始人教练视角评分 91/100，无否决项。
- v0.1.0：首个公开版。9 个场景对照测试（带技能 32/32，不带技能 25/32），Gemini 同版实测单轮 34/34、整场访谈 10/10。

## 作者

**KAI LI** · 立凯咨询 · AI经营改善顾问 · AI Operations Improvement Consultant

邮箱：superlady2049@gmail.com

扫码添加飞书联系人：

<img src="assets/lark-qr.png" width="220" alt="KAI LI 飞书二维码">

## 许可证

MIT，见 [LICENSE](LICENSE)。

## English summary

An Agent Skill that turns your AI assistant into Kayli, a coach who interviews a founder and helps them state, in their own words, who the company serves, why that value matters, and where the company should be long-term, ending with a revisable mission and vision draft (v0.1). One question per turn, exact customer quotes, no invented emotions, and it stops when you say stop. Works with Claude Code, OpenAI Codex, WorkBuddy and any tool that reads `SKILL.md`; no API key needed. Docs are in Chinese.

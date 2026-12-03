# cross-examine

**交叉询问式方案审查** —— 一个把计划、设计或决策逐条问到底的 agent skill。

一次只问一题，用弹窗给出 2–4 个具体选项 + 一个「回到上一题」，直到双方理解一致。

> **本 skill 基于 [mattpocock/skills](https://github.com/mattpocock/skills) 的 `grill-me`（及其内核 `grilling`）改写而来。**
> 原版是一个"持续拷问直到达成共识"的访谈 skill；本 skill 保留它的提问纪律与设计树方法论，在其上增加了四档累加、选择性推荐、回退、体检报告、进度卡、pre-mortem 与防点头机制。原版与本文的差异见下方「与原版的差异」。

## 它解决什么问题

人和 AI 聊方案时，最常见的失败不是"AI 不够聪明"，而是：

- AI 一次抛出十几个问题，你懒得逐个答，最后全选"同意"；
- 你答了什么、哪些是自己拍的、哪些是 AI 替你填的，聊完就忘了；
- 真正危险的决策埋在最后，前面全在聊配色和命名；
- 聊到一半发现方向错了，但前面十几项决定已经建立在这个错误方向上。

这个 skill 用「一次一题 + 设计树 + frontier」把决策顺序摆正，再用可选的档位机制控制你要付出多少注意力。

## 安装

单个 `SKILL.md` 就是全部逻辑，无依赖、无运行时注入、不改宿主程序。

```bash
# 通用位置（多数 agent 都读）
mkdir -p ~/.agents/skills/cross-examine
curl -fsSL https://raw.githubusercontent.com/JRAINL/cross-examine/main/skills/cross-examine/SKILL.md \
  -o ~/.agents/skills/cross-examine/SKILL.md
```

或者直接 clone 整个仓库，把 `skills/cross-examine/` 整个文件夹放进你的 skills 目录：

```bash
git clone https://github.com/JRAINL/cross-examine.git
cp -r cross-examine/skills/cross-examine ~/.agents/skills/
```

Windows PowerShell 版：

```powershell
$d = "$env:USERPROFILE\.agents\skills\cross-examine"
New-Item -ItemType Directory -Path $d -Force | Out-Null
Invoke-WebRequest -UseBasicParsing `
  -Uri "https://raw.githubusercontent.com/JRAINL/cross-examine/main/skills/cross-examine/SKILL.md" `
  -OutFile "$d\SKILL.md"
```

各 agent 的 skills 目录：

| Agent | 位置 |
|---|---|
| DeepSeek Harness / Codex / 多数遵循 `.agents` 约定的 agent | `~/.agents/skills/cross-examine/` |
| WorkBuddy | `~/.workbuddy/skills/cross-examine/` |
| Claude Code | `~/.claude/skills/cross-examine/` |

本机已是这个布局，无需重复下载：`~/.agents/skills/cross-examine/` 与 `~/.workbuddy/skills/cross-examine/` 各有一份。

没有弹窗工具的 agent 会自动降级成正文逐题提问，功能不减。

## 触发

说这些话会进来：

- `交叉询问`
- `cross-examine`
- `帮我过一遍方案`
- `这方案有什么坑`
- `决策树式追问`

也可以直接 `/cross-examine`。

**不会**抢这些（归原版 `grill-me`）：`grill me`、`拷问我`、`盘问我`。

## 用法

```
你：交叉询问，我想给一个小安卓 App 加个夜间模式
```

然后它会：

1. **先给你推荐一个档位**（并写明为什么是这档、放弃了什么）
2. 问你节奏（标准 / 快扫 / 逐题慢慢聊）
3. 开始一次一题地访谈，每题都有「↩ 回到上一题」

## 四档累加

```
一档 = 原版节奏 + 选择性推荐 + 回退位
二档 = 一档 + 开场定节奏 + 收尾体检报告
三档 = 二档 + 每轮进度卡 + 本轮风险提示 + 「不知道」进假设簿
四档 = 三档 + pre-mortem + 连续 3 次同意强制反弹 + 手感题转一次性原型
```

| 能力 | 一档 | 二档 | 三档 | 四档 |
|---|:--:|:--:|:--:|:--:|
| 一次一题 + 设计树 | ✓ | ✓ | ✓ | ✓ |
| 每题回退位 `↩ 回到上一题` | ✓ | ✓ | ✓ | ✓ |
| 选择性推荐（`➡️ 推荐` + 写明代价） | ✓ | ✓ | ✓ | ✓ |
| 开场档位推荐、节奏推荐 | ✓ | ✓ | ✓ | ✓ |
| 收尾体检报告 | | ✓ | ✓ | ✓ |
| 每轮进度卡 + 风险提示 + 假设簿 | | | ✓ | ✓ |
| pre-mortem + 防点头 + 转原型 | | | | ✓ |

**档位不影响题数。** 四档问的题一样多，题数只由议题有多少真实分叉决定。没有上限，也没有"到第 N 题就收尾"的阀门——想停就说「收尾吧」。

## 三个核心设计

### 1. 不是每题都给推荐

硬造推荐等于撒谎，也会把访谈变成走过场。

**给推荐**（满足任一条）：有明显更优解且依据客观（安全、可维护、成本、平台限制）／不可逆或返工代价高／你在这块没有判断力／优劣差距大但不显眼。

**不给推荐**（满足任一条）：纯偏好（命名、配色、文案语气）／这是取事实不是选方案／你已经表过态／真的五五开／是你自己的取舍（时间、预算、优先级）。

给了推荐就必须写代价，不能只写好处。

### 2. 回退不是删掉，是列出连带影响

点 `↩ 回到上一题` 后，它会先告诉你：

> 撤销「存 SQLite」会让这 2 项站不住：①不做连接池 ②单文件部署。要一并撤销吗？

确认后才清，不默默删东西。

### 3. 「不知道」是一等公民

答"不知道"不会卡住，它会替你给一个暂定值并标出来，同时记进**假设簿**（内容 / 不成立会怎样 / 代价 1–5）。收尾时按"不成立代价多大"排序交给你。

## 与原版的差异

原版 [`mattpocock/skills`](https://github.com/mattpocock/skills) 的 `grill-me` 是一句话壳子，指向内核 `grilling`：

```yaml
name: grill-me
description: A relentless interview to sharpen a plan or design.
disable-model-invocation: true
```
> Call the Skill tool with "grilling".

本 skill 在这个内核之上增加了：

| 增加项 | 为什么 |
|---|---|
| 档位（四档累加） | 原版强度固定，小事情用起来偏重 |
| 选择性推荐 + 写明代价 | 原版有推荐但格式松散，且不区分"该推"和"不该推" |
| 回退位 + 连带影响确认 | 原版走错一步只能重来 |
| 收尾体检报告 | 原版结束只给一句汇总，看不出哪些是自己拍的 |
| 进度卡 + 风险提示 | 长访谈中间容易失去方位 |
| pre-mortem | 强制想一次"半年后它为什么让你失望" |
| 防点头 | 连续 3 次同意就反弹一次，避免"四十个问题全答同意" |
| 假设簿 | "不知道"不再是死胡同 |

保留不变的：一次一题、弹窗形态、2–4 个具体选项、设计树与 frontier、事实归 agent 自己查。

## 许可

MIT，见 [LICENSE](LICENSE)。

原版 `grill-me` / `grilling` 版权归 [Matt Pocock](https://github.com/mattpocock/skills)，同样以 MIT 发布。

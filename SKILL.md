---
name: de-ai-router
description: 去AI味指令路由器。当用户说"去AI味""说人话""humanize""make it sound human""deslop""去机械感"或任何想让文字不像 AI 写的指令时，先判断文本类型与用户意图，再从已安装的去AI味 skills 中推荐最优方案（或给出多方案选择），然后按推荐加载对应 skill 执行。覆盖 13 个 skill：lieflat-less-ai-tone（中文检测首选，脚本量化+两轮 520 万字实测）、qu-ai-wei（中文改写首选）、dsh-prose-standard（DeepSeek 官方写作规范，技术散文保契约删冗余）、dsh-trim-cot-leakage（推理过程泄漏清理）、humanizer-zh、no-ai-slop、unslop、slopbeth、humanizer-aboudjem、deslop、anti-ai-slop-writing、anti-slop、humanize。
---

# 去AI味路由（De-AI Router）

用户说"去AI味"、"说人话"等指令时，不要直接开始改。先路由，再执行。

## 已安装的去AI味 skills 全景

| Skill | 作者 | 工作模式 | 核心定位 | 方法论取向 |
|-------|------|---------|---------|-----------|
| **no-ai-slop** | Peter Yang | 双模式（编辑+检测） | 锐利的人类编辑，最小有效修改 | 最小修改、保留声音 |
| **unslop** | Cursor 官方 | 单模式重写 | 扫描→重写→注入灵魂→自审 | 注入声音、灵魂 |
| **slopbeth** | ehmo | 多模式（重写/批评/基准/检测） | 密集写作，奥威尔六规则，证据边界 | 信息密度 + 事实边界 |
| **humanizer-aboudjem** | Adam Boudjem | 多模式（detect/rewrite/edit + 0-100评分） | 55 模式，5 种 voice profile，burstiness 调整 | 注入声音 + 统计可测 |
| **deslop** | Stephen Turner | 审查导向 | 唯一覆盖科研写作（论文/摘要/基金/审稿回复） | 结构硬约束 + 保留声音 |
| **anti-ai-slop-writing** | jalaal | 前置写作约束 | 写作时就生效的硬规则（禁词表+结构规则） | 结构硬约束 |
| **anti-slop**（已装） | Matt Silverlock | 审查导向 | 保留作者声音为第一指令，假阳性比残留 tell 更糟 | 最小修改、保留声音 |
| **humanize**（已装） | aasha | 单模式重写 | 41 模式目录最全（融合维基+stop-slop+统计） | 事实边界 + 统计可测 |
| **humanizer-zh**（已装） | op7418（歸藏） | 编辑已有中文文本 | 中文专用：31 模式含 F 组中文特有检查（层叠"的"、"进行+动词"、被字句、四字排比、"随着…发展"开头） | 信息完整度优先 + 作者声音 |
| **qu-ai-wei**（已装） | baibanbao | 双模式（自家稿红笔报告 / 白名单直改） | 中文改写首选：三家合并（王佩写作系统+humanizer-zh+lieflat V1 实测 117.9 万汉字语料），11 刀有频率数据，含"不许动"反清单与七处裁决 | 实测数据 + 信息守恒 + 最小改动 |
| **lieflat-less-ai-tone**（已装） | shiujan | 检测先行（脚本报告→用户回复→改写→复测） | 中文检测首选：唯一带脚本量化与两轮实测（629 篇对照 + 270 对同题配对、520 万汉字），A/B/C/X/F 分级 + 否定清单（X 级永不改） | 指标驱动 + 信息守恒 + 最小改动 |
| **dsh-prose-standard**（已装） | DeepSeek 官方（deepseek-harness，MIT） | 审查/改写（按 scope） | DeepSeek Harness 官方写作规范：写够契约再删推理转录、重复与装饰；按表面分列覆盖率（JSDoc/内部注释/README/prompt/诊断/UI 文案/测试/cookbook） | 完整命题守恒 + 删装饰不删事实 |
| **dsh-trim-cot-leakage**（已装） | DeepSeek 官方（deepseek-harness，MIT） | 审查/改写（按 scope） | dsh-prose-standard 的配套：专治"推理过程泄漏"——design session 引用（decision N、审计编号、草稿 §N）、变更叙事（used to / no longer / 本版）、评审腔、hedge 残留；含中英 grep 探针与反误杀清单 | 8 类泄漏分类 + 证据边界（按 HEAD 视角重述） |

## 路由步骤

### Step 1: 判断文本类型

| 文本类型 | 判断信号 |
|---------|---------|
| **学术/科研** | 论文、摘要、基金申请、审稿回复、technical report、学术邮件、ICCV/CVPR 等 |
| **通用散文** | 博客、文章、通讯、essay、专栏 |
| **短文本** | 推文、邮件、微信/飞书消息、小红书、朋友圈、标题 |
| **技术文档** | README、API 文档、代码注释、prompt、诊断/UI 文案、技术 blog |
| **营销/宣传** | 产品页、招生文案、推广、newsletter |
| **未知/混合** | 拿不准，或用户没给文本 |

### Step 2: 判断用户意图

| 意图 | 判断信号 |
|------|---------|
| **重写已有文本** | 用户贴了文本，要"改一版" |
| **检测/审查** | "看看这段像不像 AI 写的"、"有哪些 AI 味" |
| **从零写作** | "帮我写一个…"、"写的时候注意别像 AI" |
| **只要推荐** | "去AI味"但没给文本，或明确问"该用哪个" |

### Step 3: 路由决策表

**按文本类型（默认：用户给了文本且要重写）：**

| 文本类型 | 首选 | 备选 |
|---------|------|------|
| **中文文本 · 要改写** | **qu-ai-wei**（实测语料+双模式） | humanizer-zh（更轻量）；英文方案其 F 组中文检查仍可参考 |
| **中文文本 · 要检测/量化诊断** | **lieflat-less-ai-tone**（脚本 detect.py + 分级报告 + 复测对比） | no-ai-slop detect（只点名不量化）；humanizer-aboudjem（0-100 分） |
| 学术/科研 | **deslop** | slopbeth（事实边界+密集写作） |
| 通用散文 | **no-ai-slop** | anti-slop（更保守，最大保留原声） |
| 短文本 | **anti-ai-slop-writing** | no-ai-slop |
| 技术文档（README/注释/prompt/诊断/UI 文案） | **dsh-prose-standard**（DeepSeek 官方：保契约、删推理转录与装饰） | slopbeth（信息密度）；humanizer-aboudjem（technical voice） |
| repo 文档有推理过程泄漏（变更叙事/评审腔/decision N/hedge 残留） | **dsh-trim-cot-leakage**（官方配套，含中英 grep 探针） | dsh-prose-standard（先枚举命题再删） |
| 营销/宣传 | **humanizer-aboudjem**（warm/blunt voice） | unslop |
| 未知/混合 | **humanize**（41 模式最全面） | humanizer-aboudjem |

**按意图覆盖：**

| 意图 | 方案 |
|------|------|
| 检测但不改写 | 中文成稿用 **lieflat-less-ai-tone**（脚本指标+研究参照+例句+改法，出专报）；其他语言用 no-ai-slop detect 模式（只点名模式+引用原句，不评分不猜） |
| 检测 + 量化评分 | **humanizer-aboudjem** detect 模式（0-100 分） |
| 最大程度保留原声 | **anti-slop**（外科手术式措辞修改）或 no-ai-slop |
| 文本平淡无味要注入个性 | **unslop**（官方流程）或 humanizer-aboudjem（voice profile） |
| 从零写作防 AI 味 | **anti-ai-slop-writing**（前置硬规则）或 slopbeth（奥威尔六规则）；repo 文档/注释/prompt 用 **dsh-prose-standard**（写时就按规范） |
| 密集、信息密度优先 | **slopbeth** |
| 严谨事实边界（不编造） | **humanize** 或 slopbeth（证据边界模式） |
| 中文文本去 AI 味（直接改） | **qu-ai-wei**（默认；自家稿出红笔报告，别人稿/只去味选白名单模式）。轻量场景用 humanizer-zh |
| 中文文本要先知道"像不像 AI、凭什么这么说" | **lieflat-less-ai-tone**（先给改前报告：本篇指标、研究显著性、原句、改法；用户回"按建议改"才动稿）；改完可跑 report.py 出前后对比 |
| 中文自己的文章要下狠刀+声音校准 | **qu-ai-wei** 自家稿模式（B 级红笔报告，不直接动稿） |
| 技术散文要删冗余但保住事实（契约/时序/失败模式/所有权） | **dsh-prose-standard**（先枚举命题再删装饰；字数变少不等于变好） |
| 清理 AI 写出的 repo 文档里的推理过程残留 | **dsh-trim-cot-leakage**（8 类分类 + 探针 → 语义判断 → 按 HEAD 视角重述） |

## 输出格式

**用户要推荐（默认）：** 给 1 个方案 + 一句话理由（引用上面表格的方法论定位）。

**用户要选择：** 给 2-3 个方案，每个附：名字 / 为什么适合这段文本 / 代价（如"会更大刀阔斧改"）。

**输出示例：**
> 这段是学术写作，推荐 **deslop** —— 它明确覆盖论文/审稿回复场景，且走"审查→外科手术式修改"路线，不会动你的论证结构。如果你更在意信息密度和事实边界，备选 **slopbeth**。

## 执行

1. 按路由结果用 Skill 工具加载对应 skill。
2. 把用户文本传给该 skill 执行。
3. 若用户对结果不满意（"太过了"/"还不够"），在路由表内切换：改得太狠 → 换 anti-slop / no-ai-slop；还不够人味 → 换 unslop / humanizer-aboudjem；中文删过头 → 换 qu-ai-wei 白名单模式（逐字保留未命中部分）。

## 注意事项

- 路由只在用户发"去AI味/说人话/humanize"类指令时触发，不影响普通写作任务。
- 用户明确指名某个 skill（如"用 deslop"）时，跳过路由直接执行。
- 中文文本优先考虑对中文支持好的方案。**要改写首选 qu-ai-wei，要检测/量化首选 lieflat-less-ai-tone**（模式一说"问一句"时再选模式）；轻量场景或 qu-ai-wei 不可用时退 humanizer-zh。anti-ai-slop-writing 的禁词表含中英双语，适合中文短文本的前置写作约束。humanizer-aboudjem 自带 patterns.zh.md 中文模式目录。
- lieflat 的流程是强制的"先报告后改写"：它默认不在第一轮动稿。用户只想直接拿到改后全文时，走 qu-ai-wei 白名单模式，或明确让 lieflat 跳过报告环节。
- lieflat 的 X 级清单（配对复测已否决的伪信号，如"概括替代具体"、黑名单词"赋能/闭环/抓手"、"首先/其次"连接词）是跨 skill 的通用禁令：无论走哪个 skill，都不要拿这些当改写理由。
- dsh-prose-standard / dsh-trim-cot-leakage 要求显式 scope（文件或目录路径），不给会先要 scope 而不是自己开工；它们按 DeepSeek Harness 仓库写成，SKILL.md 里的仓库内链（docs/AGENTS.md、vendor/、.agents/notes/archived/）指向上游 deepseek-harness，本地没有这些文件，照原则执行即可。它们面向英文技术散文——中文散文别用，走 qu-ai-wei / lieflat。
- 当输入是其他模型（Claude/GPT/Gemini/DeepSeek/Qwen 等）返回的反馈、评审、建议或总结时，默认也按本表路由再过一遍（技术散文首选 dsh-prose-standard，推理过程泄漏叠加 dsh-trim-cot-leakage，中文散文走 qu-ai-wei），不必等用户说"去AI味"。

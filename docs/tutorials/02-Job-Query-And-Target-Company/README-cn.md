# 用 AI 规划求职搜索策略

> 这节课教你用两个 AI slash command，快速生成求职搜索策略：**搜哪些关键词**（Job Query）和**投哪些公司**（Job Company）。把策略规划交给 AI，你把精力放在真正投递和面试准备上。

---

## 为什么需要搜索策略？

很多人求职的第一步是打开 LinkedIn，输入"Software Engineer"，然后开始一个个翻看结果。

这个方法的问题是：**太随机了**。

- 你可能漏掉了更适合你的关键词组合
- 你可能忽略了那些不在 LinkedIn 上招人的公司
- 你可能在错误的平台上浪费时间

更聪明的做法是：**先花 30 分钟规划策略，再开始执行**。

这就像打仗之前先看地图——你需要知道：
1. **搜什么关键词**能找到最匹配的岗位？不同平台的搜索词应该怎么优化？
2. **有哪些公司**值得直接去官网投递？它们的 Career Page 在哪里？

这两件事，以前需要你自己花几个小时调研。现在，AI 可以在几分钟内帮你完成。

---

## 前置条件

这节课假设你已经完成了以下准备工作：

**你的定位已经想清楚了**
- 你知道自己想找什么方向的工作（Data Scientist？Software Engineer？Product Manager？）
- 你了解自己的优势和卖点
- 你的简历已经梳理好了

**你的个人资料已经准备好了**

在 `./profile/` 目录下准备以下文件：
- [resume.md](./profile/resume.md) - 你的简历（必需）
- [objective.md](./profile/objective.md) - 求职目标（必需）
- [narrative.md](./profile/narrative.md) - 个人叙事/补充说明（可选）

如果你还没准备好这些，建议先整理好再来。

---

## 本课程的两个工具

这节课包含两个 AI slash command，它们帮你完成求职规划的前期工作：

### `/job-query-cn` — 生成搜索关键词策略

**它做什么：**
- 分析你的简历和求职目标
- 生成 5-10 个优化的搜索关键词组合
- 为不同平台（LinkedIn、Indeed、Glassdoor 等）推荐 Filter 设置
- 输出可以直接复制粘贴使用的搜索词

**输出文件：**
- [job/query.tsv](./job/query.tsv) — 搜索词列表
- [job/filter.tsv](./job/filter.tsv) — Filter 设置建议

### `/job-company-cn` — 调研目标公司列表

**它做什么：**
- 根据你的背景和行业偏好，确定目标公司列表
- 联网搜索每个公司的官方 Career Page
- 评估公司的 H1B 友好度（如果你需要签证 sponsor）
- 输出公司清单和个性化描述

**输出文件：**
- [job/company.tsv](./job/company.tsv) — 公司列表（含 Career Page 链接和描述）

---

## 工作流程

整个流程很简单：

```
Step 1: 运行 /job-query-cn
        → 获得搜索关键词 + Filter 建议
        ↓
Step 2: 运行 /job-company-cn
        → 获得目标公司列表 + Career Page 链接
        ↓
Step 3: 开始执行
        → 用搜索词在各平台搜索岗位
        → 去目标公司官网直接投递
```

---

## 工具 1: `/job-query-cn` — 搜索关键词策略

### 这个工具解决什么问题？

你可能知道自己想找 "Data Scientist" 的工作，但你知道应该搜什么关键词吗？

- "Data Scientist" vs "ML Engineer" vs "Applied Scientist" — 哪些适合你？
- 应该加 "Entry Level" 还是 "-Senior"？
- LinkedIn 和 Indeed 的搜索逻辑有什么不同？

这个工具帮你想清楚这些问题，生成一套可以直接使用的搜索策略。

### 搜索词分层逻辑

AI 会生成三个层次的搜索词：

**Layer 1: 精准匹配（高相关性）**
- 直接匹配你的目标岗位名称
- 格式：`"Data Scientist" Entry Level`
- 特点：结果少但相关性高

**Layer 2: 技能组合（中等覆盖）**
- 你的核心技能 + 岗位类型
- 格式：`Python Machine Learning Engineer`
- 特点：覆盖用不同名称招聘的同类岗位

**Layer 3: 宽泛搜索（最大覆盖）**
- 单一技能或领域关键词
- 格式：`NLP` 或 `FinTech Data`
- 特点：可能发现意外的好机会

### 如何使用

直接在 Claude Code 中运行：

```
/job-query-cn
```

AI 会：
1. 读取你的 `profile/` 目录下的文件
2. 分析你的背景，提取关键信息
3. 生成搜索词和 Filter 建议
4. 向你确认是否需要调整
5. 输出到 [job/query.tsv](./job/query.tsv) 和 [job/filter.tsv](./job/filter.tsv)

### 输出示例

**`job/query.tsv`** — 搜索词列表：

```
query                                    layer   platform   description
"Data Scientist" Entry Level             L1      All        精准匹配目标岗位
"Machine Learning Engineer" -Senior      L1      All        排除高级岗位
Python ML NLP Engineer                   L2      LinkedIn   技能组合覆盖
Applied Scientist                        L2      All        岗位别名
FinTech Data                             L3      All        行业+领域宽泛搜索
```

**`job/filter.tsv`** — Filter 建议：

```
filter_type          value                platform    description
Experience Level     Entry/Associate      All         匹配你的经验水平
Date Posted          Past Week            All         关注新发布的岗位
Job Type             Full-time            All         排除实习/兼职
Easy Apply           Consider both        LinkedIn    Easy Apply 竞争激烈但量大
```

### 下一步

拿着生成的搜索词，去各大平台搜索：
- 打开 LinkedIn Jobs，输入 Layer 1 的搜索词
- 设置 AI 建议的 Filter
- 保存感兴趣的岗位
- 再用 Layer 2、Layer 3 的搜索词扩大覆盖面

---

## 工具 2: `/job-company-cn` — 目标公司调研

### 这个工具解决什么问题？

除了在 LinkedIn 上搜索岗位，还有一种策略是**直接去目标公司的官网投递**。

为什么这样做？
- 有些公司不在 LinkedIn 上招人，或者只放部分岗位
- 官网投递可能更受重视（说明你专门找过这家公司）
- 你可以发现一些"隐藏"的岗位

问题是：你怎么知道应该投哪些公司？每家公司的 Career Page 又在哪里？

这个工具帮你解决这两个问题。

### AI 如何确定目标公司？

AI 会根据你的背景，从以下维度筛选公司：

**公司类型分布**
- 大厂（FAANG 级别）— 资源多、名气大
- 知名独角兽 — 成长快、机会多
- 传统行业科技部门 — 稳定、竞争相对小
- 靠谱初创（有知名 VC 背书）— 学习多、成长快

**行业匹配**
- 优先你偏好的行业
- 覆盖你可接受的行业

**签证友好度**
- 如果你需要 H1B sponsor，优先历史上支持签证的公司
- AI 会查询 h1bdata.info 等数据源

### 如何使用

直接在 Claude Code 中运行：

```
/job-company-cn
```

AI 会：
1. 读取你的 profile 和搜索策略（如果已运行过 `/job-query-cn`）
2. 分析并确定目标公司列表
3. 向你确认是否需要调整
4. 联网搜索每个公司的 Career Page
5. 生成个性化描述
6. 输出到 [job/company.tsv](./job/company.tsv)

### 输出示例

**`job/company.tsv`**：

```
company      career_url                              industry    size        h1b_friendly  description
Google       https://careers.google.com              Tech        Enterprise  Yes           搜索/云/AI 巨头；大量 Data/ML 岗位；历史上支持 H1B
Stripe       https://stripe.com/jobs                 FinTech     Unicorn     Yes           支付基础设施；Data 团队做风控和增长；积极 sponsor
Bloomberg    https://careers.bloomberg.com           FinTech     Enterprise  Yes           金融数据服务；NYC 总部；大量 Quant/Data 岗位
Datadog      https://careers.datadoghq.com           DevOps      Unicorn     Likely        监控平台；ML 用于异常检测；上市公司
```

### H1B 友好度判断标准

- `Yes` — 近年有大量 H1B 申请记录，或官网明确表示支持
- `Likely` — 有 H1B 记录但数量较少，或行业惯例支持
- `No` — 明确不支持，或无任何 H1B 申请记录
- `Unknown` — 无法确认

### 下一步

拿着生成的公司列表：
1. 逐个访问 Career Page 链接
2. 在各公司官网搜索与你匹配的岗位
3. 直接在官网投递

---

## 文件结构

```
project/
├── profile/                 # 你需要准备的个人资料
│   ├── resume.md            # 你的简历（必需）
│   ├── objective.md         # 求职目标（必需）
│   └── narrative.md         # 补充说明（可选）
│
├── job/                     # AI 生成的输出
│   ├── query.tsv            # 搜索词列表
│   ├── filter.tsv           # Filter 建议
│   └── company.tsv          # 目标公司列表
│
└── .claude/skills/          # AI 工具定义
    ├── job-query-cn/        # /job-query-cn 命令
    └── job-company-cn/      # /job-company-cn 命令
```

---

## 常见问题

### 为什么要分三个层次的搜索词？

因为不同层次解决不同问题：
- **Layer 1** 保证精准 — 找到最匹配的岗位
- **Layer 2** 扩大覆盖 — 覆盖用不同名称招聘的同类岗位
- **Layer 3** 防止遗漏 — 发现意外的好机会

如果只用 Layer 1，你可能错过很多好机会；如果只用 Layer 3，你会被海量不相关的结果淹没。

### 为什么要直接去公司官网投递？

三个原因：
1. **更全面** — 有些岗位只在官网上
2. **更受重视** — 说明你专门研究过这家公司
3. **避免竞争** — LinkedIn 上热门岗位可能有几千人申请

### AI 会不会搜到过时的 Career Page 链接？

有可能。AI 会尽量验证链接的有效性，但网站会更新。建议你在使用前快速点击确认链接能打开。

### 我可以添加或排除特定公司吗？

可以。运行 `/job-company-cn` 时，AI 会先向你展示拟搜索的公司列表，你可以要求添加或排除特定公司，然后 AI 再开始搜索。

---

## 导师寄语

### 为什么要学这个？

求职的本质是一个匹配问题：你需要找到和你背景、目标、偏好匹配的机会。

但匹配的前提是**覆盖**——你必须先知道有哪些可能的选择，才能从中筛选出最匹配的。

很多人求职的问题不是"不够努力"，而是**视野太窄**：
- 只知道搜索几个固定的关键词
- 只在 LinkedIn 一个平台上找
- 只知道几家最有名的公司

这节课教你的两个工具，本质上是在帮你**扩大视野**：
- `/job-query-cn` 帮你发现更多可能的搜索关键词
- `/job-company-cn` 帮你发现更多值得投递的公司

**关键洞见：**
- 搜索策略不是一成不变的，应该根据市场反馈不断调整
- 不要只依赖 LinkedIn，直接去公司官网是一种被低估的策略
- AI 擅长的是"覆盖面"和"效率"，最终的判断和决策还是你自己的

### 下一步

完成这节课后，你应该有：
1. 一套可以直接使用的搜索关键词
2. 一份目标公司列表和它们的 Career Page 链接

接下来，你可以：
- 开始在各平台搜索岗位
- 去目标公司官网直接投递
- 根据投递反馈，调整你的搜索策略

求职是一个持续优化的过程。这节课给你的是起点，不是终点。

祝你好运。

---

## 快速参考

**Slash Commands：**
- `/job-query-cn` — 生成搜索关键词和 Filter 建议
- `/job-company-cn` — 调研目标公司和 Career Page

**输入文件（你需要准备）：**
- [profile/resume.md](./profile/resume.md) — 你的简历
- [profile/objective.md](./profile/objective.md) — 求职目标
- [profile/narrative.md](./profile/narrative.md) — 补充说明（可选）

**输出文件（AI 生成）：**
- [job/query.tsv](./job/query.tsv) — 搜索词列表
- [job/filter.tsv](./job/filter.tsv) — Filter 建议
- [job/company.tsv](./job/company.tsv) — 目标公司列表

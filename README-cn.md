# 用 Agent Skill 升级你的 AI 求职系统

> 这节课接着前面继续。如果你之前用过 Prompt 模板拼接的方式生成求职提示词，那么这节课教你一个更高级的方法：**用 Agent Skill 让 AI 主动分析你的资料、互动问你、动态生成提示词**。同样的输入、同样的输出位置，但效果好得多。

---

## 这节课为什么值得学

如果你做过之前的练习，你会发现一个明显的问题：模板拼接生成的提示词，本质上是把你的简历、目标、要求**简单地堆叠**成一个长文本。AI 拿到的只是这堆字符串，它没办法做这些事:

- 看完你的简历后说"你这种情况建议优先这几个 role"
- 发现你的目标里没写 H1B 需求，主动问你一下
- 根据你是新人还是老兵，自动调整推荐策略
- 写 cold message 时，自动从校友、项目、技能、人设几个角度各出一条让你挑

为什么模板做不到？因为模板就是字符串替换，它**不"理解"你的内容**。

**Agent Skill 不一样。** 它是一个能读你输入、能跟你对话的小程序。它会:

1. **分析**你的简历、目标、narrative，自己提炼出关键字段
2. 对于不确定或缺失的字段，**互动问你**（选择题，每题都有自由输入选项）
3. 拿到答案后，**动态生成**针对你这个人情况的提示词

同样是用你的资料，但生成的提示词质量翻几倍。

> 这节课的前置条件是你已经学过 **Claude Code Slash Command** 那一节。如果还没学，强烈建议先去学，否则你只会用这些命令，而不会改造它们。

---

## 前置条件

**你需要的工具:**

- **Claude Code** — 本地终端 AI Agent，三个 Slash Command 都在这里跑
- **Claude for Chrome** — 能操作浏览器的 AI，用来跑前两个 Skill 生成的提示词
- **LinkedIn 账号** — 已登录在 Chrome 里

**你需要的资料:**

每个 Skill 都会按这个优先级去找你的资料:

1. **你在对话里直接贴** — 最高优先级
2. **你明确告诉它路径** — 比如 `/gen-job-search-prompt 我的简历在 path/to/another-resume.md`
3. **默认文件位置** — 都没说就去下面这几个地方找

默认位置:

- [profile/resume.md](./profile/resume.md) — 你的简历（基本必需）
- [profile/objective.md](./profile/objective.md) — 求职目标（基本必需）
- [profile/narrative.md](./profile/narrative.md) — 项目深度说明（可选）
- [profile/job-description.md](./profile/job-description.md) — 目标岗位 JD（工具 2、3 用）
- [docs/contacts.md](./docs/contacts.md) — 联系人列表（工具 3 用）

这个三层 fallback 的设计很关键: 你想偷懒就用默认文件，想灵活就在对话里贴或者指路径。每次生成提示词都不用动文件。

---

## 三个新工具

这节课用三个 Slash Command Skill:

- `/gen-job-search-prompt` — 找岗位
- `/gen-contact-finder-prompt` — 找联系人
- `/gen-outreach-message` — 批量写 cold message

每个命令后面都可以**附加额外要求**:

```
/gen-job-search-prompt 这次只找 remote 的岗位，公司规模 100 人以内
```

也可以**临时提供资料**:

```
/gen-job-search-prompt 我换了一份简历，看这个:
[粘贴新简历内容]
```

下面分别介绍。

---

## 工具 1: /gen-job-search-prompt（找岗位）

### 它做什么

读你的简历 + 目标 + 额外要求，**互动问你**几个关键字段，最后生成一个高质量的 LinkedIn 搜索提示词到 [docs/linkedin-job-search-prompt.md](./docs/linkedin-job-search-prompt.md)。

它会问你的关键字段:

- 目标找几个岗位？（默认 20）
- 经验级别？（默认 Entry Level / 0-3 年）
- H1B 政策？（这个永远必问，因为太关键了）
- 工作类型？（Full-time / Contract / Intern）
- 发布时间窗口？（默认 14 天内）
- 地点 / 远程偏好？
- TSV data 用中文还是英文输出？（永远必问，因为可能是中国人也可能是美国人）

### 跟模板生成器对比

**模板版本生成的提示词:**
- 把简历整段塞进去
- 把目标整段塞进去
- "Additional Requirements" 区块经常是空的
- 让下游 AI 自由发挥

**Skill 版本生成的提示词:**
- 主动从你的资料 + 回答里提炼出 **Hard Filters**（必须满足的硬条件），写成 key:value 清单放在提示词最前面
- 头部还有 hardcode 的 **Critical Reminders** 区块，专门强调 AI 最容易忽视的两点: H1B 政策和经验级别
- Target roles 部分主动**拓宽到邻近 roles**，避免漏斗太窄
- 严格规定 TSV header 必须是 19 列中文，按你的 Google Sheets 模板顺序

### 怎么用

1. 准备好 [profile/resume.md](./profile/resume.md) 和 [profile/objective.md](./profile/objective.md)
2. 在 Claude Code 里运行:
   ```
   /gen-job-search-prompt
   ```
3. Skill 读完你的资料，**一次性问你**几个选择题（不会反复打断）。每题都有默认选项和"Other（自由输入）"
4. 回答完，提示词写入 [docs/linkedin-job-search-prompt.md](./docs/linkedin-job-search-prompt.md)
5. 打开 Claude for Chrome，登录 LinkedIn，进 Jobs 搜索页，搜你想搜的关键词，把生成的提示词粘贴给 Chrome AI
6. AI 在浏览器里点击、读 JD、评分、整理，最后吐一份 19 列 TSV 给你
7. 把 TSV 复制到 Google Sheets 就能直接用

### 输出长什么样

TSV 19 列，中文 header，跟 Google Sheets 模板严格对齐:

```
申请日期	发布日期	关注度	公司	岗位分类	具体岗位名称	申请状态	国家	是否远程	工作类型	是否Sponsor H1B	公司简介	岗位描述简介	岗位和简历匹配度简要分析	招聘广告链接	深度调研报告链接	来源	公司联系人	重要邮件链接记录
```

其中 13 列由 AI 填，6 列留空给你后续在 Google Sheets 里手填（申请日期、关注度、申请状态、深度调研链接、公司联系人、重要邮件链接）。

---

## 工具 2: /gen-contact-finder-prompt（找联系人）

### 它做什么

读目标岗位 JD + 你的简历，**互动问你**几个关键字段，生成一个 LinkedIn Contact Finder 提示词到 [docs/linkedin-contact-finder-prompt.md](./docs/linkedin-contact-finder-prompt.md)。

它会问你的关键字段:

- 你的 outreach 目标？（Referral 直推 / Info Chat 先聊 / Hybrid 混合 / Other）
- 输出语种？
- 每类人想找几个？（默认 Alumni 5、Future Peer 5、Recruiter 3、HM 2）
- 多个学校时优先哪所？（如果简历里有多个学校才会问）

### 跟模板生成器对比

最大的升级是 **JD 蒸馏**:

**模板版本:** 把 100+ 行的完整 JD 整段塞进去（一半是公司软文），下游 AI 要看着这堆东西去搜人。

**Skill 版本:** Skill 自己先读完 JD，提炼出 9 个关键事实（公司名 / 岗位 / 经验级别 / 团队 / 技术栈 / 地点 / Sponsorship 政策 / 薪资 / 可能的 HM 头衔），下游 AI 主要看这些蒸馏过的事实就够了。原始 JD 仍然附在最后作为兜底参考。

token 节省 70%+，焦点更明确，搜索结果质量更高。

另外还有三条 hardcode 的 **Critical Reminders**:
- 必须确认 "Currently at [Company]" — LinkedIn 搜索常返回前员工
- 跳过 "Open to Work" 标签的人 — 他们自己在求职，给不了 referral
- Alumni 同校就够，同专业是 bonus 不是要求 — 不要过滤太严

### 怎么用

1. 把目标岗位的完整 JD 复制到 [profile/job-description.md](./profile/job-description.md)（或者直接贴对话里）
2. 在 Claude Code 里运行:
   ```
   /gen-contact-finder-prompt
   ```
3. 回答几个选择题
4. 提示词生成到 [docs/linkedin-contact-finder-prompt.md](./docs/linkedin-contact-finder-prompt.md)
5. 打开 Claude for Chrome，进目标公司的 LinkedIn 主页（如 `linkedin.com/company/nasdaq`），粘贴提示词
6. AI 帮你搜出四类人，输出 TSV
7. 把 TSV 保存到 [docs/contacts.md](./docs/contacts.md)，给工具 3 用

### 输出长什么样

TSV 12 列，英文 header（找人没那么严格，英文 OK）:

```
category	priority_score	name	title	location	school_match	connection_degree	recent_activity	linkedin_url	outreach_angle	notes	outreach_status
```

新增的 `priority_score`（1-10 AI 评分）决定排序，最值得联系的人永远第一行。`outreach_status` 留空给你后续标 Contacted / Replied / Connected。

---

## 工具 3: /gen-outreach-message（批量写 cold message）

### 它做什么

这是三个里**最特别的一个**: 它**不生成提示词**，它**直接生成最终消息**。

为什么? Cold message 是纯文本生成任务，不需要操作浏览器。Claude Code 自己就能搞定，多一层"生成提示词→拷贝到 Claude for Chrome→运行"是浪费。

它接收: 一份联系人 TSV（来自 [docs/contacts.md](./docs/contacts.md) 或对话粘贴）+ JD + 你的简历，然后**批量为联系人列表里每个人生成一条 outreach message**，整合到一个文件 `docs/outreach/[公司名].md` 里。你打开文件，挑你要发的那条，复制粘贴到 LinkedIn。

### 跟模板生成器对比

质量差别有三处:

**1. 多角度，按 category 自动路由**

模板版本要你每次手填"联系切入点"，写完一个再写一个。Skill 版本内置一个**角度库**（项目重合 / AI Builder 人设 / 校友 / Recruiter 直推 / HM 技术深度 / 最近动态 hook），自动给每个人挑最合适的角度:

- Alumni 走"校友 + 项目"角度
- Hiring Manager 走"技术深度信号"角度
- Recruiter 走"JD 匹配项目"角度
- 联系人最近有发帖且话题跟你项目重合时，走"最近动态 hook"
- 其他默认"AI Builder 人设 + portfolio"角度

你不用操心给每个人选什么角度。

**2. 强制带项目链接**

每条消息**必须**带一个项目链接或 portfolio 链接（Skill 从你简历里挑最匹配的）。这是 cold outreach 最关键的"凭证"。

如果你简历里完全没有项目链接 / GitHub / 个人网站，Skill 会直接停下来让你先补 — 不允许产出空话。

**3. 文风强约束（避免一眼 AI）**

- **禁止破折号**（`—`, `–`, ` - `, ` -- `）— 这是 AI 最大的 tell
- **禁止 AI 套话**（"I hope this message finds you well" / "I came across your profile" 等八条经典）
- **禁止企业 buzzwords**（synergies, leverage, ecosystem, touch base 等）
- **强制 conversational 但稍 formal** — `Hi [Name],` 不是 `Dear` 也不是 `Hey`
- **强制 300 字符**（LinkedIn 连接请求上限）
- 生成后 Skill 自己扫一遍，发现违规重写

### 互动问问题

Skill 会问你 4 个问题（一次问完）:

- **Channel** — 连接请求 300 字 / InMail 或已连接 DM / Other
- **Outreach Goal** — Info Chat / Referral / Hybrid / Just Connect / Other
- **输出语种** — English / 中文 / Other
- **Tone** — Skill 从简历推断你是新人 / Peer / 老兵，你确认或改

如果资料不够（比如简历没有项目链接、没有 JD），Skill 会主动要 — **不会硬上**。

### 怎么用

1. 准备好 [docs/contacts.md](./docs/contacts.md)（工具 2 的输出）和 [profile/job-description.md](./profile/job-description.md)
2. 在 Claude Code 里运行:
   ```
   /gen-outreach-message
   ```
3. 回答 4 个选择题
4. 文件生成到 `docs/outreach/[公司名].md`
5. 打开文件，按优先级从上往下看，复制你要发的消息（在 markdown code block 里，一键复制），粘贴到 LinkedIn

### 输出文件长什么样

每个联系人一个 `##` section，含: 角色 / 类别 / LinkedIn 链接 / Skill 选用的角度 / 消息（在 code block 里，一键复制）/ 字符数 / 一行 routing 解释。例如:

```markdown
## Rachel Scherer

- **Role**: Campus Recruiting Lead, Americas, Nasdaq
- **Category**: Recruiter
- **LinkedIn**: https://linkedin.com/in/rachel-ann-scherer/
- **Angle**: A4 — Recruiter pitch + JD-matched project

​```
[这里是 300 字以内的消息文本]
​```

`287 / 300` chars

Why this angle: Recruiter 直接管这个 req，简历刚好有匹配的 RAG agent 项目，直接 pitch 最高效。
```

直接复制粘贴。

---

## 完整工作流示例

假设你想申请 Nasdaq 的 Data Scientist - Graduate 岗位:

### 第 1 步: 找岗位（开新对话, 用 Claude Code）

```
/gen-job-search-prompt
```

回答几个选择题（目标 30 个岗位 / 必须 sponsor H1B / 仅 Entry Level / TSV 用中文输出...），Skill 生成 [docs/linkedin-job-search-prompt.md](./docs/linkedin-job-search-prompt.md)。

打开 Claude for Chrome，登录 LinkedIn Jobs，搜 "Data Scientist"，粘贴提示词。Chrome AI 帮你筛 30 个岗位输出 TSV，你存到 Google Sheets。

### 第 2 步: 锁定 Nasdaq, 找人（开新对话）

复制 Nasdaq 那个岗位的完整 JD 到 [profile/job-description.md](./profile/job-description.md)（或者直接贴在对话里）。

```
/gen-contact-finder-prompt
```

回答选择题（英文输出 / Alumni 5、Peer 5、Recruiter 3、HM 2 / outreach goal Hybrid...）。Skill 生成 [docs/linkedin-contact-finder-prompt.md](./docs/linkedin-contact-finder-prompt.md)。

打开 Claude for Chrome，进 `linkedin.com/company/nasdaq`，粘贴提示词。Chrome AI 帮你搜出 15 个联系人，你保存到 [docs/contacts.md](./docs/contacts.md)。

### 第 3 步: 批量写 cold message（开新对话）

```
/gen-outreach-message
```

回答 4 个选择题（连接请求 300 字 / Hybrid / English / Humble student）。Skill 一次性为 15 个人各生成一条消息，保存到 `docs/outreach/nasdaq.md`。

打开文件，从优先级最高的人开始，复制每个人的消息，粘贴到 LinkedIn 发出。

完。

---

## 学完之后做什么（课程交付物）

这节课不是为了练习而练习，是为了让你**真的开始系统化求职**。所以把上面的工作流走通一次后，请正式开始**每周精准投递 + outreach**:

1. **每周用三个工具跑一遍** — 找新岗位 → 选 2-3 家最想去的公司 → 给每家找联系人 → 批量生成 outreach message
2. **建一个 Google Sheet 跟踪所有投递** — 直接把工具 1 生成的 19 列 TSV header 复制成 sheet header，每个新岗位一行。Sheet 名字建议: `[你的名字] - Job Tracker`
3. **每周更新状态** — 申请日期、申请状态（Applied / Interviewing / Rejected / Offer）、公司联系人（你联系到的人和回复情况）

为什么是 Google Sheet 而不是别的形式? 因为它跨设备协作、能排序筛选、未来也方便共享。比把信息散在脑子里 / 微信聊天 / 邮箱草稿里强得多。

**这一步是这节课唯一的硬性交付物。** 学了三个工具不投，等于没学。

> **想拉导师 / 家长一起？** 如果你打算和导师协作改简历，或者让家长帮你分担那些机械的"打开链接 → 上传 PDF → 填表"的体力活，那是下一节课（Branch 04）的内容。这节课先专注把**自己一个人就能跑通**的流程跑顺。现在不用着急建专门的协作 repo、不用着急把 sheet 分享出去 — 等学完下一节再统一 setup 也来得及。

---

## 常见问题

### 我可以完全不用 profile/ 文件，直接把简历贴对话里吗?

可以。所有 Skill 都优先读对话里的内容。比如:

```
/gen-job-search-prompt 这是我的简历:
[粘贴简历内容]

求职目标: 找 entry level AI engineer, 需要 H1B sponsor, 远程优先, 目标 20 个岗位
```

Skill 会用对话里的内容，不再读 profile/ 下的文件。

### 每次都开新对话吗?

**强烈推荐**。每次生成一个提示词都开新对话，原因有两个:

1. 新对话上下文干净，AI 不会被无关历史污染
2. 每次的输入可能临时变化（换简历、换目标公司、换 outreach 目标），旧对话里有缓存信息会干扰

### 工具 3 必须有简历项目链接吗?

是的。如果简历里完全没有项目链接 / GitHub / 个人网站 URL，Skill 会直接停下来让你先补一个上去。这是为了保证消息质量 — cold message 没有"凭证"就是空话。

如果你真的还没做过任何项目，建议先做一个 mini project 放到 GitHub 再回来。

### Skill 问了一堆问题，太烦了

每个 Skill 最多问 4-7 个问题，**一次问完**，不会反复打断。问的也都是关键字段（H1B 政策 / 经验级别 / 目标数量 / outreach goal 这种）。这些字段值得花一分钟确认，因为提示词一旦生成可以用好几周。

如果你觉得没必要纠结，直接选默认就行（每个选择题都有默认推荐选项）。

### Claude for Chrome 用什么版本?

需要 **Claude for Chrome**（能操作浏览器的 Claude）。普通的 Claude 网页版没法操作 LinkedIn。

工具 3（cold message）不需要 Claude for Chrome，只需要 Claude Code 本地就够了。

### 旧的 prompt_generator.py 模板生成器还能用吗?

能用。三个 Skill 跟旧的 `prompt_generator.py` 是**两套并存**的生成器，输出都写到同一个位置。你想用哪套用哪套。

但建议用 Skill 版本，效果好得多。

---

## 导师寄语

为什么我要把这节课从"模板拼接"升级到"Agent Skill"?

因为我亲眼看到很多学生卡在同一个地方: **他们花了几小时整理简历和目标，结果模板拼出的提示词把这些信息平铺直叙地堆给 AI，AI 完全识别不出哪些是 deal-breaker（H1B 必须 sponsor），哪些是 nice-to-have（公司规模）。**

结果是: AI 在浏览器里跑了 40 分钟，找回来 30 个岗位，一半根本不 sponsor H1B。一切心血白费。

模板的本质问题是**它没有"判断能力"**。它只会复制粘贴。

Agent Skill 给了你这层判断能力。它读完你的资料后会**主动**问"你确定要 entry level 吗?""你确定需要 H1B sponsor 吗?"，然后把答案写成 hard filter 放在提示词最显眼的位置，让下游 AI 不可能错过。

这不是技术升级，是**思维升级**。

写代码的世界里有一句话: "Garbage in, garbage out."

求职的世界一样: 喂给 AI 的提示词不够精准，AI 帮你找回的岗位 / 联系人 / 消息就不够精准。Agent Skill 帮你把"精准"这一步做对。

学完这节课，你不只是学了三个新命令，你学了一种**让 AI 真正理解你需求**的范式。这个范式以后不只用在求职上 — 任何你想让 AI 帮你做的高质量任务（写报告、整理资料、做研究），都可以套用同样的思路: **不要拼接，要分析 + 互动 + 动态生成**。

祝你早日 land 一个好 offer。

---

## 快速参考

**三个命令:**

- `/gen-job-search-prompt` — 找岗位
- `/gen-contact-finder-prompt` — 找联系人
- `/gen-outreach-message` — 批量写 cold message

**默认输入位置:**

- `profile/resume.md` — 简历
- `profile/objective.md` — 求职目标
- `profile/narrative.md` — 项目深度（可选）
- `profile/job-description.md` — 目标 JD（工具 2、3 用）
- `docs/contacts.md` — 联系人列表（工具 3 用）

**默认输出位置:**

- `docs/linkedin-job-search-prompt.md` — 工具 1 生成
- `docs/linkedin-contact-finder-prompt.md` — 工具 2 生成
- `docs/outreach/[公司名].md` — 工具 3 生成

**通用用法:**

```
/[命令] [额外要求或粘贴的资料]
```

不写额外要求也可以，Skill 会用默认源。你可以:

- 直接 `/gen-job-search-prompt`（用默认）
- `/gen-job-search-prompt 这次只要远程岗位`（加额外要求）
- `/gen-job-search-prompt 简历换了: [粘贴]`（临时替换资料）
- `/gen-job-search-prompt 简历在 path/to/another.md`（指别的路径）

三种姿势都行。

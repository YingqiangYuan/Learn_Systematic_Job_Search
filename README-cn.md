# 和导师 / 家长一起跑这套求职系统

> 上一节课你已经学会了**一个人怎么用 AI 找工作**: 用三个 Skill 生成提示词、找联系人、批量写 cold message，再用一个 Google Sheet 追踪。这节课的话题是: **怎么把这套系统升级成"小团队作战"** — 让导师帮你改简历内容、让家长帮你分担机械的投递工作。同一套工具，参与的人多了，你的产出量和质量都会上一个台阶。

---

## 这节课为什么值得学

求职是一件**又脑力又体力**的事:
- **脑力的部分**: 简历怎么写、bullet 怎么打磨、JD 怎么读、Cover 角度怎么选 — 这些必须你自己想清楚，没人能替。
- **体力的部分**: 一个一个 LinkedIn 链接点进去、上传 PDF、填学校名字、填手机号、点 Submit — 这些重复劳动很费时间，但其实没什么思考含量。

很多同学走到上一节课结束，已经知道怎么用 AI 把"脑力部分"提速 10 倍了。但他们还是会卡住，原因有两个:

1. **简历内容自己反复改，没人 review，写得再好看也只是"自己觉得不错"** — 你需要一个懂行的人当你的镜子，给你点对点的反馈。这是导师的位置。
2. **一周要投 30-50 个岗位 + 发 20-30 条 outreach message，光体力活就够把你劝退** — 你需要一个外援帮你做"点链接 / 上传 PDF / 发消息"这种纯机械的事。这是家长的位置。

这节课就解决这两件事。学完之后，你不再是一个人扛，而是有了一个**小型求职团队**: 你负责所有需要判断的事，导师帮你把内容打磨到能打的水平，家长帮你把数量铺出来。三个人各司其职，效率几何级上升。

> **前置条件**: 你必须已经完成上一节课 (Branch 03)，自己一个人能跑通完整工作流。如果你连自己跑都没跑过，就拉导师和家长进来，你会发现你根本不知道让他们做什么。

---

## 这节课分成两大块

- **Part 1: 学生 + 导师协作** — 怎么搭建一个共享的 student repo，让导师能直接在你的简历内容上手改；怎么用 Google Doc 排版，怎么用 Google Sheet 追踪。
- **Part 2: 学生 + 家长协作** — 哪些事可以放心让家长做、哪些事打死不能让家长做；怎么 setup 账号让家长能登录你的 LinkedIn；周一固定节奏怎么跑。

两部分独立，你可以只做 Part 1 (没家长帮忙也行)，也可以只做 Part 2 (没导师也行)，但**最好两个都做** — 这是这节课设计的完整形态。

---

# Part 1: 学生 + 导师协作

## 1.1 建一个 Student Repo (你和导师的共同战场)

你需要一个**专门用来求职**的 GitHub Repo。不是 fork 这门课的 repo，是一个**全新的、属于你自己**的 repo。

**命名规则**: `YYYY-MM-DD-[你的名字]-job-search`

举个例子: `2026-05-31-zhangsan-job-search`

为什么要带日期? 因为这是你求职项目的**正式开始日期**。等你半年后回来看，你能一眼知道"我从哪一天开始系统化找工作的"。这个 repo 后面你会持续往里加东西 (新作品、新简历版本、新经验记录)，它就是你这段求职旅程的中心仓库。

**权限设置**: 在 GitHub repo settings 里，把**你的导师加成 Collaborator**，给他**Write 权限**。这样导师可以直接在你的简历文件上改 (像改代码一样改文字)，你能在 commit history 里看到他改了哪里、为什么改。

> **为什么不直接在这门课的 repo 里改？** 因为这门课的 repo 是教材，里面有别人 (老师) 的作品。你的 student repo 是**你的资产**，里面所有内容都是关于你这个人的。两个混在一起会很乱，而且导师也分不清哪是教学示例、哪是你真实的简历。

---

## 1.2 迁徙 Skill (把工具从教材搬到你的工作台)

新的 student repo 是空的，你得把这套系统里的**所有 Agent Skill** 复制过来，否则你在 student repo 里就跑不了任何 `/gen-job-search-prompt` 这种命令。

**第 1 步**: 在 student repo 根目录创建 `.claude/skills/` 文件夹

**第 2 步**: 从**上一门课 `learn_build_resume`** 的 `.claude/skills/` 复制这 7 个文件夹过来:

- `summary-writer` — 互动写简历 Summary
- `summary-reviewer` — 用面试官视角挑刺你的 Summary
- `bullet-writer` — 写经历的 bullet (Job Family 通用版)
- `bullet-reviewer` — 针对具体 JD 精调 bullet
- `deepen-gap-analysis` — 诚实审计你的 bullet 经不经得起追问
- `deepen-learning` — 用思想实验补足你不懂的细节
- `deepen-interview` — Mock interview，把学到的东西考一遍

**第 3 步**: 从**这一门课 `learn_systematic_job_search`** 的 `.claude/skills/` 复制这 5 个文件夹过来:

- `gen-job-search-prompt` — 生成找岗位的 LinkedIn 提示词
- `gen-contact-finder-prompt` — 生成找人的 LinkedIn 提示词
- `gen-outreach-message` — 批量写 cold message
- `job-query` — 跨平台搜索策略 (LinkedIn / Indeed / Glassdoor)
- `job-company` — 联网搜目标公司的 career page

迁完之后你的 student repo 应该长这样:

```
2026-05-31-zhangsan-job-search/
└── .claude/
    └── skills/
        ├── summary-writer/
        ├── summary-reviewer/
        ├── bullet-writer/
        ├── bullet-reviewer/
        ├── deepen-gap-analysis/
        ├── deepen-learning/
        ├── deepen-interview/
        ├── gen-job-search-prompt/
        ├── gen-contact-finder-prompt/
        ├── gen-outreach-message/
        ├── job-query/
        └── job-company/
```

12 个 Skill 全在你自己的 repo 里了，**这就是你的私人 AI 求职工具箱**。以后任何时候你在这个 repo 里打开 Claude Code，所有 `/` 命令都能用。

> **为什么要复制而不是引用？** 因为这些 Skill 你以后会**根据自己的情况微调** — 比如改改默认的目标公司列表、改改 outreach 的口吻偏好。改自己 repo 里的 Skill 没人管你，改原教材的 Skill 会跟原作者冲突。

---

## 1.3 配置 profile 目录 (导师改简历的素材库)

导师能不能给你 review 简历，关键不在他多厉害，而在**你给的素材够不够全**。如果你只丢一份简历过去，他能改的就是改改标点、调调语序，没法做实质性提升。

所以你的 student repo 里要建一套**结构化的 profile 目录**，把你的所有原材料都放进去:

```
2026-05-31-zhangsan-job-search/
├── profile/
│   ├── resume/
│   │   ├── role-1-data-science.md       # 数据科学方向的简历版本
│   │   ├── role-2-ai-engineer.md        # AI 工程师方向的简历版本
│   │   └── role-3-backend.md            # 后端方向的简历版本
│   ├── experiences/
│   │   ├── 2025-06-15-experience-1-rag-agent-project.md
│   │   ├── 2024-09-01-experience-2-tiktok-internship.md
│   │   └── 2024-03-20-experience-3-airbnb-clone.md
│   └── objective.md
└── projects/
    ├── project-1-multimodal-search-engine/
    │   ├── design.md
    │   ├── architecture.md
    │   └── timeline.md
    └── project-2-ai-tutor-platform/
        └── design.md
```

**三个目录各自的角色:**

- **`profile/resume/`** — **每个目标 role 一份简历文件**。你不会只投一个方向，可能数据科学、AI 工程师、后端三个方向都投。每个方向的简历**主要差异在 Summary** (定位不同)，bullet 大同小异。一份 role 一个文件，导师改的时候知道这是给哪个方向用的。

- **`profile/experiences/`** — **你简历上每段经历的"完整 case"**。简历上一段经历可能就 3-4 个 bullet (受空间限制)，但背后的故事可能 5 页都讲不完: 项目背景、技术选型、踩过的坑、量化结果。这些**完整素材**放在 experiences 里。文件名用 `YYYY-MM-DD-experience-N-title.md` 格式，日期是经历发生的大致时间。
  - 这些素材也是上一门课 `deepen` 系列 Skill 的产物 — 你用 `/deepen-gap-analysis` 拔高过的项目，最终会沉淀成一份这样的 case 文档。

- **`projects/`** — **你还没做但即将做的项目**。如果导师给你设计了一个新作品 (比如"做一个 multimodal search engine 放到 portfolio 上")，项目的设计文档放这里。等做出来之后，再到 experiences 里写完整 case，到 resume 里加 bullet。

**为什么要分这三层？** 因为它对应了三种状态:
- `projects/` = **未来时** (在做 / 要做)
- `experiences/` = **现在完成时** (已经做完，可以详细讲)
- `resume/` = **精炼版** (从 experiences 里抽出 bullet，按 role 组装)

导师改简历的时候，他打开 `resume/role-1-data-science.md`，发现某个 bullet 写得空，就翻到对应的 `experiences/2025-06-15-rag-agent-project.md` 看完整故事，再回来给你改 bullet。**整个流程在同一个 repo 里完成**，他不需要追着你问"你这个项目还有什么细节没写"。

---

## 1.4 Google Doc 排版 (内容在 GitHub 改，长相在 Doc 调)

GitHub 是改**内容**的地方，Google Doc 是改**版面**的地方。两者分工：

- **GitHub (你的 student repo)**: 文字内容、bullet 文案、Summary 文案 — 在这里和导师反复迭代
- **Google Doc**: 字体、字号、行距、PDF 导出 — 在这里调到一份漂亮的 PDF

### Doc 的结构

请导师帮你**创建一份 Google Doc** (导师建好之后用你的 Gmail 分享给你)。命名: `[你的名字] - Resume`。

Doc 里**每个 Tab 是一份 role 简历** (Google Doc 支持左侧 Tab 导航):

- Tab 1: Data Science 简历
- Tab 2: AI Engineer 简历
- Tab 3: Backend 简历

你在 GitHub 上改完 `role-1-data-science.md` 的内容后，把内容**复制粘贴到 Doc 的 Tab 1**，在 Doc 里调字号 / 行距 / 把日期对齐右边，最后导出 PDF。

### Bullet 长度的玄学

这件事看起来很小但极其重要: **bullet 的长度直接影响简历的"密度感"和可读性**。

放到 Google Doc 里之后，一个 bullet 一般会占 1 行、2 行或 3 行。规则:

- **最理想**: 2 行 (信息饱满又不挤)
- **可以接受**: 1 行 (干净利落，适合做"概览 bullet")
- **偶尔为之**: 3 行 (只有特别给力的 bullet 才值得用 3 行，比如有惊人的数字)
- **必须避免**: 1 行多几个词 (比如这个 bullet 占 1.2 行，第二行只有 3 个词晾在那 — 极其难看，浪费空间还显得没经过精修)

**工作流**: 你在 GitHub 上写好 bullet，**贴到 Google Doc 看长度**，如果出现"1 行多几个词"的情况，回到 GitHub 改文字 — 要么删字让它缩成正好 1 行，要么加字让它撑成正好 2 行。来回调几次。

### Bullet 不是流水账，要体现"职业叙事"

写 bullet 最忌讳的就是**无脑罗列信息**: "我做了 A, 用了 B, 实现了 C, 处理了 D...". 看完之后读者只记得一堆名词，不知道你到底是个什么样的工程师。

正确姿势 — **每段经历用 3-4 个 bullet 讲一个完整的故事**:

- **Bullet 1 (概览 bullet)**: 不写细节，先说**你做了个什么项目 / 造了个啥东西 / 解决了什么问题**。让不懂技术的 HR 也能一眼看明白 — "哦这个人做了个 X，挺有意思"。
- **Bullet 2-4 (展开 bullet)**: 每个 bullet 突出一个亮点。你想表达的可以是: 你的**贡献** (你在团队里做了哪部分) / 你的**技术能力** (用了什么硬核技术) / 你的**创新** (做了什么非常规的设计) / 你的**结果** (量化的业务影响)。

举个例子 (**注意: 这里只是拿一个 AI 方向同学的简历做演示**，方法本身适用于任何方向 — 数据、后端、前端、产品 同理。每个同学的 3 个目标 role 也都不一样，这部分**需要在和导师协作的初期就一起把方向定下来**，导师设计后续项目的时候会针对你的目标 role 来规划)，如果你的项目是"做了一个 RAG agent 帮客服回答问题":

```
Bullet 1 (概览):     Built a RAG-based customer service agent that handles 60%
                     of L1 tickets autonomously, deployed to production for a
                     SaaS team of 200K users.

Bullet 2 (技术):     Designed a hybrid retrieval pipeline combining BM25 +
                     dense embeddings with a re-ranker, achieving 0.89 NDCG@10
                     on the internal eval set.

Bullet 3 (创新):     Implemented a hallucination guardrail using LLM-as-judge
                     with structured output, reducing wrong answers from 12%
                     to 1.5%.

Bullet 4 (结果):     Cut average ticket resolution time from 45 min to 8 min,
                     saving an estimated $180K/year in support headcount.
```

这样 HR 一眼看 Bullet 1 知道你做了啥，Hiring Manager 看 Bullet 2-3 知道你技术过硬，Director 看 Bullet 4 知道这事儿有实际价值。**一个 bullet 配一个角色看**，每个角色都能从你这段经历里读到他想看到的东西。

### Review 流程

1. 你自己用 `summary-writer`、`bullet-writer` 把第一版简历内容写出来 (在 GitHub 上)
2. 自己用 `summary-reviewer`、`bullet-reviewer` 走一遍 AI review，先把自己能改的改了
3. 把 `profile/experiences/`、`projects/` 里的**完整素材**整理好 (这一步极其关键 — 没有素材导师无米下锅)
4. 通知导师**这版我自己改不动了，请你 review**
5. 导师直接在 GitHub 上改 (像 code review 一样，看 commit diff)
6. 你接受导师的修改，然后把内容贴到 Google Doc 排版，导出 PDF
7. 简历**不是改完就结束** — 以后你每做完一个新项目，就回 student repo 里加新的 experience 文档，再回来更新简历，循环往复

---

## 1.5 矩阵平台投递 (一份简历的 7 个化身)

简历调好了，下一步是**让它被尽可能多的招聘方看到**。光投 LinkedIn 一个平台远远不够。

### 准备三份 PDF

针对你的三个目标 role，导出三份 PDF:

- `resume-1-data-science.pdf`
- `resume-2-ai-engineer.pdf`
- `resume-3-backend.pdf`

### 平台矩阵

科技类 / AI 相关岗位的主流平台 (美国市场):

- **LinkedIn** (必须有) — 招聘方主要看的地方
- **Indeed** (必须有) — 量大，很多公司只在 Indeed 发
- **Monster** (建议有) — 老牌平台，某些行业用得多
- 后续可以加: ZipRecruiter, Dice (技术专用), Glassdoor, Wellfound (创业公司)。**你也可以自己再找几个垂直平台**，平台越多越好。

### 账号分配的关键规则

**LinkedIn 比较特殊**: 它有一条**硬规定 — 每个真人只能有一个 profile**。所以 LinkedIn 上你只开一个账号，profile 上放你**最主力的方向** (3 个 role 里你最想做的那个)，投岗位时用这个方向对应的 resume PDF。

**LinkedIn 之外的所有平台 (Indeed / Monster / ZipRecruiter / Dice...) 都可以矩阵化** — 一个平台开 3 个账号，每个账号挂一份不同 role 的简历。理由很简单: 你的 3 份简历都是为你这个真人服务的，只是面向不同方向。让每个方向都有独立账号，**搜你简历的招聘方就能按方向精准匹配**，不用在一份杂糅简历里大海捞针。

具体怎么注册:
- 准备 3 个独立邮箱 (Gmail 注册很容易)
- 每个邮箱注册一个平台账号
- 每个账号上传一份 role 简历 PDF

**关于名字怎么填**:

最简单的做法 — **三个账号都用你的本名** (拼音也行、英文化拼写也行)，完全 OK，没有平台规则禁止。系统看到的是不同邮箱 + 不同岗位方向，不会去做"是不是同一个人"的判断。

如果你心里**总有点不安**，担心同名容易被系统合并，**那就用不同的名字变体**:
- 账号 1: 拼音名 (`Zhang San`)
- 账号 2: 英文 first + 拼音 last (`Mike Zhang`)
- 账号 3: 另一个英文 first + 拼音 last (`Tony Zhang`)

多名字方案稍微更稳一点。**反正招聘方联系你都是叫你去面试，最后拿了 offer 入职的时候提供 legal name 就行了** — 中间任何阶段用什么名字都是合规的。简历内容真实，没有任何伪造。

### 你的投递矩阵

假设你只开 LinkedIn + Indeed + Monster 3 个平台，最终就是 **7 个 "平台 + 简历" 组合**:

1. LinkedIn + resume-1 (主力 role)
2. Indeed 账号 1 + resume-1
3. Indeed 账号 2 + resume-2
4. Indeed 账号 3 + resume-3
5. Monster 账号 1 + resume-1
6. Monster 账号 2 + resume-2
7. Monster 账号 3 + resume-3

如果你再开 ZipRecruiter / Dice / 其他平台，组合数继续叠加 — 10 个、15 个都行。**入口越多，同一个岗位你可能从多个渠道触达**，招聘方在多个池子里都能看到你。

> **多账号的成本**: 你需要管理 5-6 个邮箱 + 5-6 个登录密码，建议用 1Password 或浏览器密码管理统一存。每个账号都要花半小时填基本信息 (学校、技能、经验)，一次性投入但一劳永逸。

---

## 1.6 Google Sheet 追踪 (导师能看到的中央仪表盘)

让导师帮你 review 简历是一码事，让导师**知道你在投什么、投了多少、谁回复了**是另一码事。这就要靠 Google Sheet。

### Sheet 的结构

请导师**创建一份 Google Sheet** (和 Doc 一样，建好后用你的 Gmail 分享给你 Edit 权限)。命名: `[你的名字] - Job Tracker`。

**建议结构 (你完全可以按自己习惯调整)** — 两个 Tab 起步就够:

- **Tab `applications`** — 所有投过的岗位
- **Tab `contacts`** — 所有找到的联系人，**最后多加一列直接放 outreach 文案** (没必要为 outreach 单独开一个 tab — 文案和人在同一行，家长执行的时候看到人就能直接复制旁边的文案，最省事)

如果以后你学了博客营销那门课，可以再加一个 `content` tab；想追踪面试 pipeline，可以再加一个 `interviews` tab。**Sheet 怎么组织你自己决定，这里只是建议** — 上一节课给你的模板也只是建议，不是规定。

### 每个 Tab 怎么填

**applications tab** — 19 列中文 header (跟上一节课工具 1 的 TSV 严格对齐)，多一列叫 `投递所用简历` 标记你用了 resume-1 / 2 / 3 哪个版本。

填充方式有两种:
- 用 `/gen-job-search-prompt` 选一份 resume (对应一个 role)，在 LinkedIn 上跑出来的 19 列 TSV，**整段复制粘贴**到 applications tab。在 `投递所用简历` 列标记 "resume-1"。
- 用 `/job-company` 手动搜了一些公司的 career page，自己挑岗位投递的，**手动追加**到 applications tab。

**contacts tab** — 12 列英文 header (跟上一节课工具 2 的 TSV 对齐)，再加一列 `outreach_message` 放生成的文案。

填充方式:
- 对你已投递、又**特别感兴趣**的岗位，用 `/gen-contact-finder-prompt` 找出 5-15 个联系人，整段贴进 contacts tab
- 用 `/gen-outreach-message` 一次性生成所有人的 message，**把每个人的文案对应填到他那一行的 `outreach_message` 列**

如果你**已经有作品集网站**了，message 里就带上网站链接；**没有也没关系**，先发不带链接的版本，等以后做了 portfolio 再补。

### 每周节奏 (这是这套系统的核心)

求职固定在**每周一**开跑。一周一次足够了。

**周一 — AI 跑批 (你只需要点几下，跑起来就可以去做别的事)**

1. `/gen-job-search-prompt` 选一份 resume → Claude for Chrome 在 LinkedIn 上跑 → 建议每周搜 **30-50 个岗位** → TSV 贴进 applications tab
2. 从这 30-50 个里**挑出你最想去面试的几家** (可能是 5-10 家)，对**这些公司**用 `/gen-contact-finder-prompt` 找联系人 → 贴进 contacts tab。**不是每个岗位都需要对应 contact** — 普通的岗位 Easy Apply 投了就投了，只有你真的想冲进面试的，才值得花时间找人 outreach。
3. `/gen-outreach-message` 给这些精选联系人批量生成文案 → 文案填进 contacts tab 的 `outreach_message` 列

这三步**真正动手的时间不长，跑起来后大部分时间是 AI 在浏览器里点击 / Claude Code 在生成**。你按下回车后就可以去做别的事 (上课、刷题、做项目)，回来收结果就行。**也可以放在睡前跑** — 第二天早上起来看 TSV 已经躺在那。

**周一晚上 / 周二 — 执行投递 + 发 outreach** (这一段是家长重点接管的部分，下面 Part 2 会讲)

> **关于 Claude Code 的 token 消耗**: 这套流程里 `/gen-job-search-prompt` + `/gen-contact-finder-prompt` 这两步要让 AI 在浏览器里反复点击和读 JD，**token 消耗会比较大**。如果你是 Claude 个人订阅 (Pro $17/月) 经常跑到上限，可以**升级到 Max $100/月** (上限高很多)，或者再单独**注册一个账号专门跑这个**。一周只跑一两次的话，Pro 大概率够用 — 真不够再升级也不迟。

每周稳定 30-50 个投递 + 5-10 个高质量 contact outreach，三个月就是 **400-600 个岗位 + 60-120 个高质量联系人**。比某些人海投几千份石沉大海要靠谱得多 — 你的每一份投递都是 AI 筛过的、每一个联系人都是对得上号的。

> **以后扩展**: 等你学了下一门课 (写博客做营销)，博客发布记录也可以在同一个 Sheet 里加个 Tab `content`。**一个 Sheet 管所有求职相关动作**，导师打开一个链接就能看到你的全貌。

---

## 1.7 Part 1 小结

走完 Part 1 之后，你和导师之间应该有:

1. ✅ 一个共享的 GitHub student repo (`YYYY-MM-DD-你的名字-job-search`)
2. ✅ 12 个 Agent Skill 都在你 repo 的 `.claude/skills/` 下
3. ✅ 完整的 `profile/resume/`, `profile/experiences/`, `projects/` 结构
4. ✅ 一份 Google Doc (多 Tab，每个 Tab 一份 role 简历)
5. ✅ 3 份导出的 PDF (resume-1 / 2 / 3)
6. ✅ 5-7 个平台账号注册完毕、profile 填好
7. ✅ 一份 Google Sheet (建议 applications + contacts 两个 Tab，contacts 末列直接放 outreach 文案；可按自己习惯扩展)

**这套基础设施一次搭好，后面 6-12 个月你都在这上面跑。** 求职是个长期游戏，前期 setup 多花一两天，后期省下的时间不止 100 倍。

---

# Part 2: 学生 + 家长协作

> **这一部分既写给学生看，也写给家长看。** 学生先自己读一遍理解整个流程，然后**坐下来和家长开一次会**，逐条讲给家长听。这一节也可以直接打印 / 转发给家长。

## 2.1 为什么家长能帮上忙

求职这事儿，AI 已经帮我们把"思考"的部分自动化了 — 找岗位、写文案、筛选公司，这些都是 AI 在做。**但最后一公里，仍然必须手动**:

- 点开 LinkedIn 上的 Easy Apply 链接
- 上传对应的简历 PDF
- 填写表单 (学校名字、毕业年份、是否需要 sponsor、有没有犯罪记录...)
- 点 Submit

这件事**为什么不能用机器人自动跑**? 因为**大部分招聘平台都极为不欢迎自动化投递行为** — 平台一旦检测到异常模式 (比如 1 分钟内连投 10 个岗位)，轻则给你的账号降权 (你的简历在搜索结果里排得越来越靠后)、重则限制功能甚至封号。前面你辛苦积累的 connection、profile、outreach 记录可能一夜清零，**完全不值得冒这个险**。

所以最后一步的手动操作，**还是人来做最稳**。

这个"人"理论上是学生自己。但学生一天就 24 小时，又要面试准备、又要做项目、又要刷算法题、还要应付学校的课程。如果一周要投 30-50 个岗位，每个岗位投递平均 5-10 分钟 (Easy Apply 简单的 2 分钟，公司官网 application form 长的 15 分钟)，**纯投递就要 5-8 小时**。这段时间用来做有思考含量的事 (比如 deepen 一个项目细节、准备面试) 收益高得多。

**所以家长的角色很清晰**: 做那些 AI 干不了、又不需要专业判断的纯体力活，把学生的时间解放出来去做有思考含量的事。

---

## 2.2 哪些事可以让家长做，哪些事**打死不能**让家长做

这是这一节最重要的内容，学生和家长都要看清楚。

### ✅ 可以让家长做的事

- **打开 Google Sheet 里"未投递"的岗位链接**，跳转到 LinkedIn / Indeed / Monster
- **按学生在 Sheet 里标记的 resume 编号 (1 / 2 / 3)**，上传**对应的** PDF (这一点极其关键，下面会重点讲)
- **填写常规表单字段** (姓名、学校名字、毕业年份、电话、地址、邮箱)
- **回答常见的标准化问题** (是否需要工作授权 / 是否需要 sponsor，学生预先告诉家长所有岗位统一怎么答)
- **点 Submit**
- **回到 Sheet 标记"已投"**，记上投递日期
- **登录学生的 LinkedIn 账号，按学生准备好的名单一个一个加好友 / 发消息** (文案学生提前生成好)

### ❌ **打死不能**让家长做的事

**学生绝对不能放手的事**:

- **❌ 自己都不知道在投什么岗位** — 学生必须自己**亲自读 JD**，自己决定要不要投这个岗位。理由很简单: 读 JD 是面试的必修课，你 JD 都读不懂、连这家公司是干什么的都不知道，**面试的时候人家提到 JD 里的关键词你怎么接话**? 完全让别人代搜代投的结果，就是面试的时候露馅 — 招聘方一问"你为什么投我们公司"，你哑口无言。**这种偷懒最后一定坑了自己**。
- **❌ 让家长替你回复消息** — LinkedIn 上有人回复你，**只能学生自己回**。家长可能因为不了解技术、不了解 JD、不了解你的项目，回出来的内容会让对方瞬间识破"这不是这个人"，前面所有 outreach 全部作废，还可能损失这个联系人对你的印象。**家长只管发，不管回，回复必须学生本人**。
- **❌ 让家长做需要判断的事** — 比如"这条 message 要不要修改一下口吻"、"这个公司值不值得多投几个岗位" — 这些都涉及对你职业方向的判断，家长帮不了，硬帮反而出错。

简单记忆: **凡是涉及"判断、阅读、回复、思考"的事，学生做；凡是"点击、上传、填表、复制粘贴"的纯机械动作，家长可以做。**

---

## 2.3 账号 setup (让家长能登录你的 LinkedIn 和 Google 账号)

### 方案推荐: 共用一个 Google 账号

最简单的方案是**家长和学生共用学生的 Google 账号** (这个账号也是你 LinkedIn / Indeed / Monster 的关联邮箱)。

为什么? 因为家长要做的所有事 — 打开 Sheet、打开 Doc、登录 LinkedIn — 都是从 Google 账号入口走的。**共用一个账号最少摩擦**，家长不用记多个密码。

如果家长不放心、想用自己的账号，那就让家长**单独注册一个 Gmail**，然后学生**把 Sheet 和 Doc 用 Edit 权限分享给家长的 Gmail**。LinkedIn 那边还是要登录学生本人的账号 (LinkedIn 不允许多账号关联同一个人)。

### 首次登录 (有学生在场)

家长第一次登录学生的 Gmail 或 LinkedIn 的时候，平台会**发短信验证码**到学生的手机。这个动作必须**学生在场**才能完成 — 学生看手机验证码，告诉家长输入。

完成一次首次登录之后，**家长的那台电脑 / 浏览器会被记住**，以后家长自己再打开就不需要验证码了。所以这一步是一次性的，做一次就行。

### 把链接做成书签

学生把这两个链接 (Google Sheet 链接、Google Doc 链接) **存到家长电脑浏览器的书签栏**。家长每次打开浏览器就能一键进入，**不需要记网址、不需要会搜索**。

### 如果家长不在国内电脑环境受限

如果家长在国内、需要科学上网才能访问 Google 和 LinkedIn，学生**要负责帮家长把 VPN 装好、教会怎么开关**。这一步学生有责任搞定，不能让家长自己摸索 (摸索失败的话整个协作就跑不起来)。

---

## 2.4 周一节奏 (学生先做，家长跟着做)

整个流程的节拍是**每周一**。固定一天，养成习惯。

### 周一 — 学生启动 AI 跑批 (动手时间很短，跑起来就可以去做别的事)

学生用上一节课学的 Skill，启动三件事:

1. **找新岗位** — 用 `/gen-job-search-prompt` 配合 Claude for Chrome，搜出本周的 **30-50 个岗位**，**整理后填进 Google Sheet 的 applications tab**。每行都标好用 resume-1 / 2 / 3 哪个版本投。
2. **找联系人** — 从这 30-50 个里**挑出你最想去面试的 5-10 家**，对**这些公司**用 `/gen-contact-finder-prompt` 找联系人 (不是每个岗位都要找 contact — 普通岗位 Easy Apply 投了就好，值得 outreach 的只有你真心想冲进面试的)。结果填进 contacts tab。
3. **生成 outreach 文案** — 用 `/gen-outreach-message` 一次性生成所有 message。把每条文案**填到 contacts tab 对应联系人那一行的 `outreach_message` 列** (这样家长看人和文案是同一行，最省事)；如果你嫌粘贴麻烦，也可以**直接把整个 Markdown 文件单独发给家长** (微信 / 邮件都行)。

这三步**真正动手的部分只有按几次回车 + 回答 AI 的几个选择题**，剩下都是 Claude / Chrome 在跑。可以白天启动后去上课 / 刷题 / 做项目，**也可以睡前启动**，第二天早上起来收 TSV。

### 周一下午 / 周二 — 家长的 2-3 小时

家长打开电脑，按 Sheet 的顺序做:

**投递工作:**
1. 打开 applications tab，找到所有"投递状态"空白的行 (=还没投的)
2. 从上到下，**一条一条**点开"招聘广告链接"
3. **看清楚 `投递所用简历` 列**，是 resume-1 就上传 `resume-1-data-science.pdf`，是 resume-2 就上传 `resume-2-ai-engineer.pdf`。**这一步绝对不能搞混** — 一个数据科学的岗位你投了 AI 工程师的简历，HR 看到第一眼就 pass 了。
4. 按平台流程填完表，点 Submit
5. 回到 Sheet，在"申请状态"列标记 "Applied"，"申请日期"填今天

**发 outreach 工作:**
1. 打开 contacts tab (或学生发给你的 Markdown 文件)，按 `outreach_message` 列从上到下处理
2. 登录学生的 LinkedIn，按顺序加好友
3. 加好友的时候**附上对应的 message** (LinkedIn 的 Connection Request 限制 300 字符，message 已经被学生控制在这个长度内了，直接复制粘贴就行)
4. 发完一个，**回到 Sheet 在该联系人那一行的 `outreach_status` 列填 "Contacted"**，"sent_date" 填今天

**家长全程的核心准则: 严格按顺序、严格对照 PDF 编号、严格按文案发送。不发挥、不增减、不修改。**

---

## 2.5 学生需要提前给家长准备的"工作手册"

家长第一次做这件事**一定会懵**。学生有责任写一份简短的"操作手册"，教家长怎么应对各种场景。

建议在 student repo 里新建一个 `parent-guide.md`，包含:

### A. 标准表单字段速查表

学生提前把这些字段对应的"标准答案"写下来，家长照填就行:

- **First Name** — (填你的英文 / 拼音名字)
- **Last Name** — (填你的姓)
- **Email** — (填你的求职邮箱)
- **Phone** — (填你的电话)
- **Address** — (填你的地址)
- **School Name** — (填你的学校全称)
- **Graduation Date** — (填毕业月份 / 年份)
- **Are you authorized to work in the US?** — Yes
- **Will you require sponsorship now or in the future?** — (这一项学生**必须明确告诉家长**怎么答 — 不同人答案不同)
- **How did you hear about us?** — LinkedIn / Indeed (跟随平台)
- **Race / Gender / Veteran Status** (Demographic 问题) — 学生告诉家长是答 "Prefer not to say" 还是如实填

如果家长不懂英语，学生在每个字段旁边**用中文标注一遍**，并截图标出"这一项对应你电脑上简历 PDF 的哪一部分内容"。

### B. 简历 PDF 编号速查

```
resume-1-data-science.pdf   → 数据科学方向, 适用岗位关键词: Data Scientist, ML Engineer, Analytics
resume-2-ai-engineer.pdf    → AI 工程师方向, 适用岗位关键词: AI Engineer, GenAI, LLM, Applied AI
resume-3-backend.pdf        → 后端方向, 适用岗位关键词: Backend Engineer, Software Engineer, Full-Stack
```

(家长投递的时候**只看 Sheet 上的 `投递所用简历` 列**，不需要自己判断。这张表是兜底，万一 Sheet 没标，家长能查。)

### C. 遇到不会的情况怎么办

明确告诉家长: **不会就跳过，不要瞎填**。

跳过的方式: 在 Sheet 的那一行 `备注` 列写"卡在 XX 字段，等学生处理"，然后继续下一个。学生晚上回来批量处理这些 stuck 的行。

**不要鼓励家长"猜"** — 一个错误答案 (比如把 sponsorship 答错) 可能让整个 application 直接被 reject。

### D. 给家长开一次 30 分钟的会

光写文档不够，**学生必须坐下来和家长开一次会**:

1. 一起完整走一遍**一个真实的投递** (打开 LinkedIn 链接 → 上传 PDF → 填表 → Submit → 在 Sheet 标记)，让家长亲手做，学生在旁边看
2. 一起完整走一遍**一个真实的 outreach** (登录 LinkedIn → 找到联系人 → 加好友 + 发 message → 在 Sheet 标记)，让家长亲手做
3. 把以上两个流程录屏 / 拍照 (用家长的手机拍家长操作时的屏幕)，存到家长手机里，下次忘了可以翻看
4. 解答家长所有问题

这次会是**整套系统能不能跑起来的最关键 30 分钟**。学生千万不要嫌麻烦跳过。

---

## 2.6 Part 2 小结

走完 Part 2 之后:

1. ✅ 你和家长**共享一个 Google 账号** (或家长用自己 Gmail 但有 Sheet/Doc 的 Edit 权限)
2. ✅ 家长电脑能登录你的 LinkedIn / Indeed / Monster
3. ✅ 家长浏览器书签栏有 Sheet 和 Doc 的快捷入口
4. ✅ 你写了一份 `parent-guide.md` 教家长应对常见场景
5. ✅ 你和家长开过一次 30 分钟的会，亲手走过一遍流程
6. ✅ 你们约定了每周一的固定节奏 (学生上午筛选 → 家长下午执行)

家长省了你 5-8 小时/周的体力活，你把这段时间用来**深化项目 / 准备面试 / 学新技术**。这就是这一节最实际的产出。

---

## 常见问题

### 我没有导师怎么办？

只做 Part 2 (和家长协作) 也能跑。Part 1 的 student repo 你可以自己建、自己一个人在上面改简历 — 没导师 review 不影响你**沉淀素材**。等你以后找到导师 (或者付费请一个 mentor)，repo 现成在那，直接拉他进来就能开始 review，**不需要重新搭基础设施**。

### 我家长不在国内 / 不在身边怎么办？

只要家长有电脑能上网，能装 VPN (如果在国内)，物理位置不重要 — 整个协作流程都是异步的。你周一上午把岗位和文案准备好，家长当天或第二天找时间执行就行。不需要面对面。

如果家长完全没空 / 不愿意帮 / 你不想麻烦家长，**找一个室友 / 同学 / 朋友** 也行。逻辑一样，谁帮你做体力活都可以，只要你信任他能严格按流程走。

### 共用 Google 账号会不会有隐私问题？

如果家长会看你的所有 Gmail / Google Photos 让你不舒服，那就让家长**单独注册一个 Gmail**，你把 Sheet 和 Doc 用 Edit 权限分享给家长。LinkedIn 那边没办法，必须共用 — 但 LinkedIn 上的内容**本来就是公开求职用的**，没什么隐私。

### 家长投错简历了怎么办？

发现得早 (当天)，可以**撤回 application** — 大部分平台允许在 24 小时内撤回 (LinkedIn 的 Easy Apply 撤回比较容易，公司官网的可能不支持)。撤回之后用对的 PDF 重新投。

发现得晚就**算了**，这家没戏了，下一个。不要因为一两次失误打击家长积极性，但下次要**强调一下流程**。

### 这套流程对内向 / 社恐学生友好吗？

非常友好。**所有 cold outreach 都是文字消息，不需要打电话、不需要见面**。你写好的文案家长帮你发，对方回复后你再用文字回复。整个过程**0 实时对话**，直到你真的进面试。即使是面试，前 1-2 轮也通常是文字邮件来回。这套系统对社恐学生反而是利好。

---

## 导师寄语

求职这件事，我见过两类极端的学生:

**第一类**: 凡事都自己扛。简历不让任何人看 (怕被指出问题)，投递自己一个一个慢慢点 (一天投 2-3 个就累瘫)，三个月下来投了不到 50 份、面试不到 5 个，最后崩溃了开始怀疑自己。

**第二类**: 凡事都甩出去。简历让 AI 全写完都不看一眼，岗位让爸妈帮着搜，面试约了不去 — 最后即使有面试机会，进去就露馅，更没自信。

这节课教你**走中间那条路**: **该自己扛的扛 (思考、判断、回复、面试)，该甩的甩 (机械点击、上传、填表、群发)**。

很多中国学生 / 中国家长有个误区 — 觉得"求职是孩子一个人的事"，家长出力反而显得孩子不独立。**这是错的**。

求职在美国本来就是一个**有团队配合**的事 — 你看美国本地学生，他们有 career center 顾问帮改简历、有 alumni network 内推、有家长用自己的人脉做引荐。**人家从来不是一个人扛**。

中国学生 (特别是留学生) 在美国没有这些天然的网络，**唯一能调动的就是家里人**。家长懂不懂技术不重要，家长能不能帮你点链接、上传 PDF、发 message — 这种纯执行的事谁都能做。**让家长帮忙不是依赖，是把团队搭起来。**

至于导师 — 简历这种东西**自己改是改不到位的**。你写完一段 bullet 自己读觉得"挺好的呀"，导师读完会告诉你"这段读完我不知道你具体做了什么"。**这种盲点只有外人能看到，自己永远看不到**。哪怕你 AI review 用得再溜，AI 也不知道你的导师在意什么、你的目标行业看重什么。**真人 review 不可替代**。

学完这节课，你不只是搭了几个工具，你**建立了一套"求职社会基础设施"**: 你有了一个让自己 / 导师 / 家人协作的空间 (student repo)，有了一份让导师能看到进度的仪表盘 (Google Sheet)，有了一套让家长能上手干活的流程 (parent-guide)。

这套基础设施一旦建好，**它会跟你走完整段求职**，甚至到你工作多年后跳槽，还是这套结构 — 只是参与的人可能从家长变成配偶、从导师变成 mentor in industry。

求职是个长跑，**单兵作战的人跑不远**。早点把团队搭起来，早点开始。

祝你早日 land 一个好 offer，也祝你和你的家人 / 导师在这段过程中走得更近。

---

## 快速参考

**Part 1: 学生 + 导师**

- Student repo 命名: `YYYY-MM-DD-[name]-job-search`
- 给导师 GitHub Write 权限
- `.claude/skills/` 下放 12 个 Skill (7 个改简历的 + 5 个找工作的)
- `profile/resume/role-*.md` (每个 role 一份)
- `profile/experiences/YYYY-MM-DD-*.md` (每段经历完整 case)
- `projects/project-*/` (未来要做的项目设计)
- Google Doc: 多 Tab 排版，导出 3 份 PDF
- Bullet 长度: 优先 2 行，次选 1 行，避免 1 行多几个词
- 一段经历 3-4 个 bullet: 1 个概览 + 3 个展开 (贡献 / 技术 / 创新 / 结果)
- 平台矩阵: LinkedIn 只能 1 个账号 (硬规定)；其他平台 (Indeed / Monster / ZipRecruiter / Dice...) 都可以矩阵化，一份 role 一个账号
- 多账号名字: 同名也行，担心就用名字变体 (拼音 / 英文 first + 拼音 last)；offer 入职再用 legal name
- Google Sheet 建议两个 Tab: applications + contacts (contacts 最后加一列直接放 outreach 文案)
- 每周一搜 30-50 个岗位；只对最想去的 5-10 家找 contact (不是每个都要)

**Part 2: 学生 + 家长**

- 共用 Google 账号 (最简方案)
- 首次登录学生在场过验证码
- 浏览器书签栏存 Sheet + Doc 链接
- 每周一: 学生上午筛选 (90 分钟) + 家长下午执行 (2-3 小时)
- 家长**只做**: 点击、上传、填表、发消息、标记 Sheet
- 家长**不做**: 阅读 JD、判断、回复、修改
- 必备文档: `parent-guide.md` (字段速查 + PDF 编号速查 + 不会就跳过)
- 必备会议: 学生和家长一起亲手走一遍流程 (30 分钟)

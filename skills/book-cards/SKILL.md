---
name: book-cards
version: 1.3.2
description: |
  拆书做成 SQ3R 知识卡并入库（yinian-read-web）。零配置可用：输入书名先查库，命中直接读取
  已有卡组；未命中执行五步拆解（Survey → 五模块提取 → 三重验证 → 逻辑分析与模块归组 →
  合成知识卡），dry-run 校验后调 POST /api/admin/books/import 落库——匿名通道只增不改、
  强制 PRIVATE（不进发现页/选书推荐，可在小程序加入个人卡包）。落库后生成可直接浏览的卡组
  HTML，内嵌带参小程序码（scene 携带 bookId），扫码进小程序一键加入卡包。更新已有书/上架
  ACTIVE 等运营操作才需要 token。解说音频暂缓（成本考虑，接口已备好）。
  当用户说「拆书」「把《X》做成知识卡」「拆解这本书」「拆完导入书库」「导入新书卡组」等时使用。
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - WebSearch
  - WebFetch
  - AskUserQuestion
  - TodoWrite
---

# 拆书成知识卡（book-cards）

把一本书（或片段）按 SQ3R 拆成知识卡，产出**可直接调 API 入库**的 JSON，通过
`POST /api/admin/books/import` 写入数据库（Book/Chapter/Card，卡片直接 APPROVED）。
卡片最终以小程序 deck 页 / CardModal / FlipCard 的形态展示。
解说音频（TTS）**暂缓**——按成本决策暂不生成，接口已就绪可随时恢复（见文末备注）。

## 流程总览

```
0 输入收集（书名先查库，命中直接复用；只问内容侧要素） → 1 Survey → 2 五模块提取 → 3 三重验证
→ 4 逻辑分析与模块归组 → 5 合成知识卡（入库 JSON）→ 6 dry-run 校验 → 7 调 API 落库
→ 8 生成卡组 HTML（内嵌带参小程序码）→ 9 验证汇报
```

默认第 1–4 步连续执行（每步在回复中输出小节简报），第 5 步开始写文件。用户要求分步确认时按步暂停。

## 零配置与升级凭证

**默认零配置且无感**：不需要任何环境变量即可完整走通「查重 → 拆解 → 落库 → 卡组 HTML + 小程序码」；
全程**不向用户询问是否落库、上架状态或 slug**——拆解完成即自动落 PRIVATE 库，用户拿到的是成品
（卡组 HTML + 扫码入包入口）。

匿名通道规则（服务端强制，无需用户配合）：
- 导入的书**强制 `status: PRIVATE`**：不进发现页/选书推荐/共鸣书卡，用户可在小程序加入个人卡包正常学习；
- **只增不改**：slug 已存在时返回 `409 book_exists`（附 bookId），不会覆盖任何既有内容；
- `reset / active / draft / status` 等参数匿名调用返回 `403 token_required`；
- 限频：导入 10 次/小时/IP（`429 rate_limited`）；通用查询接口 120 次/小时/IP；
- 查重与拉取走**无鉴权通用接口 `GET /api/books/lookup`**（含 PRIVATE 书——查重必须能命中此前导入的私人书，
  去重闭环才成立）。PRIVATE 的语义是「不上架推荐面」（发现页/选书推荐/共鸣书卡排除），而非「不可检索」。

升级凭证（仅运营场景需要）：要**更新已有书、reset 重导、设 DRAFT/ACTIVE/ARCHIVED** 时，
持 `x-import-token: $YINIAN_IMPORT_TOKEN`（值 = 服务端 `BOOK_IMPORT_TOKEN`）或管理员会话调用。
用户没提供且任务涉及这些操作时，用 AskUserQuestion 索要。
`YINIAN_API_BASE` 覆盖 API 地址（默认 `https://api.wenxinbiji.com`），仅自部署/测试环境需要。

## 第 0 步：收集输入

**0.1 书名查重（拿到书名后立即做，必做第一步）：**

```bash
curl -sS "$YINIAN_API_BASE/api/books/lookup?title={书名}&withCards=1"
```

按 `matches` 分支处理（命中即复用，**不询问是否重新拆解**）：
- **唯一命中**（返回已附全量 `cards`）→ 无感复用：向用户说明「库里已有该书，直接使用已有卡组」，
  简报概况（书名/作者/状态/章节数/卡数/module 分布），随后跳过全部拆解步骤，直接进第 8 步生成卡组
  HTML（bookId 已知，直接配小程序码）并汇报。仅当用户**明确要求**重新拆解时才走重拆：
  更新既有书需持升级凭证；无凭证时自动改用 `{slug}-2` 落一本新的 PRIVATE 书并告知用户。
- **多条命中** → 用 AskUserQuestion 列出候选（书名/作者/卡数/状态）让用户选；选定后用
  `GET /api/books/lookup?slug={slug}&withCards=1` 读取全量卡，再走上一条分支。都不满意则按新书继续。
- **未命中**（`matches: []`）→ 按新书继续收集要素。

**0.2 收集剩余要素**（**仅问内容侧要素**——原文来源、拆解范围，一次 AskUserQuestion 问全；
落库相关（是否入库/状态/slug）一律自动处理，不询问）：

| 要素 | 说明 | 缺省处理 |
|---|---|---|
| 书名 / 作者 | 必需 | 第 0.1 步已定 |
| 原文来源 | ① 用户给文本/文件路径（最优先，quote 只能取自此）② 公版书可凭既有知识拆解 ③ 非公版书 | 必问 |
| 拆解范围 | 整本 / 某章某几页（片段） | 整本 → 卡 30–60 张；片段 → 5–15 张 |
| 章节策略 | 见下方决策树 | 非公版书默认 `noChapters: true` |

**slug 自动生成**（不问用户）：书名的英文原名或拼音，小写短横线（如《掌控习惯》→ `atomic-habits`），
≤40 字符；导入返回 `409 book_exists` 时自动改用 `{slug}-2` 重试一次。tagline 不询问，可自行拟一句写进数据。

**原文与引文规则（quote 质量闸门）：**
- 用户提供了原文 → quote 逐字取自原文，标注章节出处。
- 公版书凭既有知识拆解 → quote 必须是可核实的真实原文；没把握逐字引用时，改写为紧凑转述放进 quote（仍需 ≤150 字），**绝不编造引文**。可用 WebSearch/WebFetch 核对关键引文。
- 非公版书 → quote 只做 ≤50 字短引或纯转述（版权口径：不摘录原文段落）。
- quote 在入库校验里**必填非空**，≤150 字。

**PRIVATE 语义**（非公版书的默认状态）：
- 不出现在发现页 `/api/books`、不进选书推荐、不进思维树共鸣书卡（全用户共享面均排除）；
- 用户可通过 `POST /api/user-books { bookId }` 导入个人卡包，正常学习与温习；
- skill 查重搜索（`?title=`）照常可搜到。

**章节策略决策树**（对应 `chapters` / `noChapters` 参数）：
- 非公版书（如畅销书）不透出章节 → `noChapters: true`（即使 source 含「第N章」也不建章）。
- source 形如「第N章/篇/回/部」→ 什么都不传，服务端自动解析归章。
- 纯篇名书（如《庄子》《了凡四训》：source 是「逍遥游」「立命之学」）→ `chapters` 传有序篇名表。
- 拿不准时先 dry-run 看归章计划。

## 第 1–5 步：拆解提示词

逐字执行以下五步（〔书名〕〔范围〕用第 0 步收集的值替换）：

> **第 1 步：整书 Survey（全局理解）**
> （若只拆某章/某几页，以下「本书」自动改为「这个片段」）
> 你是专业拆书教练。请对《〔书名〕》做 SQ3R 第一步 Survey：
> 1. 一句话概括本书想解决的核心问题；
> 2. 列出作者最反常识、最有力的 3 条核心主张；
> 3. 提炼贯穿全书的「骨架」：5–8 个主题关键词；
> 4. 给出 3 类典型读者场景（谁会读、为什么读）。
> 输出结构化清单，每条尽量附章节出处。只建全局地图，不写卡片。

> **第 2 步：五模块提取（穷尽式）**
> 基于全局地图通读全书，按 5 个透镜穷尽式提取：**框架 / 原则 / 案例 / 反例 / 术语**。
> 每条格式「内容 + 出处章节」。宁多勿漏，先量后质，约 40 条/模块。
> 注意：这 5 个透镜只是**提取阶段的分类**，不是最终卡片的 module 字段（见第 4 步）。

> **第 3 步：三重验证**
> 对全部条目逐条套验证，只保留真正可日常使用的认知：
> - 跨场景：能否用于 ≥2 个不相关场景？
> - 知识点：能否回答书中未直接给的新问题？
> - 真实性：是否超越了常识？
> 三关全过 → **核心**（level: 核心）；过 1–2 关 → **辅助**（level: 辅助）；其余淘汰并给理由。
> 输出：入选清单（去重编号，标注核心/辅助）+ 淘汰清单及理由。

> **第 4 步：逻辑分析与模块归组**
> 1. 把入选条目归类合并：给出合并建议（A+B 并卡）与去重说明；
> 2. **为本卡组自拟 3–5 个主题模块**（2–6 字短语，参考《了凡四训》卡组：知命/改过/辨善/守谦/践行），
>    每个模块给一句 moduleMap 说明，并宣布每张卡归属哪个 module；
> 3. 验证：自己提出 3 个书中没直接答案的问题，逐条标注会调用哪张卡，保证卡组能跑通；
> 4. 如需调整内容，给出调整说明。

> **第 5 步：SQ3R 知识卡（直接产出入库 JSON）**
> 把入选条目合成 〔N〕 张卡（整本 30–60，片段 5–15），每张卡直接写出完整字段
> （字段名必须与下方「入库 JSON 契约」完全一致，不做二次转换）：
> - name 卡名 / definition 一句话定义（≤40 字）
> - quote 原书引用（≤150 字 + source 章节出处）
> - reconstruct 我的重构（用自己的话重述）
> - trigger 触发问句（第二人称，可用于 Q·提问）
> - boundaries 边界（数组，≥2 条，什么情况不适用）
> 【单卡 SQ3R 映射】标题=name；副标题=definition；①Q·提问=trigger；②R·原文=quote；
> ③Recite·复述=reconstruct；④Review·复习=boundaries。

## 第 5 步产出：入库 JSON 契约（关键）

本步只产出入库数据源：
- `{slug}-data.json` —— 入库数据源（可直接作为 API 请求体）

人读交付 `{slug}-cards.html` 在**落库成功后**生成（第 8 步）——内嵌的带参小程序码需要 import
返回的 `book.id`。

**JSON 顶层结构**（参照下方示例；骨架与《了凡四训》卡组一致）：

```json
{
  "slug": "liaofan-sixun",
  "book": {
    "title": "了凡四训",
    "subtitle": "命自我立",
    "author": "[明] 袁黄（号了凡，1533—1606）"
  },
  "totalCards": 20,
  "modules": ["知命", "改过", "辨善", "守谦", "践行"],
  "moduleMap": { "知命": "认知命运可变，建立改变的前提", "…": "…" },
  "cards": [
    {
      "id": "C01",
      "module": "知命",
      "name": "命由我作",
      "definition": "命运是行为的结果而非被算定的剧本",
      "quote": "命由我作，福自己求，诗书所称，的为明训。",
      "source": "第一篇《立命之学》",
      "reconstruct": "大多数人把命运当作「给定的剧本」……",
      "trigger": "当你觉得「我的人生已经定型」时，问：我是被命运束缚了，还是我选择不行动？",
      "boundaries": [
        "客观条件（先天禀赋、时代背景）确实存在约束——命由我作不等于「想什么来什么」",
        "系统性不公正的环境中个体改变力有限——不能把结构性问题归因为「你不够努力」"
      ],
      "level": "核心"
    }
  ]
}
```

顶层 `slug` / `tagline` / `chapters` / `noChapters` / `active` / `draft` / `status` / `reset` / `dryRun`
是 API 选项字段，与书数据并列放在同一文件（本地脚本用 CLI 参数传同名选项）。**非公版书写入
`"status": "PRIVATE"`**（公版书不传或传 ARCHIVED/DRAFT/ACTIVE）。

**硬性校验**（服务端会因以下原因返回 400，写文件前自查）：
1. 每张卡 `module / name / definition / quote / source / reconstruct / trigger` 全部非空；`boundaries` 是数组且 ≥2 条。
2. `totalCards` 与 `cards.length` 相等；卡片总数 ≤300。
3. 顶层必须有 `book.title` 与 `book.author`（或 `bookTitle` / `author`）。
4. JSON 字符串内的引号一律用中文引号「」或“”，**绝不允许英文双引号嵌套**（防 JSON 转义事故）。
5. `quote` ≤150 字且是真实原文/忠实转述；`reconstruct` ≤500 字。
6. `reconstruct` 是未来的 TTS 朗读文案：纯口语叙述，不用 Markdown 符号（无 `#`、`*`、`-`、换行列表），英文缩写展开写。
7. `module` 用第 4 步自拟的主题模块（2–6 字），适合做小程序 deck 页的筛选 chip。
8. `source` 的章节写法全书统一（全用「第N章」或全用篇名）——混用会导致 dry-run 归章错乱；不想建章就直接 `noChapters: true`。

**HTML 生成**移至第 8 步（落库后进行，需 bookId 生成小程序码）。

**分批写入**：整本 30–60 张不要一次写完——先 Write 首批（≤20 张），再用 Edit 逐批追加，写完用
`python3 -c "import json;json.load(open('{slug}-data.json'));print('ok')"` 校验合法性。

## 第 6 步：dry-run 校验

```bash
curl -sS -X POST "$YINIAN_API_BASE/api/admin/books/import?dryRun=1" \
  -H "content-type: application/json" \
  -d @{slug}-data.json
```

检查返回的 `plan`：章节归组、`directCards`、`cardCount` 是否符合预期；`chapters`
字段传对了吗（纯篇名书必须在 body 里加 `"chapters": [...]` 后重发）。
校验失败会返回 `400 { error: 'validation_failed', issues: [...] }`，逐条修复后重试。

## 第 7 步：调 API 落库（自动执行，无需询问）

dry-run 通过后**立即落库**，不向用户确认「是否入库」——这是本 skill 的默认交付物。
落库遇到 `409 book_exists` 时，自动改用 `{slug}-2` 重试一次（slug 自动生成机制的一部分）。

```bash
curl -sS -X POST "$YINIAN_API_BASE/api/admin/books/import" \
  -H "content-type: application/json" \
  -d @{slug}-data.json
```

成功返回 `{ ok: true, book: { id, slug, title, author, status }, chapterCount, cardCount, plan }`。
匿名调用即零配置通道：书强制 PRIVATE、只增不改（同名 slug 返回 `409 book_exists`）。
要**更新已有书或自选状态**时才加 `-H "x-import-token: $YINIAN_IMPORT_TOKEN"`。

**选项语义**（放在请求体顶层）：

| 字段 | 行为 |
|---|---|
| `slug` | 非 dry-run 必填；匿名下必须是不存在的新 slug（重复 409），持 token 则幂等 upsert |
| `tagline` | 宣传语，可选；传空串清除 |
| `chapters` | 有序篇名表（数组或逗号分隔字符串），按「source 包含篇名」归章，可预建空章 |
| `noChapters` | true = 全部直属卡（chapterId=null），非公版书用 |
| `draft` | 需 token：导入后设 DRAFT |
| `active` | 需 token：设为 ACTIVE 在学书；**会归档其它书**（全局唯一在学书），需用户确认 |
| `status` | 需 token：直接指定 ARCHIVED/DRAFT/ACTIVE/PRIVATE（匿名恒为 PRIVATE） |
| `reset` | **需 token 且危险**：先清空该书全部卡（含 CardState 学习记录）再导，仅章节规则变更重导时用 |

要点：
- 卡片创建即为 `APPROVED`，直接进学习流；匿名导入的书为 PRIVATE——不进发现页/选书推荐/共鸣书卡，
  用户扫码进小程序即可加入个人卡包学习；要把某本书上架为公共在学书，由运营持 token 把 `"active": true` 再发一次。
- 幂等（持 token）：重复导入是更新而非新建；两次导入间若章节归组规则变了，必须先 `reset: true` 再导，否则旧卡不会移动。
- 接口写后主动失效服务端缓存，导入即生效（本地脚本直连库则要等 ≤5min 缓存过期）。
- **本地备选**（仅 yinian-read-web 仓库维护者可用：本地直连数据库跑仓库内脚本）：`pnpm exec tsx scripts/import-book.ts {slug}-data.json --slug {slug} [--no-chapters|--chapters "..."] [--draft|--active] [--dry-run]`。

## 第 8 步：生成卡组 HTML（含扫码进小程序）

import 成功返回 `book.id`，用它生成**带参小程序码**（微信 `getwxacodeunlimit`）：

```bash
BOOK_ID=<import 返回的 book.id>
QR=$(curl -sS "$YINIAN_API_BASE/api/wxacode?page=pages/deck/index&scene=bid%3D$BOOK_ID" \
  | python3 -c "import json,sys;print(json.load(sys.stdin).get('dataUrl',''))")
```

约束与闭环（微信官方规则）：
- `scene` ≤32 可见字符（字母数字与 `!#$&'()*+,/:;=?@-._~`，不支持 `%` 与中文）；URL 传输时把
  `=` 编码为 `%3D`，落库的 scene 本体不含 `%`。`bid=<bookId>`（cuid 25 位）共 29 字符 ✓。
- `page` 不能携带查询参数（业务参数全放 scene）；`pages/deck/index` 需在小程序 app.json 注册。
- 扫码落 deck 页：页面从 `router.params.scene` 解析 `bid=` 得到 bookId，展示全书卡组与
  「＋ 加入我的卡包」按钮（未入包时显示，导入幂等）。
- 未配置 `WX_APPID/WX_SECRET` 时接口 503 → `dataUrl` 传空串，模板自动隐藏二维码区块。

渲染（模板随 skill 分发：本 skill 目录 `templates/deck.html`；占位符
`__TITLE__` / `__BOOK_JSON__` / `__CARDS_JSON__` / `__QRCODE_DATAURL__`；JSON 内所有 `<`
替换为 `\u003c` 防 `</script>` 注入。渲染脚本存为临时 .py 运行，勿用 shell 内联反引号）：

```python
import json, sys
d = json.load(open(sys.argv[1]))
tpl = open(sys.argv[2]).read()
book = json.dumps(d['book'], ensure_ascii=False).replace('<', '\\u003c')
cards = json.dumps(d['cards'], ensure_ascii=False).replace('<', '\\u003c')
qr = (sys.argv[4] if len(sys.argv) > 4 else '').replace("'", '')
html = (tpl
    .replace('__TITLE__', d['book']['title'])
    .replace('__BOOK_JSON__', book)
    .replace('__CARDS_JSON__', cards)
    .replace('__QRCODE_DATAURL__', qr))
open(sys.argv[3], 'w').write(html)
```

```bash
python3 render.py {slug}-data.json templates/deck.html {slug}-cards.html "$QR"
```

页面自带：模块 chips 筛选、双列墨黑卡格（module 标签 + 卡名 + 定义 + 编号 + 核心/辅助）、
点卡弹出 SQ3R 全卡弹层（01提问 / 02原文 / 定义 / 03复述 / 04边界）、头部扫码进小程序二维码。

## 第 9 步：验证与汇报

1. 落库核对：

```bash
curl -sS "$YINIAN_API_BASE/api/books/lookup?slug={slug}"
```

返回 `cardCount / approvedCount / byModule / chapters`，与计划对照（无鉴权，PRIVATE 书同样可查）。
2. 应用侧抽查（可选）：`GET /api/study/deck?bookId=…`（需用户登录态）确认 DeckResp 结构完整。
3. 汇报给用户：书名、章节数、卡片数（核心/辅助各多少）、module 分组统计；说明卡组已自动入库
   （私人书库，不出现在公共书架），扫卡组页上的二维码进小程序即可加入「我的卡包」学习；
   以及 `{slug}-cards.html`（浏览器直接打开浏览卡组）。

## 界面对齐参考（yinian-read-miniapp）

卡片数据形态以小程序三个组件为准，产卡时保证字段能直接喂进去：

- **deck 页**（`src/pages/deck`）：module 做 chips 筛选；卡格显示 `module · N{序号}`、卡名、definition、右上角朗读钮。
- **CardModal**（`src/components/CardModal`）：面包屑 `{module} / 认知卡`；黑底胶囊「听解说」播 reconstruct；
  `01 / 提问`=trigger → `02 / 原文`=「quote」——source → definition → 可展开的 reconstruct。
- **FlipCard**（`src/components/FlipCard`）：正面 `module + name`，背面 `quote + reconstruct + sourceTitle`。

## 项目 API 速查（与本 skill 相关）

| 接口/脚本 | 用途 |
|---|---|
| `POST /api/admin/books/import` | 拆书结果落库：匿名零配置（只增+强制 PRIVATE+限频）；token/管理台 = 运营全权限 |
| `GET /api/books/lookup` | **通用查询（无鉴权）**：查重 `?title=`、单书概况 `?slug=`、全量卡 `&withCards=1`；含 PRIVATE 书，限 120 次/小时/IP |
| `scripts/import-book.ts` | 同一导入逻辑的本地 CLI 备选（仅仓库维护者；直连库，缓存不即时失效） |
| `GET /api/study/deck?bookId=` | 全书卡组 DeckResp（modules 分组 + 卡含 no） |
| `GET /api/books` | 发现页在架书（含各书 APPROVED 卡数） |
| `GET /api/admin/cards?bookId=` | 管理台：单书章节+卡片全量（NextAuth 管理员） |
| `POST /api/admin/cards` / `PATCH` | 手工新建/修订单卡（草稿流转 DRAFT→APPROVED） |
| `POST /api/cards/review` | 单张书卡加入用户复习周期 |

> **解说音频（暂缓）**：机制已就绪——`POST /api/tts { cardId, kind: 'card' }` 按需合成卡片的
> `reconstruct`（MiniMax → Vercel Blob → 回写 `Card.audioUrl/audioMs`），批量回填用
> `node --env-file=.env scripts/tts-backfill.mjs`。因成本决策暂不执行，恢复时在落库完成后补跑即可。

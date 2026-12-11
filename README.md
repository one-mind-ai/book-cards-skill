# book-cards · 拆书成知识卡技能

把一本书（或片段）按 SQ3R 拆成知识卡，通过 HTTP API 直接写入 [yinian-read](https://github.com/one-mind-ai) 书库，
并生成可浏览的卡组 HTML（内嵌带参小程序码，扫码即可把这本书加入小程序「我的卡包」）。

技能目录：`skills/book-cards/`（`SKILL.md` + `templates/deck.html` 卡组页面模板）。

## 安装

**方式一：plugin marketplace（推荐，可随版本更新）**

```bash
# Claude Code 会话内
/plugin marketplace add one-mind-ai/book-cards-skill
/plugin install book-cards@one-mind-ai
```

或 shell：

```bash
claude plugin marketplace add one-mind-ai/book-cards-skill
claude plugin install book-cards@one-mind-ai
```

**方式二：手动拷贝**

把 `skills/book-cards/` 整个目录拷到 `~/.claude/skills/`（用户级）或项目 `.claude/skills/` 下。

## 前置条件

**开箱即用，无需任何配置。** 默认走匿名通道：

| 能力 | 凭证要求 | 说明 |
|---|---|---|
| 查重搜索 / 拉取已有卡组 | **无需任何凭证** | 通用接口 `GET /api/books/lookup`（`?title=` 搜索、`?slug=` 详情、`&withCards=1` 全量卡）；含 PRIVATE 书，限 120 次/小时/IP |
| 导入新书 | **无需任何凭证** | 强制 `PRIVATE`，只增不改（同名 slug 返回 409），限 10 次/小时/IP |
| 更新已有书 / `reset` 重导 / 状态控制（DRAFT·ACTIVE·ARCHIVED） | 需升级凭证 | 持 token（`x-import-token`）或管理员会话 |

PRIVATE 书不会出现在发现页、选书推荐与思维树共鸣书卡（不上架推荐面），但可通过 lookup 接口检索到——
这是拆书查重闭环的前提；用户在小程序内可把它加入个人卡包正常学习，导入即生效、不影响线上公共内容。

需要**更新已有书、重导、上架公共书**时才需要升级凭证：服务方（yinian-read-web 部署环境）配置
`BOOK_IMPORT_TOKEN`，使用者把它设为环境变量 `YINIAN_IMPORT_TOKEN`，技能会自动以
`x-import-token` 头携带；不设环境变量也可以，技能在需要时会直接在对话里向你要。
`YINIAN_API_BASE`（API 地址）可选项，默认 `https://api.wenxinbiji.com`，仅自部署/测试环境需要覆盖。

## 使用

对 Claude 说：

- 「拆书《掌控习惯》」
- 「把《庄子》做成知识卡导入书库」
- 「查一下库里有没有《了凡四训》的卡组」

流程概要：书名查重（命中直接读取）→ 五步拆解（Survey / 五模块提取 / 三重验证 / 模块归组 / 合成卡片）→
dry-run 校验 → `POST /api/admin/books/import` 落库 → 生成卡组 HTML（含带参小程序码）→ 核对汇报。

产出物（当前工作目录）：

- `{slug}-data.json`：入库数据源（与导入 API 同构，可改后重导，幂等）
- `{slug}-cards.html`：浏览器直接打开的卡组页（模块筛选 + 卡格 + SQ3R 弹层 + 扫码入包二维码）

## 状态语义

- 非公版书默认 `PRIVATE`：不进发现页/选书推荐/共鸣书卡，用户可在小程序内加入个人卡包学习
- 公版书默认 `ARCHIVED`，可按需 `DRAFT` / `ACTIVE`（ACTIVE 为全局唯一在学书，会归档其它书）

## 本地开发（yinian-read-web 仓库维护者）

同一导入逻辑的 CLI 备选与批量音频回填脚本在 yinian-read-web 仓库 `scripts/` 下；
解说音频（TTS）按成本决策暂缓，接口与脚本已就绪。

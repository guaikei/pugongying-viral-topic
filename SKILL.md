---
name: pugongying-viral-topic
display_name: 蒲公英爆款笔记选题台
display_name_en: PGY Viral Note Topic Desk
description: "小红薯蒲公英内容广场只读技能：按 8 大榜单拉取热门商业笔记快照，支持行业、场域、内容类型、题材、报价与粉丝区间筛选，服务爆款笔记选题台相关选题与投放灵感。触发词：爆款笔记、选题台、题材灵感、爆文拆解、蒲公英、内容广场、pugongying、pgy。不是小红薯全站关键词搜索，不登录不发布不编造数据。需在 www.guaikei.com 开通 GUAIKEI_API_TOKEN（第三方付费服务，按量 / 包月，包月单次最多 10 条）。抖音、快手不要用本技能。"
description_zh: "只读拉取蒲公英内容广场 8 榜商业笔记快照，从蒲公英 8 榜爆款笔记里找选题、拆题材、定方向；需 GUAIKEI_API_TOKEN，可用 --dry-run 免 Key 先验参。"
description_en: "Read-only Pugongying Content Square (8 boards) for PGY Viral Note Topic Desk: commercial-note snapshots for topic and placement research. Needs GUAIKEI_API_TOKEN; --dry-run works without a key."
examples_zh:
  - "产品种草里美妆个护最近什么笔记在跑？"
  - "小红书热门美食类目只要视频，拉一页样例"
  - "客资收集家居家装发现页，看近 7 日按阅读率"
examples_en:
  - "What notes are running in product-seeding for beauty & personal care?"
  - "Hot board food category, video only—pull a page of samples"
  - "Lead-gen home & décor on Discover, last 7 days sorted by read rate"
summary: 爆款笔记选题台：蒲公英 8 榜只读拉取，输出结构化 JSON 商业笔记快照
license: MIT
version: 1.0.0
author: "GUAIKEI"
metadata:
  openclaw:
    primaryEnv: GUAIKEI_API_TOKEN
    homepage: https://www.guaikei.com
    emoji: "🌼"
    requires:
      bins:
        - node
      env:
        - GUAIKEI_API_TOKEN
    envVars:
      - name: GUAIKEI_API_TOKEN
        required: true
        description: >-
          在 www.guaikei.com 开通的 API TOKEN，第三方付费服务：按量按条计费 / 包月有单次条数上限（内容广场最多 10 条）
      - name: GUAIKEI_ENABLE_LOG
        required: false
        description: 可选。设为 1 时将成功结果 JSON 写入系统临时目录（与 --save 等效），默认不落盘。
  tags:
    - "蒲公英"
    - "内容广场"
    - "小红书"
    - "产品种草"
    - "客资收集"
    - "种草直达"
    - "商业笔记"
    - "爆款选题"
    - "对标笔记"
    - "pugongying"
    - "pgy"
    - "xiaohongshu"
examples:
  - '产品种草美妆个护 → node "{baseDir}/scripts/pugongying/content-square-cli.js" --type 2 --industry "美妆个护" --limit 10'
  - '小红书热门美食视频 → node "{baseDir}/scripts/pugongying/content-square-cli.js" --type 1 --category "内容类目#美食" --note-type 2 --limit 10'
  - '客资收集家居发现页 → node "{baseDir}/scripts/pugongying/content-square-cli.js" --type 5 --industry "家居家装" --placement 1 --limit 10'
  - '免 Key 先验参 → node "{baseDir}/scripts/pugongying/content-square-cli.js" --dry-run --type 2 --industry "美妆个护" --limit 10'
---

# 蒲公英爆款笔记选题台

只读拉取蒲公英「学内容 → 创意灵感 → **内容广场**」当前榜单笔记。输出统一 JSON 信封（`assets/output_envelope.schema.json`）。**不是**小红书全站关键词搜索。

> **第三方付费**：GUAIKEI API（`www.guaikei.com`，自备 `GUAIKEI_API_TOKEN`）。技能免费；数据按量/包月。包月单次最多 **10** 条，按量最多 **1000**。`--dry-run` **免 Key** 可先验参。开通 → https://www.guaikei.com 。

## 1. 执行前置

1. **绝对路径**：`node "{baseDir}/scripts/pugongying/content-square-cli.js" …`。`{baseDir}` 为 OpenClaw/ClawHub 官方占位符（含本 `SKILL.md` 的目录）；须解析为绝对路径，禁止原样拼进命令。
2. 真拉取须配置 `GUAIKEI_API_TOKEN`；未配置 → `AUTH_REQUIRED`。可先 `--dry-run`。
3. **一次一条命令**，等结束；禁止并发同参。
4. 榜单/筛选项不清先追问（[ask.md](references/ask.md)）。
5. Windows：中文用双引号传统 flag。勿把 `--json-args` 当 PowerShell 兜底。
6. `--version` / `--doctor` / `--dry-run` 可用；本地 `npm test`（66）自检。

## 2. 何时用

| 场景 | 做法 |
| --- | --- |
| 某营销诉求下什么笔记在跑 | `--type` 选榜 + 行业 |
| 对标种草/客资/电商内容 | 叠加 `--note-type` / `--placement` / `--theme` |
| 只要一页样例 | 省略 `--limit` 或 `--limit 10`，**勿擅自 1000** |

**不用**：写文案不查数；要蒲公英登录态；平台是抖音/快手。

## 3. 命令

```bash
node "{baseDir}/scripts/pugongying/content-square-cli.js" --type 2 --industry "美妆个护" --limit 10
node "{baseDir}/scripts/pugongying/content-square-cli.js" --dry-run --type 2 --industry "美妆个护" --limit 10
```

枚举/白名单/口语示例 → [options.md](references/options.md)。口语路由 → [routing.md](references/routing.md)。运行案例 → [cases.md](references/cases.md)。

八榜：`1` 小红书热门 · `2` 产品种草 · `3` 电商推广 · `4` 蒲公英合作 · `5` 客资收集 · `6` 电商热门 · `7` 种草直达 · `8` 应用推广。

## 4. 叠加示例

```bash
node "{baseDir}/scripts/pugongying/content-square-cli.js" --type 2 --industry "美妆个护" --placement 1 --note-type 2 --theme "测评类" --limit 10
node "{baseDir}/scripts/pugongying/content-square-cli.js" --type 5 --industry "家居家装" --content-type 1 --time 7 --sort 3 --limit 10
node "{baseDir}/scripts/pugongying/content-square-cli.js" --type 3 --industry "彩妆/香水/美妆工具" --marketing-target 3 --note-type 1 --sort 9 --limit 10
```

`NO_MATCH` 时先去掉 theme/placement，只留 type+industry。

## 5. 输出与错误

- stdout JSON 信封；向用户只摘标题/作者/互动/链接。
- `AUTH_*` / `PLAN_LIMIT` / 余额不足：**禁止同参重试**。
- 退出码 0/1/2/3 与全表 → [errors.md](references/errors.md)。示例信封 → `examples/dry-run.json`、`examples/success.json`。

## 6. 硬性禁止

- 不得把内容广场当成小红书关键词搜索。
- 不得传二级 `#` 行业/类目；不得假装支持高潜或专属排序缺口。
- 不得编造笔记数据；空结果如实说明。
- 不得登录蒲公英或做写操作。

## 7. references

| 时机 | 打开 |
| --- | --- |
| 枚举/白名单/口语示例 | [options.md](references/options.md) |
| 口语路由 | [routing.md](references/routing.md) |
| 运行案例 | [cases.md](references/cases.md) |
| 缺参追问 | [ask.md](references/ask.md) |
| 错误码 | [errors.md](references/errors.md) |
| FAQ | [faq.md](references/faq.md) |
| 信封 | [contract.md](references/contract.md) |
| 安全 | [SECURITY.md](SECURITY.md) |

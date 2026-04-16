# lark-group-sentinel

[![Skill for lark-cli](https://img.shields.io/badge/Skill-lark--cli-blue.svg)](https://github.com/larksuite/cli)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

基于 [lark-cli](https://github.com/larksuite/cli) 的飞书群舆情监控 Skill。通过 WebSocket 实时监听群聊消息，结合 AI 进行情绪分析、关键词检测和话题聚类，在异常时自动推送预警并生成结构化舆情报告。

## 它解决什么问题

企业用飞书群做客户反馈、内部讨论、社区运营，但群消息量大、人工无法逐一跟进。出了负面舆情往往事后才发现，错过最佳处理窗口。

这个 Skill 把飞书 CLI 的事件订阅、消息、文档、多维表格能力串成一条完整的监控管道：

```
群消息 ──→ 实时捕获 ──→ AI 分析 ──→ 异常预警 ──→ 舆情报告
           (event)     (Agent)     (im send)    (doc/base)
```

## 两种监控模式

本 Skill 支持两种监控模式，按需选择：

| 模式 | 实时性 | 身份 | 是否需要机器人入群 |
|------|--------|------|------------------|
| **实时监控** | 毫秒级 | bot | ✅ 必须 |
| **定时批量分析** | 按调度频率 | user | ❌ 不需要，用户在群里即可 |

**实时监控**：通过 WebSocket 长连接接收消息，机器人必须被拉入目标群。适合需要即时响应的场景。

**定时批量分析**：通过 REST API 拉取历史消息，只需用户身份在群里即可。适合定期生成报告、事后复盘等场景。

## 前置条件

1. 安装 lark-cli：`npm install -g @larksuite/cli`
2. 安装本 Skill：`npx skills add <your-github-username>/lark-group-sentinel -g -y`
3. 在[飞书开放平台](https://open.feishu.cn)完成应用配置：
   - 事件与回调 → 订阅方式 → 选择「使用长连接接收事件」（实时监控需要）
   - 添加事件：`im.message.receive_v1`（实时监控需要）
   - 开通权限：`im:message:receive_as_bot`、`im:message`、`im:chat:read`、`im:message:readonly`
4. **实时监控模式**：将机器人拉入目标监控群
5. 完成认证：`lark-cli config init` → `lark-cli auth login --recommend`

## 快速开始

### 实时监控

```bash
# 启动监听，输出 compact 格式的 NDJSON
lark-cli event +subscribe \
  --event-types im.message.receive_v1 \
  --compact --quiet
```

每条消息输出一行 JSON：

```json
{"type":"im.message.receive_v1","message_id":"om_xxx","chat_id":"oc_xxx","chat_type":"group","message_type":"text","content":"这个功能太烂了","sender_id":"ou_xxx","timestamp":"1773491924409"}
```

AI Agent 读取每一行，做情绪分析和关键词匹配，按规则决定是否触发预警。

### 发送预警

```bash
# 检测到负面消息后，推送预警到管理员群
lark-cli im +messages-send \
  --chat-id "oc_<管理员群>" \
  --msg-type post \
  --title "⚠️ 舆情预警" \
  --content "**群**：产品反馈群\n**消息**：这个功能太烂了\n**情绪**：🔴 负面 (-0.85)\n**关键词**：功能、烂"
```

### 生成日报

```bash
# 搜索历史消息
lark-cli im +messages-search \
  --chat-id "oc_<目标群>" \
  --start-time "2026-04-14T00:00:00+08:00" \
  --end-time "2026-04-15T00:00:00+08:00" \
  --page-all --format json

# AI 批量分析后，生成日报文档
lark-cli docs +create \
  --title "📊 群舆情日报 - 产品反馈群 (2026-04-15)" \
  --markdown "<分析结果>"
```

### 数据持久化

```bash
# 每条分析结果写入多维表格
lark-cli api POST /open-apis/bitable/v1/apps/<app_token>/tables/<table_id>/records \
  --data '{"fields":{"消息内容":"...","情绪得分":-0.85,"话题":"产品反馈","是否预警":true}}' \
  --as bot
```

## 完整管道示例

```bash
#!/bin/bash
MONITORED_CHATS="oc_<群1>,oc_<群2>"
ALERT_CHAT="oc_<管理员群>"

lark-cli event +subscribe \
  --event-types im.message.receive_v1 \
  --compact --quiet \
  | while IFS= read -r line; do
      chat_id=$(echo "$line" | jq -r '.chat_id // empty')
      content=$(echo "$line" | jq -r '.content // empty')
      message_id=$(echo "$line" | jq -r '.message_id // empty')
      [[ -z "$content" ]] && continue
      echo "$MONITORED_CHATS" | grep -q "$chat_id" || continue

      # AI 分析情绪、关键词、话题（由 Agent 完成）
      # 满足预警条件时：
      # lark-cli im +messages-send --chat-id "$ALERT_CHAT" --msg-type text --text "⚠️ ..."
    done
```

## Skill 结构

```
lark-group-sentinel/
├── SKILL.md                                      # Skill 定义（AI Agent 入口）
├── README.md                                     # 本文件
├── LICENSE
└── references/
    ├── lark-group-sentinel-pipeline.md           # 实时监控管道详解
    ├── lark-group-sentinel-analysis.md           # 情绪分析 / 关键词 / 话题聚类
    └── lark-group-sentinel-report.md             # 预警推送 / 日报周报 / 数据持久化
```

## 分析能力

### 情绪分析

对每条消息打分 -1.0 ~ 1.0，分五个档位：

| 得分 | 标签 | 含义 |
|------|------|------|
| 0.3 ~ 1.0 | 🟢 积极 | 强正面反馈 |
| 0.0 ~ 0.3 | 🟢 偏正面 | 一般好评 |
| -0.3 ~ 0.0 | 🟡 偏负面 | 轻微不满 |
| -0.7 ~ -0.3 | 🟠 消极 | 明确抱怨 |
| -1.0 ~ -0.7 | 🔴 严重负面 | 强烈不满，需立即处理 |

分析维度：词汇情感 + 语气强度 + 上下文关联。

### 关键词检测

预设关键词分三类，命中后按最高级别预警：

| 类别 | 示例 | 级别 |
|------|------|------|
| 产品问题 | 崩溃、卡顿、闪退、bug | 🟠 高 |
| 服务投诉 | 退款、投诉、差评、维权 | 🔴 紧急 |
| 舆情风险 | 爆料、内幕、曝光、媒体 | 🔴 紧急 |

**以上关键词仅为示例，用户可完全自定义。** 修改方式：

1. **通过 AI Agent 配置**：在对话中告诉 Agent 你的关键词列表，例如：
   > 「帮我监控这些关键词：竞品A、竞品B、服务器宕机、数据丢失」

2. **修改管道脚本**：在 `完整管道示例` 的脚本中定义：
   ```bash
   KEYWORDS="竞品A,竞品B,服务器宕机,数据丢失"
   # 在管道中用 grep 或 jq 匹配
   echo "$content" | grep -qE "$(echo $KEYWORDS | tr ',' '|')" && echo "命中关键词"
   ```

3. **修改 SKILL.md**：直接编辑 `SKILL.md` 中的关键词列表，让 AI Agent 按你的定义执行。

同理，**情绪阈值、话题分类、预警规则**都可以自定义，详见 `references/lark-group-sentinel-analysis.md`。

### 话题聚类

自动将消息归类：产品反馈、技术问题、投诉建议、价格相关、竞品讨论、日常闲聊。

### 预警规则

| 触发条件 | 级别 | 动作 |
|---------|------|------|
| 单条情绪 ≤ -0.7 | 🔴 | 立即推送 |
| 命中舆情风险词 | 🔴 | 立即推送 |
| 10min 内负面 ≥ 5 条 | 🟠 | 批量推送 |
| 1h 负面占比 ≥ 30% | 🟡 | 趋势预警 |

内置去重机制：同一发送者同一话题 30min 内只预警一次。

## 权限

| 操作 | 身份 | scope |
|------|------|-------|
| 事件监听 | bot | `im:message:receive_as_bot` |
| 发送预警 | bot | `im:message` |
| 搜索历史消息 | user | `im:message:readonly` |
| 创建文档 | user/bot | `docx:document:create` |
| 写入多维表格 | bot | `base:record:create` |

## 安全

- 监控前需获得群管理员和成员知情同意
- 仅采集必要字段，不存储敏感个人信息
- 写入操作前用 `--dry-run` 预览
- 舆情结果仅限授权人员查看

## 依赖

- [lark-cli](https://github.com/larksuite/cli) ≥ 1.0.0
- [jq](https://jqlang.github.io/jq/)（管道模式需要）

## License

[MIT](LICENSE)

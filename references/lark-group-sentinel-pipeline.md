# 实时监控管道

> **Prerequisite:** Read [`../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) first.

## 核心命令

```bash
# 启动实时消息监听（Agent 管道标准用法）
lark-cli event +subscribe \
  --event-types im.message.receive_v1 \
  --compact --quiet
```

## 输出字段说明

`--compact` 模式下每条消息输出为单行 JSON：

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | string | 固定为 `im.message.receive_v1` |
| `id` | string | 事件 ID |
| `message_id` | string | 消息 ID（`om_xxx`） |
| `chat_id` | string | 群聊 ID（`oc_xxx`） |
| `chat_type` | string | `group`（群聊）或 `p2p`（单聊） |
| `message_type` | string | 消息类型：`text`, `post`, `image`, `file`, `interactive` 等 |
| `content` | string | 消息文本内容（已解析双编码 JSON） |
| `sender_id` | string | 发送者 open_id（`ou_xxx`） |
| `create_time` | string | 消息创建时间（毫秒时间戳） |
| `timestamp` | string | 同 create_time |

## 消息类型处理

| message_type | 处理方式 |
|-------------|---------|
| `text` | 直接分析 `content` 文本 |
| `post` | 富文本消息，`content` 为 JSON，需提取 `title` 和 `content` 字段 |
| `interactive` | 卡片消息，原始数据返回，需解析卡片 JSON 中的文本 |
| `image` | 无文本内容，可记录但不做情绪分析 |
| `file` / `audio` / `video` | 无文本内容，可记录但不做情绪分析 |
| `sticker` | 表情包，可辅助情绪判断 |

## Agent 管道模式

AI Agent 应使用以下模式处理实时消息流：

```
1. 读取 stdin 的每一行 JSON
2. 解析 chat_id，判断是否在监控列表中
3. 解析 message_type，过滤非文本消息
4. 解析 content，执行情绪分析
5. 根据分析结果决定是否触发预警
6. 将分析结果持久化
```

### 过滤指定群

```bash
# 只监控特定群（通过 --filter 无法按 chat_id 过滤，需在管道中处理）
lark-cli event +subscribe \
  --event-types im.message.receive_v1 \
  --compact --quiet \
  | jq -c 'select(.chat_id == "oc_xxx" or .chat_id == "oc_yyy")'
```

### 记录到文件

```bash
# 同时输出到终端和文件
lark-cli event +subscribe \
  --event-types im.message.receive_v1 \
  --compact --quiet \
  | tee ./sentinel-events-$(date +%Y%m%d).ndjson
```

### 路由到目录

```bash
# 按群 ID 路由到不同目录
lark-cli event +subscribe \
  --event-types im.message.receive_v1 \
  --compact --quiet \
  --output-dir ./events-raw
```

## 注意事项

- WebSocket 连接会自动重连（SDK 内置）
- `Ctrl+C` 优雅关闭并打印事件总数
- 不要使用 `--force`，否则事件会被拆分到多个连接
- 事件必须在飞书开放平台后台配置，CLI 无法动态订阅

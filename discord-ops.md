---
name: discord-ops
description: OpenClaw Discord maintenance and troubleshooting. Use when diagnosing Discord connectivity, proxy issues, WebSocket disconnects, message delivery failures, gateway restarts, or any Discord-related agent communication problems.
---

# OpenClaw Discord 运维手册

## 系统架构

```
用户 Discord 消息
  ↓
Discord WebSocket (wss://gateway.discord.gg)
  ↓ (通过 HTTP 代理)
OpenClaw Gateway (Node 22, port 18789)
  ↓ (路由到 agent channel binding)
Agent Session (LLM)
  ↓ (回复通过 Discord REST API)
用户看到回复
```

### 关键文件

| 文件 | 用途 |
|------|------|
| `~/.openclaw/openclaw.json` | 主配置（Discord token/proxy/guilds/bindings） |
| `~/Library/LaunchAgents/ai.openclaw.gateway.plist` | Gateway launchd 服务 |
| `~/Library/LaunchAgents/ai.openclaw.discord-watchdog.plist` | WebSocket 看门狗（每10分钟） |
| `~/.openclaw/discord-watchdog.sh` | 看门狗脚本（检测 WS 断连+自动重启） |
| `~/.openclaw/proxy-preload.cjs` | 全局 fetch 代理（备用方案） |
| `/tmp/openclaw/openclaw-YYYY-MM-DD.log` | 结构化日志（JSONL） |
| `~/.openclaw/logs/gateway.log` | Gateway stdout |
| `~/.openclaw/logs/gateway.err.log` | Gateway stderr |
| `~/.openclaw/logs/discord-watchdog.log` | 看门狗日志 |

### Discord 配置速查

检查 `~/.openclaw/openclaw.json` 中的以下字段：

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "<YOUR_BOT_TOKEN>",
      "proxy": "http://127.0.0.1:10808",
      "groupPolicy": "allowlist",
      "guilds": {
        "<GUILD_ID>": { "requireMention": false }
      }
    }
  }
}
```

Agent channel 绑定位于 `agents.bindings[]`，格式：
```json
{ "agentId": "<agent-id>", "match": { "channel": "discord", "peer": { "kind": "channel", "id": "<CHANNEL_ID>" } } }
```

---

## 诊断流程

遇到 Discord 问题时，按以下顺序排查：

### Step 1: 确认 Gateway 运行状态

```bash
openclaw status --deep 2>&1 | grep -E "Gateway|Discord|Memory|Channel"
```

期望输出：
- Gateway: `running`
- Discord: `ON` / `OK`
- Memory: `enabled` 或 `disabled`（不应报错）

### Step 2: 检查错误日志

```bash
# 最近 stderr 错误
tail -20 ~/.openclaw/logs/gateway.err.log

# 结构化日志中的错误
grep -i "error\|failed\|close\|disconnect" /tmp/openclaw/openclaw-$(date -u +%Y-%m-%d).log | tail -20
```

### Step 3: 检查 WebSocket 连接

```bash
# 确认 Discord 登录
grep "logged in to discord" ~/.openclaw/logs/gateway.log | tail -3

# 检查 WebSocket 断连
grep "WebSocket connection closed" ~/.openclaw/logs/gateway.log | tail -5

# 检查网络连接（假设代理端口为 10808）
lsof -p $(pgrep -f "openclaw.*gateway") -i TCP 2>/dev/null | grep -E "ESTABLISHED.*10808"
```

### Step 4: 检查消息接收

```bash
# 看消息是否被接收（skip 表示被过滤）
grep -i "skip\|message\|dispatch\|incoming" /tmp/openclaw/openclaw-$(date -u +%Y-%m-%d).log | tail -10

# 看 agent 是否被触发
grep "lane enqueue\|lane dequeue\|embedded run" /tmp/openclaw/openclaw-$(date -u +%Y-%m-%d).log | tail -10
```

### Step 5: 测试 Discord API

```bash
# REST API 连通性测试（替换 TOKEN 和 CHANNEL_ID）
BOT_TOKEN="<YOUR_BOT_TOKEN>"
CHANNEL_ID="<TEST_CHANNEL_ID>"
PROXY="http://127.0.0.1:10808"

curl -s -X POST "https://discord.com/api/v10/channels/$CHANNEL_ID/messages" \
  -H "Authorization: Bot $BOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content":"[诊断] Discord REST API 连通性测试"}' \
  --proxy "$PROXY" | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'OK: id={d.get(\"id\")}')"

# Bot guild 检查
curl -s "https://discord.com/api/v10/users/@me/guilds" \
  -H "Authorization: Bot $BOT_TOKEN" \
  --proxy "$PROXY" | python3 -c "import sys,json; [print(f'{g[\"name\"]} ({g[\"id\"]})') for g in json.loads(sys.stdin.read())]"
```

---

## 已知陷阱与修复方案

### 陷阱 1: NODE_OPTIONS=--use-env-proxy 破坏 WebSocket

**症状**: Discord WebSocket 反复断连（code 1005/1006），gateway.log 显示 `WebSocket connection closed`，消息收不到

**原因**: Node 22 的 `--use-env-proxy` 是实验性功能（`EnvHttpProxyAgent`），会干扰 WebSocket 长连接。Discord 的 `ws` 库不兼容这个全局代理拦截

**修复**: 从 plist 移除 `NODE_OPTIONS=--use-env-proxy`。Discord 用自己的 proxy 配置（`channels.discord.proxy` in openclaw.json）

**绝对不要做**:
- 不要在 gateway plist 中设置 `NODE_OPTIONS=--use-env-proxy`
- 不要设置 `all_proxy=socks5://...`（Python httpx 和 Node undici 都不兼容 SOCKS5 直连）

### 陷阱 2: openclaw gateway install 覆盖 plist

**症状**: 手动添加的环境变量消失，gateway 行为异常

**原因**: `openclaw gateway install` 重新生成 plist 文件，覆盖所有手动修改。还有 bug (#13340) 会把 API key 写成 `__OPENCLAW_REDACTED__`

**修复**: 永远不要运行 `openclaw gateway install`。用 launchctl 手动管理：
```bash
# 重启
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist
sleep 3
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

### 陷阱 3: requireMention 导致消息被忽略

**症状**: Gateway 日志显示 `discord: skipping guild message` + `reason: no-mention`

**原因**: `guilds.*.requireMention: true`，用户消息没有 @bot 就被跳过

**修复**: 确保 openclaw.json 中每个 guild 的 `requireMention: false`：
```json
"guilds": {
  "GUILD_ID": { "requireMention": false }
}
```

### 陷阱 4: guilds 用通配符 "*" 导致问题

**症状**: groupPolicy=allowlist 但 guilds 配 `"*"`，消息可能被过滤或路由异常

**修复**: 显式列出所有 guild ID，不要用通配符

### 陷阱 5: memorySearch (OpenAI embeddings) 阻塞消息处理

**症状**: `DiscordMessageListener timed out after 30000ms`，`memory sync failed: TypeError: fetch failed`

**原因**: memorySearch 用 OpenAI API 做 embedding，通过 Node native fetch 走代理失败。fetch 失败导致 10-15 秒超时，级联导致 30 秒消息监听器超时

**修复**: 禁用 memorySearch：
```json
"memorySearch": {
  "enabled": false,
  "provider": "openai",
  "fallback": "none"
}
```
注意 `provider: "none"` 不是合法值（会导致配置校验失败），必须用 `enabled: false`

### 陷阱 6: OAuth token 过期（如 openai-codex）

**症状**: `[openai-codex] Token refresh failed: 401`，`refresh_token_reused`

**原因**: OAuth refresh token 已被使用过，需要重新认证

**影响**: 使用 OAuth 认证模型的 agent 第一次调用失败，然后回退到 fallback 模型。回退多花 ~1 秒

**修复**: 重新运行 `openclaw auth <provider>` 或将 agent 主模型改为非 OAuth 模型

### 陷阱 7: Agent 回复 NO_REPLY

**症状**: 消息收到了，agent 也运行了，但 Discord 里没有回复

**原因**: Agent 的 system prompt 含 "When you have nothing to say, respond with ONLY: NO_REPLY"。对于纯确认性消息（如"收到"、"好的"），agent 判定不需要回复

**判断**: 检查 agent session 文件：
```bash
# 找最新的 session 文件
ls -lt ~/.openclaw/agents/AGENT_ID/sessions/*.jsonl | head -1
# 查看最后的 assistant 回复
tail -5 SESSION_FILE | python3 -c "import sys,json; [print(json.loads(l).get('message',{}).get('content','')[:200] if isinstance(json.loads(l).get('message',{}).get('content',''),str) else 'complex') for l in sys.stdin if 'assistant' in l]"
```

### 陷阱 8: Discord CDN 附件下载失败 (SSRF Guard)

**症状**: Agent 看不到用户发送的图片/文件附件

**原因**: Discord CDN (cdn.discordapp.com) 通过 VPN/代理解析到私有 IP 段，被 SSRF guard 拦截。附件元数据被静默丢弃

**临时方案**: 无完美解决方案。`proxy-preload.cjs` 可以部分修复但会引入 WebSocket 问题。等待 OpenClaw 上游修复 (#28816)

### 陷阱 9: Discord REST API 不走 proxy

**症状**: REST API 调用超时或 `fetch failed`，但 WebSocket 正常

**原因**: OpenClaw 底层用 @buape/carbon 库发送 REST API 请求，carbon 的 RequestClient 使用 globalThis.fetch 但不传递 proxy 配置。只有 WebSocket gateway 连接用了 `channels.discord.proxy`

**现状**: plist 设置了 HTTP_PROXY/HTTPS_PROXY 环境变量（大小写都有），但未设 `--use-env-proxy`，所以 Node native fetch 不读代理。REST API 能工作可能依赖透明代理或 DNS 层面解析

**如果 REST 失败**: 考虑用 `proxy-preload.cjs`（`NODE_OPTIONS=--require=$HOME/.openclaw/proxy-preload.cjs`），但注意这会影响 WebSocket 稳定性。需要权衡

---

## 重启操作

### 标准重启

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist
sleep 3
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

### 验证重启成功

```bash
# 等待 8 秒让 Discord 登录
sleep 8

# 1. 检查进程
pgrep -f "openclaw.*gateway"

# 2. 检查 Discord 登录
tail -5 ~/.openclaw/logs/gateway.log | grep "logged in"

# 3. 检查无错误
cat ~/.openclaw/logs/gateway.err.log | grep -v "sensitive key" | tail -5

# 4. 深度状态
openclaw status --deep 2>&1 | grep -E "Discord|Gateway"
```

### 紧急重启（连接完全断开）

```bash
# 清空错误日志以便追踪新问题
: > ~/.openclaw/logs/gateway.err.log

# 强制重启
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist 2>/dev/null
sleep 5
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist

# 等待并验证
sleep 10
openclaw status --deep 2>&1 | grep -E "Discord|Gateway|Health"
```

---

## 配置变更检查清单

修改 `openclaw.json` 中 Discord 相关配置后：

1. **语法校验**: `openclaw doctor 2>&1 | head -10`（不要加 `--fix` 除非确认要自动修复）
2. **热重载**: 部分配置支持热重载（如 `requireMention`），看日志确认：`config hot reload applied`
3. **如果热重载不生效**: 标准重启
4. **验证**: 发一条 Discord 消息测试回复

---

## Gateway plist 环境变量规范

plist 中应有的环境变量（不要多也不要少）：

```
# 代理（给 Node.js 库读取，如 axios、got、https-proxy-agent）
HTTP_PROXY=http://127.0.0.1:10808
HTTPS_PROXY=http://127.0.0.1:10808
http_proxy=http://127.0.0.1:10808
https_proxy=http://127.0.0.1:10808
NO_PROXY=localhost,127.0.0.1,::1,0.0.0.0
no_proxy=localhost,127.0.0.1,::1,0.0.0.0

# 不要设置的：
# NODE_OPTIONS=--use-env-proxy  ← 破坏 WebSocket
# all_proxy=socks5://...        ← 破坏 httpx 和 undici
# OPENCLAW_LOG_VERBOSE=1        ← 仅调试时临时添加

# API Keys（按需，替换为实际值）
OPENAI_API_KEY=sk-proj-...
BOCHA_API_KEY=...
BRAVE_API_KEY=...
FIRECRAWL_API_KEY=...
GOOGLE_API_KEY=...
TAVILY_API_KEY=...

# OpenClaw 服务
HOME=/Users/<username>
OPENCLAW_GATEWAY_PORT=18789
OPENCLAW_GATEWAY_TOKEN=<your-token>
```

---

## 监控与自动化

### 看门狗服务

`ai.openclaw.discord-watchdog` 每 10 分钟运行一次：
- 检查 gateway 是否在运行
- 读取日志判断 WebSocket 是否在 login 后断连
- 如果 login 超过 1 小时且有后续断连 → 自动重启

日志：`~/.openclaw/logs/discord-watchdog.log`

### 手动触发看门狗

```bash
bash ~/.openclaw/discord-watchdog.sh
cat ~/.openclaw/logs/discord-watchdog.log | tail -5
```

---

## 常见场景速查

| 场景 | 诊断命令 | 可能原因 |
|------|---------|---------|
| 消息完全收不到 | `grep "logged in" gateway.log \| tail -1` | WebSocket 未连接或已断连 |
| 消息收到但不回复 | 查 session JSONL 最后回复 | NO_REPLY / 模型调用失败 |
| 回复延迟很久 | `grep "memory sync failed" err.log` | memorySearch 阻塞 |
| 间歇性断连 | `grep "WebSocket.*closed" gateway.log` | 代理不稳/NODE_OPTIONS 问题 |
| 配置改了不生效 | `openclaw doctor 2>&1 \| head -5` | 配置语法错误 / 需要重启 |
| 附件看不到 | 检查 SSRF guard 日志 | CDN 域名被 SSRF 拦截 |
| cron 任务不发消息 | `grep "guildId required" log` | delivery 配置缺少 channel |

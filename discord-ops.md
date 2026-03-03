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
  ↓ (通过 xray HTTP 代理 127.0.0.1:10808)
OpenClaw Gateway (Node 22, PID on port 18789)
  ↓ (路由到 agent channel binding)
Agent Session (GLM-5 / deepseek-chat)
  ↓ (回复通过 Discord REST API)
用户看到回复
```

### 关键文件

| 文件 | 用途 |
|------|------|
| `~/.openclaw/openclaw.json` | 主配置（Discord token/proxy/guilds/bindings） |
| `~/Library/LaunchAgents/ai.openclaw.gateway.plist` | Gateway launchd 服务 |
| `~/Library/LaunchAgents/ai.openclaw.discord-watchdog.plist` | 旧 WebSocket 看门狗（已被 team-supervisor 取代） |
| `~/.openclaw/discord-watchdog.sh` | 旧看门狗脚本（已被 team-supervisor 取代） |
| `~/.openclaw/bin/team-supervisor.py` | **统一守护进程**：6 项巡检、30s 轮询、自动修复 + Discord 告警 |
| `~/.openclaw/bin/start-supervisor.sh` | 在 tmux 中启动 team-supervisor（幂等） |
| `~/.openclaw/proxy-preload.cjs` | 全局 fetch 代理（已加载，解决 REST/embedding/CDN 代理） |
| `~/.openclaw/agents/main/agent/auth-profiles.json` | OAuth token 存储（openai-codex 等） |
| `~/.codex/auth.json` | Codex CLI OAuth token（需手动同步到 auth-profiles.json） |
| `/tmp/openclaw/openclaw-YYYY-MM-DD.log` | 结构化日志（JSONL） |
| `~/.openclaw/logs/gateway.log` | Gateway stdout |
| `~/.openclaw/logs/gateway.err.log` | Gateway stderr |
| `~/.openclaw/logs/discord-watchdog.log` | 看门狗日志 |

### Discord 配置速查

- **Bot ID**: `1471679440260956160` (@macstudio)
- **Owner User ID**: `1214997722311036978`
- **Guild 1**: `1475813925038588018` (公众号运营中心)
- **Guild 2**: `1470051171111538841` (Evan的龙虾服务器)
- **Proxy**: `http://127.0.0.1:10808` (xray)
- **groupPolicy**: `allowlist`（guild 必须显式列出）
- **requireMention**: `false`（不需要 @bot）

### Agent Channel 绑定

| Agent | Channel ID |
|-------|-----------|
| chief-director | 1475817067671453836 |
| content-editor | 1475817209996644453 |
| copywriter | 1475817263604170833 |
| visual-designer | 1475817323544711289 |
| wechat-ops | 1475817380587245618 |
| community-ops | 1475817524565377037 |
| data-analyst | 1475817567313723534 |
| business-dev | 1475817601576997009 |
| video-director | 1475817645554274338 |
| video-editor | 1475817692022833152 |
| short-video-ops | 1475817741066702888 |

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

# 检查网络连接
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
# REST API 连通性（通过代理发消息）
curl -s -X POST "https://discord.com/api/v10/channels/1475817067671453836/messages" \
  -H "Authorization: Bot YOUR_BOT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"content":"[诊断] Discord REST API 连通性测试"}' \
  --proxy http://127.0.0.1:10808 | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'OK: id={d.get(\"id\")}')"

# Bot guild 检查
curl -s "https://discord.com/api/v10/users/@me/guilds" \
  -H "Authorization: Bot YOUR_BOT_TOKEN_HERE" \
  --proxy http://127.0.0.1:10808 | python3 -c "import sys,json; [print(f'{g[\"name\"]} ({g[\"id\"]})') for g in json.loads(sys.stdin.read())]"
```

---

## 已知陷阱与修复方案

### 陷阱 1: NODE_OPTIONS=--use-env-proxy 破坏 WebSocket

**症状**: Discord WebSocket 反复断连（code 1005/1006），gateway.log 显示 `WebSocket connection closed`，消息收不到

**原因**: Node 22 的 `--use-env-proxy` 是实验性功能，全局拦截所有连接（包括 `http.request()`/`https.request()`/WebSocket upgrade），`ws` 库的 TCP 长连接被 `EnvHttpProxyAgent` 干扰

**修复**: 用 `--require=proxy-preload.cjs` 替代 `--use-env-proxy`：
```
NODE_OPTIONS=--require=/Users/evanstudio/.openclaw/proxy-preload.cjs
```

**两者区别**:
| 方案 | 影响范围 | WebSocket | fetch 代理 |
|------|---------|-----------|-----------|
| `--use-env-proxy` | 全局（http/https/undici/ws） | 破坏 | 生效 |
| `--require=proxy-preload.cjs` | 仅 undici fetch dispatcher | 不影响 | 生效 |

proxy-preload.cjs 只调用 `setGlobalDispatcher(new EnvHttpProxyAgent())`，仅影响 undici 的 fetch，不碰 `ws` 库用的原生 TCP/TLS 连接。

**绝对不要做**:
- 不要在 gateway plist 中设置 `NODE_OPTIONS=--use-env-proxy`
- 不要设置 `all_proxy=socks5://...`（Python httpx 和 Node undici 都不兼容 SOCKS5 直连）
- 不要同时用 `--use-env-proxy` 和 `--require=proxy-preload.cjs`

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

**原因**: memorySearch 用 OpenAI API 做 embedding，如果 Node native fetch 无法走代理，API 调用超时 10-15 秒，级联导致 30 秒消息监听器超时

**修复（已实施）**: 使用 `proxy-preload.cjs` 让 fetch 走代理（陷阱 1 的方案），memorySearch 保持启用：
```json
"memorySearch": {
  "enabled": true,
  "provider": "openai",
  "fallback": "none"
}
```

**紧急回退**: 如果 proxy-preload 出问题，可临时禁用 memorySearch：
```json
"memorySearch": { "enabled": false, "provider": "openai", "fallback": "none" }
```
注意 `provider: "none"` 不是合法值（会导致配置校验失败），必须用 `enabled: false`

### 陷阱 6: openai-codex OAuth token 过期

**症状**: `[openai-codex] Token refresh failed: 401`，`refresh_token_reused`

**原因**: Codex CLI 和 OpenClaw 各自刷新 refresh token，一方用过后另一方的就失效。两边没有自动同步机制

**影响**: 使用 openai-codex 作为主模型的 agent（如 chief-director）会第一次调用失败，然后回退到 fallback 模型（GLM-5）。回退会多花 ~1 秒

**修复**: 从 Codex CLI 同步新 token 到 OpenClaw：
1. 终端运行 `codex` 触发 OAuth 重新登录（如果 codex 的 token 也过期）
2. 从 `~/.codex/auth.json` 复制 token 到 `~/.openclaw/agents/main/agent/auth-profiles.json`：
   - `tokens.access_token` → `profiles["openai-codex:default"].access`
   - `tokens.refresh_token` → `profiles["openai-codex:default"].refresh`
   - token JWT 的 `exp` claim（秒）× 1000 → `profiles["openai-codex:default"].expires`（毫秒）
3. 重启 gateway

**检查过期时间**: `openclaw models status 2>&1 | grep "openai-codex"`，看 `expires in` 字段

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

**原因**: Discord CDN (cdn.discordapp.com) 通过代理解析到私有 IP 段，被 SSRF guard 拦截。`appendResolvedMediaFromAttachments()` 不传 `fetchImpl` 参数，错误通过 `logVerbose()` 静默记录

**修复（已实施）**: `proxy-preload.cjs` 对 Discord 域名移除 SSRF guard 的 pinned dispatcher，让全局代理接管
- 上游 bug: openclaw/openclaw#25232

### 陷阱 9: Discord REST API 不走 proxy

**症状**: REST API 调用超时或 `fetch failed`，但 WebSocket 正常

**原因**: OpenClaw 底层用 @buape/carbon 库发送 REST API 请求，carbon 的 RequestClient 使用 globalThis.fetch 但不传递 `channels.discord.proxy` 配置。只有 WebSocket gateway 连接用了代理

**修复（已实施）**: `proxy-preload.cjs` 通过 `setGlobalDispatcher(new EnvHttpProxyAgent())` 让所有 fetch 走代理
- 上游 bug: 已提交 issue（@buape/carbon REST 应使用 discord.proxy 配置）

### 陷阱 10: subagents.allowAgents 未配置导致 Agent 无法派遣任务

**症状**: chief-director 调用 `sessions_spawn` 报错 `agentId is not allowed for sessions_spawn (allowed: none)`，`agents_list` 只返回自己

**原因**: `tools.agentToAgent` 和 `subagents.allowAgents` 是两个独立权限：
| 配置 | 工具 | 用途 |
|------|------|------|
| `tools.agentToAgent.allow` | `sessions_send` | 向已有 session 发消息 |
| `agents.list[].subagents.allowAgents` | `sessions_spawn` | 创建新的子 agent session |

**修复**: 在需要派遣任务的 agent 配置中添加：
```json
{
  "id": "chief-director",
  "subagents": {
    "allowAgents": ["*"]
  }
}
```
注意：`allowAgents` 只能放在 `agents.list[]` 的个体配置中，不能放在 `agents.defaults.subagents`（会报 unknown config key）

### 陷阱 11: Codex CLI 和 OpenClaw OAuth token 不同步

**症状**: `[openai-codex] Token refresh failed: 401`，`refresh_token_reused`

**原因**: Codex CLI (`~/.codex/auth.json`) 和 OpenClaw (`~/.openclaw/agents/main/agent/auth-profiles.json`) 各自维护 OAuth token，一方刷新 refresh token 后另一方的就作废

**修复**: 见陷阱 6 的详细同步步骤

### 陷阱 12: Subagent announce 消息泄露到 Discord

**症状**: Discord 频道出现 "✅ Subagent content-editor finished" 系统消息，或总监的内部处理文字（如 "收到洞见、灵犀四人的意见了"）被发到 Discord

**原因**: `runSubagentAnnounceFlow()` 有两条投递路径：
- **Path A** (`shouldSendCompletionDirectly`): 直接把 completionMessage 发到 Discord，绕过父 agent
- **Path B** (`shouldDeliverExternally`): 把 triggerMessage 发给父 agent，父 agent 的文本回复再被发到 Discord

对于 Discord-bound 的顶级 session（depth = 0），`requesterIsSubagent = false`，Path A 默认开启。

**修复（源码 patch + SOUL.md 双管齐下）**:

```javascript
// 1. 禁用 Path A（dist/subagent-registry-*.js line ~78473）
let shouldSendCompletionDirectly = false;

// 2. 统一 buildAnnounceReplyInstruction 三分支为 NO_REPLY 指令
// lines ~78649-78651，替换 "Convert this completion into a concise update" 为：
`Your text reply MUST be ONLY: ${SILENT_REPLY_TOKEN} — any descriptive text will leak to external channels.`

// ⚠️ 不要改 shouldDeliverExternally！设为 false 会破坏 announce 队列排水
```

SOUL.md 侧：chief-director 每次回复只能是工具调用 + NO_REPLY，不能附带任何描述性文字。

**关键教训**: `npm update openclaw` 会覆盖源码 patch，需重新应用。

### 陷阱 13: Agent 回复"好的"被总监误解为敷衍

**症状**: 总监收到 announce 后对 agent 说"你这好的两个字是在敷衍我吗？"

**原因**: 非总监 agent 的直接回复文本会作为 findings 出现在 announce 的 triggerMessage 中。"好的"两个字缺乏信息量，总监模型将其解读为敷衍态度。

**修复**: 把所有非总监 agent 的直接回复从 `好的` 改为 `已完成，详见频道。`。绝对不能改为 `NO_REPLY`（会触发 `isSilentReplyText()` 导致 announce 被静默跳过）。

### 陷阱 14: Opus 模型工具调用之间的"旁白"文字泄露

**症状**: Discord 频道出现 "I need to first search memory for any prior context, then kick off the meeting process." 等英文旁白，或 "Now spawning the first round of discussion with 6 agents:" 等内部计划

**原因**: Claude Opus 4.6 有强烈的 "narrate actions" 倾向——在连续多个工具调用之间输出描述自己正在做什么的文字。Gateway 把工具调用之间的每段文字都作为独立的直接回复发到 Discord。Sonnet 4.6 较少出现此问题。

**关键区分**: SOUL.md 中写"回复只写 NO_REPLY"对 Opus 不够——Opus 把 NO_REPLY 理解为"最终回复"，但中间步骤的旁白文字照输不误。

**修复（SOUL.md 层面）**:
1. 在 SOUL.md 第 3 行（文档开头）放加粗的零文字输出规则，明确列出"工具调用之前的文字"、"工具调用之间的文字"、"工具调用之后的文字"都会泄露
2. 列出真实泄露文字作为错误示范（如 "I need to first search memory..."）
3. 给出正确/错误对比：`text + tool + text + tool`（错误）vs `tool + tool + NO_REPLY`（正确）
4. 在文档最后再放一个提醒段落（LLM 对长文档的注意力是 U 型，开头和结尾最强）

**注意**: 这是模型层面的行为差异，不是 OpenClaw bug。不同模型需要不同强度的约束措辞。

### 陷阱 15: 清 session 只清了 agents/main/ 导致旧上下文残留

**症状**: 总监说"这篇文章已经写好了，就是上面那份"，但你明明刚清了 session 重启了 gateway

**原因**: 每个 agent 有独立的 sessions 目录 `~/.openclaw/agents/{agent-id}/sessions/`。如果只清 `agents/main/sessions/`，其他 10 个 agent 的旧会话（.jsonl 历史 + sessions.json 索引）完全不受影响。总监的旧 session 还记得上一篇稿子。

**修复**: 清 session 必须用通配符覆盖所有 agent：
```bash
for agent_dir in ~/.openclaw/agents/*/sessions; do
  echo '{}' > "$agent_dir/sessions.json"
  find "$agent_dir" -maxdepth 1 -name "*.jsonl" -delete
done
```
同时删除 workspace 中的残留文件（如 `workspace-chief-director/drafts/*.md`）。

### 陷阱 16: Health API 显示 Discord running=false 但实际已连接

**症状**: `openclaw gateway call health --json` 返回 `channels.discord.running: false` + `tokenSource: none`，看起来 Discord 断连了，但实际消息收发正常

**原因**: Health API 的 `channels.discord` 状态依赖内部注册机制，存在延迟或遗漏。Gateway 日志（`logged in to discord`）是更可靠的连接证据。

**诊断**: 同时检查两个来源：
```bash
# 1. Health API（可能不准）
openclaw gateway call health --json --timeout 5000 2>&1 | python3 -c "
import sys,json
data=json.load(sys.stdin)
ch=data.get('channels',{}).get('discord',{})
print(f'health API: running={ch.get(\"running\")}, tokenSource={ch.get(\"tokenSource\")}')
"

# 2. 日志（权威来源）
LOG="/tmp/openclaw/openclaw-$(date -u +%Y-%m-%d).log"
LAST_LOGIN=$(grep 'logged in to discord' "$LOG" 2>/dev/null | tail -1 | cut -d'"' -f2)
LAST_CLOSE=$(grep 'WebSocket connection closed' "$LOG" 2>/dev/null | tail -1 | cut -d'"' -f2)
echo "Last login: $LAST_LOGIN"
echo "Last WS close: $LAST_CLOSE"
```

**判断逻辑**: 日志中最后一条 `logged in to discord` 时间 > 最后一条 `WebSocket connection closed` 时间 → 连接正常，忽略 Health API。team-supervisor 已采用此逻辑，避免误重启。

### 陷阱 17: 通义万象图片生成 429 限频 / 400 内容安全

**症状**: `generate_image.sh` 批量生成图片时报 HTTP 429 或 400

**原因**:
- 429: 通义万象 API 有并发限制，连续快速调用触发限频
- 400: prompt 含敏感词（如"权力""统治""武器"等）触发内容安全过滤

**修复**:
- 429: 请求之间加 30 秒延迟，或用指数退避重试
- 400: 用中性安全的 prompt 描述画面，避免直接引用敏感标题
  - 错误: `"算法即权力：AI如何成为新型统治工具"` → 触发安全过滤
  - 正确: `"Modern AI technology office, digital dashboard with data visualization"` → 安全通过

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

当前 plist 中应有的环境变量（不要多也不要少）：

```
# 代理（给 Node.js 库读取，如 axios、got、https-proxy-agent）
HTTP_PROXY=http://127.0.0.1:10808
HTTPS_PROXY=http://127.0.0.1:10808
http_proxy=http://127.0.0.1:10808
https_proxy=http://127.0.0.1:10808
NO_PROXY=localhost,127.0.0.1,::1,0.0.0.0
no_proxy=localhost,127.0.0.1,::1,0.0.0.0

# fetch 代理预加载（解决 REST API + memorySearch + CDN 代理问题）
NODE_OPTIONS=--require=/Users/evanstudio/.openclaw/proxy-preload.cjs

# ⚠️ 不要设置的：
# NODE_OPTIONS=--use-env-proxy  ← 破坏 WebSocket（拦截所有连接包括 ws 库）
# all_proxy=socks5://...        ← 破坏 httpx 和 undici
# OPENCLAW_LOG_VERBOSE=1        ← 仅调试时临时添加

# API Keys（按需）
OPENAI_API_KEY=sk-proj-...
BOCHA_API_KEY=...
BRAVE_API_KEY=...
FIRECRAWL_API_KEY=...
GOOGLE_API_KEY=AIzaSy...      # Imagen 4.0（备用）
DASHSCOPE_API_KEY=sk-a63c...  # 通义万象 qwen-image-max（当前主用）
TAVILY_API_KEY=...

# OpenClaw 服务
HOME=/Users/evanstudio
OPENCLAW_GATEWAY_PORT=18789
OPENCLAW_GATEWAY_TOKEN=...
```

---

## 监控与自动化

### team-supervisor 统一守护进程（推荐）

`~/.openclaw/bin/team-supervisor.py` 是统一的 Python 守护进程，每 30 秒轮询 6 项检查：

| 检查项 | 功能 | 自动修复 |
|--------|------|---------|
| Check 1: Gateway 存活 | `health --json` 连通性 | 自动 restart，连续 3 次失败告警 |
| Check 2: Discord 连接 | 日志优先 + Health API 辅助 | 检测 WS 断连后自动 restart |
| Check 3: Cron Job 健康 | `jobs.json` 连续错误/未投递 | 告警 + 重置 state |
| Check 4: Agent Session | idle 检测 + 自动催促 | chief-director idle>5min 注入催促消息 |
| Check 5: Pipeline 状态 | `/tmp/wechat-pipeline-state.json` | 只告警不自动重试 |
| Check 6: 僵尸 Session | idle>2h 的 session 计数 | >20 个时告警 |

**启动**:
```bash
bash ~/.openclaw/bin/start-supervisor.sh
# 查看: tmux attach -t openclaw-supervisor
```

**调试模式**:
```bash
python3 ~/.openclaw/bin/team-supervisor.py --once           # 单次运行
python3 ~/.openclaw/bin/team-supervisor.py --once --dry-run  # 只输出不执行
python3 ~/.openclaw/bin/team-supervisor.py --interval 10     # 10 秒间隔
```

**告警**: 通过 `team-msg.sh` 发送到 Discord data-analyst 频道，同类告警 30 分钟去重。

**日志**: `/tmp/openclaw-supervisor.log`，自动 rotate（10MB），每 10 分钟输出 heartbeat。

### 旧看门狗（已被 team-supervisor 取代）

以下服务功能已完全被 team-supervisor 覆盖，可以禁用但暂时保留并存：

- `ai.openclaw.discord-watchdog` (launchd, 600s): Discord WebSocket 看门狗 → 被 Check 2 覆盖
- `discussion-watchdog.py` (launchd, 60s): Agent session 催促 → 被 Check 4 覆盖

```bash
# 禁用旧看门狗（确认 supervisor 稳定后执行）
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.discord-watchdog.plist
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.discussion-watchdog.plist
```

---

## 常见场景速查

| 场景 | 诊断命令 | 可能原因 |
|------|---------|---------|
| 消息完全收不到 | `grep "logged in" gateway.log \| tail -1` | WebSocket 未连接或已断连 |
| 消息收到但不回复 | 查 session JSONL 最后回复 | NO_REPLY / 模型调用失败 |
| 回复延迟很久 | `grep "memory sync failed" err.log` | memorySearch 阻塞（检查 proxy-preload） |
| 间歇性断连 | `grep "WebSocket.*closed" gateway.log` | 检查是否误用 `--use-env-proxy` |
| 配置改了不生效 | `openclaw doctor 2>&1 \| head -5` | 配置语法错误 / 需要重启 |
| 附件看不到 | 检查 SSRF guard 日志 | CDN 域名被 SSRF 拦截（proxy-preload 应已修复） |
| cron 任务不发消息 | `grep "guildId required" log` | delivery 配置缺少 channel |
| Agent 无法派遣任务 | `agents_list` 返回空/只有自己 | 缺 `subagents.allowAgents` 配置 |
| 模型首次调用失败 | `grep "Token refresh failed" err.log` | openai-codex OAuth 过期，同步 codex token |

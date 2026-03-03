# discord-ops

Claude Code skill for maintaining and troubleshooting OpenClaw Discord integration — proxy pitfalls, WebSocket stability, message delivery debugging.

## What it does

When you encounter Discord connectivity issues with OpenClaw agents, invoke `/discord-ops` in Claude Code. The skill provides:

- **5-step diagnostic flow**: Gateway status -> error logs -> WebSocket connection -> message reception -> REST API test
- **17 documented pitfalls** from real-world production incidents (proxy, WebSocket, config, Health API, image gen traps)
- **Ready-to-run commands** for testing Discord REST API, checking bot guild membership, inspecting agent session logs
- **Restart procedures** (standard & emergency) with verification steps
- **team-supervisor integration**: Unified 24/7 daemon (6 checks, 30s polling, auto-repair + Discord alerts)
- **Configuration reference** for plist environment variables, `openclaw.json` Discord section, agent-channel bindings

## Pitfalls covered

| # | Pitfall | Impact |
|---|---------|--------|
| 1 | `NODE_OPTIONS=--use-env-proxy` breaks WebSocket | Discord gateway disconnects (code 1005/1006), messages not received |
| 2 | `openclaw gateway install` overwrites plist | Custom env vars lost, API keys redacted |
| 3 | `requireMention: true` silently drops messages | Bot ignores all messages without @mention |
| 4 | Wildcard `"*"` in guilds config | Message routing anomalies with allowlist policy |
| 5 | memorySearch (OpenAI embeddings) blocks listeners | 30s timeout on message processing |
| 6 | openai-codex OAuth token expiry | First model call fails, falls back to secondary model |
| 7 | Agent responds with NO_REPLY | Looks like no response but is intentional behavior |
| 8 | SSRF guard blocks Discord CDN | File/image attachments silently dropped |
| 9 | Discord REST API bypasses proxy config | REST calls fail while WebSocket works fine |
| 10 | `subagents.allowAgents` not configured | Agent dispatch blocked, `sessions_spawn` denied |
| 11 | Codex CLI and OpenClaw OAuth token desync | Model fallback on first call due to refresh token conflict |
| 12 | Subagent announce messages leak to Discord | System "✅ finished" messages appear in channels |
| 13 | Agent reply "好的" misinterpreted by director | Director thinks agent is being dismissive |
| 14 | Opus model narrates between tool calls | Planning text leaks to Discord as messages |
| 15 | Session cleanup only clears agents/main/ | Other 10 agents retain old conversation context |
| 16 | Health API shows Discord running=false incorrectly | False-positive gateway restarts; use log-based detection |
| 17 | Tongyi Wanxiang 429/400 on image generation | Rate limiting and content safety filter on batch calls |

## Install

Copy the skill file to your Claude Code commands directory:

```bash
# Option 1: Clone and copy
git clone https://github.com/evan966890/discord-ops-skill.git
cp discord-ops-skill/discord-ops.md ~/.claude/commands/

# Option 2: Direct download
curl -sL https://raw.githubusercontent.com/evan966890/discord-ops-skill/main/discord-ops.md \
  -o ~/.claude/commands/discord-ops.md
```

## Usage

In Claude Code, type `/discord-ops` or describe a Discord-related problem. The skill activates automatically when Claude detects Discord connectivity, proxy, or message delivery issues.

Example triggers:
- "Discord messages not being received"
- "Gateway keeps disconnecting"
- "Agent not responding in Discord"
- "How to restart the gateway"

## Requirements

- [OpenClaw](https://openclaw.ai) gateway running on macOS
- Discord bot configured with Message Content Intent
- HTTP proxy (e.g., xray, v2ray, Clash) for environments requiring proxy access to Discord

## Context

Built from production experience running 11 OpenClaw agents on macOS (M3 Ultra) with xray proxy, serving a WeChat content operations team through Discord channels. Every pitfall documented here was encountered and resolved in production.

## License

MIT

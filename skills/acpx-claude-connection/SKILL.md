---
name: acpx-claude-connection
description: Troubleshoot and fix acpx connection to Claude Code. Covers adapter setup, config fixes, proxy compatibility, and environment variable issues. Use when acpx claude exec hangs at initialize or fails to spawn.
---

# acpx + Claude Code 连接排查与修复

当 `acpx claude exec` 卡在 `[client] initialize (running)` 或报错 `Failed to spawn agent command` 时，按以下步骤排查。

## 前置条件

```bash
# 1. Claude Code 已安装且可用
which claude && claude --version

# 2. claude -p 模式正常（验证 API 连通性）
claude -p "say hello" --max-turns 1

# 3. acpx 已安装（建议 v0.5.3+）
acpx --version

# 4. claude-agent-acp 适配器已安装
which claude-agent-acp || npm install -g @agentclientprotocol/claude-agent-acp@latest
```

## 核心原理

acpx 连接 Claude Code **不是**通过 `claude --acp --stdio`（Claude Code CLI 本身不支持该参数），而是通过独立的适配器包：

```
acpx → claude-agent-acp（基于 Claude Agent SDK）→ Anthropic API
```

## 排查步骤

### 1. 确认 claude-agent-acp 适配器已安装

```bash
npm install -g @agentclientprotocol/claude-agent-acp@latest
claude-agent-acp --version
```

如果未安装，acpx 会尝试用 `npx` 自动下载，但在代理环境下可能失败。

### 2. 检查 acpx 配置

```bash
acpx config show
```

**关键**：`~/.acpx/config.json` 中 **不要** 手动指定 `agents.claude.command`。如果存在自定义 command，acpx 会跳过自动适配器检测，直接用你指定的命令（通常是 `claude` CLI），导致 ACP 握手失败。

❌ 错误配置：
```json
{
  "agents": {
    "claude": {
      "command": "/path/to/claude"
    }
  }
}
```

✅ 正确配置（删掉 agents 部分，让 acpx 自动检测）：
```json
{
  "defaultAgent": "claude",
  "defaultPermissions": "approve-all",
  "nonInteractivePermissions": "deny",
  "authPolicy": "skip"
}
```

修复方法：
```bash
# 编辑 ~/.acpx/config.json，删除 agents 字段
# 或直接重置
cat > ~/.acpx/config.json << 'EOF'
{
  "defaultAgent": "claude",
  "defaultPermissions": "approve-all",
  "nonInteractivePermissions": "deny",
  "authPolicy": "skip"
}
EOF
```

### 3. 确认环境变量已加载

如果使用代理或自定义 API 地址，确保环境变量已设置：

```bash
# 检查
echo $ANTHROPIC_BASE_URL
echo $ANTHROPIC_API_KEY

# 如果为空，加载 shell 配置
source ~/.zshrc 2>/dev/null
```

常见配置：
```bash
export ANTHROPIC_BASE_URL=https://open.bigmodel.cn/api/anthropic
export ANTHROPIC_API_KEY=your-api-key
```

### 4. 确认代理可用

```bash
# 如果走代理
curl -s -o /dev/null -w "%{http_code}" --proxy http://127.0.0.1:7890 https://open.bigmodel.cn/api/anthropic
```

### 5. 升级 acpx 到最新版

```bash
npm install -g acpx@latest
acpx --version  # 应该 >= 0.5.3
```

### 6. 验证连接

```bash
acpx claude exec "say hello in one word"
```

预期输出：
```
[client] initialize (running)
[client] session/new (running)
[thinking] ...
Hello!
[done] end_turn
```

## 常见问题

| 症状 | 原因 | 解决 |
|------|------|------|
| 卡在 `initialize (running)` | 配置里指定了自定义 command | 删除 `~/.acpx/config.json` 中的 `agents` 字段 |
| `Failed to spawn agent command` | claude 路径不对或不可执行 | 删除自定义 command，让 acpx 用适配器 |
| `claude-agent-acp` 下载失败 | npm 代理不通 | 手动 `npm install -g @agentclientprotocol/claude-agent-acp@latest` |
| 连接超时 | API 地址或代理不通 | 检查 `ANTHROPIC_BASE_URL` 和代理设置 |
| `claude --acp` 未知选项 | Claude Code CLI 不支持 ACP | 不需要，acpx 用的是适配器而非 CLI 的 ACP 模式 |

## OpenClaw 集成

如果 OpenClaw 的 `sessions_spawn` 用 `runtime: "acp"` 连接 Claude Code 也失败，可能是 OpenClaw 插件内嵌的 acpx 版本过旧。解决方案：

1. 确保全局 acpx 是最新的：`npm install -g acpx@latest`
2. 命令行直接用 `acpx claude` 派活（绕过 OpenClaw 的内置 acpx）
3. 或等 OpenClaw 更新插件版本

## 一键修复脚本

```bash
#!/bin/bash
# fix-acpx-claude.sh - 修复 acpx + Claude Code 连接问题

echo "🔧 修复 acpx + Claude Code 连接..."

# 1. 安装适配器
echo "📦 安装 claude-agent-acp..."
npm install -g @agentclientprotocol/claude-agent-acp@latest 2>&1 | tail -1

# 2. 升级 acpx
echo "📦 升级 acpx..."
npm install -g acpx@latest 2>&1 | tail -1

# 3. 重置配置
echo "⚙️ 重置 acpx 配置..."
cat > ~/.acpx/config.json << 'EOF'
{
  "defaultAgent": "claude",
  "defaultPermissions": "approve-all",
  "nonInteractivePermissions": "deny",
  "authPolicy": "skip"
}
EOF

# 4. 测试
echo "🧪 测试连接..."
acpx claude exec "say hello in one word" 2>&1

echo "✅ 完成！"
```

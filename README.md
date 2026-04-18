# Longxia Skills 🦞

龙虾开发团队的 Agent Skill 合集。

## Skills

| Skill | 说明 |
|-------|------|
| [acpx-claude-connection](./skills/acpx-claude-connection/) | acpx 连接 Claude Code 排查与修复 |

## 安装

```bash
# 安装单个 skill
npx skills add cpfzone/longxia-skills@acpx-claude-connection -g -y

# 或安装全部
npx skills add cpfzone/longxia-skills -g -y
```

## 维护

所有 skill 放在 `skills/` 目录下，每个 skill 一个子目录，包含 `SKILL.md`。

新增 skill 时：
1. 在 `skills/` 下创建新目录
2. 编写 `SKILL.md`
3. 更新本 README 的表格
4. Push 到 main 分支

# Kora

**一个人开发，也能按需叫上六个 AI 角色。**
A six-role AI development team for Codex. Start with one role and hand off through files in your project.

比如你想给记账应用加一个月度视图，可以先找产品经理讨论该看哪些数字，再请设计师做可点击的预览。若只是修复一个按钮，直接找开发者就好。

```sh
kora pm "只聊，不写文件。月度视图最值得先回答哪个问题？"
kora ivy "给月度视图做一个可点击的预览，先用模拟数据"
kora coder "修复空列表时导出按钮仍可点击的问题，补一个回归测试"
```

## 安装 · Setup

适用于 macOS / Linux，需要 Git、Python 3.9+ 和已登录的 Codex CLI。使用支持 `--no-daemon`、`memories` 和 `external_agent_memory_import` 的版本。角色说明以中文编写。

```sh
mkdir -p "$HOME/.agents/skills" "$HOME/.local/bin"
git clone https://github.com/Eyuyuyuyu/Kora.git "$HOME/.agents/skills/Kora"
ln -s "$HOME/.agents/skills/Kora/start" "$HOME/.local/bin/kora"
export PATH="$HOME/.local/bin:$PATH"
```

在目标项目根目录运行 `kora pm`。如需长期使用，请确保 shell 启动时会加载上述 PATH。已有同名文件时先检查原有安装。也可以重启 Codex，直接点名 `$dev-pm`。

Run a command from your project root. The launcher starts a fresh Codex session with platform memory disabled. It still reads the project's files and the role's local notes. This does not restrict filesystem access.

## 角色 · Roles

| 成员 | CLI | Codex | 工作 |
| --- | --- | --- | --- |
| Clara · 产品经理 | `kora clara` / `kora pm` | [$dev-pm](dev-pm/ROLE.md) | 整理反馈，澄清目标，写出可验证的验收条件 |
| Ivy · 设计师 | `kora ivy` / `kora designer` | [$dev-designer](dev-designer/ROLE.md) | 制作交互预览，记录设计决定 |
| Theo · 架构师 | `kora theo` / `kora architect` | [$dev-architect](dev-architect/ROLE.md) | 划分模块、接口与可测试的开发步骤 |
| Max · 开发者 | `kora max` / `kora coder` | [$dev-coder](dev-coder/ROLE.md) | 实现功能、修复问题并自测 |
| Morgan · 总控 | `kora morgan` / `kora director` | [$dev-director](dev-director/ROLE.md) | 核对进度、安排返工、组织验收 |
| Vera · 测试员 | `kora vera` / `kora tester` | [$dev-tester](dev-tester/ROLE.md) | 独立实测、复现缺陷、记录证据 |

在 Codex 中也可以说「Kora Ivy，帮我做一个交互预览」。每个角色都能单独工作。需要交接时，下一位角色从项目内的 `tasks/` 读取同一份任务记录。由你决定是否验收、切换角色或启动协作。详见 [团队约定](TEAM.md)。

## 从反馈到复验

按需分次调用。修复后若同类问题再次出现，Max 会补自动检查并记录修复前后的结果。

```sh
kora clara "整理我提供的反馈，合并重复报告，建议优先级"
kora max "修复空列表仍能导出的问题，记录自测结果"
kora vera "独立复验空列表导出任务，也试试先选中再清空"
```

## 可选 · Native agents

需要在 Codex 中显式委托子代理时，再链接六份配置。以下命令跳过已有同名配置。

```sh
mkdir -p "$HOME/.codex/agents"
for file in "$HOME"/.agents/skills/Kora/codex/*.toml; do
  target="$HOME/.codex/agents/${file##*/}"
  if [ ! -e "$target" ] && [ ! -L "$target" ]; then ln -s "$file" "$target"; fi
done
```

角色记忆保存在各目录的 `MEMORY.md`。公开提交前请排除个人笔记、项目资料和凭据。

[MIT License](LICENSE)

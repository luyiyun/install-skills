# install-skills

用于从 git 仓库或本地目录批量安装 Claude skills，并自动软链接到 `~/.claude/skills/`。

## 功能

- 支持两种模式：
  - **Git 仓库模式**：克隆/更新仓库，扫描并链接 skills
  - **本地目录模式**：直接使用本地目录中的 skills
- 自动递归扫描含 `SKILL.md` 的目录
- 智能处理 symlink：新建、跳过（已存在）、更新（路径变化）、警告（冲突）

## 用法

```bash
# Git 仓库模式
./install-skills <git-repo-url> <install-dir>

# 本地目录模式
./install-skills <local-dir>
```

## 示例

```bash
# 从 GitHub 安装 composio 的 skills
./install-skills https://github.com/composiohq/awesome-claude-skills ~/skills

# 使用本地已存在的 skills 目录
./install-skills ~/my-skills
```

## 实现细节

- `SKILL.md` 是判断 skill 的唯一标准
- 软链接创建在 `$HOME/.claude/skills/`
- 排除 `.git` 目录扫描
- 颜色输出：绿色=安装，黄色=跳过，红色=错误

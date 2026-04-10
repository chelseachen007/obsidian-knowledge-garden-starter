# Claude Code Obsidian Skills

适用于 Obsidian + Claude Code 的 5 个开箱即用工具。

## 包含内容

| 类型 | 名称 | 功能 | 触发方式 |
|------|------|------|---------|
| Skill | clip-process | 剪藏深度处理：从剪藏文章生成常青笔记、发现卡片连接、建议行动 | `/clip-process` 或说"处理剪藏" |
| Skill | daily-learning-journal | 日/周复盘：扫描 Claude Code 会话记录，生成结构化学习总结 | "总结今天的学习"或"周复盘" |
| Skill | ob-insights | 多视角洞察分析：7种视角审视笔记，发现思维盲点和隐藏模式 | `/obinsights` |
| Command | discover | 发现笔记间的隐藏连接：识别枢纽笔记、孤立笔记和跨领域关联 | `/discover` |
| Command | trace | 追溯主题学习路径：生成某个主题在知识库中的学习时间线 | `/trace 主题名` |

## 安装方法

将 `.claude-skills/` 中的内容复制到你的 Obsidian vault 根目录下的 `.claude/` 文件夹：

```
你的vault/
  .claude/
    skills/
      clip-process/
        SKILL.md
      daily-learning-journal/
        SKILL.md
      ob-insights/
        SKILL.md
    commands/
      discover.md
      trace.md
```

具体操作：

```bash
# 进入你的 Obsidian vault 目录
cd /path/to/your-vault

# 创建 .claude 目录（如果不存在）
mkdir -p .claude/skills .claude/commands

# 复制 Skills
cp -r .claude-skills/skills/clip-process .claude/skills/
cp -r .claude-skills/skills/daily-learning-journal .claude/skills/
cp -r .claude-skills/skills/ob-insights .claude/skills/

# 复制 Commands
cp .claude-skills/commands/discover.md .claude/commands/
cp .claude-skills/commands/trace.md .claude/commands/
```

## 需要定制的地方

每个文件中，需要根据你的 vault 结构定制的地方都用 HTML 注释标注：

```html
<!-- 自定义：说明要改什么 -->
```

打开每个 Skill/Command 文件，搜索 `<!-- 自定义` 即可找到所有需要调整的位置。主要涉及：

- **目录路径**：将默认的目录名（如 `剪藏/`、`卡片/`、`行思录/`）改为你的 vault 中实际使用的目录名
- **状态标签**：将 `状态/未整理`、`状态/已整理` 改为你自己使用的标签体系
- **输出路径**：洞察报告、日记、周复盘的存放位置

## 使用方法

安装后在 Claude Code 中：

1. 进入你的 Obsidian vault 目录启动 Claude Code
2. 直接说出触发词即可，例如：
   - "处理剪藏" -- 开始处理未整理的剪藏文章
   - "总结今天的学习" -- 生成日复盘
   - `/obinsights` -- 选择视角分析笔记
   - `/discover` -- 发现笔记间的隐藏连接
   - `/trace AI学习` -- 追溯"AI学习"主题的学习路径

## 前提条件

- 安装 [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)
- 在 Obsidian vault 目录下运行 Claude Code
- **daily-learning-journal** 需要有 Claude Code 的会话历史（`~/.claude/projects/` 下的 `.jsonl` 文件）

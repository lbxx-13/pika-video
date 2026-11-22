[English](README.md) · 简体中文

# Pika Video

让 AI Agent 帮你剪辑视频。Pika Video 帮你规划和打磨剪辑节奏、字幕、音频、画幅与导出，并优先沿用项目已有的剪辑工具。

[访问 Pika Video 落地页](https://pika-video.mytools.fyi/)

## 安装

```bash
npx skills add lbxx-13/pika-video --skill pika-video -g
```

这个 Skill 仓库是公开的。按 `skills` 提示选择要安装到的 Agent，也可以通过 `-a codex -a claude-code` 等参数指定。

## 试着这样使用

```text
用 Pika Video 把这些素材剪成一支 45 秒的竖屏短片，适合社交媒体发布。保留原始文件，添加准确字幕，并先导出一个预览版让我检查，再输出最终版本。
```

```text
用 Pika Video 精简这段访谈。保留说话者原意，删掉过长停顿，添加易读字幕，并保留可编辑的工程文件。
```

```text
用 Pika Video 检查这版剪辑的节奏、对白清晰度、字幕时间和结尾。先告诉我建议改什么，不要动工程。
```

## 指南

- [剪辑流程](references/editing-workflow.md)
- [字幕与音频](references/captions-and-audio.md)
- [导出与交付](references/export-and-delivery.md)

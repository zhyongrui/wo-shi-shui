# 我是谁

人往往不是缺一个更强的模型，是不会把自己的日子和一辈子翻译成能问、能造的事。

装上之后，agent 会做两层，缺一层都不算做完：

- **近处**：挖学习、工作、生活里已经在发生的摩擦，变成今晚能贴进 ChatGPT / Codex 的做法
- **远处**：诊断人生红点，再倒推：为了靠近它，现在能做什么，能用 ChatGPT / Codex 创造什么

对话里叫「我是谁」。安装用的文件夹名是 `wo-shi-shui`：Cursor、Claude Code、Codex 的 skill 标识只能用小写英文和连字符。三家用的是同一份 `SKILL.md`。

官网：[woshishui.zhiwu.net.cn](https://woshishui.zhiwu.net.cn/)。把官网里的安装提示词发给 Agent，它会按 `install.json` 把 skill 装到个人 skills 目录，并在使用时自动检查更新。

## 安装

也可以把这个仓库放到 skills 目录，文件夹名保持 `wo-shi-shui`。

```bash
mkdir -p ~/.cursor/skills ~/.claude/skills ~/.codex/skills
ln -s "$(pwd)" ~/.cursor/skills/wo-shi-shui
ln -s "$(pwd)" ~/.claude/skills/wo-shi-shui
ln -s "$(pwd)" ~/.codex/skills/wo-shi-shui
```

| 产品 | 路径 |
| --- | --- |
| Cursor（所有项目） | `~/.cursor/skills/wo-shi-shui` |
| Cursor（只在某个项目） | 该项目下的 `.cursor/skills/wo-shi-shui` |
| Claude Code | `~/.claude/skills/wo-shi-shui` |
| Codex | `~/.codex/skills/wo-shi-shui` |

其他认 [Agent Skills](https://agentskills.io) 的产品，可以放到 `~/.agents/skills/wo-shi-shui`。

要复制而不是链接时，复制后的文件夹也要叫 `wo-shi-shui`，里面要有 `SKILL.md`。目标位置已经有同名文件夹时，先挪走再放，避免盖掉本地修改。装好后从下一轮对话开始生效。

## 怎么用

说「开始」「我不知道 ChatGPT 干什么」「诊断红点」，或把已有的人生红点报告贴进来。

你会得到四块：

- 红点报告：主红点、次生底色、餐巾纸取舍、硬反馈
- 今晚卡片 3–5 张：嵌进你昨天真实发生的一幕，提示词可粘贴
- 创造物 3–5 项：为靠近红点而造的计算器、过滤器、管道、练习场或小工具
- 错位警告 + 7 天实验：指出哪些用法会把你推离红点

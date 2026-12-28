# 抖音小游戏工作室 v2.0

同一份技能，四种安装入口。这个包不会自行登录、创建定时任务或发布。每个人使用自己的抖音创作者账号，不要把密码、验证码或 Cookie 发给 AI。

用自己的抖音账号完成趋势调研、三案评分、原创开发、测试与试玩。试玩确认后再提交发布。

## 下载安装

- [完整安装包 v2.0](https://raw.githubusercontent.com/l1311477/douyin-game-studio/main/douyin-game-studio-v2.0.zip) · 含技能源码、安装器、说明和对话版
- [通用 Skill ZIP](https://raw.githubusercontent.com/l1311477/douyin-game-studio/main/douyin-game-studio-skill.zip) · 适合 WorkBuddy 等支持本地上传的客户端
- [普通聊天窗口使用的对话版](./对话版.txt)
- [历史版本 v1.0（Codex）](./douyin-game-studio-v1.0.zip) · [旧版指南](./朋友先读.txt)

已测试安装器、进度续做与评分。未在所有客户端逐一实测抖音登录和发布。

## 最快开始

下载完整包并解压。用你常用的电脑 Agent 打开这个文件夹，发送以下指令。

> 请检查本地 douyin-game-studio 技能，按 README 只安装到我当前使用的客户端。已有同名技能先保留，只报告安装结果，暂时不要登录、建卡或发布。

重新打开客户端，在新的可写工作目录中发送以下指令。

> 使用 douyin-game-studio 开始一轮抖音小游戏。先检查你能使用的工具，按需引导我登录。查近 24 小时和 7 天的趋势，比较三个原创方案，做一款并测试，交给我试玩。不要发布。

## 自己安装

使用 Node.js 22 或更高版本，先在解压目录运行 `node install.mjs --check` 查看路径。仅选择一个目标，避免同一客户端加载两份。脚本只复制本地技能文件。手动安装时也可直接复制整个 douyin-game-studio 文件夹到表中的父目录。

| 客户端 | 命令 | 默认技能父目录 |
| --- | --- | --- |
| Codex | `node install.mjs codex` | $CODEX_HOME/skills 或 ~/.codex/skills |
| Claude Code | `node install.mjs claude` | ~/.claude/skills |
| WorkBuddy | `node install.mjs workbuddy` | ~/.workbuddy/skills，优先用下方客户端导入方式 |
| DeepSeek Harness | `node install.mjs deepseek` | ~/.dsh/skills，选择实际执行端的用户目录 |
| 其他明确兼容 Agent Skills 的客户端 | `node install.mjs agents` | ~/.agents/skills，仅客户端明确扫描时使用 |

- WorkBuddy 在「技能 → 添加技能 → 上传技能」选择随附的 douyin-game-studio-skill.zip，导入后检查是否启用。不要上传外层分发包。如版本不识别，用本机实际技能目录安装。这是本地使用包，不含市场上架资料。
- Claude Code 可输入 `/douyin-game-studio`，Codex 可输入 `$douyin-game-studio`。其他客户端优先从技能列表选择，或在对话里直接点名。
- DeepSeek Harness 与 DeepSeek 普通聊天窗口不同。单独切换模型不会赋予终端权限。若是通过 WorkBuddy 使用 DeepSeek，选 WorkBuddy。远程执行环境要把 Skill 安装到实际运行工具的主机。
- ~ 表示用户主目录。自定义路径用 `node install.mjs --dir "技能父目录"`。最终应是 父目录/douyin-game-studio/SKILL.md。升级前把旧版备份到扫描目录之外，安装器不会覆盖旧版。卸载只需移走该技能文件夹。
- 不支持安装技能的聊天窗口可上传“对话版.txt”，请它按文档工作。无终端只能做有条件的调研、设计和代码交付，无联网不能核实今日热度。抖音 CLI 登录、建卡、校验和发布需要另在有权限的执行环境完成。

## 试玩之后

可说“把中后期难度提高，重测交给我”。确认当前版本后才说“我已试玩通过，请发布《实际作品名》的这次版本”。本人在官方页面完成必要的安全验证。若只要查询，直接说“检查审核状态，不重复提交”。定时运行须另行要求并依赖宿主能力，默认不自动发布。

## 兼容范围

同一份 SKILL.md 和同一套脚本，按宿主能力选择执行方式。通用 ZIP 内只有一个技能文件夹。agents/openai.yaml 仅提供 Codex 显示信息，其他宿主可忽略。本机目录检测不会验证云端权限或实际加载结果。文件安装、真实客户端加载、抖音平台许可是三个独立步骤。

[Claude Code](https://code.claude.com/docs/en/skills) · [WorkBuddy](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) · [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md) · [兴趣卡 CLI 指南](https://lf3-static.bytednsdoc.com/obj/eden-cn/nuptubqnuhbo/interest-card-cli-installation-guide.md?c=doc)


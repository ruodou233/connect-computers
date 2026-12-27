# 多电脑互联与远程访问｜Multi-Computer Setup & Remote Access

Set up SSH, VPN, remote desktop access, and remote AI agents across your computers for work at home and on the go.

一台电脑不够用，多台电脑各自为战也不行。这个 skill 帮你把家里的台式机、随身的笔记本和其他电脑连成一个工作网络：从一台机器执行另一台的命令，调用远端 Agent，需要时看屏幕，出门也能接着用。先盘点你有什么设备、想怎么用，再把网络、SSH、远控和供电一起配好。

## 连起来以后可以干什么

- **笔记本借用台式机干活**：“我在笔记本上写东西，想把重任务交给家里的电脑。”先打通 SSH，让命令能到、结果能拿回来。
- **出门继续用自己的电脑**：“帮我把两台电脑连起来，离家也能 SSH 上去。”配好 VPN 入口，在外面也能找到那台机器。
- **几台电脑一起跑 Agent**：“我有三台电脑，想让远端也能跑 Agent，还能看屏幕。”把命令、Agent 和画面分别接通，不用来回搬电脑。
- **手机临时接手**：“我不带电脑时，也想用手机连上家里的工作环境。”按远端 Agent 和手机条件选入口。
- **机器随时能用，屏幕不用常亮**：“电脑屏幕别亮，但我希望随时能远程操作。”把显示器关闭和主机休眠分开设置，再实测唤醒是否可用。

## 核心功能/亮点

- 把网络层、命令层、屏幕层、Agent 层、手机层、供电层分开设计和验收。
- 先打通内网 SSH 和 VPN SSH 两条命令入口，再按需要叠加屏幕、远端 Agent 和供电策略。
- 明确哪些信息不能复制或公开：密钥、token、session、浏览器 Cookie、真实设备清单。
- 将 Wake-on-LAN 视为需实测的备用能力，而不是可靠性的默认前提。
- 提供 `local-config.example.md`，方便把真实设备清单隔离在本地。

## 安装

Claude Code：

```bash
git clone https://github.com/ruodou233/connect-computers.git ~/.claude/skills/connect-computers
```

Codex：

```bash
git clone https://github.com/ruodou233/connect-computers.git ~/.agents/skills/connect-computers
```

其他支持 SKILL.md 的平台：放入其 skills 目录即可。

## 首次使用

Agent 会先只读盘点你的设备、系统、连接方式，以及是否需要远程屏幕和远端 Agent，再从两条命令入口起步逐层配置、逐层实测。真实设备清单只在你同意后写到本地（读取位置和字段见 `local-config.example.md`），不会进入可分享文件。

## 运维方法论

首次配置只是起点。多机长期协作中沉淀的分层思路、无头屏幕方案选择顺序、设备验收清单和配置同步安全边界，见 [operations.md](./operations.md)。

## Changelog

| 时间 | 变更 |
|---|---|
| 2026-07 | 补充多机长期运维方法论 operations.md |
| 2026-07 | 首次开源发布 |

<!-- skill-support -->
<a id="skill-help"></a>

## 需要帮忙，或想给我提个建议？

我是错误乱码。这个技能免费分享给你。

两台电脑连不上时，说说两边用的系统和卡住的那一步就行。地址、密码和密钥都别贴。

遇到困难或想提建议，可以[在 GitHub 公开留言](https://github.com/ruodou233/connect-computers/issues/new)，也欢迎直接提 PR。哪怕只留一句话也行。不用 GitHub 的话，在小红书找「错误乱码」、微信公众号找「能工智人错误乱码」，或在 B 站找「若逗道人」。

不知道怎么写，就跟助手说“帮我把刚才的问题整理成给作者的留言”。先看草稿，删掉隐私再发送。只在聊天里说，我还收不到。

**[查看版本](https://github.com/ruodou233/connect-computers/tags)** · [更新说明](https://github.com/ruodou233/connect-computers/releases)　想让助手用时自动检查，可以说“以后用这个技能时，允许检查 GitHub 上的新版”。支持运行 Python 3.9+ 的助手可用技能目录里的 `python3 -I scripts/skill_update.py --online` 读取本仓库的公开版本清单，结果按仓库在本机缓存 24 小时。GitHub 能看到请求来源，脚本不上传对话或本地文件，也不会安装更新。可以说“以后不用提示，也不要检查更新”。
<!-- /skill-support -->

## 相关 Skill 推荐

- [agent-orchestration](https://github.com/ruodou233/agent-orchestration)：复杂任务跑到半夜，你不可能一直盯着。让 Agent 分工跑长任务和批量工作，你只管第二天早上收结果。<br>Coordinate AI agents for long-running tasks, parallel work, and overnight workflows.
- [upgrade-audit](https://github.com/ruodou233/upgrade-audit)：把你教过 AI 的东西留下来：沉淀偏好、复盘踩坑、更新 skill 和工作流程<br>Review conversation history, agent memory, and skills to identify reusable lessons and propose updates to outdated instructions.

完整目录见 [GitHub 主页](https://github.com/ruodou233)。

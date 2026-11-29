# moky-find-ai-games · 查找 AI 游戏

[English](README.en.md) | **中文**

让 AI 助手帮你在蒙奇大陆找游戏：按关键词、分类或热度搜索平台上的 AI 游戏，直接给出能玩的链接。**不用登录。**

```bash
curl -fsSLO https://raw.githubusercontent.com/MokyAI/moky-cli/main/moky.py
python3 moky.py find 机甲                    # 关键词（名称、介绍、分类）
python3 moky.py find --cat 解谜 --limit 10   # 分类：动作 射击 跑酷 治愈 休闲 策略 解谜 竞速（还有 多人联机）
python3 moky.py find --sort plays            # 最多人玩
python3 moky.py find --region intl puzzle    # 海外站 moky.ai
python3 moky.py find 塔防 --json             # 给程序用的 JSON
```

也可以直接调公开接口：国内 `GET https://clawapps.cn/api/catalog?ext=1`；海外 `GET https://api.moky.ai/app/v1/web/ext-games` 和 `GET https://api.moky.ai/app/v1/feed?platform=web`。

## Moky 技能家族

| 仓库 | 做什么 | 要登录 |
|---|---|---|
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | 免费云部署：把游戏文件交给平台托管 | 是 |
| [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free) | 免费链接：游戏留在你自己的网站上，接入平台 | 是 |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | 管理我的游戏：状态、数据、更新、下架、官方接口 | 是 |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | 查找平台上的 AI 游戏 | 否 |
| [moky-create-ai-games](https://github.com/MokyAI/moky-create-ai-games) | 图片 / 小说 / 视频生成游戏（即将推出） | 是 |
| [moky-cli](https://github.com/MokyAI/moky-cli) | 所有技能共用的命令行工具 | — |
| [moky-skills](https://github.com/MokyAI/moky-skills) | 全部技能合集，一次安装 | — |

## 联系我们

合作、投诉、账号问题：hi@moky.ai

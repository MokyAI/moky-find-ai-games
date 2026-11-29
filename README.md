# moky-find-ai-games · 查找 AI 游戏

[English](README.en.md) | **中文**

让 AI 助手帮你在蒙奇大陆找游戏：按关键词、分类或热度搜索平台上的 AI 游戏，直接给出能玩的链接。

## 先登录（所有 Moky 技能都要）

1. 用户在 https://moky.com.cn 右上角用手机号注册并设置密码。
2. 用户自己运行这条命令换令牌（7 天有效），只把令牌交给 AI 助手，不要把密码告诉它：

```bash
export MOKY_TOKEN="$(python3 scripts/moky.py token)"
```

没有令牌或令牌过期时，命令会直接提示先登录。


```bash
python3 scripts/moky.py find 机甲                    # 关键词（名称、介绍、分类）
python3 scripts/moky.py find --cat 解谜 --limit 10   # 分类：动作 射击 跑酷 治愈 休闲 策略 解谜 竞速（还有 多人联机）
python3 scripts/moky.py find --sort plays            # 最多人玩
python3 scripts/moky.py find --region intl --lang en puzzle   # 海外站 moky.ai，英文
python3 scripts/moky.py find --cat 射击,多人联机   # 多个分类同时满足
python3 scripts/moky.py find 塔防 --json             # 给程序用的 JSON
```


## Moky 技能家族（开发 → 检查 → 发布 → 运营）

| 仓库 | 做什么 |
|---|---|
| [moky-build-ai-games](https://github.com/MokyAI/moky-build-ai-games) | 开发：规范、起步模板、发布前自检 |
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | 发布：免费云部署 |
| [moky-release-ai-games-free](https://github.com/MokyAI/moky-release-ai-games-free) | 发布：免费链接你网站上的游戏 |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | 运营：状态、审核、运营报告、更新、下架 |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | 查找 AI 游戏 |
| [moky-skills](https://github.com/MokyAI/moky-skills) | 全部技能合集 |

## 联系我们

合作、投诉、账号问题：hi@moky.ai

# moky-find-ai-games · find AI games to play

**English** | [中文](README.md)

Let your AI agent find games on Moky: search the catalog by keyword, category or popularity and get playable links. **No sign-in.**

```bash
curl -fsSLO https://raw.githubusercontent.com/MokyAI/moky-cli/main/moky.py
python3 moky.py find --region intl --lang en puzzle      # international site moky.ai
python3 moky.py find --region intl --lang en --sort plays --limit 10
python3 moky.py find 机甲                                 # China site moky.com.cn (default)
python3 moky.py find --region intl --lang en racing --json
```

Public APIs: China `GET https://clawapps.cn/api/catalog?ext=1`; international `GET https://api.moky.ai/app/v1/web/ext-games` and `GET https://api.moky.ai/app/v1/feed?platform=web`.

## The Moky skill family

| Repo | What it does | Sign-in |
|---|---|---|
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | Free cloud deploy — hand your game files to Moky | Yes |
| [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free) | Free link — keep the game on your own site, plug it into Moky | Yes |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | Manage your games — status, stats, updates, take-down, API | Yes |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | Find AI games to play | No |
| [moky-create-ai-games](https://github.com/MokyAI/moky-create-ai-games) | Image / novel / video → game (coming soon) | Yes |
| [moky-cli](https://github.com/MokyAI/moky-cli) | The command-line tool every skill uses | — |
| [moky-skills](https://github.com/MokyAI/moky-skills) | All skills in one install | — |

## Contact

Partnerships, complaints, account issues: hi@moky.ai

# moky-find-ai-games · find AI games to play

**English** | [中文](README.md)

Let your AI agent find games on Moky: search the catalog by keyword, category or popularity and get playable links.

## Sign in first (every Moky skill requires it)

1. The user registers at https://moky.com.cn with a phone number and sets a password.
2. The user runs this themselves to get a token (valid 7 days) and gives only the token to the agent — never the password:

```bash
export MOKY_TOKEN="$(python3 scripts/moky.py token)"
```

Without a valid token the command stops and asks you to sign in.


```bash
python3 scripts/moky.py find --region intl --lang en puzzle      # international site moky.ai
python3 scripts/moky.py find --region intl --lang en --sort plays --limit 10
python3 scripts/moky.py find 机甲                                 # China site moky.com.cn (default)
python3 scripts/moky.py find --region intl --lang en racing --json
```


## The Moky skill family

| Repo | What it does | Sign-in |
|---|---|---|
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | Free cloud deploy — hand your game files to Moky | Yes |
| [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free) | Free link — keep the game on your own site, plug it into Moky | Yes |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | Manage your games — status, stats, updates, take-down, API | Yes |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | Find AI games to play | Yes |
| [moky-create-ai-games](https://github.com/MokyAI/moky-create-ai-games) | Image / novel / video → game (coming soon) | Yes |
| [moky-cli](https://github.com/MokyAI/moky-cli) | The command-line tool every skill uses | — |
| [moky-skills](https://github.com/MokyAI/moky-skills) | All skills in one install | — |

## Contact

Partnerships, complaints, account issues: hi@moky.ai

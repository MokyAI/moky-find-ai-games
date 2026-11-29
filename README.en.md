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


## The Moky skill family (build → check → publish → grow)

| Repo | What it does |
|---|---|
| [moky-build-ai-games](https://github.com/MokyAI/moky-build-ai-games) | Build: requirements, starter template, pre-flight check |
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | Publish: free cloud deploy |
| [moky-release-ai-games-free](https://github.com/MokyAI/moky-release-ai-games-free) | Publish: link a game on your own site, free |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | Grow: status, review, reports, updates, take-down |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | Find AI games |
| [moky-skills](https://github.com/MokyAI/moky-skills) | Every skill in one place |

## Contact

Partnerships, complaints, account issues: hi@moky.ai

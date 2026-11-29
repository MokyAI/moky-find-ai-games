---
name: moky-find
description: Find AI games to play on Moky (蒙奇大陆 / moky.ai) — search the public catalog by keyword, category or popularity and return playable links. No sign-in. Use when the user asks for a game recommendation, 「找一款…游戏」, a game of some genre, or what's popular on Moky.
---

# Find AI games on Moky

No account needed.

```bash
curl -fsSLO https://raw.githubusercontent.com/MokyAI/moky-cli/main/moky.py   # or use scripts/moky.py in this repo
python3 moky.py find 机甲                      # keyword (title / intro / category)
python3 moky.py find --cat 解谜 --limit 10     # by category: 动作 射击 跑酷 治愈 休闲 策略 解谜 竞速 (also 多人联机)
python3 moky.py find --sort plays --limit 10   # most played
python3 moky.py find --region intl --lang en puzzle   # international site moky.ai, English text
python3 moky.py find 塔防 --json               # machine-readable
```

Default region is `cn` (moky.com.cn, Chinese). Use `--region intl` for English-speaking users. Give the user the title, one-line intro and the link; links open in a browser and ask the player to sign in.

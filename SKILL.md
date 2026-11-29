---
name: moky-find
description: Find AI games to play on Moky (蒙奇大陆 / moky.ai) — search the catalog by keyword, category or popularity and return playable links. Requires the user's Moky login token (MOKY_TOKEN). Use when the user asks for a game recommendation, 「找一款…游戏」, a game of some genre, or what's popular on Moky.
---

# Find AI games on Moky

Requires sign-in: the user runs `export MOKY_TOKEN="$(python3 scripts/moky.py token)"` themselves (Moky China account; never ask for the password). Without a valid token `find` stops.

```bash
python3 scripts/moky.py find 机甲                      # keyword (title / intro / category)
python3 scripts/moky.py find --cat 解谜 --limit 10     # by category: 动作 射击 跑酷 治愈 休闲 策略 解谜 竞速 (also 多人联机)
python3 scripts/moky.py find --sort plays --limit 10   # most played
python3 scripts/moky.py find --region intl --lang en puzzle   # international site moky.ai, English text
python3 scripts/moky.py find 塔防 --json               # machine-readable
```

Default region is `cn` (moky.com.cn, Chinese). Use `--region intl` for English-speaking users. Give the user the title, one-line intro and the link; links open in a browser and ask the player to sign in.

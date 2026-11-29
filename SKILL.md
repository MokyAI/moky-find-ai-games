---
name: moky-find
description: "Find AI games to play on Moky (蒙奇大陆 and moky.ai): search the catalog by keyword, genre or popularity and return playable links. Requires the user's Moky login token (MOKY_TOKEN). Use this whenever the user wants game recommendations, asks 「有什么好玩的…游戏」 or 「找一款…游戏」, looks for a genre such as puzzle, racing, shooter or multiplayer, or asks what's popular on Moky."
compatibility: "Python 3.8+ (standard library only) and network access to clawapps.cn."
---

# Find AI games on Moky

Search Moky's catalog and hand the user a few good games with links they can open right away.

## Before you start: sign in (required)

Every Moky skill acts on the user's own Moky account, so it needs their login token.

1. The user registers at https://moky.com.cn (phone number + password) if they haven't.
2. Ask the user to run this themselves and hand you only the token — never ask for, type or store their password:

   ```bash
   export MOKY_TOKEN="$(python3 scripts/moky.py token)"
   ```

3. Tokens last 7 days. Keep the token in the `MOKY_TOKEN` environment variable only: never write it to a file, a commit or a log. If a command answers `login_required` (HTTP 401), the token is missing or expired: ask the user to sign in again instead of retrying.

## When to use this skill

- The user wants something to play, or recommendations in a genre.
- The user asks what's popular or new on Moky.

When the request is really about something else, hand over to the sibling skill instead (skill name → repo to install):

| The user wants to… | Skill | Repo |
|---|---|---|
| make a web game (or fix one) so it runs on Moky | moky-build | MokyAI/moky-build-ai-games |
| host a finished game's files on Moky | moky-deploy | MokyAI/moky-deploy-ai-games-free |
| plug a game already on their own site into Moky | moky-release | MokyAI/moky-release-ai-games-free |
| check status, review, stats, reports; update or take down | moky-manage | MokyAI/moky-manage-my-games |
| find games to play | moky-find | MokyAI/moky-find-ai-games |

Answer the user in their own language; the tool prints Chinese, so translate what you report when the user writes in another language.

## Steps

```bash
python3 scripts/moky.py find 机甲                      # keyword (title, intro, category)
python3 scripts/moky.py find --cat 解谜 --limit 10     # category: 动作 射击 跑酷 治愈 休闲 策略 解谜 竞速 多人联机 …
python3 scripts/moky.py find --sort plays --limit 10   # most played
python3 scripts/moky.py find --region intl --lang en puzzle   # international site moky.ai, English text
python3 scripts/moky.py find 塔防 --json               # machine-readable
```

Tips:
- **Several conditions at once:** comma-separate categories — all must match: `find --cat 射击,多人联机`. A keyword plus a category also works: `find 塔防 --cat 策略`.
- **Sorting:** `--sort plays` is the default. Many games still have very few plays, so when the counts are all small, pick by how well each game fits the request (genre, players, device) and say so — don't call a game "popular" because it has 3 plays.
- **English users:** always pass `--region intl --lang en`; the output is then fully English.
- **Check the token without searching:** `python3 scripts/moky.py whoami`.
- **Few or no results:** say so plainly instead of padding the list; if the only match is the user's own game, tell them that. Keywords match title, intro, category and the game's URL name.
- **Newly released games:** with a keyword, results also include games that are live but not yet featured in New Releases (category ends with 新上架). They only show up in keyword searches — never in browsing, sorting or recommendation lists, however many plays they have. Present them as new releases, not as recommendations.

Default region is `cn` (moky.com.cn, Chinese); use `--region intl --lang en` for English-speaking users. `find` checks the token first and stops if it's missing or expired.

When the user is not around to answer questions, choose sensible values yourself, finish the job, and list every value you chose in the report.

## Report back to the user

Always tell the user:

- 3–5 picks with title, one-line intro and link;
- why each fits what they asked for;
- that the links open in a browser and ask the player to sign in.

## If something fails

Look up the error code in `references/errors.md` and follow its fix. Don't loop on the same failing call; if the fix needs the user (sign in again, change their website), stop and tell them exactly what to do. Platform-side errors mean "try again later" — don't resubmit repeatedly.

## Safety

- Read-only; never print, store or commit the token.

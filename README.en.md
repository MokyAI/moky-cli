# moky-cli · the Moky command-line tool

**English** | [中文](README.md)

One file, Python 3 standard library only. Used by every Moky skill: find games, sign in, free cloud deploy, link a game, manage your games.

```bash
curl -fsSLO https://raw.githubusercontent.com/MokyAI/moky-cli/main/moky.py
python3 moky.py --help
```

## Commands

| Command | What it does | Token |
|---|---|---|
| `find [query] [--cat C] [--sort plays\|new] [--limit N] [--region cn\|intl] [--json]` | Search games on Moky | Yes |
| `token` | Exchange phone + password for a token (7 days) | — |
| `status` | My games: status, players, review state, URL | Yes |
| `stats <name> [--days 30]` | Daily new players and opens | Yes |
| `report [name] [--days 7] [--md]` | Ops report: this period vs last, review state, next steps | Yes |
| `preflight <dir>` | Pre-publish check (deploy runs it first; must-fix items block) | No |
| `deploy <dir> --name --title --intro --cat [--cover]` | Free cloud deploy (zip, upload, wait until live) | Yes |
| `key <url>` / `check <url> <key>` / `submit --key --name --title --intro --cat [--cover]` | Link a game hosted on your own site | Yes |
| `cover <image>` | Upload a cover on its own | Yes |
| `remove <name> --yes` | Take a game down (the URL stops working — ask the user first) | Yes |

Categories (Chinese values): 动作 action, 射击 shooter, 跑酷 runner, 治愈 cozy, 休闲 casual, 策略 strategy, 解谜 puzzle, 竞速 racing.

## Account and token (every skill requires sign-in)

1. The user registers at https://moky.com.cn with a phone number and sets a password.
2. The user runs this themselves to get a token (valid 7 days) and gives only the token to the AI agent — never the password:

```bash
export MOKY_TOKEN="$(python3 moky.py token)"
```

Keep the token in the `MOKY_TOKEN` environment variable only — never in files, commits or logs.

> Account skills currently work with Moky China (moky.com.cn) accounts. `--region intl` for moky.ai accounts will be added once its token API is live.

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

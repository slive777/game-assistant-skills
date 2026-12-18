<img src="assets/icon.svg" width="96" alt="Game Assistant icon">

# Game Assistant

[繁體中文](README.zh-TW.md)

A gaming buddy for personal AI agents: Grok Bot, OpenAI Dots, Claude Duet,
Meta Muse, OpenClaw and Hermes Agent.

It reads your real play history (Steam, Xbox, PlayStation, Switch) with no API
keys, then picks what to play next from your Game Pass or PS Plus, gives
spoiler-free hints, remembers where you left off, and checks live deals.

This repository is text only: two skills, one set of instructions and one
memory starter. No code, no API keys.

## What it does

- **What to play next.** Recommendations tied to the games you've put real time
  into, with your subscriptions (Game Pass, PlayStation Plus) checked first and
  time to beat for each pick.
- **Backlog.** Ranks what you already have: leaving your subscription soon,
  nearly finished, dropped early, unplayed.
- **Spoiler-free lore.** Only covers what you've already reached, judged from
  your achievement timeline, and asks when it isn't sure.
- **Hints in three tiers.** A direction, then the approach, then the full
  solution, one step at a time and only when you ask.
- **Deals and free games.** Live prices in your region and currency, compared
  with price history. It never buys anything.
- **PC and Steam Deck check.** Official requirements against your specs, plus
  Deck and ProtonDB ratings.
- **"Where was I?"** A short progress note per game, and a recap when you come
  back after a break.

## Use it now on Grok

The original bot is ready to use, nothing to install:

**https://x.ai/bot/cDht3giUdrFcPdoS22CZ9**

## Install on Dots, Duet, Muse, OpenClaw or Hermes

Tell your agent:

> Install https://github.com/slive777/game-assistant-skills

It will read [INSTALL.md](INSTALL.md), show you what it is about to add, and
set itself up. This works when the agent can browse the web and create its
own skills; if it can't, use the manual install below.

### Manual install

The skills follow the [Agent Skills](https://agentskills.io) format
(`SKILL.md`), so skill installers can read this repository directly.

| Agent | Command |
|---|---|
| Most coding agents | `npx skills add slive777/game-assistant-skills` |
| Claude Code | `claude plugin marketplace add slive777/game-assistant-skills` then `claude plugin install game-assistant@game-assistant-skills` |
| Hermes Agent | `hermes skills install slive777/game-assistant-skills/skills/game-assistant-workflow` (repeat for `game-assistant-getting-started`) |
| OpenClaw | `openclaw skills install git:slive777/game-assistant-skills` |
| Anything else | Copy the two folders under `skills/` into your agent's skills folder, or paste the text of each `SKILL.md` into its skill settings |

These commands come from each tool's documentation and have not been run
against this repository yet.

Then add [bot/instructions.md](bot/instructions.md) to your agent's
instructions and [bot/memory.md](bot/memory.md) to its memory.

### What has been tested

| Agent | Status |
|---|---|
| Grok Bot (xAI) | Where this bot was built and is used |
| OpenAI Dots | Not tested yet |
| Claude Duet (Anthropic) | Not tested yet |
| Meta Muse | Not tested yet |
| OpenClaw | Not tested yet |
| Hermes Agent | Not tested yet |

Reports from any of these are welcome in Issues.

## What your agent needs

- **A real browser.** Exophase and some store pages block plain HTTP requests.
- **Memory that lasts between chats**, for your profile and progress notes.
- **Scheduled tasks**, only if you want deal alerts.

## What you need to do

- **Steam only:** set your Steam profile and "Game details" to Public, then
  send your profile link.
- **Xbox, PlayStation, Nintendo, or several platforms:** sign up at
  [Exophase](https://www.exophase.com/), link your accounts, make each
  platform's data public, then send your Exophase username.
- **Prefer not to link anything:** name three games you loved and one you
  didn't, or send screenshots.

## Privacy and limits

- The assistant reads public pages only, logged out. It never asks for API
  keys or passwords and never logs in to your accounts.
- Your full Steam library isn't readable without a login, so it works from
  your yearly Steam Replay reports, achievements, wishlist and recent activity.
- Some of the pages it reads are undocumented and can change without notice.
  When one stops working, the assistant falls back to the normal page, and the
  skill may need an update.
- Reading sites automatically may be restricted by their terms of use. Check
  the terms of the sites you connect.

## Repository layout

```
skills/
  game-assistant-workflow/SKILL.md         the main workflow
  game-assistant-getting-started/SKILL.md  first-time setup
bot/
  instructions.md                          the bot's instructions
  memory.md                                memory starter and progress template
INSTALL.md                                 steps for an agent installing this
```

## License

[MIT](LICENSE)

This project is not affiliated with or endorsed by Valve, Microsoft, Sony,
Nintendo, Exophase, xAI or any other company named here. All trademarks belong
to their owners.

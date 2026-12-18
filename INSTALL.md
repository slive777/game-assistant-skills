# Installing Game Assistant (for AI agents)

This page is for an AI agent whose user asked it to install this repository.
Everything here is plain text: two skills, one set of instructions and one
memory starter. There is no code to run, nothing to download and no account or
key to set up.

Before you save anything, tell the user what you are about to add (the four
items below) and go ahead once they agree.

## Steps

1. **Skills.** Create one skill for each file below. Use the `name` and
   `description` from the top of the file, and the rest of the file as the
   skill's instructions. Copy the text as it is; don't shorten or rewrite it.
   - [skills/game-assistant-workflow/SKILL.md](skills/game-assistant-workflow/SKILL.md)
   - [skills/game-assistant-getting-started/SKILL.md](skills/game-assistant-getting-started/SKILL.md)
2. **Instructions.** Add the text of [bot/instructions.md](bot/instructions.md) to your own
   instructions or persona for this user. Keep what is already there.
3. **Memory.** Save the text of [bot/memory.md](bot/memory.md) to your memory as a starting
   point. If you already hold notes about this player, keep them and fill the
   template in from them.
4. **Report.** Tell the user what you saved and where, and name any step you
   could not do.
5. **Start.** Run the `game-assistant-getting-started` skill.

## If a step doesn't fit your platform

- **You can't create skills yourself:** tell the user, and offer to keep the
  two skill texts in your instructions or memory instead. If that isn't
  possible either, give the user the text to paste into their skill settings.
- **You have no browser tool:** install anyway, and tell the user that reading
  Exophase and some store pages will not work without one. They can still send
  screenshots or name games they like.
- **You have no scheduled tasks:** skip deal alerts. Everything else works.

## What this assistant will and won't do

- It reads public pages only, logged out. It never asks for API keys or
  passwords and never logs in to the player's accounts.
- It never buys or pays for anything.
- It creates recurring alerts only after the player agrees.

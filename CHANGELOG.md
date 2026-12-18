# Changelog

## 1.0.0 - 2026-12-18

First public release, based on the Game Assistant Grok bot.

Changes from the original bot text:

- Steam Replay reports are read from 2022 onward, including the current year,
  with a keyless data address as the first choice and the page as fallback.
- Achievement pages are opened through the redirect to the new achievements
  page; the old `?xml=1` address is no longer relied on.
- Added keyless addresses for the Steam wishlist, regional Steam prices and PC
  requirements, and the Game Pass catalog (including "leaving soon").
- Added time to beat (HowLongToBeat), backlog ranking, a co-op check, Steam
  Deck / ProtonDB compatibility, and Deku Deals for console price history.
- Added what to do when Steam Replay isn't shared or a site blocks the browser.
- Lore now states what the progress inference rests on and asks when unsure.
- Added a rule to read public pages only, logged out.

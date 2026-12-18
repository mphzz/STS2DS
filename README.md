# Slay the Spire 2 DS

A Nintendo DS port of *Slay the Spire 2* (Early Access v0.111.1), written in C for [BlocksDS](https://blocksds.skylyrac.net/).
Game by Mega Crit. DS port by mphz.

**This is an unofficial fan project. It is not affiliated with or endorsed by Mega Crit.**
You need your own copy of Slay the Spire 2. No game assets are included in this repository.

## What works
- Characters: Ironclad, Silent, Regent, Necrobinder, Defect
- Three acts with bosses, elites, events, shops, rest sites, Ancients, potions and relics
- Ascension 0 to 10, saves and resume, music and sound volume settings
- Top screen shows the battlefield, bottom screen shows your hand (touch)
- Rules are ported from the game's own code and text, then tested on a PC build of the core

## Known gaps
- No epochs or unlocks; all content is available
- Maps differ from the PC game for the same seed (the port has its own RNG)
- A few approximations: Feral, Free Power, Storm/Subroutine chained autoplays, some long card texts are cut
- Elite and boss mid-fight music changes are not implemented
- Multiplayer-only cards are left out

## Building
See [docs/BUILDING.md](docs/BUILDING.md). In short: install BlocksDS, extract the data and art from
your own game files with the tools in `tools/`, then run `make`.

Core tests (PC, gcc): `make -C tests`

## Licence
Code and tools: MIT (see LICENSE). Slay the Spire 2 and everything extracted from it belong to Mega Crit.

# Slay the Spire 2 DS
 
A fan port of *Slay the Spire 2* (Early Access v0.111.1) to the Nintendo DS, written in C with BlocksDS.
 
> **Unofficial.** This is a fan project, not affiliated with or endorsed by Mega Crit. It was made out of love for the game. If you enjoy it, please buy and support [Slay the Spire 2](https://store.steampowered.com/app/2868840/Slay_the_Spire_2/).
 
![Slay the Spire 2 DS](docs/screenshot.png)
 
## Credits
 
- **Slay the Spire 2:** Mega Crit (game, art, music, sound and voices)
- **DS port:** mphz
- **Toolchain:** [BlocksDS](https://blocksds.skylyrac.net/) and the Wonderful Toolchain
 
## Features
 
| | |
|---|---|
| Characters | Ironclad, Silent, Regent, Necrobinder, Defect |
| Cards | 562 |
| Relics | 221 |
| Potions | 64 |
| Powers | 228 |
| Acts | Overgrowth or Underdocks, then Hive and Glory, with bosses, elites and Ancients |
| Ascension | A0 to A10 |
 
- Rules are ported from the game's own code and text, not from memory.
- Top screen is the battlefield, bottom screen is your hand and the touch map.
- Defect orbs sit in an arc over the character, front orb on the right, as in the game.
- Music and voice lines come from the game and change with the room, the boss and the Ancient.
- Separate music and sound-effect volume in Settings (START on the title screen).
- Autosave at Ancients and on the map, with Continue.
 
**Not in yet:**
- Epochs and unlocks (everything is available from the start)
- Maps match the game's rules but not its layout for the same seed
- Elite and boss mid-fight music changes
- Multiplayer-only cards
- A few rare card interactions are approximate (Feral, Free Power, chained Storm and Subroutine autoplays)
 
## Installing
 
You need a ROM built from your own copy of the game (see below), or a release ROM if one is posted.
 
1. Copy `sts2ds.nds` to your flashcart's SD card, or open it in an emulator.
2. Run it. Saves and settings are written to the SD card (`s2prefs.dat` and the save files), so keep the card writable.
3. On a flashcart, use one that supports DLDI. The music and voices are read from inside the ROM.
 
Tested in an emulator only. It has **not** been tested on real DS, DSi or 3DS hardware yet. Reports are welcome.
 
## Controls
 
| Where | Button | Action |
|---|---|---|
| Title | A / touch | Start run |
| Title | Y | Continue |
| Title | X / Up / Down | Change Ascension |
| Title | L / R | Choose Overgrowth or Underdocks |
| Title | START | Settings |
| Title | SELECT | Mute or unmute music |
| Combat | Touch / D-pad + A | Play a card, pick a target |
| Combat | L / R | Change target |
| Combat | X | End turn |
| Combat | Y | Powers panel |
| Combat | SELECT | Draw pile and deck |
| Combat | START | Relics and potions |
| Anywhere | B | Close or go back |
 
## Building
 
Generated files and the game's art, music and data are **not** in this repository. They are made from your own copy of the game.
See [docs/BUILDING.md](docs/BUILDING.md).
 
Core tests (PC, gcc): `make -C tests`
 
## License
 
The code and tools written for this port are MIT licensed (see `LICENSE`).
Slay the Spire 2, and all art, music, sound, text and data from it, belong to Mega Crit and are not covered by that licence. Please respect the creators.
 
## About
 
A Nintendo DS port of Slay the Spire 2 by mphz.
 

# Scarface: The World Is Yours for PS Vita

A free tool that builds the game for the PS Vita **from your own PS2 disc**. No game files are included: no game code, pictures, sounds or movies. Everything of the game is made on your PC, from your disc, for you alone.

**100 % free, always. No money and no donations of any kind are accepted: this is purely a fun project, made for the love of the game.** If anyone asks you to pay for it, it does not come from me.

Port by **TC**, with help from **Claude** (the AI assistant by Anthropic)

**Based on PS2RC by SandstoneDev**
https://github.com/SandstoneDev/PS2RC
Community: https://discord.gg/wV8x46ZTDu

## Disclaimer
**This is an unofficial, free, non-commercial fan project. It is not affiliated with, endorsed by, sponsored by or approved by Radical Entertainment, Sierra Entertainment, Vivendi Games, Activision, Universal, Sony, or any other developer, publisher or rights holder of the game, the film or the consoles.**

- **Credit for the game** belongs to Radical Entertainment, who made it, to Sierra Entertainment and Vivendi Games, who published it, and to everyone who worked on it. Thank you for a great game.
- **All rights stay with their owners.** Scarface: The World Is Yours, its names, characters, story, art, music and trademarks belong to their respective owners. The names are used here only to say what this tool works with. PlayStation, PS2 and PS Vita are trademarks of Sony Interactive Entertainment.
- **No game files are included.** This page and the download have no disc image, no game program, no pictures, sounds, music or movies from the game, and no ready-made VPK. It is a build tool plus the port's own code, and it does nothing without your own disc image.
- **You need your own legal copy.** Use an image of a disc you own, and follow the law where you live. Do not ask here for disc images, VPKs or data folders, and do not post links to them.
- **Keep what you build to yourself.** The VPK and the data folder are made from your disc. Never share, upload or sell them.
- **No warranty.** You use this at your own risk.

**Rights holders:** if you have a concern about anything here, please open an issue on this page.

## How it works
The tool makes the whole game on your PC **from your own copy**: the game code, the movies, the pictures and the data folder all come from your disc image. The download holds only the build tool and the code of this port.

## Download
Get `Scarface_Vita_1.00_TC.zip` from the **[Releases page](../../releases)**.

## You need
- An image (.iso) of your own disc: the **USA version, SLUS-21111, version 1.00**. Other versions are refused.
- Windows 10 or 11, 64 bit, with internet for the first run and about **10 GB** free space.
- A PS Vita or PS TV that runs homebrew, with about **4 GB** free on the memory card.
- On the Vita: `libshacccg.suprx` in `ur0:data/`. Many homebrew games need it, so you may have it already. If not, the free app [ShaRKBR33D](https://github.com/Rinnegatamante/ShaRKBR33D/releases) by Rinnegatamante puts it there for you: install it, start it once, done.

## Install these two plugins first
This port was made and tested with **both of them**. Without them it has not been tested, so expect it to run slower.

| Plugin | Made by | What it does |
|---|---|---|
| **[lolita500](https://store.brewology.com/vita/ahomebrew.php?brewid=761)** | **teakhanirons** | runs the CPU at 500 MHz ([source](https://github.com/AuroraWright/lolita500)) |
| **[CapUnlocker](https://github.com/GrapheneCt/CapUnlocker/releases)** | **GrapheneCt** | opens the 4th CPU core |

Huge thanks to both of them. The plugins are not in the download: get them from the links above.

1. Copy `lolita500.skprx` and `CapUnlocker.skprx` to `ur0:tai/` with VitaShell.
2. Open `ur0:tai/config.txt` and add these two lines right under the line `*KERNEL` that is already there:
   ```
   ur0:tai/lolita500.skprx
   ur0:tai/CapUnlocker.skprx
   ```
3. Restart the Vita.

> [!WARNING]
> **lolita500 is an overclock, and it is always on, in everything you run.** That means more heat and a battery that empties faster, and it is at your own risk. To switch it off, remove its line and restart the Vita.

## Build it
1. Unpack the zip to a short place with plain letters, for example `C:\Scarface`. Not the desktop, not OneDrive.
2. Drop your `.iso` on **DROP YOUR ISO HERE.bat**. If Windows shows a blue window: *More info*, *Run anyway*.
3. A page opens in your browser. Pick your own four pictures for the bubble, or just press Save for plain ones. Nothing is uploaded. Sizes are below.
4. Leave it alone until it says **DONE**. That can take from 15 minutes to an hour, depending on your PC. If you stop it, start it again: it goes on where it was.
5. **Your finished files** are in the new folder `Scarface_Vita`, inside the folder you unpacked: `Scarface.vpk` and the folder `data`. A window with them opens by itself, maybe behind your other windows.

### Pictures for the bubble
Any JPG or PNG works, in any size. The tool resizes and crops it, and you can move and zoom it on the page. For the sharpest result use these sizes or larger ones of the same shape:

| Picture | Best size |
|---|---|
| Bubble (shown round) | 128 x 128 |
| Page background | 840 x 500 |
| Start button | 280 x 158 |
| Loading picture | 960 x 544 |

## Put it on the Vita
> [!IMPORTANT]
> **The folder on the Vita must be named exactly `SCARPS2`.** It is the only place the game looks for its files:
> ```
> ux0:data/SCARPS2/
> ```

1. Install `Scarface.vpk` with VitaShell.
2. Copy everything **inside** the `data` folder to `ux0:data/SCARPS2/`. It has to look like this:

```
ux0:data/SCARPS2/disc
ux0:data/SCARPS2/movies
ux0:data/SCARPS2/discmap.txt
ux0:data/SCARPS2/iso_meta.bin
```

3. Start the game. The first start takes longer.

## What is new in this port
- Big shootouts come in waves, with tougher enemies
- Gang fights are sieges: hold out until the leader shows up
- New explosions
- Sharper textures for Tony, his outfits, the guns and the view over Miami
- A HUD and control pages made for the Vita

## If something goes wrong
- The tool says **STOPPED** and why. The details are in `Scarface_Vita\work\build.log`.
- The game stops by itself: look for `ux0:data/SCARPS2/crash.txt`. If the Vita shows its own error screen, there is a file `psp2core...` in `ux0:data/`.
- Open an [issue](../../issues), say where you were in the game, and attach the `build.log` or `crash.txt`. **Never attach the VPK or anything from the data folder.**

## Credits
- **TC**: maker of the port. The idea, the direction, the design choices and all testing on the real Vita
- **Claude**, the AI assistant by [Anthropic](https://www.anthropic.com): helped throughout with the code, bug hunting, speed work, PC testing and these texts. (Anthropic did not make this port and does not endorse it.)
- **[SandstoneDev](https://github.com/SandstoneDev/PS2RC)**: PS2RC, which this port is based on
- **teakhanirons** (lolita500) and **GrapheneCt** (CapUnlocker): the two plugins
- **Radical Entertainment**: the game itself

The full list and the licences are in the download.

## Please
**Never share the VPK or the data folder.** They are made from your disc. This port is free, always: if you paid for it, you were cheated.

This is an unofficial fan project: see the [Disclaimer](#disclaimer). The full credits and licences are in the download.

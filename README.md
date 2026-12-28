# Scarface: The World Is Yours for PS Vita

A free tool that builds the game for the PS Vita **from your own PS2 disc**. No game files are included: no game code, pictures, sounds or movies. Everything of the game is made on your PC, from your disc, for you alone.

Port by **TC**

**Based on PS2RC by SandstoneDev**
https://github.com/SandstoneDev/PS2RC
Community: https://discord.gg/wV8x46ZTDu

## How it works
The tool makes the whole game on your PC **from your own copy**: the game code, the movies, the pictures and the data folder all come from your disc image. The download holds only the build tool and the code of this port.

## Download
Get `Scarface_Vita_1.00_TC.zip` from the **[Releases page](../../releases)**.

## You need
- An image (.iso) of your own disc: the **USA version, SLUS-21111, version 1.00**. Other versions are refused.
- Windows 10 or 11, 64 bit, with internet for the first run and about **10 GB** free space.
- A PS Vita or PS TV that runs homebrew, with about **4 GB** free on the memory card.
- On the Vita: `libshacccg.suprx` in `ur0:data/`.

## Install these two plugins first
This port was made and tested with **both of them**. Without them it has not been tested, so expect it to run slower.

| Plugin | Made by | What it does |
|---|---|---|
| **[lolita500](https://store.brewology.com/vita/ahomebrew.php?brewid=761)** | **teakhanirons** | runs the CPU at 500 MHz ([source](https://github.com/AuroraWright/lolita500)) |
| **[CapUnlocker](https://github.com/GrapheneCt/CapUnlocker/releases)** | **GrapheneCt** | opens the 4th CPU core |

Huge thanks to both of them. The plugins are not in the download: get them from the links above.

## Build it
1. Unpack the zip to a short place with plain letters, for example `C:\Scarface`. Not the desktop, not OneDrive.
2. Drop your `.iso` on **DROP YOUR ISO HERE.bat**. If Windows shows a blue window: *More info*, *Run anyway*.
3. A page opens in your browser. Pick your own four pictures for the bubble, or just press Save for plain ones. Nothing is uploaded. Sizes are below.
4. Leave it alone until it says **DONE**. That can take from 15 minutes to an hour, depending on your PC. If you stop it, start it again: it goes on where it was.

### Pictures for the bubble
Any JPG or PNG works, in any size. The tool resizes and crops it, and you can move and zoom it on the page. For the sharpest result use these sizes or larger ones of the same shape:

| Picture | Best size |
|---|---|
| Bubble (shown round) | 128 x 128 |
| Page background | 840 x 500 |
| Start button | 280 x 158 |
| Loading picture | 960 x 544 |

## Put it on the Vita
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

## Please
**Never share the VPK or the data folder.** They are made from your disc. This port is free, always: if you paid for it, you were cheated.

This is an unofficial fan project, not connected to or endorsed by the makers or rights holders of the game. The full credits and licences are in the download.

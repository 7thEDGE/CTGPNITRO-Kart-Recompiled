# CTGP NITRO Kart Recompiled

**A native PC port experiment of the European Mario Kart DS, made by static recompilation — no emulator.**

## What it is

Instead of emulating a Nintendo DS, the game's own code (for both of the DS processors, the ARM9 and the ARM7)
is translated into C and compiled into a normal Windows program. Around it, a small "runtime" does the job of the
console: memory, interrupts, timers, the 2D and 3D graphics engines, sound, saving and controls.

Because it runs natively, it can go beyond the original:

- **3D at 2×, 3× or 4× resolution** — menus and HUD stay pixel-perfect like on the DS
- **Up to 240 fps** — in-between 3D frames are generated while the game logic stays at 60
- **Full screen with both screens side by side**, or the top screen big with the touch screen small beside it (16:9)
- **3D on the graphics card** — same image, much less CPU
- **PS5, PS4 and Xbox controllers**, and your **PC microphone** for Balloon Battle
- **In-game settings menu** (F1 or L3 + R3): graphics, controllers, audio, name, language, FPS counter
- **Its own launcher** in English, Spanish, French, German and Italian

## What you will need

- Windows 10 or 11 (64-bit)
- A dump of **your own** European *Mario Kart DS* cartridge (game code `AMCP`).
  **The game is not and will never be included here.**

|  | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit | Windows 11 64-bit |
| **Processor** | 4 cores (Intel Core i5-4590 / AMD Ryzen 5 1500X) | 8 cores or more (Intel Core i7-8700 / AMD Ryzen 7 3700X) |
| **Memory** | 4 GB RAM | 8 GB RAM |
| **Graphics** | Any graphics card with OpenGL (integrated is fine) | Any graphics card with OpenGL (integrated is fine) |
| **Storage** | 1.5 GB free space | 1.5 GB free space |
| **Network** | Internet connection the first time (about 200 MB of downloads) | Broadband Internet connection |
| **Other** | | Controller (PS5, PS4 or Xbox) and microphone for Balloon Battle |

The 3D is drawn by the processor, so the processor matters much more than the graphics card.
The first time you press PLAY, the launcher translates and compiles the game on your PC:
it takes about 5 minutes with 8 cores (longer with fewer). After that the game starts instantly.
These figures are estimates: so far it has been tested on an Intel Core i7-14700KF with 32 GB of RAM.

## Disclaimer

Fan project **not affiliated with Nintendo**. *Mario Kart* and *Nintendo DS* are trademarks of Nintendo.

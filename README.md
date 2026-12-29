# Mega Man X3: Zero Project + FinalMixMods

Zero's eight saber techniques from [X3 Final Mix](https://github.com/finalmixmods/X3_finalmix), now in justin3009's [Zero Project v4.8](https://github.com/justin3009/MMX3-ZeroProject). The newest version, 1.6, is mostly fixes: the hidden lab, the item map, the weapon screen, and a crash with the Ride Armors. What changed in each version is in [PATCH_NOTES.md](PATCH_NOTES.md).

**Made compatible and improved by [@csmegamanhackfan5921](https://www.youtube.com/@csmegamanhackfan5921).**

This repository contains a patch, not the game. To play, you need your own legally obtained copy of **Mega Man X3 (USA)** for the SNES. No ROMs are provided or linked here.

## 1. Check your ROM

The patch only works on Mega Man X3 (USA), unheadered, 2 MB (2,097,152 bytes):

- CRC32: `FA0FE671`
- SHA-1: `b226f7ec59283b05c1e276e2f433893f45027cac`

If your file is 2,097,664 bytes, it has a 512-byte header. Remove the header first (Rom Patcher JS has a "remove header" option).

Use the original game, not a Zero Project ROM or an older version of this hack. Zero Project v4.8 is already part of this patch.

## 2. Apply the patch

Download `MMX3_ZeroProject_FinalMixMods_v1.6.bps` from the [Releases](../../releases) page, then use one of these:

### In your browser (easiest)

1. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
2. For **ROM file**, choose your Mega Man X3 ROM. The page shows its CRC32, so you can check step 1 here.
3. For **Patch file**, choose `MMX3_ZeroProject_FinalMixMods_v1.6.bps`.
4. Click **Apply patch** and save the new file.

### On your computer

1. Download [Flips](https://github.com/Alcaro/Flips) (Windows, Linux; Mac users can use Rom Patcher JS).
2. Open Flips and click **Apply Patch**.
3. Pick `MMX3_ZeroProject_FinalMixMods_v1.6.bps`, then your ROM.
4. Choose where to save the patched game.

The patched game is 4 MB (4,194,304 bytes) with CRC32 `37E73971`. Keep your original ROM. Patching makes a new file and doesn't change the original.

Your saves from older versions still work. If your emulator doesn't find them, rename the save file to match the new game file.

## 3. Pick an emulator

Mega Man X3 uses the Cx4 chip, so use an emulator that supports it:

- **snes9x** (this release was tested on it)
- **BizHawk** (what @csmegamanhackfan5921 tests on)
- **Mesen**
- **RetroArch**, with the snes9x core

On **bsnes**, the game may need the manifest file from the [Zero Project page](https://github.com/justin3009/MMX3-ZeroProject).

## 4. Controls

These are the default buttons: **B** jumps, **A** dashes, **Y** attacks.

| What | How |
|---|---|
| Start as Zero or X | **Select** on the title screen |
| Swap X and Zero | **Select** in a stage |
| Zero's saber combo | **Y, Y, Y** on the ground. **Y** in the air is an air slash |
| Zero's saber techniques | See step 5 |
| Zero's saber or buster | **R** switches. In buster mode **Y** fires and charges the buster, and the techniques on **X** still work |
| Zero's Maverick weapons | In buster mode, pick one with **L** or in the pause menu, and fire it with **Y**. They use weapon energy |
| X's weapons | **L** and **R** change weapons. With the helmet, use **R**, or **L** while you're moving |
| X's item map | With the helmet, stand still and press **L**. **Y** closes it. It works in the eight Maverick stages |
| X's chips | In the pause menu, press **Down** on EXIT, pick a chip with **Left** and **Right**, and press **Y**. Not in boss rooms |
| Save | The save screen comes up after you beat a stage (20 files, no passwords) |
| Load | **Load Game** on the title screen |

## 5. Zero's saber techniques

Get a Maverick's weapon to unlock its technique. Techniques use no weapon energy.

| Technique | Japanese name | Name in the menu | Buttons | What it does |
|---|---|---|---|---|
| Triad Thunder | Mozu Otoshi (百舌落とし) | MOZU O. | **Down + Y** | A low slash that turns into a rising uppercut |
| Ray Splasher | Sanrensai (三連砕) | SANREN | **Up + Y** | A triple slash on the spot |
| Parasitic Bomb | Uzumakizan (渦巻斬) | UZUMAKI | **Dash + Y**, ground or air | Three rolling slashes. Hold **Y** to keep going, even across gaps |
| Acid Burst | Kaikijin (回帰刃) | KAIKIJIN | **X** | Throws the saber out, and it comes back |
| Tornado Fang | Mutekizan (無敵斬) | MUTEKI | **Dash + X**, ground or air | A dashing thrust. He can't be hurt during it |
| Spinning Blade | Shousenpuu (昇旋風) | SHOUSEN | **Up + X**, ground or air | A spinning slash that carries him up. Hold **X** to keep rising |
| Gravity Well | Genkisen (元気泉) | GENKISEN | **Down + X** | Stabs the saber into the ground and sends dust waves both ways |
| Frost Shield | Hyoutotsu (氷突) | HYOU T. | **Down + X** in the air | A straight dive, saber first. Leaves an ice spike where he lands |

For the two dash moves, hold **A** first, then press **Y** or **X**. Pressing both at the same time gives you a different move.

After you beat a Maverick, the weapon screen shows the new technique's name and buttons, and Zero does the move. The pause menu lists the buttons too.

### Boss weaknesses

A technique does its weapon's own damage, often just 1 per hit on a Maverick. But each Maverick is weak to one of them, and that one does more than a normal slash:

| Technique | Boss weak to it | Damage per hit | A normal slash |
|---|---|---|---|
| Triad Thunder | Crush Crawfish | 7 | 5 |
| Ray Splasher | Gravity Beetle | 8 | 6 |
| Parasitic Bomb | Blizzard Buffalo | 6 | 4 |
| Acid Burst | Tunnel Rhino | 6 | 4 |
| Tornado Fang | Volt Catfish | 7 | 5 |
| Spinning Blade | Neon Tiger | 6 | 4 |
| Gravity Well | Blast Hornet | 6 | 4 |
| Frost Shield | Toxic Seahorse | 7 | 5 |

Gravity Beetle is also weak to Parasitic Bomb. If a weapon can't hurt a Maverick at all, its technique does a normal slash's damage.

### Glow boosts

Three of the moves power Zero up for 5 seconds. A new boost replaces the one before it.

| Technique | Glow | Boost |
|---|---|---|
| Triad Thunder | Purple | 50% more damage |
| Acid Burst | Green | Half damage taken |
| Ray Splasher | White | Spikes can't hurt him |

## 6. Dr. Cain's hidden lab

In the intro stage, right after the fight with Mac, there's a tall shaft with a small HQ sign on the right wall. Shoot or slash the wall there, then hold **Right** to go in. Mosquitus is waiting inside. If you beat him, X gets the Z-Saber and Zero gets a better buster, right from the start of the game.

## Troubleshooting

- **"Checksum mismatch" or the patch won't apply:** your ROM is a different version (such as the Japanese Rockman X3 or a re-release), it still has a header, or it's already patched. The patch only works on the original, unheadered USA version.
- **Black screen or the game won't start:** your emulator may not support the Cx4 chip. Try one of the emulators listed above.
- **A technique doesn't come out:** you need that Maverick's weapon first. Without it, the **Y** techniques are a plain slash and the **X** techniques do nothing. In the air, only Parasitic Bomb, Tornado Fang, Spinning Blade and Frost Shield work.

## Credits

- **Made compatible and improved by:** [@csmegamanhackfan5921](https://www.youtube.com/@csmegamanhackfan5921)
- **Saber techniques:** FinalMixMods ([X3 Final Mix](https://github.com/finalmixmods/X3_finalmix))
- **Zero Project v4.8:** [justin3009](https://github.com/justin3009/MMX3-ZeroProject)
- **Item map, chip menu, X's walking shots, the double jump spin, and most of the changes in 1.6:** Project Xtreme (Saber Project 1.0.5 and 1.0.6) by syketohn and team, ported by @csmegamanhackfan5921
- **Hidden lab:** from FinalMixMods' X3 Final Mix v0.34. The Mosquitus fight and the rewards are by @csmegamanhackfan5921
- **Three-hit combo and air slash:** Saber Project 1.0.1 (syketohn, WATTPADWARROIR, kensuyjin33; sprites by Patrick2002)
- **Technique sprites:** hansungkee, kensuyjin33

The saber technique code in `source/` is by FinalMixMods, under the MIT license in that folder. Zero Project, the Saber Project and the port belong to their authors.

---

Mega Man X3 © CAPCOM CO., LTD. This is a free fan project, not affiliated with or endorsed by Capcom. Support Capcom by buying the official release: Mega Man X3 is included in Mega Man X Legacy Collection.

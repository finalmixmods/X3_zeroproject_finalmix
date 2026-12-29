# Mega Man X3: Zero Project + FinalMixMods 1.6

What this version adds to justin3009's **Zero Project v4.8** for Mega Man X3 (USA). Made compatible and improved by **@csmegamanhackfan5921**, from the saber techniques in FinalMixMods' **X3 Final Mix**.

## Fixed in 1.6

By FinalMixMods:

- **Hidden lab, after losing:** when you went back in, the background was scrambled and Mosquitus looked broken. Both are fixed.
- **Hidden lab, X's colors:** after Dr. Cain's gift, X's saber was blue and his charged shot was green. He keeps his own colors now.
- **Item map:** items are gold stars, like the list under the map says. They were red squares, the same as the boss.
- **Weapon screen:** Zero shows every new move in full and lands again. Before, moves that go up or down were cut short, and he was left hanging in the air.

By @csmegamanhackfan5921, most of them from Project Xtreme 1.0.6:

- **Ride Armors:** the game could crash when one fell into a pit.
- **Tunnel Rhino:** his charge no longer drags Zero up into the air when it hurts him.
- **Blizzard Buffalo** no longer turns around and rams the wall when you jump at him.
- **Zero's health bar** stays red after a boss explodes. It turned blue.
- **Weapon screen:** Frost Shield shows the right move (it showed Gravity Well), and Zero is black there when he wears the Black Armor.

## Changed in 1.6

By @csmegamanhackfan5921, from Project Xtreme 1.0.6:

- **Tornado Fang:** Zero can't be hurt during the whole dash again. In 1.5 it was only the first 8 frames.
- **Zero's health** is the same as X's now. He starts with 16 instead of 20, and New Game+ starts with 32 instead of 36. Heart Tanks add 2, as before.
- **X's weapons** only use half the energy while the Helmet Chip is on. The helmet alone used to be enough.
- **Chips** can't be changed in boss and sub boss rooms.

## Credits we missed in 1.5

@csmegamanhackfan5921's new notes say where some of the 1.5 features come from:

- The item map, the chip menu, X's walking shots and the double jump spin are from **Project Xtreme (Saber Project 1.0.5) by syketohn and team**. He ported them.
- The hidden lab started in FinalMixMods' X3 Final Mix v0.34. The Mosquitus fight and the rewards are his.

## 1.6: tested in the emulator

On snes9x:

- The lab as X and as Zero: 30 visits, the first time, after losing, and after leaving and coming back. The background and Mosquitus were right every time.
- A walk from the Mac fight into the lab without losing a life: the same pictures as before, frame by frame.
- All eight weapon screens, with and without the Black Armor.
- The item map in all eight stages, and the chips in the stages and in boss rooms.
- Beating all eight Mavericks as Zero: the health bar stays red.
- Every technique on all eight Mavericks: the same damage per hit as in 1.5.
- Hell Crusher, Hotareeca and Worm Seeker: 8 slashes each.
- All four Ride Armors, as X and as Zero: calling them, getting in and out, and about 27 minutes of random buttons.
- Starting from power-on, starting all eight stages, and loading a save from 1.5.
- About five and a half hours of random buttons in the stages, the intro, the lab and the Maverick fights: no crash, no freeze, and never more than one slash at once.

Not covered: the Doppler and Sigma stages, and the fights with Bit, Byte and Vile. The crash with the Ride Armor and Tunnel Rhino's charge were tested by @csmegamanhackfan5921, not by us. Not tested on real hardware.

## 1.6: how

- `build_v1.6/MMX3_ZeroProject_FinalMixMods_v1.6.bps` goes from the original Mega Man X3 (USA) to this version in one step (CRC32 `37E73971`).
- It's @csmegamanhackfan5921's version from 29 December (CRC32 `DC1922F9`) with four fix files on top. They're in [source](source/README.md).

## New in 1.5: Dr. Cain's hidden lab

Everything under "New in 1.5" and "Changed in 1.5" was put together by @csmegamanhackfan5921.

- **Where:** in the intro stage, right after the fight with Mac. The next room is a tall shaft with a small HQ sign on the right wall. Shoot or slash the wall there, then hold **Right** to go in.
- **The fight:** Mosquitus is after Dr. Cain. He has 32 health. If you lose, you start again in the shaft.
- **The reward:** X gets the Z-Saber, which normally comes much later, in the Doppler stages. Zero's buster gets better too: the second shot of a full charge turns into four spinning shots. You get both, whoever you play as.
- After the fight, your health slowly refills in the lab. Hold **Left** to leave. You can come back, and there's no second fight.

## New in 1.5: for X

- **Item map at any time.** With the helmet, stand still and press **L**. It shows where you are, items, bosses, sub bosses and Ride Armors. NIGHTMARE is the Bit or Byte room and UNKNOWN is the way to Vile, while they can still show up. **Y** closes it. The map no longer opens by itself when a stage starts.
- With the helmet, **L** only changes weapons while X is moving or in the air. **R** always does.
- **Chips in the pause menu.** Press **Down** on EXIT, pick a chip you own with **Left** and **Right**, and press **Y** to switch to it. With the golden armor, you can turn each of the four on or off. HYPER C. is in the weapon list only while its chip is on.
- **X keeps walking while he fires his charged shots.** Before, he stopped.

## New in 1.5: for Zero

- **A spin for the double jump.**
- **Maverick weapons in buster mode.** Switch to the buster with **R**, pick a weapon with **L** or in the pause menu, and fire it with **Y**. They use weapon energy, and he can't charge them.
- **Buttons in the pause menu.** In saber mode, each technique's buttons are listed under its name. In buster mode, the menu lists the weapons and their energy.
- **Opening scene:** if you start as Zero, there are more explosions where X shoots the helicopter.

## Changed in 1.5

- **Techniques do their weapon's own damage now,** to enemies and bosses. On a Maverick that's often just 1 per hit, where a normal slash does 4 to 6. If the weapon can't hurt him at all, the technique does a normal slash's damage. Tougher enemies can survive a technique too.
- **A boss's weakness still does the most damage,** the same 6 to 8 per hit as in 1.3 (see the table there).
- The air slash and the third hit of the combo no longer do 1 extra damage to bosses. Because of that, Hotareeca takes 8 slashes now, up from 7.
- **Tornado Fang:** Zero can't be hurt in the first 8 frames of the dash. Before, it was the whole dash.
- The ice spike from Frost Shield does 3 damage to Toxic Seahorse and Bit, down from 6.
- The safety check that frees Zero from stuck invincibility no longer cuts in while he's hurt or dying.

## Fixed in 1.5

By FinalMixMods:

- **Pick-ups:** Zero no longer falls to pieces when he picks up health or energy during a normal slash. That happened in every version since 1.0.
- **Double jump:** on snes9x, Zero nearly disappeared during the new spin, and its start flickered.
- **Frost Shield:** its shot looked garbled when you changed weapons and came back to it, for X and for Zero.
- **Bit and Byte:** the game picks one of them for each stage again. In the new version it stayed with the same one unless you opened the item map, and after beating him you didn't see the other until seven Mavericks were beaten.
- The fixes from 1.2, 1.3 and 1.4 are all in: sub bosses, boss weaknesses and broken slashes.

## 1.5: tested in the emulator

On snes9x:

- The lab as X and as Zero: the fight, the reward, leaving and coming back, then the intro boss, the save screen and the pause menu in the next stage. As Zero, also the way there from a new game.
- The item map in all eight stages, and the chips, with and without the golden armor.
- All eight weapons as Zero, and all his techniques in saber and buster mode.
- Every technique on all eight Mavericks: the damage per hit.
- Hell Crusher, Hotareeca and Worm Seeker: 8 slashes each.
- About 5,300 attacks on Mavericks and enemies: never more than one slash at once.
- Pick-ups during every kind of move.
- The weapon screens: the same pictures as in 1.4.
- Starting from power-on, starting all eight stages, saving and loading. A save from 1.4 loads too.
- About four and a half hours of random buttons in the eight stages, the intro and the lab: no crash, no freeze.

Not covered: the Doppler and Sigma stages, the fights with Bit, Byte and Vile, and the Ride Armors. Not tested on real hardware.

## 1.5: how

- One step from the original Mega Man X3 (USA), the same way as 1.6 (CRC32 `B022D66E`).
- It's @csmegamanhackfan5921's "New Lab" version (CRC32 `A073B463`) with our fixes on top. In [source/newlab_fix.asm](source/newlab_fix.asm), 1 to 5 are from 1.5.

## Fixed in 1.4: broken slash pictures

- **Slashes no longer break into pieces.** When a slash hit something right as it started, the game made extra slashes on top of it, up to nine at once, and the picture broke up for a few frames. Spinning Blade and Parasitic Bomb did this the most. Now there is only one slash at a time.
- **Moves play all the way through when they hit a boss.** Acid Burst keeps spinning, Gravity Well's blade goes down with Zero, and Tornado Fang's blade stays in front of him. Before, the slash froze when it hit.
- **The plain slash** broke up the same way when Tunnel Rhino's drills blocked it. That's fixed too.

Damage per hit is the same as in 1.3. You may notice one difference on Tunnel Rhino: a slash that his drills block now stays blocked. Before, one of the extra slashes could get through.

## 1.4: tested in the emulator

On snes9x, with the same button presses in 1.3 and 1.4:

- 2,887 enemies destroyed with the techniques, and no broken slash after any of them. In 1.3 it was 522 of 2,943.
- About 7,000 attacks on the Mavericks, the sub bosses and enemies from all eight stages: the same damage per hit.
- Hell Crusher, Hotareeca and Worm Seeker take as many slashes as before (8, 7 and 8).
- X plays exactly the same, with and without the Z-Saber.
- The weapon screens, saving and loading, starting from power-on, and about 40 minutes of random buttons across the eight stages: no crash, no freeze.

Not covered: the Doppler and Sigma stages, Bit, Byte and Vile, and the Ride Armors. Not tested on real hardware.

## 1.4: how

- One step from the original Mega Man X3 (USA), the same way as 1.5 (CRC32 `6E60EC7F`).
- The code is in [source/slash_fix.asm](source/slash_fix.asm).

## Fixed in 1.3: boss weaknesses

The technique a boss is weak to now does more damage than Zero's other moves. In 1.1 and 1.2 it did less (2 or 3 per hit). It does 2 more than a normal hit now, or the weapon's own damage if that's higher.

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

- Gravity Beetle is weak to Parasitic Bomb too.
- Other bosses with a weakness get the same bonus. For example, Hell Crusher takes 6 from Spinning Blade, up from 2.
- Bit, Byte and Vile still take a fixed 6 from theirs.

## 1.3: tested in the emulator

On snes9x: every Maverick hit with his weakness and with Zero's other moves, about 13 minutes of random buttons across the eight stages (no crash, no freeze), the Hell Crusher fight, and saving and loading.

Not covered: the Doppler and Sigma stages, Bit, Byte and Vile, and the Ride Armors.

## 1.3: how

- One step from the original Mega Man X3 (USA), the same way as 1.4 (CRC32 `2FBCD26C`).
- The code is in [source/weakness_fix.asm](source/weakness_fix.asm).

## Fixed in 1.2: sub bosses

- **Hell Crusher** (Tunnel Rhino's stage) no longer dies in one slash. The saber was hitting him again on every frame of the swing. He now takes 8 slashes.
- **Hotareeca** (Toxic Seahorse's stage) no longer gets hit twice by each slash. He now takes 7.
- **Worm Seeker** takes 8 damage from the saber, down from 30, so he takes 8 slashes instead of 3. Zero's strongest buster shot shares that damage, so it's weaker on him too.

The three-hit combo still lands all three hits. The Mavericks and regular enemies are the same as in 1.1, and so are the known limits in 1.1.

## 1.2: tested in the emulator

On snes9x:

- Single slashes and moves on Hell Crusher, Hotareeca, Worm Seeker and Shurikein in their stages, and beating each one from full health.
- Hits on all eight Mavericks: the same damage as in 1.1.
- Starting the game from power-on, and about 20 minutes of random buttons across the eight stages: no crash, no freeze.
- Saving to a file, then loading it after a restart.

FinalMixMods also played this version by hand.

Not covered by the snes9x tests: the Doppler and Sigma stages, Bit, Byte and Vile, and the Ride Armors.

## 1.2: how

- One step from the original Mega Man X3 (USA), the same way as 1.3 (CRC32 `B87B4B6C`).
- The fix goes on top of @csmegamanhackfan5921's 1.1 game. Its code is in [source/subboss_fix.asm](source/subboss_fix.asm).

## New in 1.1: move demos and Japanese names

- **Move demos:** beat a Maverick, and on the weapon screen Zero does his new technique twice. Before, he only did a plain slash there.
- **Buttons on the weapon screen:** it now lists the technique's buttons, whether it works on the ground or in the air, and its glow boost if it has one (ATK UP, DEF UP or SPIKE GUARD).
- **Japanese names:** the weapon screen and the weapon menu now use each technique's Japanese name. The [README](README.md) has the full list. The menu no longer shows the buttons.

## Changed in 1.1: damage

- **Zero's saber does Zero Project's full damage again.** 1.0 had cut it to about a third. A normal hit on a Maverick now does 4 to 6, up from 2.
- **His strongest buster shot** is back to Zero Project's damage too.
- **Against bosses,** the air slash and the third hit of the combo do 1 extra damage (2 in 1.0).
- **Boss weaknesses:** a technique that a boss is weak to now does that weapon's own damage instead of a fixed 6. See the known limits below.

## Fixed in 1.1

- Zero's red armor no longer turns black when he slashes while glowing.

## Known limits in 1.1

- Fixed in 1.3: the technique a boss is weak to does less damage than Zero's other moves: 2 or 3 per hit, where the others do 4 to 6.
- On the weapon screen, Spinning Blade doesn't spin and Triad Thunder skips the uppercut. After the demos in the air, Zero stays up there instead of landing. It's only that screen: the moves work normally in the stages.
- Frost Shield's weapon screen also lists WATER RISER. The tests didn't find anything that it changes.
- Triad Thunder, Ray Splasher, Acid Burst and Gravity Well only work on the ground. Frost Shield only works in the air. The 1.0 notes also listed Tornado Fang as ground only. That was a mistake: it works in the air in both versions.

## 1.1: tested in the emulator

On snes9x:

- The weapon screen after each of the eight Mavericks.
- Every technique, the buster switch and its charge, the X and Zero swap, and the pause menu.
- Starting all eight Maverick stages from power-on, and about 40 minutes of random buttons across them: no crash, no freeze, and Zero never got stuck.
- The three glow boosts: how much each one does, and that it lasts 5 seconds.
- The armor color: 40 slashes while glowing, and it never turned black. In 1.0, 13 of the same 40 did.
- Saving to a file, then loading it after a restart. Saves from 1.0 load too.

@csmegamanhackfan5921 tests the game by hand in BizHawk.

Not covered by the snes9x tests: the Doppler and Sigma stages, Bit, Byte and Vile, and the Ride Armors. Not tested on real hardware.

## 1.1: how

- One step from the original Mega Man X3 (USA), the same way as 1.2. It makes the same game as @csmegamanhackfan5921's own patch, which goes on top of Zero Project v4.8 (CRC32 `1144B1DA`).
- His technical notes are in [source/PORT_NOTES.md](source/PORT_NOTES.md).

## New in 1.0: Zero's saber techniques

- **Eight techniques**, one for each Maverick weapon, each on its own buttons. There's no weapon to pick first. The full list is in the [README](README.md).
- **No weapon energy.** A technique is locked until you get that weapon. Without it, the Y techniques are a plain slash and the X techniques do nothing.
- **Bosses take extra damage** from the technique they're weak to.
- **Volt Catfish:** the Tornado Fang technique knocks him out of his electric attack, as the weapon does.
- **Crush Crawfish's stage:** the breakable platform also breaks to Parasitic Bomb, Gravity Well and Frost Shield.
- The weapon menu shows the buttons for each technique.

## New in 1.0: what's different from X3 Final Mix

- **Parasitic Bomb:** three rolls, on the ground and in the air. Hold **Y** to keep rolling. In the air he stays level, so he can cross gaps.
- **Spinning Blade:** hold **X** to keep spinning and rising.
- **Acid Burst:** the thrown saber flies a quarter further.
- **Frost Shield:** leaves an ice spike where he lands. It hurts enemies that touch it for 4 seconds, then shatters. A new dive replaces it.
- **Tornado Fang:** he can't be hurt during the dash, and he glows pink. The dash stops at walls and at bosses.
- **Gravity Well:** finishing an enemy with it adds a little energy to a sub tank.

## New in 1.0: glow boosts

- **Triad Thunder** (purple): 50% more damage.
- **Acid Burst** (green): half damage taken.
- **Ray Splasher** (white): spikes can't hurt him.
- Each one starts when the move ends and lasts 5 seconds. A new boost replaces the one before it.

## New in 1.0: three-hit combo and air slash

- From the Saber Project 1.0.1: **Y, Y, Y** on the ground, and **Y** in the air.
- **Regular enemies:** the whole combo does about as much as one slash did in Zero Project.
- **Bosses:** the third hit does 2 more damage.
- The air slash does 2 more damage to everything.

## New in 1.0: saber and buster on a button

- **R** switches Zero between his saber and his buster.
- His strongest buster shot is weaker than in Zero Project, because it shares the saber's damage.

## Changed in 1.0

- X and Zero can swap in a Bit or Byte room that has no fight.
- The extra Hyper Charge bar next to the Z-Saber icon in Zero's menu is gone.
- Zero stands still while on-screen text is showing.
- Zero can't attack in the scenes after a boss is beaten in the Doppler and Sigma stages.

## Known limits in 1.0

- Slashing while Zero is glowing can turn his red armor black. Only the color changes. It goes back with his next slash after the glow ends, or when you swap characters.
- Triad Thunder, Ray Splasher, Acid Burst and Gravity Well only work on the ground. Frost Shield only works in the air.

## 1.0: tested in the emulator

On snes9x:

- Every technique, the buster switch, the X and Zero swap, and the pause menu.
- All eight Mavericks, beaten as Zero.
- All eight Maverick stages with random buttons: no crash, no freeze, and Zero never got stuck.
- The three glow boosts: how much each one does, and that it lasts 5 seconds.
- Saving to a file, then loading it after a restart.

@csmegamanhackfan5921 tests the game by hand in BizHawk.

Not covered by the snes9x tests: the Doppler and Sigma stages, Bit, Byte and Vile, and the Ride Armors. Not tested on real hardware.

## 1.0: how

- One step from the original Mega Man X3 (USA), the same way as 1.1. The 1.0 game has CRC32 `7A30CBE9`.

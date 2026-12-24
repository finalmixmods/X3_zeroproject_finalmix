# Mega Man X3: Zero Project + FinalMixMods 1.0

What this version adds to justin3009's **Zero Project v4.8** for Mega Man X3 (USA). Made compatible and improved by **@csmegamanhackfan5921**, from the saber techniques in FinalMixMods' **X3 Final Mix**. Almost all of the changes are for Zero.

## New in 1.0: Zero's saber techniques

- **Eight techniques**, one for each Maverick weapon, each on its own buttons. There's no weapon to pick first. The full list is in the [README](README.md).
- **No weapon energy.** A technique is locked until you get that weapon. Without it, the Y techniques are a plain slash and the X techniques do nothing.
- **Bosses take extra damage** from the technique they're weak to.
- **Volt Catfish:** the Tornado Fang technique knocks him out of his electric attack, as the weapon does.
- **Crush Crawfish's stage:** the breakable platform also breaks to Parasitic Bomb, Gravity Well and Frost Shield.
- The weapon screen shows the buttons for each technique.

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
- Triad Thunder, Ray Splasher, Acid Burst, Tornado Fang and Gravity Well only work on the ground. Frost Shield only works in the air.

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

- `build_v1.0/MMX3_ZeroProject_FinalMixMods_v1.0.bps` goes from the original Mega Man X3 (USA) to this version in one step. It makes the same game as @csmegamanhackfan5921's own patch, which goes on top of Zero Project v4.8 (CRC32 `7A30CBE9`).
- His technical notes are in [source/PORT_NOTES.md](source/PORT_NOTES.md).

_Criminal Dawn_ has a unique gameplay loop compared to vanilla PAYDAY 2 where you start a run, play heists, gain points, and send checks. You can receive coins that can be spent to upgrade the safehouse, with each room upgrade also sending a check. Non-score goals also send a check upon reaching new heist milestones (beating the first heist for the first time, beating the second heist for the first time, etc).

To limit how far you can go, there's a custom **point of no return system**. Upon masking up, a point of no return will begin ticking for the remainder of the heist - this starts at 10 minutes, but extends each time you receive a progression item. After finishing a heist, the time remaining carries over into the next heist - if you had 3 minutes left, you'll still have 3 minutes left.

As you progress through a run the number of points you gain increases, but so does the difficulty. If you find the mod too easy or too hard, there are some adjustments you can make in the mod options (`Options > Mod Options > Criminal Dawn`):
- **Difficulty**: Adjusts the difficulty cap. Over your playthrough and as you progress through a run, the difficulty will inch closer towards the cap. Defaults to _Overkill_.
- **Mutator Mode**: Allows you to change how random mutators are applied, or if they should apply at all:
  - **Off:** No random mutators will generate. Cloaker Arrest, Friendly Fire (Hard+), and Winters' Shields (Death Wish+) will still be enabled.
  - **On:** Number of mutators will scale with heist number (1 mutator for first heist, 2 for second heist, etc).
  - **On + Scaling (default):** Number of mutators will also scale with items received in the same way as difficulty.
  - **Inverted Scaling:** Number of mutators will start maxed out (based on difficulty setting), but _decrease_ as you receive items.
- **Death Link**: Disabled by default. If enabled, a death link is sent to all other slots in the multiworld upon failing a heist. Received death links will take one down the next time you receive damage. Enabling the *lethal* option allows received death links to also send you into custody, if you have no downs left (this can be incredibly punishing!).
- **Infinite Time**: Enabled by default. Upon receiving all progression items the timer will be disabled. This makes it a lot easier to goal, but it kills all tension during the final heist (it's up to you to decide whether that's a good thing!).
- **Heist Toggles**: Allows you to enable or disable heists in each tier. You still need to own the DLC for a heist to be enabled, even if it's enabled in this menu. Stealth only heists are disabled by default.

Upon failing a heist, running out of time, or manually aborting the run, your build is reset. You can check your current build by clicking on skills or perks in the inventory, but you can also assign a keybind for it in the options to view your build at any time (`Options > Mod Keybinds > Criminal Dawn Upgrades`).

The number of progression items received doesn't just increase the amount of time you have per run. It also affects the following:
- Objective speed (drills, hacks, arbitrary timers).
- Starting difficulty.
- Starting mutators.

# Changes From Vanilla
- **Kickstarter** is guaranteed to repair drills on melee (50% chance in vanilla).
- If you get the associated skill, all drills are guaranteed to be auto restarters (max 30% chance in vanilla).
- Stamina has been removed.
- Remaining downs persist between heists. You restore one between heists.
- You come out of custody with no extra downs (all downs in vanilla).
- Doctor bags only restore one down (all downs in vanilla).
- Player base health has been slightly reduced to 200 (230 in vanilla).
- Lighter armours recover faster, while heavier armours take longer to recover:
  - **Two-Piece Suit:** 1s regen (affected by suppression).
  - **Lightweight Ballistic Vest:** 1.5s regen (affected by suppression).
  - **Ballistic Vest:** 2.5s regen (affected by suppression).
  - **Heavy Ballistic Vest:** 3.5s regen (affected by suppression).
  - **Flak Jacket:** 4.5s regen (ignores suppression).
  - **Combined Tactical Vest:** 6s regen (ignores suppression).
  - **Improved Combined Tactical Vest:** 7.5s regen (ignores suppression).
- **Tooth and Claw** (Hitman 9) isn't a fixed 1.5s armour regen on armour break - it's now half of your normal regen time, to a minimum of 1.5s.
- Enemy health is locked at **Overkill** values on all difficulties, with a lower headshot/crit multiplier (same as vanilla Normal/Hard).
- Enemy base damage is locked at **Hard** values, with some tweaks for problematic enemies to bring them in line.
  - Enemy damage fall-off/ramp-up values are based on **Overkill**/**Mayhem**.
- Friendly fire is enabled on Hard+, with the damage multiplier increasing by 100% on Very Hard and Overkill (total of 300% team damage).
- Cloaker cuffing is enabled by default, with a chance to be disabled on Very Hard+.
- Snipers don't have lasers on Mayhem+, and now fire tracers.
- Shields are replaced with Winters shields on Death Wish+.
- Enemies cannot penetrate player armour.
- Enemies cannot pick up bags.
- Enemy spawns have been reduced by ~25%.
- Assault breaks always last between 45 and 60 seconds (depending on how long the heist has been loud). Having a hostage forces the 60 second timer.
- Damage grace period only applies on armour break and duration varies with difficulty. Additionally, revive health is different per difficulty:
  - **Normal:** 2 second grace period, revived with 50% health (10% more than vanilla).
  - **Hard:** 1.5 second grace period, revived with 40% health (same as vanilla).
  - **Very Hard:** 1 second grace period, revived with 30% health (10% less than vanilla).
  - **Overkill:** 0.75 second grace period, revived with 25% health (15% less than vanilla).
  - **Mayhem:** 0.5 second grace period, revived with 20% health (10% more than vanilla).
  - **Death Wish:** 0.25 second grace period, revived with 15% health (5% more than vanilla).
  - **Death Sentence:** No grace period, revived with 10% health (same as vanilla).
- Dodge is no longer random, instead stacking for each shot you take until it exceeds 100%. With 25% dodge you will take 3 shots and then dodge 1, for example.
  - Each consecutive dodge also adds a stack of **entropy** (5% dodge penalty) to prevent insane dodge values from being untouchable. Entropy is reset upon taking damage.
- Sicario's smoke bomb now provides a fixed +50% dodge (unaffected by entropy and works with armour).
- **Agility Shield** (Sicario 7) restores 2 HP on dodge (restores all armour in vanilla).
- Damage taken cannot be reduced below 1.
- All unlockables are available by default (infamy, masks, weapon mods, etc).
- All bot boosts are available by default.
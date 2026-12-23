# Multiplayer Compatibility
**Make sure you launch the game with -steamMM in your launch options, or multiplayer won't work!**

As long as everyone that wants to play together connects to the same multiworld slot, you can play multiplayer just fine. Players on different slots can't crossplay due to potential issues with goal conflicts.

Because all it takes is connecting to the slot to play multiplayer, this means anyone else in the multiworld can join your game at any time if they wish! Get BKd and don't know what to do? Join the Payday lobby and help out!

# DLC Compatibility
All DLC that you verifiably own is accounted for by the mod, and the corresponding content is automatically added into the appropriate pools.

# Mod Compatibility
As long as it isn't a gameplay overhaul or a mod that adds new content (new weapons, new heists, etc) it should work fine! Custom weapons will probably be available from the start, and custom heists just won't appear at all.

The world has built in support for BigLobby, but in my testing it seemed a little unstable. I left it in as an option in the YAML since it *is* pretty neat, even if a little broken. I don't recommend it as a serious option though.

## HUD Compatibility
If a HUD adds a stamina bar, you will probably want to turn it off (stamina is disabled in Criminal Dawn).

The main issues you might come across are related to the assault ticker and hostage counters, as this mod makes some changes to them. If a HUD uses the default assault panel (or gives you an option to use the default assault panel), it will probably be fine!

Any info HUD will likely show incorrect values for certain stats as the mod uses some upgrades that are inaccessible in vanilla.

Below is a list of every HUD mod that I've tested, how well they work, and any additional steps needed.

**[MUI](https://modworkshop.net/mod/46681):** Works perfectly.  
**[HopHUD](https://modworkshop.net/mod/31306?tab=description):** Works perfectly.  
**[BL2HUD](https://modworkshop.net/mod/23623):** Works perfectly.  
**[Minimalist HUD Ultimate](https://modworkshop.net/mod/36309):** Works perfectly.

**[Enhanced Vanilla Hud](https://modworkshop.net/mod/43776):** Works perfectly.  
Stamina circle can be disabled at `HUD > Player HUD > Stamina Display`.  
**[HEVHUD](https://modworkshop.net/mod/27954):** Works perfectly. Can't disable stamina bar.

**[Warframe HUD](https://modworkshop.net/mod/36010):** Works perfectly, but some buffs may show incorrect values.  
**[PocoHud3](https://modworkshop.net/mod/40870):** Works perfectly, but some buffs may show incorrect values.  
**[VanillaHUD+](https://modworkshop.net/mod/25629):** Works perfectly, but some hudlist buffs may show incorrect values.  
Stamina circle can be disabled at `General HUD Panel Options > Player Panel > Show Stamina`.  

**[Void UI](https://modworkshop.net/mod/20997):** Works perfectly after disabling assault panel.  
**[CS HUD](https://modworkshop.net/mod/29734):** Works perfectly after disabling assault panel.  
`Components > Assault Panel`  
**[Hotline Miami Hud](https://modworkshop.net/mod/27294):** Works perfectly after disabling assault panel.  
`Hud Options > Assault Panel > Flashing Assault Panel`  
**[Restoration HUD](https://modworkshop.net/mod/28118):** Works perfectly after disabling assault panel, but first you have to turn the HUD on (why is it off by default???). Enable "Alpha HUD On/Off". Disable "Debug Stamina Indicator" and "Alpha Assault Tape".

**[PDTH HUD](https://modworkshop.net/mod/19900):** Works, but no assault indicator.  
Fixed by disabling "PDTH Style HUD Assault Corner", but ruins the aesthetic.  
**[Sora's HUD Reborn](https://modworkshop.net/mod/22152):** Works, but no assault indicator.  
Stamina bar can be disabled at `HUD Options > Activate the Stamina Bar`.  
**[HoloUI](https://modworkshop.net/mod/12501):** Works, but assault panel is broken.  
Easiest fix is disabling "Assault HUD" on the "Main" tab, though this looks out of place.  
Through various settings it's possible to replace the heist timer with the PONR timer, but it's a little jank.

**[Better Assault Indicator](https://modworkshop.net/mod/22712):** Doesn't work - hides hostage counter and no assault indicator.

# VR Compatibility
Untested. Feel free to give it a shot and tell me how it goes, but realistically it *should* work? The VR exclusive skill/perk bonuses are not part of this mod, but if QuickMenu works in VR then the mod should be fully playable.
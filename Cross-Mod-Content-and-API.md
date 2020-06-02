The Options do copy even modded projectiles from other mods, which is great. This comes with a cost, however. Due to a mod creator's unique way of coding projectile AI, the options may not behave properly if their AI and behavior are advanced, and may duplicate generated projectiles created by another friendly projectile, or even projectiles owned by the enemy.

This is why there are many filters if the projectile should be duplicated. As a default behavior, this mod requires both vanilla and modded projectiles to go through the filter if they can be duplicated or not. However, there is a way to bypass the filters. Read more to find out how.

As a mod creator, one might want to have the Options work well with their own mod's projectile. Below are ways on how to achieve this.

# Option Compatibility

It is highly unlikely that we will be able to support all existing mods. The more appropriate description for the task is it being impossible to complete.

If you one wants their mod's projectiles to be compatible with the Options, then they should take these items below in mind when implementing their projectile:

- Make sure the projectile is **active**. (`projectile.active = true;`)
- Make sure that your projectile is **not a Yo-yo**.
- Make sure the projectile is **not hostile**. (`projectile.hostile = false;`)
- Make sure the projectile is **friendly**. (`projectile.friendly = true;`)
- Make sure the projectile is **not an NPC projectile**. (`projectile.npcProj = false;`)
- Make sure the projectile **has damage**.
- Make sure the projectile **can deal critical damage**. (Melee, Ranged, Thrown and Magic)
- Make sure the projectile is **not a minion**. (`projectile.minion = false;`)
- Make sure the projectile is **not a trap**. (`projectile.trap = false;`)
- Make sure the projectile is **owned by the same player who generated the projectile**.

This mod offers an API for other mod creators through Mod.Call. Mod Creators can bypass the filters to outright allow a projectile to be duplicated no matter the circumstance. They can also ban the projectiles from being duplicated by the Options. Read on to find out more about this mod's API.

# "BanOptionRule"

If a mod creator's projectiles have an advanced AI or feature, and then suddenly, they are duplicating a lot of projectiles which causes lag with the Options (e.g. an Option duplicates 5 more!), then this function will be helpful.

This function will add an Ban Option Rule in the list that will be checked for Options Projectile Duplication ability. Adding a rule in the list *will ban that projectile from being duplicated*.

- *When to use:* Use this function to add projectiles that are:
  - Misbehaving in function (e.g. the Projectile has a limit on how much can exist in the world)
  - Duplicating a lot that can cause lag or crash (e.g. Vilethorn causes infinite duplication due to the nature of how it works)
  - Already overpowered. For balancing purposes.
- *Invoke #1:*&nbsp;&nbsp;&nbsp;`mod.Call("BanOptionRule", ItemID.BeesKnees, ProjectileID.BeeArrow);`
  - Use this for adding a **vanilla** weapon and projectile pair in the rule list.
  - Use this also for modded projectiles as long as the weapon and projectile integer type is known.
  - `args[0]`: Method name in `string`
  - `args[1]`: Weapon type in `int`
  - `args[2]`: Projectile type in `int`
- *Invoke #2:*&nbsp;&nbsp;&nbsp;`mod.Call("BanOptionRule", "ChensGradiusMod", "BeesKneesPlus", "BeeArrowPlus");`
  - Use this for adding a **mod** projectile in the rule list.
  - Make sure to use internal names and not the display names.
  - `args[0]`: Method name in `string`
  - `args[1]`: Your mod's Internal Name in `string`
  - `args[2]`: Weapon Internal Name in `string`
  - `args[3]`: Projectile Internal Name `string`
- *Where to put:* In your Mod's `Load()` override, or anywhere if weapon/projectile addition is dynamic and projectile integer types are known.
- *Returns:* `True` (Rule was added and will ban the weapon and projectile pair) or `False` (Rule already existing and already banned)

# "AllowOptionRule"

This function will add an Allow Option Rule in the list that will bypass any filters provided by the mod. Adding a rule in the list *will allow that projectile to be duplicated and ignore the other conditions, even if the said rule exists in the Ban Option Rule list*.

Please be warned that this may cause severe and exponential duplication according to how the projectile was coded.

- *When to use:* Use this function to add projectiles that are:
  - Not being duplicated (e.g. the Projectile does not pass the filters)
  - Limited to only being duplicated when holding certain equipment (e.g. Fallen Star projectiles can only be duplicated when a player is holding a Star Cannon, and Fallen Star projectiles naturally do not pass the filters)
- *Invoke #1:*&nbsp;&nbsp;&nbsp;`mod.Call("AllowOptionRule", ItemID.OnyxBlaster, ProjectileID.BlackBolt);`
  - Use this for adding a **vanilla** weapon and projectile pair in the rule list.
  - Use this also for modded projectiles as long as the weapon and projectile integer type is known.
  - `args[0]`: Method name in `string`
  - `args[1]`: Weapon type in `int`
  - `args[2]`: Projectile type in `int`
- *Invoke #2:*&nbsp;&nbsp;&nbsp;`mod.Call("AllowOptionRule", "ChensGradiusMod", "OnyxBlasterForce", "BlackBoltForce");`
  - Use this for adding a **mod** projectile in the rule list.
  - Make sure to use internal names and not the display names.
  - `args[0]`: Method name in `string`
  - `args[1]`: Your mod's Internal Name in `string`
  - `args[2]`: Weapon Internal Name in `string`
  - `args[3]`: Projectile Internal Name `string`
- *Where to put:* In your Mod's `Load()` override, or anywhere if weapon/projectile addition is dynamic and projectile integer types are known.
- *Returns:* `True` (Rule was added and will allow the weapon and projectile pair to bypass the filters) or `False` (Rule already existing)

# "AddCustomDamage"

This function will add **your mod's custom damage type** so that the Options may copy those projectiles as well! Please do note that the Custom Damage still falls in the filters listed above in Options Compatibility section.

- *When to use:* Use this function if you want to allow the Options to duplicate your projectiles with custom damage type.
- *Invoke #1:*&nbsp;&nbsp;&nbsp;`mod.Call("AddCustomDamage", "CalamityMod", "CalamityGlobalProjectile", "rogue");`
  - Use this if your projectile's custom damage type is in GlobalProjectile.
  - `args[0]`: Method name in `string`
  - `args[1]`: Your mod's Internal Name in `string`
  - `args[2]`: Your global projectile's Internal Name in `string`
  - `args[3]`: Your boolean variable name which determines the custom damage type in `string`
- *Invoke #2:*&nbsp;&nbsp;&nbsp;`mod.Call("AddCustomDamage", "ChensGradiusMod", "laser");`
  - Use this if your projectile's custom damage type is in ModProjectile.
  - `args[0]`: Method name in `string`
  - `args[1]`: Your mod's Internal Name in `string`
  - `args[2]`: Your boolean variable name which determines the custom damage type in `string`
- *Where to put:* In your Mod's `Load()` override.
- *Returns:* `True` (Custom Damage added for support) or `False` (Custom Damage is already supported)

# "BanCheck"

This function is for checking whether a projectile is in the Ban Option Rule list or not.

- *When to use:* This function is not really necessary, but it might help for debugging something.
- *Invoke:*&nbsp;&nbsp;&nbsp;`mod.Call("ProjectileBanCheck", item.type, projectile.type);`
- *Where to put:* Anywhere
- *Returns:* `True` if banned, `False` if not.

# "AllowCheck"

This function is for checking whether a projectile is in the Allow Option Rule list or not.

- *When to use:* This function is not really necessary, but it might help for debugging something.
- *Invoke:*&nbsp;&nbsp;&nbsp;`mod.Call("AllowCheck", item.type, projectile.type);`
- *Where to put:* Anywhere
- *Returns:* `True` if allowed to bypass filters, `False` if not.
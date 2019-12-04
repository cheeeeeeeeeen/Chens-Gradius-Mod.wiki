The Options do copy even modded projectiles from other mods, which is great. This comes with a cost, however. Due to a mod creator's unique way of coding projectile AI, the options may not behave properly, and may duplicate generated projectiles created by another friendly projectile, or even projectiles owned by the enemy.

This is why there is what we call an **[Option Rule List](https://github.com/cheeeeeeeeeen/Chens-Gradius-Mod/issues/14)**. The **Option Rule List** exists to explicitly stop a projectile from misbehaving, and thus will not be duplicated by the Options. The rule list is a work in progress always. It may never end due to the unlimited possibilities of other mods.

As a modder, one might want to have the Options work well with their own mod's projectile. Below are ways on how to achieve this.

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

Following the list above, projectiles will surely be copied by the Options. There is still, however, something that should be tackled.

If their projectile creates more projectiles, it is possible the Options may infinitely copy them, which can cause a severe lag and power output.

If they want to avoid this problem, they should follow one of the items below to avoid infinite duplication.

- Set the newer projectiles to **be an NPC projectile**. (`projectile.npcProj = true;`)
- Set the newer projectiles to **be a trap projectile**. (`projectile.trap = true;`)
- Set the newer projectiles to **be unable to deal critical damage**. (`projectile.melee`, `projectile.ranged`, etc is `false`)

However, there may be side effects when using these fields. The **most recommended way** to approach this duplication problem is through the API offered by this mod through `Mod.Call`. Read on to find out more about this mod's API.

# "AddOptionRule"

This function will add an Option Rule in the lists that will be checked for Options Projectile Duplication ability. Adding a rule in the list *will ban that projectile from being duplicated*.

- *When to use:* Use this function to add projectiles that are:
  - Misbehaving in function (e.g. the Projectile has a limit on how much can exist in the world)
  - Duplicating a lot that can cause lag or crash (e.g. Vilethorn causes infinite duplication due to the nature of how it works)
- *Invoke #1:*&nbsp;&nbsp;&nbsp;`mod.Call("AddOptionRule", ItemID.BeesKnees, ProjectileID.BeeArrow);`
  - Use this for adding a **vanilla** weapon and projectile pair in the rule list.
  - Use this also for modded projectiles as long as the weapon and projectile integer type is known.
  - `args[0]`: Method name in `string`
  - `args[1]`: Weapon type in `int`
  - `args[2]`: Projectile type in `int`
- *Invoke #2:*&nbsp;&nbsp;&nbsp;`mod.Call("AddOptionRule", "ChensGradiusMod", "BeesKneesPlus", "BeeArrowPlus");`
  - Use this for adding a **mod** projectile in the rule list.
  - Make sure to use internal names and not the display names.
  - `args[0]`: Method name in `string`
  - `args[1]`: Your mod's Internal Name in `string`
  - `args[2]`: Weapon Internal Name in `string`
  - `args[3]`: Projectile Internal Name `string`
- *Where to put:* In your Mod's `Load()` override, or anywhere if weapon/projectile addition is dynamic and projectile integer types are known.
- *Returns:* `True` (Rule was added and will ban the weapon and projectile pair) or `False` (Rule already existing and already banned)

# "AddCustomDamage"

This function will add **your mod's custom damage type** so that the Options may copy those projectiles as well!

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

This function is for checking whether a projectile is in the rule list or not.

- *When to use:* This function is not really necessary, but it might help for debugging something.
- *Invoke:*&nbsp;&nbsp;&nbsp;`mod.Call("ProjectileBanCheck", projectile.type);`
- *Where to put:* Anywhere
- *Returns:* `True` if banned, `False` if not.
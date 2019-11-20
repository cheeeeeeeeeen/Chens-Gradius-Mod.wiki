The Options do copy even modded projectiles from other mods, which is great. This comes with a cost, however. Due to a mod creator's unique way of coding projectile AI, the options may not behave properly, and may duplicate generated projectiles created by another friendly projectile, or even projectiles owned by the enemy.

This is why there is what we call an **[Option Rule List](https://github.com/cheeeeeeeeeen/Chens-Gradius-Mod/issues/14)**. The **Option Rule List** exists to explicitly stop a projectile from misbehaving, and thus will not be duplicated by the Options. The rule list is a work in progress always. It may never end due to the unlimited possibilities of other mods.

As a modder, one might want to have the Options work well with their own mod's projectile. Below is a list of possible ways to make their projectiles work properly with the Options.

# Option Compatibility

# "AddOptionRule"

# "AddCustomDamage"

# "ProjectileBanCheck"
# List of Weapons
All Weapons have tooltips ingame showing their stats.  

### Explanation:  
Ammo: _ITEM_NAME_ : the item required for reloading.   
DamageType: _TYPE_ : the damage type this weapon has, see article about Damage System (NOT WRITTEN YET).  
Damage: _MAX_ - _MIN_: the damage this weapon deals, the max damage is dealt close range, the min damage on targets far away.  
Damage(x _NUMBER_OF_PROJECTILES_): _MAX_ - _MIN_: if a gun shoots more than 1 bullet per shot (like a shotgun), the number of projectiles is shown. Each individual projectile does the displayed damage.  
Range: _MAX_ - _MIN_ - _DISSAPEAR_: The 3 range values mean the following, up to _MAX_ the projectile does full damage, between _MAX_ and _MIN_ the damage is interpolated lineary, from _MIN_ onwards the projectile does minimal damage until _DISSAPEAR_ where it's deleted.  
Spread _VALUE_: spread is how accurate the weapon is. The value descibes how much the angle of the shot might be randomly off.  
ClipSize _NUMBER_OF_BULLETS_: How many bullets the weapon can shoot before reloading.  
ReloadTime _TIME_ s: How long reloading takes.  




## Handgun
Very cheap and early game weapon. Shoots stone bullets that have gravity.
Mediocre damage, low RoF.

## Revolver
Cheap, not very expensive. Shoots 9mm bullets. 6shot magazine. 1 x 9mm Bullets per 6 shots.
Semi automatic. Mediocre damage.

## Submachine Gun
Fully automatic SMG. 25 rounds. Requires SMG magazines. 2x 9mm Bullets per magazine.
Low damage.
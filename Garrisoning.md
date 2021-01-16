This page discusses general instances of cargo actors whose passengers can attack from within with their own weapon or in some other way contribute to its combat capability. This is primarily implemented through the `AttackGarrisoned` and `AttackOpenTopped` traits, but as OpenRA does not support multiple attack traits on a single actor some actors simply have additional weapons enabled with additional passengers instead.

Actors whose passengers can directly attack include:
* RA Allies
   * Pillbox
   * Camo Pillbox
* RA2 Allies
   * Pillbox
   * Battle Fortress
* RA2 Soviets
   * Battle Bunker
* Yuri
   * Tank Bunker (vehicles only)
* USA
   * Combat Chinook
   * Humvee
* China
   * Bunker
* GLA
   * Battle Bus
   * Combat Cycle
* Terran
   * Bunker
* Misc.
   * RA2 garrisonable buildings

Actors that acquire additional weapons with passengers include:
* USA
   * Firebase
* China
   * Bunker Overlord
   * Bunker Helix

## Garrison clearing
Some weapons have a `OpenToppedDamage` warhead allowing them to clear out garrisons by directly killing the occupants. They can also affect passengers of regular cargo actors.
* GLA
   * Jarmen Kell
   * Toxin Tractor (against buildings only)
* China
   * Dragon Tank (against buildings only)
   * Neutron Mines (against vehicles only)
   * Nuke Cannon with neutron munitions
* USA
   * Microwave Tank (against buildings only)
   * Pathfinder
   * Ranger with Flashbang upgrade (against buildings only)
   * Stealth Fighter with Bunker Buster upgrade (against buildings only)
* RA2 Allies
   * Sniper
* RA2 Soviets
   * Kirov (against tank bunkers only)
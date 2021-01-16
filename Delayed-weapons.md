Cameo uses **delayed weapon** logic for a range of unrelated weapons and effects. Upon being attached to an actor, the weapon explodes at the victim's position after a set amount of time, unless it is removed by other weapons capable of doing so.
# Timed bombs
These delayed weapons deal damage exclusively from the final explosion. They are internally treated as the same type of delayed weapon (`ivanbomb`).
## C4/Demolition
Commando units as typical for the C&C games can attach explosives to buildings to completely destroy them. The damage scales with building health and should always destroy the target.
* Commando
* RA Tanya
* Ghost Stalker
* RA2 Tanya
* SEAL
* Colonel Burton

## Ivan bombs
Ivan bombs can be attached by Crazy Ivans to most units and buildings. They detonate with some splash damage that can maim if not kill most units, but the damage is fixed and will not always destroy the target.

## Tank Hunter TNT
Tank hunters can attach TNT to buildings. The damage is fixed and will not always destroy the target.

## Tanya C4
RA2 Tanya can attach C4 to vehicles and ships. The damage is fixed and will not always destroy the target.

## SEAL C4
SEALs can attach C4 to ships. The damage is fixed and will not always destroy the target.

# Removable debuffs
These delayed weapons do not do any damage but a condition granted for the duration of their attachment produces effects on the victim. the choice to use delayed weapon logic to replicate these effects was mainly to recreate their removability.
## Lockdown
Ghosts can shut down vehicles and aircraft with auto-cast Lockdown; they can not move, attack, use abilities, or unload cargo in this state.

## Plague
The default Defiler attack applies the Plague effect to targets in a small area, dealing damage over time through negative regeneration. This can quickly kill most infantry if left unattended.

# Defusers
These units can remove delayed weapons:
* Engineer (Timed bombs)
* Mechanic (Timed bombs)
* RA & TS Medic (Plague)
* TS mobile repair vehicle (Timed bombs)
* USA ambulance (all)
* SC Medic (all)
* SC SCV (Timed bombs)
* WZ2100 Trucks and Cranes (Timed bombs)
* WZ2100 healing units (Timed bombs)
* WZ2100 Repair Facility (Timed bombs)

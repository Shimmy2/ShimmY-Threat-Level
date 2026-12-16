# ShimmY Threat Level

## Description
Right-click a monster, creature bank, guarded dwelling, Death Chamber or Pyramid to see how hard the fight is for your **active hero**. The same line is added to the bank visit dialog.

The threat level only uses what you can see on the map. It never reveals hidden guard numbers.

## Threat levels
There are 5 levels, from your hero's power compared with the guards' power:

- **Trivial**: you win with no losses, or next to none
- **Easy**: you win with small losses
- **Matched**: an even fight, you win but lose part of your army
- **Challenging**: a hard fight, you can win only with heavy losses
- **Impossible**: you will most likely lose or have to retreat

When the exact guards are not known, a range is shown, for example `Easy - Challenging`.

For creature banks the level is based on the bank's possible sizes, before and after a visit: before you visit it, all its sizes are possible; after the visit, only the sizes that match the guards you saw.

## Your hero
- **Army**: Fight Value of every stack, with stack experience, commander, henchman and war machines
- **Hero**: Attack, Defense, morale, luck and specialty
- **Secondary skills**: read from the game, so mods that change them are counted too
- **Spells**: the best damage spells you can cast with your spell points and spell power
- **Artifacts**: commander artifacts and artifacts that change the fight (extra strikes and similar)
- **Speed**: who strikes first, and whether the guards can reach your shooters in the first round
- **Special terrain**: Magic Plains, Cursed Ground and others

## Guards
- **Stats and abilities**: Fight Value, Attack, Defense, speed, abilities, shooters, flyers and spellcasters
- **WoG neutral stack experience**: rank by week and difficulty
- **WoG neutral bonuses and stack size**
- **Enhanced Monsters** and **Emerald Tower** upgrades
- **Bank commanders**: stats grow every week
- **Fire Shield**: from the creature itself or from stack experience (Basic, Advanced, Expert and Mass)

## Creature banks
- **Not visited**: a range over all the bank's possible sizes
- **Visited**: only the sizes that look like the guards you saw
- **One upgraded stack**: the game can upgrade one stack of a bank, and this is counted
- **WoG bank growth (option 235)**: +10% every week, new stacks in empty slots and a commander in the last one
- **Refilled banks**: Crypt and Dragon Utopia refill after 28 days, and only a player who has visited the refilled bank knows it was refilled
- **Enhanced Dragon Utopias (option 53)**: the four new Utopia types
- **Memory**: a bank you identified stays known after the weekly visit reset, until someone fights it

### Hot-seat and network games
Every human player sees only what he has found out himself. A bank you looted still looks like a normal bank (or an old, grown bank, if bank growth is active) to the other players until they visit it.

## Settings
Balance values are in `Data/s/threat level.erm`, function `ThreatLevel_Config`:

- **Level thresholds**: `threat_limitTrivial`, `threat_limitEasy`, `threat_limitMatched`, `threat_limitChallenging`
- **Debug**: set `threat_debug` to 1 to show all the numbers in the popup

## Installation
1. Extract the mod folder to your Heroes III ERA/Mods/ installation directory
2. Enable the mod in the Mod Manager
3. Start a new game and have fun

## Compatibility
Compatible with WoG Scripts, ERA Scripts, Third Upgrade Mod, Advanced Classes Mod, Enhanced Henchmen, Mixed Neutrals, ShimmY Power Spells, Combo Skills and GEM.

## Languages
English and Russian.

## About
This mod was created by **ShimmY** to enhance the Heroes of Might and Magic III gaming experience.

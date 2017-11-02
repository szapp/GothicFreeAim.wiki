Incorporating the **Re-usable Projectile** feature (`GFA_REUSE_PROJECTILES`) into an existing mod-project introduces balancing issues, where the number of available arrows and bolts increases as they may be picked up and re-used. The player will have way to many projectiles at their disposal. This not only makes this feature completely useless but also leads to inflation, because vast amounts of projectiles can be sold to traders and the player becomes richer.

To counterbalance this, the overall number of existing projectiles in the world, chests and inventories of NPCs need to be reduced immensely. While this adjustment is not much effort script-wise, the changes to the world are exhausting (a lot of time consuming Spacer work). This work can be replaced by a few lines of script code that is provided here.

At first initialization of each world a script will search for all arrows and bolts laying in the world, as well as iterate over all containers and their contents. It will then remove some of the projectiles, leaving only an adjustable fraction of them remaining.

This wiki page will provide this script and explain it in three parts.  
&nbsp;  
<table><td>

**Contents**  

[1. &nbsp; NPC Inventories](#npc-inventories)  
[2. &nbsp; Chests and Containers](#chests-and-containers)  
[3. &nbsp; World](#world)  
[4. &nbsp; Complete Script](#complete-script)</td></table>
___

# NPC Inventories
The number of projectiles in the inventories of all NPCs can be reduced by adjusting their NPC instances in the scripts as well as the trading scripts. This has two disadvantages:
- It takes a lot of time to go through all scripts to adjust these numbers. In case the fraction of remaining projectiles turns out to be still too many or too few, this process has to be repeated.
- Should this be a patch to an already released modification, any player would have to start a new game, because the NPCs will have already spawned at that time. Likewise any later patch or update on the modification cannot take action on the number of projectiles.

Instead, the recommended approach is to iterate over all NPCs and their inventory on initialization of each world. This way, any game in progress will also be affected and this process can be repeated should the number of projectiles be adjusted in later patches. This method also has a disadvantage to it you should be aware of.
- This reduction of iteration only takes place once and will only affect NPCs that are in the respective world from the beginning (typically via `Wld_InsertNpc` in the startup function of the world). Any NPC added at a later point, from a dialog or with the start of a new chapter, will not be affected. Those, usally only few, NPCs should still be adjusted in their NPC instances.

The only thing left to do is to adjust the trade inventories if your mod has them separate as done in the vanilla Gothic 2. Do not forget the scripts that are triggered at the start of each chapter to distribute new goods to all traders.

### Requirements
To use this script you will need the **Broadcast** scripts written by Sektenspinner available [here](https://forum.worldofplayers.de/forum/threads/775333?p=17232705).

### The Script
Explanation on how to use the function is below.
```D
/* Fraction of remaining projectiles, e.g 0.2 to remove 80% of the projectiles  */
var float _projectileReduceToFraction;

/*
 * Broadcast function to reduce number of arrows and bolts from all (N)PCs
 */
func void reduceItemsInInventory(var C_Npc slf) {
    var string instName; instName = MEM_ReadString(MEM_GetSymbolByIndex(Hlp_GetInstanceID(slf)));

    // Get arrow and bolt instances depending on G1 or G2
    var int arrowInst;
    var int boltInst;
    if (GOTHIC_BASE_VERSION == 1) {
        arrowInst = MEM_GetSymbolIndex("ItAmArrow");
        boltInst  = MEM_GetSymbolIndex("ItAmBolt");
    } else {
        arrowInst = MEM_GetSymbolIndex("ItRw_Arrow");
        boltInst  = MEM_GetSymbolIndex("ItRw_Bolt");
    };

    // Number of projectiles present in the inventory
    var int numArrows; numArrows = Npc_HasItems(slf, arrowInst);
    var int numBolts;  numBolts  = Npc_HasItems(slf, boltInst);
    var int reduceTo;

    // Reduce for player only once ever!
    var int gotPlayer;
    if (Npc_IsPlayer(slf)) {
        if (gotPlayer) {
            return;
        };
        gotPlayer = TRUE;
    };

    // Reduce number of arrows
    if (numArrows) {
        reduceTo = roundf(mulf(mkf(numArrows), castToIntf(_projectileReduceToFraction))); // Amount * x

        // Keep at least two instances
        if (reduceTo < 2) {
            reduceTo = 2;
        };
        Npc_RemoveInvItems(slf, arrowInst, numArrows-reduceTo);

        s = SB_New();
        SB("  Removed ");
        SBi(numArrows-reduceTo);
        SB(" of ");
        SBi(numArrows);
        SB(" arrows from ");
        SB(instName);
        SB(", kept ");
        SBi(reduceTo);

        MEM_Info(SB_ToString());
        SB_Destroy();
    };

    // Reduce number of bolts
    if (numBolts) {
        reduceTo = roundf(mulf(mkf(numBolts), castToIntf(_projectileReduceToFraction))); // Amount * x

        // Keep at least two instances
        if (reduceTo < 2) {
            reduceTo = 2;
        };
        Npc_RemoveInvItems(slf, boltInst, numBolts-reduceTo);

        s = SB_New();
        SB("  Removed ");
        SBi(numBolts-reduceTo);
        SB(" of ");
        SBi(numBolts);
        SB(" bolts from ");
        SB(instName);
        SB(", kept ");
        SBi(reduceTo);

        MEM_Info(SB_ToString());
        SB_Destroy();
    };
};
```
The function `reduceItemsInInventory` will be called for all NPCs including the player when called with
```D
_projectileReduceToFraction = 0.2;
DoForAll(reduceItemsInInventory);
```
The variable `_projectileReduceToFraction` should be set to the desired fraction of remaining projectiles. Recommended is `0.2` (20% of the projectiles will remain). This might sound like it is way too little, but this value was tested thoroughly.

This call should be performed at the end of the initialization of each world - **only once** for each world:
```D
func void Init_World1 ()
{
    // ...

    var int reduceOnce;
    if (!reduceOnce) {
        _projectileReduceToFraction = 0.2;
        DoForAll(reduceItemsInInventory);

        reduceOnce = TRUE;
    };
};
```

Additionally, it is recommended to remove any trace of the projectiles from the NPC instance scripts. The engine automatically creates the respective munition for an NPC the first time they are initialized if they have a ranged weapon. In the scope of the **Re-usable Projectile** feature this number of automatically created projectiles has been adjusted to five (by default 50).

Nevertheless, the above script should still be used, as it also adjusts the already spawned trading inventories in game saves (should this change come in a patch to an already released modification).

# Chests and Containers

ToDo

# World

ToDo

# Complete Script

ToDo


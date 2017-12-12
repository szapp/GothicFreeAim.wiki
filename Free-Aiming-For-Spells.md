The feature **Free Aiming for Spells** (`GFA_SPELLS`) implements free aiming for spell combat. There is not much room for configuration.

For adjustments to the reticle for spells, see [[reticle adjustments|Free-Aiming#reticle]].  
&nbsp;  
<table><td>

**Contents**  

[1. &nbsp; Requirements for Spells](#requirements-for-spells)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.1. &nbsp; Free Movement](#free-movement)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.2. &nbsp; Free Aiming](#free-aiming)  
[2. &nbsp; Config Functions](#config-functions)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.1. &nbsp; GFA_ShiftAimVob](#gfa_shiftaimvob)  
[3. &nbsp; Aim Vob Helper Functions](#aim-vob-helper-functions)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.1. &nbsp; GFA_AimVobAttachFX](#gfa_aimvobattachfx)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.2. &nbsp; GFA_AimVobDetachFX](#gfa_aimvobdetachfx)</td></table>
___
# Requirements for Spells #
Not all spells support free aiming or movement while investing/casting as explained [[here|Features#spells]]. Three properties of the `C_Spell` instance decide over the mechanic of each spell.
```D
Class C_Spell {
    // ...
    var int targetCollectAlgo;
    var int canTurnDuringInvest;
    var int canChangeTargetDuringInvest;
};
```
All Gothic 1 and Gothic 2 spells meet the necessary requirements (or explicitly don't if they shouldn't) of these properties out of the box. The properties of any new spells, you might design or introduce to your mod, should be adjusted to the requirements below.

Here is an overview
<table width="1000px"><tbody><th></th><th>Requirements</th><th>Spell Type</th><th>Example</th>
<tr><td>Free aiming +<br>Movement while while investing/casting</td>
<td width="480px"><code>targetCollectAlgo == TARGET_COLLECT_FOCUS_FALLBACK_NONE</code><br>
<code>canTurnDuringInvest == TRUE</code><br>
<code>canChangeTargetDuringInvest == TRUE</code></td>
<td>Projectile</td>
<td>Fireball</td></tr>
<tr><td>Movement while while investing/casting</td>
<td width="480px"><code>targetCollectAlgo != TARGET_COLLECT_FOCUS</code><br>
<code>canTurnDuringInvest == TRUE</code><br>
<code>canChangeTargetDuringInvest</code> does not matter</td>
<td>Area-of-effect<br>
Summoning<br>
Light</td>
<td>Firerain<br>
Golem<br>
Light</td></tr>
<tr><td>Stationary (vanilla Gothic)</td>
<td width="480px">Anything else</td>
<td>Focus<br>
Healing<br>
Teleport<br>
Transformation</td>
<td>Sleep/Control<br>
Medium Heal<br>
Teleport<br>
Sheep</td></tr>
</tbody></table>

## Free Movement ##
For a spell to support movement while investing/casting, the properties need to meet the following requirements.
- `targetCollectAlgo` must *not* be `TARGET_COLLECT_FOCUS`
- `canTurnDuringInvest` must be true

If any of the requirements is not met, the spell behaves like in Gothic vanilla. This is, however, sometimes desired like for example for sleep or control (Gothic 1), where the player should remain stationary.

## Free Aiming ##
For a spell to support movement while investing/cast **and** free aiming, the properties need to need the following requirements:
- `targetCollectAlgo` must be `TARGET_COLLECT_FOCUS_FALLBACK_NONE`
- `canTurnDuringInvest` must be true
- `canChangeTargetDuringInvest` must be true
___
# Config Functions #
The configuration of this feature is found in the file [config/spells.d](../blob/master/_work/data/Scripts/Content/GFA/config/spells.d).
## GFA_ShiftAimVob ##
This function is called continuously while aiming with spells to correct the aim vob position.  
It should never be of use and should be adjusted for individual spells only. Usually, no spell requires the aim vob to be shifted. Exceptions are spells that utilize the aim vob as target to spawn VFX on it with the functions [GFA_AimVobAttachFX](#gfa_aimvobattachfx) and [GFA_AimVobDetachFX](#gfa_aimvobdetachfx).
```C++
func int GFA_ShiftAimVob(var int spellID, var int posPtr)
```
| | |
:-- | :--
`spellID` | Active spell ID (e.g. `SPL_Firebolt`)
`posPtr`  | Pointer to the position vector of the aim vob
| | |
return | Distance in centimeters to shift the aim vob along the viewing angle of the camera.
___
# Aim Vob Helper Functions #
These functions are provided by GFA and aid in visualizing the aim vob. They may be used in the function documented above.
## GFA_AimVobAttachFX ##
*This is not a config function. It is a function provided by GFA and can be called from outside.*  
Attach a visual FX to the aim vob. This function is never used internally, but is useful for spells that visualize the aim vob.  
This function should go hand in hand with detaching the visual FX ([GFA_AimVobDetachFX](#gfa_aimvobdetachfx)): If you attach an FX, you should make sure to remove the FX, when it is no longer needed.
```C++
func void GFA_AimVobAttachFX(string effectInst)
```
| | |
:-- | :--
`effectInst` | VisualFX instance to attach (e.g. `"spellFX_LIGHTSTAR_WHITE"`)

&nbsp;  
## GFA_AimVobDetachFX ##
*This is not a config function. It is a function provided by GFA and can be called from outside.*  
Detach the visual FX from the aim vob, that was previously spawned with [GFA_AimVobAttachFX](#gfa_aimvobattachfx).
```C++
func void GFA_AimVobDetachFX()
```
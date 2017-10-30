The Feature **Free Aiming** (`GFA_RANGED` and/or `GFA_SPELLS`) offers some fundamental configuration options, as well as reticle adjustments. Detailed configuration, however, is separated into [[free aiming for ranged combat|Free-Aiming-For-Ranged-Combat]] and [[free aiming for spells|Free-Aiming-For-Spells]].  
&nbsp;  
<table><td>

**List of setting constants**

[GFA_STRAFING](#gfa_strafing)  
[GFA_NO_AIM_NO_FOCUS](#gfa_no_aim_no_focus)  
[GFA_ROTATION_SCALE](#gfa_rotation_scale)  
[GFA_CAMERA_X_SHIFT](#gfa_camera_x_shift)  
[GFA_DEBUG_CONSOLE](#gfa_debug_console)  
[GFA_DEBUG_PRINT](#gfa_debug_print)</td></table>
The constants can be found in the file [config/settings.d](../blob/master/_work/data/Scripts/Content/GFA/config/settings.d).  
&nbsp;  
<table><td>

**Reticle Adjustments**

[GFA_GetRangedReticle](#gfa_getrangedreticle)  
[GFA_GetSpellReticle](#gfa_getspellreticle)  
&nbsp;  
[GFA_AnimateReticleByTime](gfa_animatereticlebytime)  
[GFA_AnimateReticleByPercent](#gfa_animatereticlebypercent)</td></table>
The configuration of the reticle is found in the file [config/reticle.d](../blob/master/_work/data/Scripts/Content/GFA/config/reticle.d).
____
# Fundamental Settings #
## GFA_STRAFING ##
Enable/Disable the movement while aiming. This affects both ranged and spell combat, but is only applied to either if free aiming for them is initialized (`GFA_RANGED` and/or `GFA_SPELLS`).
## GFA_NO_AIM_NO_FOCUS ##
Remove focus when not aiming. The focus (focus name and focus bar) will only be visible in combat when aiming. This prevents using ranged weapons or spells as enemy detector when running around with them drawn. This setting affects both ranged and spell combat, but is only applied to either if free aiming for them is initialized (`GFA_RANGED` and/or `GFA_SPELLS`).
## GFA_ROTATION_SCALE ##
Turn rate while aiming. This constant has by default a carefully chosen value and it is not recommended to change this constant. **This has nothing to do with mouse sensitivity.** Do not change if you don't know what you are doing. Affects Gothic 1 controls only.
## GFA_CAMERA_X_SHIFT ##
Set to true, if the free aiming camera (CCamSys_Def script instance) is modified to shoulder view. This is not recommended! Shot origin and camera would be to different causing parallax effect and aiming becomes highly inaccurate.
## GFA_DEBUG_CONSOLE ##
Enable [[console commands|Debugging-and-Console-Commands#wiki-wrapper]] (debugging). It is recommended to disable in this in a final mod release.
## GFA_DEBUG_PRINT ##
Disply [[output information to zSpy|Debugging-and-Console-Commands#output-to-zspy]] by default. This can also be enabled via console in a running game, if [GFA_DEBUG_CONSOLE](#gfa_debug_console) is enabled.
____
# Reticle #
The reticle is very dynamic as it may change with aiming distance, target focus and may be animated by time or external criteria. A reticle has the following properties kept in the `Reticle` class. You do not have to create or maintain this class in the configuration, but only fill or change its properties. Reticle size is represented as a percentage (100 is biggest size, 0 is smallest).
```C++
class Reticle {
    var string texture;
    var int size;
    var int color;
};
```

## GFA_GetRangedReticle ##
This function is called continuously while aiming with a ranged weapon (bows and crossbows). It allows defining the  reticle texture, size and color at any point in time while aiming, based on a variety of properties.

Ideas: more sophisticated customization like e.g. change the texture by draw force, the size by accuracy, ...  
Examples are given inside the function, but commented out to serve as inspiration of what is possible.

By default, for example, the size is scaled by aiming distance. As indicated by the in-line comments in the function, basing the size (or color) on the functions [[GFA_GetDrawForce|Free-Aiming-For-Ranged-Combat#gfa_getdrawforce]] and [[GFA_GetAccuracy|Free-Aiming-For-Ranged-Combat#gfa_getaccuracy]] is also possible.
```C++
func void GFA_GetRangedReticle(C_Npc target, C_Item weapon, int talent, int dist, int returnPtr)
```
| | |
:-- | :--
`target`    | The NPC that is hit by the projectile.
`weapon`    | The ranged weapon that the shooter used (might be empty if unequipped immediately!).
`talent`    | The talent value of the shooter depending on the ranged weapon.
`dist`      | Aiming distance to the next obstacle.
`returnPtr` | Instance pointer to the reticle definition.

&nbsp;
## GFA_GetSpellReticle ##
This function is called continuously while aiming with a spells. It allows defining the reticle texture, size and color at any point in time while aiming, based on a variety of spell properties.

To hide the reticle (might be of interest for certain spells), set the texture to an empty string.

Ideas: more sophisticated customization like e.g. change the texture by spellID, the size by spellLevel, ...  
Examples are given inside the function, but commented out to serve as inspiration of what is possible.

By default, for example, the size is scaled by aiming distance. As indicated by the in-line comments in the function, basing the size (or color) on the any provided spell properties is easily possible.
```C++
func void GFA_GetSpellReticle(C_Npc target, int spellID, C_Spell spellInst, int spellLevel, int isScroll, int manaInvested, int dist, int returnPtr)
```
____
## GFA_AnimateReticleByTime ##
*This is not a config function. It is a function provided by GFA and can be called from outside.*
```C++
func string GFA_AnimateReticleByTime(string textureFileName, int framesPerSecond, int numberOfFrames)
```

## GFA_AnimateReticleByPercent ##
*This is not a config function. It is a function provided by GFA and can be called from outside.*
```C++
func string GFA_AnimateReticleByPercent(string textureFileName, int percent, int numberOfFrames)
```

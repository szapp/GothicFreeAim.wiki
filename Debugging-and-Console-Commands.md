Some steps have been taken to make debugging GFA easier and to help with customizing it (see [[Features & Configuration|Features-and-Configuration#wiki-wrapper]]).

## Console Commands
The below commands can be entered into the in-game console. It is opened in marvin mode (`b` `marvin` `b`) by pressing `F2`.

Command              | Description
:------------------- | :----------
<a name="cc-gfa-version" />`GFA version`        | Displays the current version of GFA, e.g. "Gothic Free Aim v1.0.0".
<a name="cc-gfa-license" />`GFA license`        | Displays the license information of GFA.
<a name="cc-gfa-info" />`GFA info`           | Displays the enabled features of GFA.
<a name="cc-gfa-stats" />`GFA stats`          | Displays the shooting statistics (shots, shots hit, personal accuracy, critical hits).
<a name="cc-gfa-stats-reset" />`GFA stats reset`    | Reset the shooting statistics to zero.
<a name="cc-debug-gfa-zspy" />`debug GFA zSpy`     | Toggles debugging output in the zSpy, see [below](#output-to-zspy). It sets the constant [`GFA_DEBUG_PRINT`](Free-Aiming#gfa_debug_print). This command requires [`GFA_DEBUG_CONSOLE`](Free-Aiming#gfa_debug_console) to be set to true.
<a name="cc-debug-gfa-traceray" />`debug GFA traceray` | Toggles the visualization of the aim ray and the determined nearest intersection. This should only be useful if the underlying GFA mechanics are modified (which is not recommended). This command requires [`GFA_DEBUG_CONSOLE`](Free-Aiming#gfa_debug_console) to be set to true.
<a name="cc-debug-gfa-trajectory" />`debug GFA trajectory` | Toggles the visualization of the trajectory of the last shot projectile that had a collision candidate. This command requires [`GFA_DEBUG_CONSOLE`](Free-Aiming#gfa_debug_console) to be set to true.
<a name="cc-debug-gfa-weakspot" />`debug GFA weakspot` | Toggles the visualization of the trajectory of the last shot projectile (same as `debug GFA trajectory` above) and the bounding box of the defined weak spot for the hit target (if any). This command requires [`GFA_DEBUG_CONSOLE`](Free-Aiming#gfa_debug_console) to be set to true.


## Output to zSpy
When the constant [`GFA_DEBUG_PRINT`](Free-Aiming#gfa_debug_print) is true, or it is enabled by console command, see [above](#console-commands), additional information is printed to the zSpy for debugging.
- Information about shots from bows and crossbows at time of shooting, containing
    - Aiming distance (meters)
    - Draw force (percent)
    - Accuracy (percent) and resulting scatter (degrees of deviation in visual angle) *OR* hit chance (depending on whether [`GFA_TRUE_HITCHANCE`](Free-Aiming#gfa_true_hitchance) is enabled or disabled)
    - Recoil (percent)
    - Adjusted base damage and original base damage

  This output is only displayed if the feature free aiming for ranged weapons is used.
- Information about critical hits from bows and crossbows at time of collision, containing
    - Whether or not it was a critical hit
    - Original base damage
    - Critical hit base damage
    - Damage on target (damage by formula)
    - Critical hit zone (body node/weak spot)
    - Additional debugging information as set in the [[configuration|Critical-Hits#gfa_getcriticalhitdefinitions]].

  This output is only displayed if the feature critical hits (`GFA_CRITICALHITS`) is used.
- Information about damage behavior of shots from bows and crossbows at time of shooting, containing
    - Damage behavior (prevent knockout, prevent kill, instant knockout, instant kill)
    - Base damage (new/old)
    - Damage on target (damage by formula)
- Information at first creation of the aim vob.

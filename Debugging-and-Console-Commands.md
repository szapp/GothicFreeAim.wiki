Some steps have been taken to make debugging GFA easier and to help with customizing it (see [[Features & Configuration|Features-and-Configuration#wiki-wrapper]]).

## Console Commands
The below commands can be entered into the in-game console. It is opened in marvin mode (`b` `marvin` `b`) by pressing `F2`.

<table><tbody><th align="left">Command</th><th align="left">Description</th>
<tr><td width="30%"><code>GFA version</code></td><td><a name="cc-gfa-version" />Displays the current version of GFA, e.g. "Gothic Free Aim v1.0.0".</td></tr>
<tr><td><code>GFA license</code></td><td><a name="cc-gfa-license" />Displays the license information of GFA.</td></tr>
<tr><td><code>GFA info</code></td><td><a name="cc-gfa-info" />Displays the enabled features of GFA.</td></tr>
<tr><td><code>GFA stats</code></td><td><a name="cc-gfa-stats" />Displays the shooting statistics (shots, shots hit, personal accuracy, critical hits).</td></tr>
<tr><td><code>GFA stats reset</code></td><td><a name="cc-gfa-stats-reset" />Reset the shooting statistics to zero.</td></tr>
<tr><td><code>debug GFA zSpy</code></td><td><a name="cc-debug-gfa-zspy" />Toggles debugging output in the zSpy, see <a href="#output-to-zspy">below</a>. It sets the constant <a href="Free-Aiming#gfa_debug_print"><code>GFA_DEBUG_PRINT</code></a>. This command requires <a href="Free-Aiming#gfa_debug_console"><code>GFA_DEBUG_CONSOLE</code></a> to be set to true.</td></tr>
<tr><td><code>debug GFA traceray</code></td><td><a name="cc-debug-gfa-traceray" />Toggles the visualization of the aim ray and the determined nearest intersection. This should only be useful if the underlying GFA mechanics are modified (which is not recommended). This command requires <a href="Free-Aiming#gfa_debug_console"><code>GFA_DEBUG_CONSOLE</code></a> to be set to true.</td></tr>
<tr><td><code>debug GFA trajectory</code></td><td><a name="cc-debug-gfa-trajectory" />Toggles the visualization of the trajectory of the last shot projectile that had a collision candidate. This command requires <a href="Free-Aiming#gfa_debug_console"><code>GFA_DEBUG_CONSOLE</code></a> to be set to true.</td></tr>
<tr><td><code>debug GFA weakspot</code></td><td><a name="cc-debug-gfa-weakspot" />Toggles the visualization of the trajectory of the last shot projectile (same as `debug GFA trajectory` above) and the bounding box of the defined weak spot for the hit target (if any). This command requires <a href="Free-Aiming#gfa_debug_console"><code>GFA_DEBUG_CONSOLE</code></a> to be set to true.</td></tr>

</tbody></table>

## Output to zSpy
When the constant [`GFA_DEBUG_PRINT`](Free-Aiming#gfa_debug_print) is true, or it is enabled by console command ([`debug GFA zspy`](#cc-debug-gfa-zspy)), additional information is printed to the zSpy for debugging.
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

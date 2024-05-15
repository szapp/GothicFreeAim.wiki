# Hit registration probability

To represent a learnable character skill for ranged combat with bow and crossbow, Gothic implements a probability at which shots register based on the character skill.
The automatic aiming of Gothic calculates whether a shot hits or misses based on two criteria:

- Character skill (dexterity in Gothic 1 amd hit chance talent in Gothic 2)
- Distance to target

Both are important, because the percentage of registered hits should depend on the character skill, but should also take into account that targets further away are harder to hit.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gfa.szapp.de/wiki/media/autoaim_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://gfa.szapp.de/wiki/media/autoaim.png">
  <img alt="Auto aiming" src="https://gfa.szapp.de/wiki/media/autoaim.png">
</picture>
</div>

The figure above shows the percentage of shots that register a hit (vertical axis) depending on the distance to target (horizontal axis) for different character skill values (colored curves).
The left axes show the implementation for Gothic 1 based for different dexterity values, the right axes show Gothic 2 based on hit chance talent, both at their default settings.
For a specific distance, the probability of a hitting the target is indicated on the vertical axis where the curves intersect the distance value.

> **Example (Gothic 1, left graph)**  
> At a distance of 20 meters the 10-dexterity curve indicates a hit probability of 10% on the vertical axis.

Based on the graphs, we can spot difference between Gothic 1 and Gothic 2:

In Gothic 1, the character skill is equal to the hit percentage at *20 meters*, whereas in Gothic 2 that distance is *15 meters*.
The hit percentage is linearly falling with increased distance in Gothic 1.
For Gothic 2, however, the implementation is nonlinear and the hit probability approaches zero toward the maximum distance for all character skill values.

> [!TIP]
> If the default hit probability of Gothic's auto aiming is preferred for free aiming, refer to the configuration around [[GFA_TRUE_HITCHANCE|Free-Aiming-For-Ranged-Combat#gfa_true_hitchance]].

# Free aiming

> [!TIP]
> A discussion of whether free aiming should even implement a hit probability is attached at the bottom of this article.

<img align="left" alt="Scattering cone" src="https://gfa.szapp.de/wiki/media/cone.png">

Imperfect shots will deviate from the aiming target with varying angles (colored areas; colors carry no meaning) forming a scattering cone (colored lines) around the perfect flight trajectory (gray line) expanding from the shooter (left).
The implementation of hit probability is based on the circle area of the scattering cone (light gray circle).
<br /><br />
The radius of the cone is proportional to the character skill, such that uniform random sampling from the area of the circle results in the desired ratio of hits and misses.
The illustration below shows a human model as target from the perspective of the shooter.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gfa.szapp.de/wiki/media/schematic_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://gfa.szapp.de/wiki/media/schematic.png">
  <img align="right" alt="Autoaim" src="https://gfa.szapp.de/wiki/media/autoaim.png">
</picture>


<br />

<div align="justify">
Centered around the aiming position (not indicated) are to circles.
The inner circle (red) defines the space that is considered a positive hit (inside) or miss (outside).
The outer circle (purple) is scaled in such a way that the ratio between the areas of the circles matches the character skill.

For example, in the illustration, the player character has a 40% hit chance.
The area of the smaller circle makes up 40% of the area of the larger circle.
Points sampled uniformly from inside the outer circle at random will result in 40% of the points inside the inner circle (red area) and 60% of them will lie in the annulus between the two circle outlines (purple area).
</div>









# Discussion

The first big question is *whether* hit percentages should be implemented in free aiming.

- On the one hand, it is *free* aiming.
  There should not be any mechanism to adjust the hit probability.
  After all, we are shooting where we are aiming!

- On the other hand, Gothic has the hit chances tightly integrated into the learning element of the game.
  Free aiming without some sort of hit probability would make the learning points obsolete.
  This also does not match the role-playing aspect of the game, if the playing character has perfect accuracy when picking up a bow for the very first time in their life.

- Furthermore, having no hit probability would also be completely imbalanced when comparing auto aiming with free aiming.
  Using free aiming should not be too superior, because there are players who prefer auto aiming that want to have a similar playing experience.

> [!NOTE]
> It is clear that free aiming, too, needs some sort of hit probability scaled by dexterity (Gothic 1) and hit chance talent (Gothic 2).

# Approach

The next big question is *how* hit percentages should be implemented in free aiming.

Gothic's auto aiming physically hits every shot.
Only when the shot arrives on target, Gothic calculates whether a hit registers based on probabilities.
The same could be done for free aiming, but when a shot was aimed well and hits its target physically, it should naturally also register.
Otherwise free aiming looses much of its charm and logic.

To detach the player's skill from the in-game character skill, imperfect aerodynamics offer a great solution: random scattering of shots based on character skill!

> [!TIP]
> If you prefer the hit probability based on Gothic's auto aiming while shooting arrows perfectly, refer to the configuration around [[GFA_TRUE_HITCHANCE|Free-Aiming-For-Ranged-Combat#gfa_true_hitchance]].

# Scattering cone

<img align="left" alt="Scattering cone" src="media/cone.png">

During a perfect shot, a projectile arrives exactly where it was aimed at.
A shot that is imprecise will arrive slightly off, that is, it deviates from the target.
From the perspective of the shooter, the origin of the flight trajectory, this deviation can be described as an angle.
Specifically that is the angle between the intended and the actual trajectory.

This angle-based scattering of shots forms a cone expanding from the origin centered around the imaginary aiming line.
In the illustration, the projectile is shot from left to right and the possible deviations form an expanding cone around the trajectory around the target (plus sign; colors carry no meaning).
The area of the cone base (light gray circle in the illustration) is the spread of shots on the target.

This scattering cone already comes with interesting properties:

1. Each shot can be assigned a random deviation in a range based on the character skill.
2. The maximum deviation can be decreased with increasing character skill to increase the hit probability:
   The cone becomes tighter for higher skill level.
3. The hit probability naturally decreases with distance as the cone is expanding.
   The further away the target is, the larger the radius (and area) of the cone base at that distance.

The expanding scattering cone sounds like a fitting solution for a hit probability implementation.
Unfortunately, the area of the cone base increases not linearly but proportionally to the *square of the radius*.
That makes the hit probability difficult to control, especially when trying to implement it similarly to Gothic's auto aiming.
The scattering cannot match the hit probability at small and also of large distances.

1. Either the hit probability is **correct at large distances**, but **close targets are always hit**.
   The character skill does not matter and free aiming is very easy at realistic target distances.
2. Or the hit probability is **correct for medium range distances**, but targets **further away are always missed**.
   Free aiming becomes frustrating and objectively worse that auto aiming at large distances.

**Gothic Free Aim** (versions <= 1.3) attempted to tweak these two extremes as best as possible.
This list of forum posts illustrates the
[thought process](https://forum.worldofplayers.de/forum/threads/1473223?p=25508647),
[ideas from the community](https://forum.worldofplayers.de/forum/threads/1473223?p=25510500),
and a final [implementation including equations](https://forum.worldofplayers.de/forum/threads/1473223?p=25522151)
and videos demonstrating [empirical tests](https://forum.worldofplayers.de/forum/threads/1473223?p=25525183).
Nevertheless, no matter the effort, the problem could not be solved.
The hit probability always left players unsatisfied and certainly did not fully match Gothic's auto aim hit probability.

# Spread area

The new implementation (version >= 1.4) tackles the problem anew.
Please view the figures below to convince yourself of the implementation.

First, it is important to acknowledge the unnatural hit probability of Gothic's auto aiming.
It is impossible to both have physically realistic spread and also mimic Gothic's hit probability.
Compromises have to be made.
Let's establish the basic requirements, that hit probability in free aiming needs to meet.

1. The hit probability percent matches the character skill value at 15 meters distance.
   For example, with a skill of 50 (dexterity or hit chance talent), 50% of the shots have to register at 15 meters distance, like they do in Gothic 2.
2. The probability should increase with shorter distances.
   For example, with a skill of 50, targets closer than 15 meters should be hit more that 50%.
   Ideally matching the probabilities of Gothic 2.
3. ~~The probability should decrease at greater distances.~~

Note, that the last point on the list is dropped here:
Going back to the start, Gothic's auto aim calculation is explicitly based on distance, because farther targets are naturally harder to hit.
Free aiming itself already accounts for that, because it is physically more difficult for the player to aim at targets in the distance.

Based on these points, the hit probability for free aiming should

1. Mimic the auto aim hit probability at close range and decrease from 100% to the character skill at 15 meters
2. Stay constant beyond 15 meters with character skill = hit probability

That requires the calculation of the hit probability to be split into two regimes (distance < 15 meters and distance >= 15 meters), with the first regime being non-linear and both involving the aiming distance.

# Implementation

The implementation is based on the area of the base of the cone (see illustration above).
The radius of the cone is proportional with the character skill, such that uniform random sampling from the area of the circle results in the desired ratio of hits and misses.
The illustration shows a human model representing a target from the perspective of the shooter.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/schematic_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/schematic.png">
  <img align="left" alt="Autoaim" src="media/autoaim.png">
</picture>

Centered around the aiming position (not indicated) are to circles.
The inner circle (red) defines the space that is considered a positive hit (inside) or miss (outside).
The outer circle (purple) is scaled in such a way that the ratio between the areas of the circles matches the character skill.
For example, in the illustration, the player character has a 40% hit chance.
The area of the smaller circle makes up 40% of the area of the larger circle.

Points sampled uniformly from inside the outer circle at random will result in 40% of the points inside the inner circle (red area) and 60% of them will lie in the space between the two circle edges (purple area).

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/study_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/study.png">
  <img alt="Autoaim" src="media/study.png">
</picture>
</div>





<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/scatter_grid_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/scatter_grid.png">
  <img alt="Autoaim" src="media/autoaim.png">
</picture>
</div>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/schematic_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/schematic.png">
  <img alt="Autoaim" src="media/autoaim.png">
</picture>
</div>

# Hit registration probability

## Auto aiming

The automatic aiming of Gothic calculates whether a shot hits or misses based on two criteria:

- Distance to target
- Character skill: dexterity (Gothic 1) or hit chance talent (Gothic 2)

That makes sense here, because the percentage of registered hits should depend on the character skill.
But it also takes into account that targets further away are harder to hit.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gfa.szapp.de/wiki/media/autoaim_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://gfa.szapp.de/wiki/media/autoaim.png">
  <img alt="Autoaim" src="https://gfa.szapp.de/wiki/media/autoaim.png">
</picture>
</div>

The figure above shows the percentage of shots that register a hit (vertical axis) depending on the distance to target (horizontal axis) for different character skill (colored curves).
The left axes show the implementation for Gothic 1 based for different dexterity values, the right axes show the implementation for Gothic 2 based on hit chance talent, both at their default settings.
For a specific distance, the probability of a hitting the target is indicated by the height where the curves intersect the distance on the vertical axis.

> **Example (Gothic 1, left graph)**  
> At a distance of 20 meters the curve for a dexterity of 10, the percentag on the vertical axis shows 10%.

Based on the graphs, we can see that there are already difference between Gothic 1 and Gothic 2:

In Gothic 1, the dexterity is equal to the hit percentage at *20 meters*:
The chance of hitting a targets 20 meters away is the same as the current dexterity.
In Gothic 2, however, the hit chance talent is equal to the hit percentage at a distance of *15 meters*.
For closer targets the chance increases and targets further away become increasingly harder to hit.
Furthermore, the hit percentage is linearly falling with increased distance in Gothic 1.
For Gothic 2, the implementation is non-linear and serves to decrease the hit percentages towards the maximum distances for all hit chance talents.

## Free aiming

The first big question is *whether* hit percentages should be implemented in free aiming.

- On the one hand, it is *free* aiming.
  There should not be any mechanism to adjust the hit probability.
  After all, we are shooting where we are aiming!

- On the other hand, Gothic has the hit chances tightly integrated into the learning element of the game.
  Free aiming without some sort of hit probability would make the learning points obsolete.
  This also does not match the role-playing aspect of the game, when the hero has perfect accuracy when picking up a bow for the very first time in their life.

- Furthermore, having no hit probability would also be completely inbalanced when comparing auto aiming with free aiming.
  Using free aiming should not be too superiour, because there are players who prefer auto aiming that want to have a similar playing experience.

> [!NOTE]
> It is clear that free aiming, too, needs some sort of hit probability scaled by dexterity (Gothic 1) and hit chance talent (Gothic 2).

# Implementation

The next big question is *how* hit perceptages should be implemented in free aiming.

Gothic's auto aiming physically hits every shot.
Only when the shot arrives on target, Gothic calculates whether a hit registers based on probilities.
The same could be done for free aiming, but when a shot was aimed well and hits its target physically, it should naturally also register.
Otherwise free aiming looses much of its charme and logic.

To detach the player's skill from the in-game character skill, imperfect areodynamics offer a great solution: random scattering of shots based on character skill!

> [!TIP]
> If you prefer the hit probability based on Gothic's auto aiming while shooting arrows perfectly, refer to the configuration around [[GFA_TRUE_HITCHANCE|Free-Aiming-For-Ranged-Combat#gfa_true_hitchance]].

# Scattering

<img align="left" alt="Scattering cone" src="https://gfa.szapp.de/wiki/media/cone.png">

During a perfect shot, a projectil arrives exactly where it was aimed at.
A shot that is imprecise will arrive slightly off, that is, it deviates from the target.
From the perspective of the shooter, the origin of the flight trajectory, this deviation can be described as an angle.
Specifically that is the angle between the intended and the actual trajectory.

This angle-based scattering of shots forms a cone expanding from the origin centered around the imaginary aiming line.
In the illustration, the projectile is shot from left to right and the possible deviations form an expanding cone around the trajectory around the target (plus sign; colors carry no meaning).

A scattering cone already comes with interesting properties:

1. Each shot can be assigned a deviation in a range based on the character skill.
2. The maximum deviation can be decreased with increasing character skill to increase the hit probability. That means, the cone becomes tighter for higher skill level.
3. The hit probability naturally decreases with distance as the cone is expanding. The further away the target is, the larger the radius of the cone base at that distance.

It sounds like an expanding scattering cone is a perfect solution for a hit probability implementation!

Unfortunately, it is not.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gfa.szapp.de/wiki/media/study_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://gfa.szapp.de/wiki/media/study.png">
  <img alt="Autoaim" src="https://gfa.szapp.de/wiki/media/study.png">
</picture>
</div>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gfa.szapp.de/wiki/media/scatter_grid_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://gfa.szapp.de/wiki/media/scatter_grid.png">
  <img alt="Autoaim" src="https://gfa.szapp.de/wiki/media/autoaim.png">
</picture>
</div>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gfa.szapp.de/wiki/media/schematic_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://gfa.szapp.de/wiki/media/schematic.png">
  <img alt="Autoaim" src="https://gfa.szapp.de/wiki/media/autoaim.png">
</picture>
</div>

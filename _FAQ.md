[Do balancing issues arise from GFA?](#do-balancing-issues-arise-from-gfa)  
[How can I try this script package?](#how-can-i-try-this-script-package)  
[Which of the Gothic games does GFA support?](#which-of-the-gothic-games-does-gfa-support)  
[How do I install GFA into my Gothic installation?](#how-do-i-install-gfa-into-my-gothic-installation)  
[It does not work? What now?](#it-does-not-work-what-now)  
[Why does my game crash?](#why-does-my-game-crash)  
[What is the deal with the license? May I use GFA in my modification?](#what-is-the-deal-with-the-license-may-i-use-gfa-in-my-modification)  
[Why do I have a rock-like texture instead of a reticle on my screen?](#why-do-i-have-a-rock-like-texture-instead-of-a-reticle-on-my-screen)  
[I have a great idea for a feature! Could you implement it, please?](#i-have-a-great-idea-for-a-feature-could-you-implement-it-please)  
[I have found a bug. How can I report it?](#i-have-found-a-bug-how-can-i-report-it)  

----

### Do balancing issues arise from GFA?

It is difficult to answer this question with a clear "yes". GFA with all its features has been carefully tested by a group of dedicated testers that contributed a lot to adjusting any aspect of it to match the Gothic games' defaults. Eventually, the hit chance by scattering was brought very close to what is found in Gothic. Difference is noticeable at larger distances (more difficult with free aiming), however this well compensated by the ability to walk backwards while aiming.

The re-usable projectile feature (`GFA_REUSE_PROJECTILES`) is the remaining sub-feature that really has impact on balance. Since projectiles can be collected and re-used, the number of arrows and bolts in the world has to be adjusted. Read on [[here for more details and recommendations|Features-and-Configuration#recommended-initialization]].
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### How can I try this script package?

Anyone can try the free aiming by downloading the demo modifications. These extend the normal games of Gothic 1 and Gothic 2. So far these modifications are only available in German language, with English version on the way, to be released soon.  
You can easily download and try out GFA in the modifications by following the links provided in the [project readme](../#selected-modifications-featuring-gfa).
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Which of the Gothic games does GFA support? ###

GFA is made for Gothic 1 and Gothic 2 - NotR.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### How do I install GFA into my Gothic installation?

You can find the latest release [here](http://github.com/szapp/GothicFreeAim/releases/latest). Follow the installation instructions [[here|Installation-and-Requirements#wiki-wrapper]].
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### It does not work, what now?

Should the installation of GFA fail, please read through this README.md first. If this does not help, post your
problem into the mentioned forum thread (see **Contact and Discussion** below) with the following information:

  - What exaclty is not working: Is the game not launching (list possible parser errors)? Is nothing happing in the game
    (as if GFA was not installed)? Does the game crash (when and how)?
  - Attach possible error messages/codes
  - Attach the zSpy log
  - If possible, please post the output when entering `GFA info` into the F2-ingame-console.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Why does my game crash?

See **"It does not work? What now?"**. Additionally, it will be essential to describe your configuration, ideally by
attaching your files in `freeAim\config\`.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### What is the deal with the license? May I use GFA in my modification?

In the section **Installation** above, I have written what the license implies. Please read it, keep it in mind and
respect it. If you see a modification making use of this script and not mentioning it in the credits, feel free to
remind the creator of that mod of the license conditions or report them to me.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Why do I have a rock-like texture instead of a reticle on my screen?

You seem to have missed the textures. You can download them
[here](http://github.com/szapp/GothicFreeAim/releases/latest).
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I have a great idea for a feature! Could you implement it, please?

See **Future** and **Contact and Discussion** below for more information.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I have found a bug. How can I report it?

You can report bugs either in the forum thread or to me directly via the information in the section
**Contact and Discussion** or create a ticket directly here in the Github Issue Tracker. A good bug report should
include the following information:

 - Detailed description of what happened.
 - Detailed description of how it happened.
 - Output when entering `GFA info` into the F2-ingame-console.
 - zSpy Log.
 - The Access Violation message (if applicable).
 - Your configuration (attach the files in `freeAim\config\`).
 - Used versions of Ikarus/LeGo.
 - If possible: Your own attempts to isolate and reproduce the bug.


If your question is not listed here, please read through this README.md first, before posting into the forum thread or
asking for help (see **Contact and Discussion**).
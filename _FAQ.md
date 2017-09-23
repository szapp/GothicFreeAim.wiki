[Do balancing issues arise from GFA?](#do-balancing-issues-arise-from-gfa)  
[Is there an easy way to try and get a feel for this script?](#is-there-an-easy-way-to-try-and-get-a-feel-for-this-script)  
[How do I install GFA into my scripts?](#how-do-i-install-gfa-into-my-scripts)  
[I am getting an error while parsing: *"Syntax error : ï»¿ ( line 1 )"*, what now?](#i-am-getting-an-error-while-parsing-syntax-error--ï--line-1--what-now)  
[I am getting and error telling me *"CC_Register"* is missing, what now?](#i-am-getting-and-error-telling-me-cc_register-is-missing-what-now)  
[It does not work? What now?](#it-does-not-work?-what-now)  
[Why does my game crash?](#why-does-my-game-crash)  
[What is the deal with the license? May I use GFA in my modification?](#what-is-the-deal-with-the-license?-may-i-use-gfa-in-my-modification)  
[Why is the reticle not in the center of my screen?](#why-is-the-reticle-not-in-the-center-of-my-screen)  
[Why do I have a rock-like texture instead of a reticle on my screen?](#why-do-i-have-a-rock-like-texture-instead-of-a-reticle-on-my-screen)  
[How can I define critical hit zones for different monsters?](#how-can-i-define-critical-hit-zones-for-different-monsters)  
[Is this script still being developed?](#is-this-script-still-being-developed)  
[I have a great idea for a feature! Could you implement it, please?](#i-have-a-great-idea-for-a-feature!-could-you-implement-it,-please)  
[(I think) I have found a bug. How can I report it?](#(i-think)-i-have-found-a-bug.-how-can-i-report-it)  

----

### Do balancing issues arise from GFA?

No. The option, to collect/re-use projectiles, however, increases the amount of arrows/bolts (since the player will need
less of them). This should be kept in mind. If you disable this features, there is absolutely no impact on balance.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Is there an easy way to try and get a feel for this script?

Anyone can try the free aiming by downloading the demo modification (see link above). This can be done without much
effort. Note that this demo is in German.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### How do I install GFA into my scripts?

You can find the latest release [here](http://github.com/szapp/GothicFreeAim/releases/latest). Follow the instructions
above.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I am getting an error while parsing: *"Syntax error : ï»¿ ( line 1 )"*, what now?

In the zSpy log you should see which file was parsed last, before the error occured (presumably `Startup.d`). Open the
file and save it with the encoding *ANSI (Windows-1252)*.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I am getting and error telling me *"CC_Register"* is missing, what now?

Your version of LeGo is out dated: GFA requires LeGo 2.4.0 or higher.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### It does not work? What now?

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

### Why is the reticle not in the center of my screen?

You seem to be using version v0.1.0 of GFA. Update it to the
[latest version](http://github.com/szapp/GothicFreeAim/releases/latest).
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Why do I have a rock-like texture instead of a reticle on my screen?

You seem to have missed the textures. You can download them
[here](http://github.com/szapp/GothicFreeAim/releases/latest).
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### How can I define critical hit zones for different monsters?

In the default configuration the critical hit zones are defined very loosely as the head for all NPCs. This should be
adjusted if possible, since these definitions are very inaccurate. This has not been done to not conflict with mods that
do not include all monsters from Gothic II and to encourage you to put in a little work yourself. Nevertheless, well
defined critical hit zones (head for all native Gothic II creatures) are available in the
[mod scripts](http://www.worldofgothic.de/?go=moddb&action=view&fileID=1330) of the demo modification
*"Gothic II - Freies Zielen"*. Furthermore, in order to design your own critical hit zones, I created a script to help
with that. You can find it in the forum thread linked in the section **Contact and Discussion** below.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Is this script still being developed?

No, it is complete. See **Future** and **Contact and Discussion** below for more information.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I have a great idea for a feature! Could you implement it, please?

See **Future** and **Contact and Discussion** below for more information.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### (I think) I have found a bug. How can I report it?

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
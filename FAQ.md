**General Information**  
[What exactly is GFA?](#what-exactly-is-gfa)  
[How can I try this script package?](#how-can-i-try-this-script-package)  
[Which of the Gothic games does GFA support?](#which-of-the-gothic-games-does-gfa-support)  
[Can I use free aiming with an existing mod?](#can-i-use-free-aiming-with-an-existing-mod)  
[Do balancing issues arise from GFA?](#do-balancing-issues-arise-from-gfa)  
[Is GFA stable?](#is-gfa-stable)

**Installation Problems**  
[How do I install GFA into my Gothic installation?](#how-do-i-install-gfa-into-my-gothic-installation)  
[I get a parsing error "Unknown Var LEGO_DRAW3D". What's wrong?](#i-get-a-parsing-error-unknown-var-lego_draw3d-whats-wrong)  
[I get the error "Insufficient LeGo flags for Gothic Free Aim". What's wrong?](#i-get-the-error-insufficient-lego-flags-for-gothic-free-aim-whats-wrong)  
[Why do I have a rock-like texture instead of a reticle on my screen?](#why-do-i-have-a-rock-like-texture-instead-of-a-reticle-on-my-screen)  
[Moving while aiming does not work. What's wrong?](#moving-while-aiming-does-not-work-whats-wrong)  
[It doesn't work, what now?](#it-does-not-work-what-now)  
[Why does my game crash?](#why-does-my-game-crash)

**Miscellaneous Questions**  
[What is the deal with the license? May I use GFA in my modification?](#what-is-the-deal-with-the-license-may-i-use-gfa-in-my-modification)  
[Will GFA ever be available as a stand-alone patch that can be used with any mod?](#will-gfa-ever-be-available-as-a-stand-alone-patch-that-can-be-used-with-any-mod)  
[I have a great idea for a feature! Could you implement it, please?](#i-have-a-great-idea-for-a-feature-could-you-implement-it-please)  
[I have found a bug. How can I report it?](#i-have-found-a-bug-how-can-i-report-it)  

----

### What exactly is GFA?

GFA stands for Gothic Free Aim. It is a script package (source code) for Gothic 1 and Gothic 2 developers to incorporate into their modifications. Aside free aiming for ranged combat and spells, GFA offers some further features listed [[here|Features#wiki-wrapper]]. A big strength of GFA is its [[high configurability|Features-and-Configuration#configuration]].
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### How can I try this script package?

Anyone can try the free aiming by downloading the demo modifications. These extend the normal games of Gothic 1 and Gothic 2. These modifications are available in ![](media/flagDE.png)&nbsp;German, ![](media/flagEN.png)&nbsp;English, ![](media/flagPL.png)&nbsp;Polish and ![](media/flagRU.png)&nbsp;Russian language.  
You can easily download and try out GFA in the modifications by following the [[links|Demo-Mods#wiki-wrapper]] provided.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Which of the Gothic games does GFA support?

GFA is made for Gothic 1 and Gothic 2 - NotR.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Can I use free aiming with an existing mod?

~Unfortunately not. It is up to the mod creators to include GFA in their mod. However, GFA is designed to be extremely easy to incorporate with extensive [[documentation|home#wiki-content]], balancing and high stability (thanks to a lot of beta testing). The last remaining obstacle is for the mod developers to know about GFA. Consider it your job to bring GFA to their attention. Thank you!~  
  
**UPDATE:** **Yes, you can!** As of March 2018, I have managed to release GFA as a "stand-alone" patch, that should work with any Gothic 2 mod. You can find the download [here](https://forum.worldofplayers.de/forum/threads/?p=25754968). (The website is in German, but you should find the download link "Ninja_GFA.vdf" easily.) This patch was made possible with [Ninja](http://tiny.cc/GothicNinja).
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Do balancing issues arise from GFA?

It is difficult to answer this question with a clear "no". GFA with all its features has been carefully tested by a group of dedicated testers that contributed a lot to adjusting any aspect of it to match the Gothic games' defaults. Eventually, the hit chance by scattering was brought very close to what is found in Gothic. Difference is noticeable at larger distances (more difficult with free aiming), however this well compensated by the ability to walk backwards while aiming.

The re-usable projectile feature (`GFA_REUSE_PROJECTILES`) is the remaining sub-feature that really has impact on balance. Since projectiles can be collected and re-used, the number of arrows and bolts in the world has to be adjusted. Read on [[here for more details and recommendations|Features-and-Configuration#recommended-initialization]].
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Is GFA stable?

It is always difficult if not dangerous to guaranty stability. However, there are no known issues with the current version: GFA has been tested thoroughly for a period of more than two months by a group of independent and dedicated testers. Gothic 1 and Gothic 2 have both been played through completely with GFA without any problems or crashes.  
Consequently, it should be fair to claim that, in itself, GFA is stable; in conjunction with complex mods, however, full compatibility can of course not be guarantied.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### How do I install GFA into my Gothic installation?

You can find the latest release [here](http://github.com/szapp/GothicFreeAim/releases/latest). Follow the installation instructions [[here|Installation-and-Requirements#wiki-wrapper]].
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I get a parsing error "Unknown Var LEGO_DRAW3D". What's wrong?

Your LeGo version is older than 2.5.0. Check the [[installation requirements|Installation-and-Requirements#wiki-wrapper]].
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I get the error "Insufficient LeGo flags for Gothic Free Aim". What's wrong?

Your LeGo initialization is insufficient. Add the necessary package, as explained [[here|Features-and-Configuration#required-lego-packages]].
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Why do I have a rock-like texture instead of a reticle on my screen?

You seem to have missed the textures. You can download them
[here](http://github.com/szapp/GothicFreeAim/releases/latest).
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Moving while aiming does not work. What's wrong?

You might have missed the necessary animations, the additions to the `MDS`-files or deleting the compiled animation files. Please follow the installation instructions carefully ([[Gothic 1|https://github.com/szapp/GothicFreeAim/wiki/Installation-Steps-for-Gothic-1#inst6]], [[Gothic 2|Installation-Steps-for-Gothic-2#inst7]]).
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### It does not work, what now?

Should the installation of GFA fail, please make sure you followed the [[installation instructions|Installation-and-Requirements#wiki-wrapper]] correctly. With the zSpy enabled check for any error messages or warnings related to GFA and its initialization. If this does not help, [[share|Contact-and-Discussion#wiki-wrapper]] your problem with the following information:

  - What exactly is not working: Is the game not launching (list possible parser errors)? Is nothing happening in the game (as if GFA was not installed)? Does the game crash (when and how)?
  - Attach possible error messages/codes.
  - Attach the zSpy log.
  - If possible, please post the output when entering `GFA info` into the F2-ingame-console.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Why does my game crash?

See ["It does not work, what now?"](#it-does-not-work-what-now). Additionally, it will be essential to describe your configuration, ideally by attaching your files in `GFA\config\`.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### What is the deal with the license? May I use GFA in my modification?

There is a section in on the [[installation requirements wiki page|Installation-and-Requirements#usage-important]] with a description what the license implies. Please read it, keep it in mind and respect it. If you see a modification not mentioning their use of GFA anywhere, feel free to remind the creator of that mod of the license conditions or report them to me.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### Will GFA ever be available as a stand-alone patch that can be used with any mod?

~No. GFA is scripted and thus will always require being part of a compiled `Gothic.dat`. A stand-alone patch would require programming GFA from scratch.~  
  
**UPDATE:** **Yes!** See ["Can I use free aiming with an existing mod?"](#can-i-use-free-aiming-with-an-existing-mod) for the good news.
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I have a great idea for a feature! Could you implement it, please?

Your idea might already be possible with the [[extensive configuration|Features-and-Configuration#configuration]] of GFA. If not please [[share|Contact-and-Discussion#wiki-wrapper]] your thoughts and ideas!
<div align="right"><a href="#wiki-wrapper">Back to top</a></div>

### I have found a bug. How can I report it?

You can report bugs via any of the listed [[contact information|Contact and Discussion#wiki-wrapper]] or create a ticket directly here in the Github Issue Tracker. A good bug report should include the following information:

 - Detailed description of what happened.
 - Detailed description of how it happened.
 - Output when entering `GFA info` into the F2-ingame-console.
 - zSpy Log.
 - The Access Violation message (if applicable).
 - Your configuration (attach the files in `GFA\config\`).
 - Used versions of Ikarus/LeGo.
 - If possible: Your own attempts to isolate and reproduce the bug.

____

If your question is not listed here, please do not hesitate to [[ask for help|Contact-and-Discussion#wiki-wrapper]]!
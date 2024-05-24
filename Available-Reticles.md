Gothic Free Aim comes with a collection of reticle textures. Some of the reticles can be [[animated|Free-Aiming#reticle-helper-functions]]. Of course, GFA is not limited to the provided textures and you can [easily add your own](#add-new-reticle-textures).

Hovering over the reticles below with your mouse will show their string constant (as defined in [config/reticleTextures.d](../blob/master/_work/data/Scripts/Content/GFA/config/reticleTextures.d)), by which they are identified in the GFA scripts.

&nbsp;  
<div align="center">

![GFA_RETICLE_DOT](http://upload.worldofplayers.de/files10/reticleDot.png)
![GFA_RETICLE_CROSSTWO](http://upload.worldofplayers.de/files10/reticleCrossTwo.png)
![GFA_RETICLE_CROSSTHREE](http://upload.worldofplayers.de/files10/reticleCrossThree.png)
![GFA_RETICLE_CROSSFOUR](http://upload.worldofplayers.de/files10/reticleCrossFour.png)
![GFA_RETICLE_X](http://upload.worldofplayers.de/files10/reticleX.png)
![GFA_RETICLE_CIRCLE](http://upload.worldofplayers.de/files10/reticleCircle.png)
![GFA_RETICLE_CIRCLECROSS](http://upload.worldofplayers.de/files10/reticleCircleCross.png)
![GFA_RETICLE_DOUBLECIRCLE](http://upload.worldofplayers.de/files10/reticleDoubleCircle_A.gif)  
![GFA_RETICLE_PEAK](https://upload.worldofplayers.de/files10/reticlePeak_A1.gif)
![GFA_RETICLE_NOTCH](http://upload.worldofplayers.de/files10/reticleNotch_A.gif)
![GFA_RETICLE_TRI_IN](http://upload.worldofplayers.de/files10/reticleTriIn_A.gif)
![GFA_RETICLE_TRI_IN_DOT](http://upload.worldofplayers.de/files10/reticleTriInDot_A.gif)
![GFA_RETICLE_TRI_OUT_DOT](http://upload.worldofplayers.de/files10/reticleTriOutDot_A.gif)
![GFA_RETICLE_DROP](http://upload.worldofplayers.de/files10/reticleDrop_A.gif)
![GFA_RETICLE_FRAME](http://upload.worldofplayers.de/files10/reticleFrame.png)
![GFA_RETICLE_EDGES](http://upload.worldofplayers.de/files10/reticleEdges.png)  
![GFA_RETICLE_BOWL](http://upload.worldofplayers.de/files10/reticleBowl.png)
![GFA_RETICLE_HORNS](http://upload.worldofplayers.de/files10/reticleHorns.png)
![GFA_RETICLE_BOLTS](http://upload.worldofplayers.de/files10/reticleBolts.png)
![GFA_RETICLE_BLAZE](http://upload.worldofplayers.de/files10/reticleBlaze_.gif)
![GFA_RETICLE_WHIRL](http://upload.worldofplayers.de/files10/reticleWhirl_A.gif)
![GFA_RETICLE_BRUSH](http://upload.worldofplayers.de/files10/reticleBrush.png)
![GFA_RETICLE_SPADES](http://upload.worldofplayers.de/files10/reticleSpades.png)
![GFA_RETICLE_SQUIGGLE](http://upload.worldofplayers.de/files10/reticleSquiggle.png)

</div>

## Add New Reticle Textures

To add a new reticle texture, create an image with the dimensions 64x64. The reticle in it should be all white `#FFFFFF` (possibly with a black 1px outline `#000000`). Create an alpha channel for the transparent areas (corresponding to black in the above images) and export the texture to `TGA` format.

Move the file into `_work/data/Textures/` (where the default reticles are) and add the file name (all capitalized) as a new string constant to [config/reticleTextures.d](../blob/master/_work/data/Scripts/Content/GFA/config/reticleTextures.d).

If you want to animate the reticle, create one texture for each animation frame with the file post fix `_xx`, where `xx` is a two digit frame number starting from 0, e.g `reticleName_00.tga` to `reticleName_08.tga`. When adding the reticle as a string constant, leave out the this post fix, e.g. `"GFA_RETICLENAME.TGA"`.

> [!Note]
> Keep in mind, that when shipping your final mod project, that all reticles have to be present in compiled form (.tex). Gothic compiles textures automatically, but only when they are used in-game at least once. So make sure you display each reticle at least once in your game before packing/releasing your mod.

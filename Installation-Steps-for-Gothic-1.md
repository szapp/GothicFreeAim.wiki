Check the [[installation requirements|Installation-and-Requirements]] first.

## Usage (Important!)

By using these scripts, you agree to the terms of the **[MIT License](http://opensource.org/licenses/MIT)** and need to include the license as well as visible mentions of the original author when redistributing your source code.

Please respect my efforts and accredit my work in your project accordingly by visibly mentioning the name of the project, the original author and a link to this repository, i.e:
> Gothic Free Aim by mud-freak (@szapp) https:<span></span>//github.com/szapp/GothicFreeAim

<br/>

## Installation Steps for Gothic 1

1. <a name="inst1"></a>Make sure [Ikarus](http://forum.worldofplayers.de/forum/threads/1299679) and [LeGo](http://lego.worldofplayers.de) are installed and parsed in `_work\data\Scripts\Content\Gothic.src`.
2. <a name="inst2"></a>Copy all files from this repository into your Gothic installation. Mind the relative paths. Do not forget the binary files (GFA_Textures.zip) that come with the [release](../releases).
3. <a name="inst3"></a>Have the files parsed:  
    - In `_work\data\Scripts\Content\Gothic.src`, somewhere **after** Ikarus, LeGo and `ANIMS\FOCUS.D`, add
      ```
      GFA\GFA_G1.src
      ```
    - In `_work\data\Scripts\System\Camera.src`, at the end, add
      ```
      GFA\Camera.src
      ```
    - In `_work\data\Scripts\System\ParticleFX.src`, at the end, add
      ```
      GFA\PFX_G1.src
      ```
    - In `_work\data\Scripts\System\SFX.src`, at the end, add
      ```
      GFA\SFX.src
      ```
    - In `_work\data\Scripts\System\VisualFX.src`, at the end, add
      ```
      GFA\VisualFX.src
      ```
    - In `_work\data\Scripts\System\Menu.src`, between `_intern\menu.d` and `menu\menu_main.d`, add
      ```
      GFA\Menu.src
      ```
4. <a name="inst4"></a>Add a new menu entry to the options game menu. With this users can enable and disable free aiming from the options menu. Keep in mind, that there are still players preferring keyboard controls over mouse. Free aiming will always be possible to disable in the `Gothic.ini` file.

    - In `_work\data\Scripts\System\Menu\Menu_Opt_Game.d` find `items[XX] = "MENUITEM_GAME_BACK";` in the instance
      `MENU_OPT_GAME` and change it to
      ```D
      items[XX]       = "MENUITEM_OPT_GFA";
      items[XX+1]     = "MENUITEM_OPT_GFA_CHOICE";

      items[XX+2]     = "MENUITEM_GAME_BACK";
      ```
      By default, `XX` is 13 and it should look like this afterwards:
      ```D
      items[13]       = "MENUITEM_OPT_GFA";
      items[14]       = "MENUITEM_OPT_GFA_CHOICE";

      items[15]       = "MENUITEM_GAME_BACK";
      ```

    - In the same file find `posy = MENU_BACK_Y;` in the instance `MENUITEM_GAME_BACK` and change it to
      ```D
      posy = MENU_BACK_Y+300;
      ```

    - In `_work\data\Scripts\System\GFA\instances\Menu_Opt_GFA.d` set the constant `GFA_MENU_ID` to the next
      available slot in the menu, typically `(XX-1)/2+1` which is 7 by default. For example:
      ```D
      const int  GFA_MENU_ID        = 7; // Next available Y-spot in game menu = entry number
      ```

    - In the same file you might have to adjust the menu labels. By default they are in German.
      ```D
      // Menu text labels
      const string GFA_MENU_LABEL   = "Freies Zielen";            // "Free aiming"
      const string GFA_MENU_CHOICES = "aus|an";                   // "off|on"
      const string GFA_MENU_DESCR   = "Erfordert Maus Steuerung"; // "Requires mouse controls"
      ```

5. <a name="inst5"></a>In `_work\data\Scripts\Content\Story\Startup.d` find the function `INIT_Global()`. If you do not have that function yet, create it and call it from all `INIT_*()` functions in that file (not the `INIT_SUB_*()` functions!). Inside, either somewhere *after* Ikarus and LeGo or *instead* of them, initialize Gothic Free Aim with
    ```D
    GFA_Init(GFA_ALL);
    ```
    `GFA_ALL` will enable all features that come with this script package. You can disable features like so
    ```D
    GFA_Init(GFA_ALL & ~GFA_REUSE_PROJECTILES);
    ```
    Read on [[here|Features-and-Configuration#initialization-by-features]] to find out more about the different
    features.  
    &nbsp;  
    If you initialize LeGo *before* GFA, make sure to do so with the necessary LeGo packages for GFA (`LeGo_All` is
    not enough!): [[Required Lego Packages|Features-and-Configuration#required-lego-packages]].
6. <a name="inst6"></a>Make sure you have the following three files.  
    `_work\data\Anims\Humans.mds`  
    `_work\data\Anims\MDS_Overlay\Humans_BowT2.mds`  
    `_work\data\Anims\MDS_Overlay\Humans_CBowT2.mds`  
    If not, extract them from `Data\anims.VDF` with the
    [GothicVDFS-tool](http://www.worldofgothic.com/dl/?go=dlfile&fileid=99) of the mod development kit.
7. <a name="inst6"></a>In `_work\data\Anims\Humans.mds` add the lines as indicated in
    `_work\data\Anims\Humans.mds.additions`. Make sure you add the lines **before** the two closing brackets "`} }`"
    at the end of the file.  
    Do the same analogous for `_work\data\Anims\MDS_Overlay\Humans_BowT2.mds.additions` and
    `_work\data\Anims\MDS_Overlay\Humans_CBowT2.mds.additions`.

    For Gothic to detect the changes to the animation files, tick `VDFS physical first` in the
    `GothicStarter_mod.exe`. (This won't be necessary once you pack everything into a mod-file in your final mod.)

After parsing the scripts, GFA should be fully implemented. Read on [[here|Features-and-Configuration#wiki-wrapper]] to find out how to adjust GFA to your preferences.

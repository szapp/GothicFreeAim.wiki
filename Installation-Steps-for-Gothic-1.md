 1. Make sure [Ikarus](http://forum.worldofplayers.de/forum/threads/1299679) and [LeGo](https://app.assembla.com/spaces/lego2/subversion/source/HEAD/dev) are installed and parsed in `_work\data\Scripts\Content\Gothic.src`.
 2. Copy all files from this repository into your Gothic installation. Mind the relative paths. Do not forget the
    binary files (textures) that come with the [release](http://github.com/szapp/GothicFreeAim/releases/latest).
 3. Have the files parsed:
    1. Add the line `FREEAIM\freeAim_G1.src` to `_work\data\Scripts\Content\Gothic.src` somewhere
       **after** Ikarus, LeGo and `ANIMS\FOCUS.D`.
    2. Add the line `camera\caminstfreeaim.d` to the end of `_work\data\Scripts\System\Camera.src`.
    3. Add the line `Pfx\PfxInstFreeAim_G1.d` to the end of `_work\data\Scripts\System\PFX.src`.
    4. Add the line `sfx\sfxinstfreeaim.d` to the end of `_work\data\Scripts\System\SFX.src`.
    5. Add the line `visualfx\visualfxfreeaim.d` to the end of `_work\data\Scripts\System\VisualFX.src`.
    6. Add the line `menu\menu_opt_game_freeaim.d` to `_work\data\Scripts\System\Menu.src` between `_intern\menu.d` and `menu\menu_main.d`.
 4. Add a new menu entry to the options game menu. With this you can enable and
    disable free aiming from the options menu. Keep in mind, that there are still players preferring keyboard controls
    over mouse. Free aiming will always be possible to disable in the `Gothic.ini` file.
    1. Extend the instance `MENU_OPT_GAME` in `_work\data\Scripts\System\Menu\Menu_Opt_Game.d` with the following two
    lines just before `items[XX] = "MENUITEM_GAME_BACK";`, where `XX` is the index. Of course, increase `XX` to `XX+2`
    for `MENUITEM_GAME_BACK`.
    
        ```
            items[XX]       = "MENUITEM_OPT_GFA";
            items[XX+1]     = "MENUITEM_OPT_GFA_CHOICE";
        ```
    
    2. In the same file change `posy = MENU_BACK_Y;` in the instance `MENUITEM_GAME_BACK` to `posy = MENU_BACK_Y+300;`.
    This re-positions the menu entries such that everything fits vertically.
    3. Set the constant `MENU_ID_GFA` in `Menu_Opt_Game_FreeAim.d` to the next available slot in the menu, typically
    `(XX-1)/2`. For example:

        ```
        const int  MENU_ID_GFA      = 7; // Next available Y-spot in the menu
        ```
        
    4. You might have to adjust the labels in `_work\data\Scripts\System\Menu\Menu_Opt_Game_FreeAim.d`. By default they are in German.

 7. Initialize free aim by adding the line `GFA_Init(GFA_ALL);` in to the function `INIT_Global()` in
    `_work\data\Scripts\Content\Story\Startup.d` either somewhere *after* Ikarus and LeGo or *instead* of them.  
    If you do not have the function `INIT_Global()` yet, create it and call it from all `INIT_*()` functions in that
    file (not the `INIT_SUB_*()` functions!).
    `GFA_ALL` can be adjusted based on the features you want to initialize. Read on (here)[configuration] to find out more about it.
 8. Add the lines as indicated in `_work\data\Anims\Humans.mds.additions` into `_work\data\Anims\Humans.mds`. Do the
    same analogous for `_work\data\Anims\MDS_Overlay\Humans_BowT2.mds.additions` and
    `_work\data\Anims\MDS_Overlay\Humans_CBowT2.mds.additions`.
 9. Backup and delete the files `_work\data\Anims\_compiled\HUMANS.MDH`, `_work\data\Anims\_compiled\HUMANS_BOWT2.MDH`
    and `_work\data\Anims\_compiled\HUMANS_CBOWT2.MDH`.  
    You might have to start the game twice for the animations to fully work.

After parsing the scripts, GFA should be fully implemented. Read on [here](configuration) to find out how to adjust GFA to your preferences.
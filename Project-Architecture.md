Gothic Free Aim is organized into internal functions ([_intern](../blob/master/_work/data/Scripts/Content/freeAim/_intern)) and configuration functions ([config](../blob/master/_work/data/Scripts/Content/freeAim/config)).

This diagram shows how all the functions of GFA are connected. When not otherwise specified, arrows denote one function
calling another. The left column represents the engine, the middle shows the internal functions and on the right
are the config functions.

To understand the architecture, it is recommended to read from right to left:  
 &nbsp; config &#9656; wrapper functions &#9656; underlying mechanics &#9656; engine hooks  
Features are color coded (see legend).

This is a vector graphic: Open it in your web browser and zoom in to read everything.

[![Project architecture](https://rawgit.com/szapp/GothicFreeAim/media/wiki/architecture.svg)](https://rawgit.com/szapp/GothicFreeAim/media/wiki/architecture.svg)
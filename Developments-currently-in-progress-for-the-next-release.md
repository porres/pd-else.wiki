**Thirtieth first Beta Release of ELSE 1.0-0:**
---------------------------

Objects count: total of 377 (232 signal and 145 control objects)! 

This library version needs at least Pd version 0.51-1 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta31/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-31 -  this tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

Breaking changes:
- [xgate~] & [xselect~] removed linear crossfade option, instead of adding this option to all the other objects that were similar, it was decided just not to support this option, as it doesn't seem the best option.
- [rec~] renamed to [tabwriter~], so it's related to [tabwrite~] and [tabplayer~]. Design has changed as well.

Non breaking changes:
- [mono.rev~] and [stereo.rev~]: Default wet values is now "0.5". 
- [rec.file~]: minimum fade is now 0 ms. 
- [pvoc.live~]: 1st buffer size argument is not obligatory anymore, default is 5000ms. 
- [stretch.shift~~]: 1st argument default is now 5000ms like in [pvoc.live~]. 

Improvements/fixes:
- [else]: fixed Pd version check (minimum should have been 0.51-1, not 0.51-0). 
- [tempo] & [tempo~]: added 'hz' time measure and messages with more than one item (like 'ms 100') now sets other parameters. 
- [function]: improvements on drawing instructions, don't draw if it should not be visible. Now inlet/outlets are only shown if in edit mode and if no send/receive symbol are given.
- [tabplayer~]: fixed -loop flag. 
- [slider2d]: init message fixed. 
- [circle] & [slider2d]: Now these can be used in a GOP (Graph On Parent) buried more than one level of depth (this means it can be used anywhere) - this is thanks to a new implementation based on the new [pad] object. 
- [button]: this is now a compiled object and can now be used inside GOP (in any depth level). You can set colors and different dimension sizes for x/y axis. 
- 4 new objects for a total of 377: [gbman], [pad], [perlin~] and [batch.write~].
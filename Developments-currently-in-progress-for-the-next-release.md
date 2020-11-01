**Thirtieth third Beta Release of ELSE 1.0-0:**
---------------------------

Objects count: total of 380 (233 signal and 147 control objects)! 

This library version needs at least Pd version 0.51-1 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta33/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-33 -  this tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

Breaking changes:
- [nbang]: default is now '0'.
- [lastvalue]: default is now 'none'.
- [drum.seq]: tracks and slots are now indexed from 1 (like sequencer/sequencer~/imp.seq~).
- [sequencer]: float now outputs value.
- [sequencer~]: float method removed, it is now a "goto" message.
- [pic]: set message removed.

Improvements/fixes:
- [drum.seq]: fixed crashing at creation. Added goto message and bang method.
- [sequencer] now allows symbols/bangs as elements, and a new "-" syntax joins elements together or represents a pause. A new 'goto' message sets index but doesn't output as the float method used to.
- [nbang] now allows '0' bangs.
- Fixed all band limited oscillators.
- [lastvalue] has lots new functionalities, like setting to 'none', which prevents output when first value is received.
- [stack]: new store method/flag, dump method and now clicking the object opens window. Fixed a bug where you always had "list" selector displayed.
- [midi] new dump method.
- 1 new object for a total of 380: [combine] 
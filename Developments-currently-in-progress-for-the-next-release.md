**Thirtieth fifth Beta Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 383 (232 signal and 151 control objects)! 

This library/tutorial pack version needs at least Pd version 0.51-3 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta35/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-35 -  this tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

Breaking changes:
- [moses~] object deleted (that was just stupid, right?)
- [setmess] object deleted (use the new [insert] object instead)
- [coin]/[coin~] objects deleted (use the new [chance]/[chance~] objects instead now)
- [plate.rev~] not a real issue I hope, but now we have some default parameters other than 0.

Breaking enhancement:
- [sequencer] new middle outlet to output rests and "." are now filtered to represent a "tie"

Enhancements/fixes:
- [mono] fixed input bug, now picthes need to be >= 0, otherwise it's ignored
- [routeall] new right inlet sets element to match to
- [bangdiv] new right outlet bangs when there is a rest
- [group] new right outlet bangs when there's no remainder
- [drum.seq] outputs bangs when reaching the end of the sequence. Export now takes an argument to define a single track number to export.
- 6 new objects for a total of 383: [markov], [euclid], [spread], [chance], [chance~] and [insert]
**Fortieth first Beta Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 424 (240 signal and 184 control objects)! 

This library/tutorial pack version needs at least Pd version 0.51-3 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta41/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-41 - check the link for its changelog! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

See also ELSE compiled to run inside Camomile so you can build VSTs: https://github.com/porres/Camomile-ELSE/releases/tag/beta41

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [limit]: ignore mode behaviour changed, now the limit clock gets restarted when new messages come in before the time limit.

Enhancements/fixes:
- [messbox] expands $0 and takes "$1", fixed regression bug with append message, handle displacement and other improvements.
- [morph] behaviour is now better thanks to the changes in [limit].
- [scales] added 3rd outlet for scale output in cents.
- [slider2d] fixed bug by removing unnecessary cnv.
- 3 new objects for a total of 424: [glide], [glide2] and [presets]. 

--------------------------------------

**TUTORIAL:**
- incremented an example to include the new [glide/[glide2] object
- incremented example on [eqdiv] to also include [gmean] and [amean] as means to generate scales
- fixed some minor bugs .

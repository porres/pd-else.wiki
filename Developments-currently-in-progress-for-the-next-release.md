**8th Release Candidate of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 478 (248 signal objects and 230 control objects)! 

- 269 coded objects (166 signal objects / 103 control objects)
- 209 abstractions (82 signal objects / 127 control objects)

This library/tutorial pack version needs at least Pd version 0.53-2 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-rc8/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download ELSE directly via Pd (in Help => Find Externals).

When you download via Pd you also get ELSE with the "Live Electronics Tutorial" directly via Pd. Just find the 'Live-Electronics-Tutorial' folder inside the 'else' folder! The "Live Electronics Tutorial" follows the same version of the library, it is compatible to the same version of ELSE and it has its own repository, available in: <https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-rc8>! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it. The last experimental version of ELSE and the tutorial is always downloadable as a single package directly from within Pure Data. Other earlier experimental versions reside in this repository of the ELSE library.

Note that the ELSE library is still in an experimental stage ("release candidate" stage at this point), this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

See also ELSE compiled to run inside Camomile so you can build VSTs: https://github.com/porres/Camomile-ELSE/releases

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [canvas.name] no more '-w' flag as it is now the default and only option.
- [numbox~] 'set' method renamed to 'init', input values are now clipped to min/max range

Enhancements/fixes:
- [else]: now loads a browser tcl/tk plugin for browsing ELSE's object and adding them to your patch when right clicking anywhere on a patch. Fixed the warning to say that the Live-Electronics-Tutorial is part of the downloaded package. The object was also simplified to not print info all the time and the argument was removed.
- [dir] open message without a symbol opens the directory where the binary resides
- [fbdelay~] fixed regression bug from rc5 where this was blowing up
- [openfile] now opens files from search paths, not only in the patch's directory
- [numbox~] implemented a new double click feature that sets to the 'init' value.
- [button]: added toggle/bang mode, bang/float/set messages.
- [note]: fixed setting receive name from properties.
- [plaits~] fixed parameter's out of range issues
- [graph~]/[spectrograph~] do not allow mouse clicks on arrays no more...
- [sfont~] fixed compilation for linux manjaro.
- [keyboard] fixed zooming issues.
- [note] fixed loading receive flag.
- 3 new objects for a total of 478: [knob] (yay, finally a knob), [var] and [clouds~].

--------------------------------------

**TUTORIAL:**
- new example to promote [clouds~]
- Total number of examples is now 499

--------------------------------------

- [out~]/[out4~]/[out8~] abstractions are now multichannel aware (not yet)
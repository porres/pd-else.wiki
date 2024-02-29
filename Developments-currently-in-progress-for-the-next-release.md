**12th Release Candidate of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

This library/tutorial pack version needs at least Pd version 0.54-1 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-rc12/README.md for more details (also available as a PDF in the download). You can also download ELSE directly via Pd (in Help => Find Externals). You can also download the latest hardcode bleeding edge from github actions for the main platforms.

When you download via Pd you also get ELSE with the "Live Electronics Tutorial" directly via Pd. Just find the 'Live-Electronics-Tutorial' folder inside the 'else' folder! The "Live Electronics Tutorial" follows the same version of the library, it is compatible to the same version of ELSE and it has its own repository, available in: <https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-rc12>! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it. The last experimental version of ELSE and the tutorial is always downloadable as a single package directly from within Pure Data. Other earlier experimental versions reside in this repository of the ELSE library.

Note that the ELSE library is still in an experimental stage ("Release Candidate" phase at this point), this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [plaits~] changed inlet order of modulation inputs
- [gbman~] output is now filtered to remove DC and rescaled for a proper -1 to 1 audio output range

Enhancements/fixes/other changes:
- [knob] now prevents a tcl/tk error if lower and upper values are the same
- add "mc" awareness to: (nothing yet)
- The ELSE library now loads a modified version of [pdlua] by Tim Schoen that allows graphics and also a new object for lua scripting.
- 2 new objects: [vcf2~] and [damp.osc~] (one needs mc awareness, but nothing yet)

Objects count: total of 530 (287 signal objects [82 of which are MC aware] and 242 control objects)! 

- 308 coded objects (201 signal objects  / 107 control objects)
- 221 abstractions (86 signal objects / 135 control objects)

--------------------------------------

**TUTORIAL:**
- New examples and revisions to add the new objects, features and breaking changes in ELSE. 
- Total number of examples is now 515!

--------------------------------------
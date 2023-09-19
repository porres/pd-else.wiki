**10th Release Candidate of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

This library/tutorial pack version needs at least Pd version 0.54-0 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-rc9/README.md for more details (also available as a PDF in the download). You can also download ELSE directly via Pd (in Help => Find Externals). You can also download the latest hardcode bleeding edge from github actions for the main platforms.

When you download via Pd you also get ELSE with the "Live Electronics Tutorial" directly via Pd. Just find the 'Live-Electronics-Tutorial' folder inside the 'else' folder! The "Live Electronics Tutorial" follows the same version of the library, it is compatible to the same version of ELSE and it has its own repository, available in: <https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-rc9>! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it. The last experimental version of ELSE and the tutorial is always downloadable as a single package directly from within Pure Data. Other earlier experimental versions reside in this repository of the ELSE library.

Note that the ELSE library is still in an experimental stage ("release candidate" stage at this point), this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [rms~] and [peak~], new 'lin' method instead of old ones, -lin flag instead of -db and now default is 'db'
- [fbsine~] default now is filter on

Enhancements/fixes/other changes:
- [adsr~] fixed 'lin' message 
- [maxpeak~] added 'lin' method 
- [loadbanger] added '-fin' flag 
- [knob] and [numbox~] allow min value greater than max, renamed min/max to lower/upper
- Improved peak metering for [meter~], meter2~], [meter4~] and [meter8~]
- Added MC support to [sine~], [cosine~], [fbsine~] and [adsr~].
- Added internal wavetable lookup instead of trig functions for [sine~], [cosine~], [fbsine~], [sin~] and more stuff (improves efficiency and accuracy).
- Fixed [conv~] which had been ruined for way too long.
- [conv~] fixed flush and clear messages.
- 2 new objects: [list.inc] and [circuit~].

Objects count: total of 511 (274 signal objects and 237 control objects)! 

- 292 coded objects (187 signal objects / 105 control objects)
- 219 abstractions (87 signal objects / 132 control objects)

--------------------------------------

**TUTORIAL:**
- New examples and revisions to add the new objects in ELSE. Total number of examples is now 509!

--------------------------------------
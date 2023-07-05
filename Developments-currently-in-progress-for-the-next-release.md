**9th Release Candidate of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 480 (250 signal objects and 230 control objects)! 

- 270 coded objects (167 signal objects / 103 control objects)
- 211 abstractions (84 signal objects / 127 control objects)

This library/tutorial pack version needs at least Pd version 0.54-0 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-rc8/README.md for more details (also available as a PDF in the download). You can also download ELSE directly via Pd (in Help => Find Externals). You can also download the latest hardcode bleeding edge from github actions for the main platforms.

When you download via Pd you also get ELSE with the "Live Electronics Tutorial" directly via Pd. Just find the 'Live-Electronics-Tutorial' folder inside the 'else' folder! The "Live Electronics Tutorial" follows the same version of the library, it is compatible to the same version of ELSE and it has its own repository, available in: <https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-rc8>! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it. The last experimental version of ELSE and the tutorial is always downloadable as a single package directly from within Pure Data. Other earlier experimental versions reside in this repository of the ELSE library.

Note that the ELSE library is still in an experimental stage ("release candidate" stage at this point), this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [out1~] removed, use [out.mc~] instead now.
- [sin~] doesn't take float input anymore.

Enhancements/fixes:
- Added MC (multichannel connection) support for some objects (very few gained it out of the box for being abstractions, lke [gain~]), they are: [ceil~], [floor~], [rint~], [trunc~], [sin~], [cents2ratio~], [ratio2cents~], [db2lin~], [lin2db~] (now a compiled object), [gain~], [samps2ms~], [ms2samps~], [mag~], [pol2car~]/[car2pol~] (now compiled objects), [bitnormal~], [sig2float~], [flot2sig~], [op~],
- added "not" operation (!) to [op] and [op~].
- [adsr~] and [asr~] fixed 2nd outlet in log mode.
- [stepnoise~] and [rampnoise~] fixed hz argument with 'seed' flag.
- 7 new objects for a total of 483: [sfz~], [nchs~], [mix~], [out.mc~], [osc.mc~], [phaseseq~] and [oscnoise~].

--------------------------------------

**TUTORIAL:**
- nothing yet... lop~
- Total number of examples is 500

--------------------------------------
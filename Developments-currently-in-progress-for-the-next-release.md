**Fortieth third Beta Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 431 (242 signal and 189 control objects)! 

This library/tutorial pack version needs at least Pd version 0.51-3 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta43/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-43 - check the link for its changelog! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

See also ELSE compiled to run inside Camomile so you can build VSTs: https://github.com/porres/Camomile-ELSE/releases/tag/beta43

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- envelope~: phase argument removed, use a flag now
- range~: reset method replaced by a bang message
- rad2hz~ and hz2rad~ have been removed... it was just too stupid... others like that might go too...

Enhancements/fixes:
- [envelope~] added 3 new envelope types: vsaw (variable saw), gauss (gaussian) and trap (trapezoid).
- [grain.synth~]/[grain.sampler~]/[grain.live~], added more envelope options (hann, tri and gaussian).
- [midi2freq] can now convert lists.
- [pattern] fixed crash.
- [morph] added exponential factor to morph.
- [presets] added exponential factor to morph too besides interpolation.
- [op]/[op~] added '%' (fmod) operator
- [drive~] added a 3rd new mode
- [glide~]/[glide2~] fixed a bug when updating the target before reaching the last target
- 8 new objects for a total of 431: [gaussian~], [pimpmul~], [freq2midi], [deg2rad], [rad2deg], [pz2coeff], [coeff2pz] and [zbiplot]

--------------------------------------

**TUTORIAL:**
- added examples for [freq2midi], [gaussian~] oscillator and gaussian envelope.
- revised 14-Triggers-LFO-LFNoise section, added more examples with more objects, including the new [pimpmul~] object.
- added an example for [impseq~] in 19-Sequencing.
- Filters-II section Revised/Rewrritten, fixed some bugs/translations, added a new section about Moving Average Filters, added new examples and now we're using new objects from the ELSE library [pz2coeff], [coeff2pz] and [zbiplot].
- Total number of examples is now 440!

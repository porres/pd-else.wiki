**Fortieth fourth Beta Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 433 (242 signal and 191 control objects)! 

This library/tutorial pack version needs at least Pd version 0.51-3 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta44/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-43 - check the link for its changelog! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

See also ELSE compiled to run inside Camomile so you can build VSTs: https://github.com/porres/Camomile-ELSE/releases/tag/beta44

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- stack: removes -store and export functionality in favor of a new [store] object
- midi: start message now only sets to slave mode. Added a new 'play' message that works a bit like the old start.

Enhancements/fixes:
- [midi]; added 'loop' method; 'read' message now warns when file is not found, same for file argument; [midi] now correctly finds "end of track"; opening files while reading an old one now restart from the beginning. Import/export to txt files; new clear message; fixed dump message; fix stop message when in 'clock' mode.
- [nmess] fixed initialization, this fixes many abstractions ([samps2ms], [gran.player~], [pvoc.player~] and probably much more).
- [keyboard]: new 'set' message and a new (considered better) color scheme.
- [op] fixed "<<" and ">>" and symbol input to set the operator
- [gain~]/[gain2~], fixed loading args correctly
- minor fixes in [group] and [circle]
- [tabplayer~]: fix arg loading.
- [function]: fixed initialization.
- [presets]: fixed asking to save, addd click functionality to open edit window.
- 2 new objects for a total of 433: [rec] and [store].

--------------------------------------

**TUTORIAL:**
- Revised 19-Sequencing, added an example for [presets], added new examples to reflect new features and objects ([midi] / [rec] / [store]).

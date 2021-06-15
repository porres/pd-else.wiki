**Fortieth second Beta Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 425 (240 signal and 185 control objects)! 

This library/tutorial pack version needs at least Pd version 0.51-3 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta42/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-41 - check the link for its changelog! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

See also ELSE compiled to run inside Camomile so you can build VSTs: https://github.com/porres/Camomile-ELSE/releases/tag/beta42

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [sequencer]: bar outlet now gives bar number instead of 'bang' - (and default now is 'empty', where nothing comes out!)

Enhancements/fixes:
- [unmerge] fixed output for mixed (float/symbol) input.
- [break] now can break with symbols more than character that matches the argument.
- [presets] fixed a bug where it didn't handle messages with a single '|' (as needed for [else/sequencer]).
- [sequencer]: fixed float input not take into acccount barlines as elements in the sequence. Fixed dealing with actual symbols thatr start with "-" (by not considering a symbol separator). Added 'clear' method - plus other fixes.
- [sample~]: fixed 'load' message.
- 1 new object for a total of 425: [pattern]. 

--------------------------------------

**TUTORIAL:**
- revised '01-Pd.Quickstart/2.syntax'

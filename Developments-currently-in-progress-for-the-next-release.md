**Fortieth fifth Beta Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 435 (241 signal and 194 control objects)! 

This library/tutorial pack version needs at least Pd version 0.52-0 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta45/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-45 - check the link for its changelog! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

See also ELSE compiled to run inside Camomile so you can build VSTs: https://github.com/porres/Camomile-ELSE/releases

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [sr~] removed functionality to set sample rate because it doesn't work any more in Pd 0.52 (will try to figure out how t bring this back).
- [output~] object removed. I always hated it! Now Vanilla has one with the same name as of Pd 0.52, which also bad, but nothing justifies keeping this here now...
- [canvas.wname] object removed, this functionality is now incorporated into [canvas.name].
- [ctl.in] added a new mid inlet for control number.
- [clock] renamed to [midi.clock] / [clock] is now a new object

Enhancements/fixes:
- [note]: support for italic variants of DejaVu Sans Mono thanks to Pd 0.52.
- [sample~]: added support for .caf sound file thanks to Pd 0.52.
- [display]: improved efficiency in canvas label handling thanks to improvements in GUI labels in Pd 0.52.
- [else]: fixed minimum Pd version checking.
- [loadbanger]/[lb]: now reacts to 'loadbang' message sent to subpatch/abstraction.
- [sequencer]: fixed bug getting the right index.
- [player~]: fixed sample rate compensation on 'open' message.
- [message] can now expand dollar signs via inlet;
- [median~] fixed it blowing up Pd;
- [bin.shift~] fixed "divide by 0" warning;
- [ctl.out] added arg to set control #;
- [canvas.name] added -w and -env flag;
- [pattern] added a 'i' flag to output index;
- 4 new objects for a total of 434: [metronome], [clock], [tap] and [midi.learn]. 

--------------------------------------

**TUTORIAL:**
- small fixes/improvements; a mentioning of the new [midi.learn]/[tap] objects; and new examples for [metronome] and [clock]. Total number of examples is now 452.
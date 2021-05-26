**Fortieth Beta Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

Objects count: total of 421 (240 signal and 181 control objects)! 

This library/tutorial pack version needs at least Pd version 0.51-3 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta40/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-40 - check the link for its changelog! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

See also ELSE compiled to run inside Camomile so you can build VSTs: https://github.com/porres/Camomile-ELSE/releases/tag/beta40

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [slider2d]: xsyze/ysize messages renamed to 'width'/'height', -xsyze/-ysize flags replaced by -dim
- [store]: renamed to [default]
- [autofade~]/[autofade2~]: gate values now set the maximum fade level.

Enhancements/fixes:
- [slider2d]: bgcolor fixed
- [slice]: fixed float/symbol input
- [play.file~]: fixed 'set' message
- [keyboard]: new 'on'/'off' messages
- [eqdiv]: addd new 'ratio' flag
- [stack]: make it also store 'bang' message
- [retrieve] can now retrieve from built-in receive names in compiled objects.
- [range.hsl]/[slder2d]/[circle]/[multi.vsl] abstraction now work with [retrieve] with built-in receive names.
- [range.hsl]: fixed receive/send symbols
- [messbox]: some usability improvements and bug fixes, mostly now hitting enter outputs the message instead of shift+click
- [changed]: fixed bug with 'anythings' as input
- [receiver]: new bang method outputs receive names
- 10 new objects for a total of 421: [pipe2], [pimp], [slew], [slew~], [slew2], [slew2~], [cents2scale], [scale2cents], [frac2cents] and [cents2frac]. 

--------------------------------------

**TUTORIAL:**
- Major reorg, new chapter order, removed separation in volumes. Part 04-Control had chapters 16-Lines, 17-Envelopes and 18-MIDI-OSC revised, new examples added. A new chapter 20-Stochastic was included as such (these examples were first part of the 'sequencer' chapter).

- New part Part.02-Basic-Processing came to be as a division from Part 1. New chapter just for fade.in/fade.out, new examples for [autofde~]/autofade2~] objects and new examples that reflect the new [slew~]/[slew2~] objects from ELSE beta 40.

--------------------------------------
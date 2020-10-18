**Thirtieth second Beta Release of ELSE 1.0-0:**
---------------------------

Objects count: total of 379 (233 signal and 146 control objects)! 

This library version needs at least Pd version 0.51-1 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta31/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download. You can also download else directly via Pd (in Help => Find Externals).

This download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE - available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-32 -  this tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

When you download via Pd you also get else with the live electronics tutorial directly via Pd. Just find the 'live-electronics-tutorial' folder inside the 'else' folder! Check the tutorial's readme as well. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

Breaking changes:
- [note]: changed some method/flag names.
- [separate]: now elements that look like floats are converted to floats / separator method has been removed in favor of a secondary inlet (this now makes it compliant to a new counterpart object named [unite]).
- [colors]: you must now specify "iemgui" instead of "gui", and default output is now 'hexadecimal'
- [else]: now it won't add else's path anymore to preference's path, so you must now load else via preferences => path or [declare -path else]. You can still load else in startup to print the library version.

Improvements/fixes:
- Fixed issues that prevented ELSE from being compiled inside Camomile (which turns pd patches into plugins). 
- Lots of random objects now have a unique seed value based on system time. Objects affected: rand.f/rand.f~/rand.i/rand.i~/rampnoise/rampnoise~/stepnoise/stepnoise~/lfnoise/lfnoise~.
- [drum.seq]: fixed embedding sequence values. 
- [note]: several new methods and graphical improvements as well as a properties window (this is basically stolen from cyclone's comment).
- [separate]: added an "empty" separator that separates all characters from the symbol. 
- virtually all abstractions: now it's possible to create them and load them correctly via dynamic patching. 
- improved GOP visibility for GUI objects: keyboard, pad, button & function. 
- [canvas.edit]/[canvas.zoom]/[fontsize]: added a a bang method to query for status. 
- [spectrograph~]: added a hann window and fixed a bug related to setting parameters via messages and also another bug with the -db and -log flags. Added a rate parameter and the possibility to graph via bangs. 
- [colors]: added input for gray scale, CMYK, HSL and HSV. 
- [unmerge]: fixed outlet order (now is right to left). 
- [rotate~]: added a 2nd argument for position. 
- [player~]: added a float argument to the start message to set a staring point in ms. 
- [gain~]/[gain2~]: fixed set method, added init option, bang method to mute/unmute, added flags for all parameters and now pd asks you if you want to save changes. 
- [note]: fixed loading receive symbol arg without making Pd asking to save changes. 
- [canvas.edit]: now also detects getting into edit mode via "select all" (also true for compiled GUI objects that react to getting in and out of edit mode: keyboard/pad/pic/function/button). 
- 3 new objects for a total of 379: [unite], [symbol2any] and [oscilloscope~] (basically stolen from cyclone).
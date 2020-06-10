**Twenty-eigth Beta Release of ELSE 1.0-0:**
---------------------------

Objects count: total of 371 (228 signal and 143 control objects)! 

This library version needs at Pd version 0.51-0 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v1.0-beta28/README.md for more details and an object list (separated into categories)! The readme is also available as a PDF in the download.

Note that this download also contains the "Live Electronics Tutorial", in a version compatible to this version of ELSE. Namely the version 1.0-0 beta-28 (same versioning number as of this release) of the tutorial, available in: https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-beta-28 -  this tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it.

You can also download this directly via Pd, you'll now see a "else_and_live_electronics" single download that unzips to two separate folders, the 'else' folder with the library and the 'live-electronics-tutorial' folder with the tutorial! Check the readme inside both folders for more details on how to install and load them. The last experimental version of ELSE is always downloadable directly from within Pure Data. Other earlier experimental versions reside in this repository.

Note that the ELSE library is still in a beta stage, this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

--------------------------------------
CHANGELOG:
--------------------------------------

Breaking changes:
- With the new feature of inlet~ where it can take control messages (as of Pd 0.51), several objects had their inlet messages changed. 29 objects affected: [bin.shift~], [bpbank], [compress~], [conv~], [drunkard~], [duck~], [free.rev~], [freeze~], [gain~], [gain2~], [graph~], [mix2~], [mix4~], [mono.rev~], [oscbank~], [out~], [out1~], [out4~], [out8~], [phaser~], [plate.rev~], [pvoc.freeze~], [pvoc.live~], [resonbank~], [resonbank2~], [spectrograph~], [stereo.rev~], [stretch.shift~] & [vocoder~] 
- [savechange] object deleted (using something based on [canvas.setname] for what that other object did now).


Improvements/fixes:
- The ELSE library now is accompanied by the Live Electronics Tutorial by Alexandre Torres Porres as a single download combo.
- The ELSE library now should be loaded as a binary pack because of a new "else" binary. This allows the ELSE library to be loaded as a regular lib, via Startup, or using [declare -lib else]. The binary can also be loaded as an object, which outputs version and information about the library.
- With the new feature of inlet~ where it can take arguments, several objects got improvements. 11 objects affected: [allpass.filt~], [bl.imp~], [bl.imp2~], [bl.saw~], [bl.saw2~], [bl.sine~], [bl.square~], [bl.tri~], [bl.vsaw~], [bl.wavetable~] & [crusher~].
- [keyboard]: many improvements to the code (basically a rewrite from scratch). Implemented zooming. Finally implemented the toggle mode and added a flush message. Improved/fixed the way it was detecting the click on the right keys. Fixed clicking in Graph on Parent. Now the object asks you if you want to save changes after changing parameters from messages, plus other minor fixes.
- [slider2d] and [cricle] are now usable in an abstraction or GOP subpatch, but only as deep as only one layer of encapsulation.
- [avg]: fixed "clear" message.
- [nyquist~]: wasn't creating in linux.
- [graph~]: added an outlet for the input signal come out to.
- [dir]: fixed a bug where it printed an annoying error on windows.
- [canvas.vis]: fixed bug when it didn't report it being invisible when the window was closed, added an inlet to query for visibility with a bang.
- [pic]: added "set" and "size" methods - included an example on how to use [canvas.zoom] for emulating a zoom.
- fixed peak estimation for [peak~], [vu~], [meter~], [meter2~], [meter4~] and [meter8~].
- Now [spectrograph~], [graph~], [range.hsl], [drum.seq], [mtx.ctl] and [button] will properly ask if you want to save changes on parent patch.
- 6 new objects for a total of 371: [else], [canvas.bounds], [canvas.pos], [canvas.gop], [canvas.zoom] & [canvas.setname].
**Next Release: ELSE 1.0 Beta 28**
----------------------------------------------------------------

Breaking changes:
- [out~] has been renamed to [out2~] & [out1~] was renamed to [out~] and is now a mono input to stereo output abstraction (you cannot set a mono output channel anymore).
- With the new feature of inlet~ where it can take control messages (as of Pd 0.51), several objects had their inlet messages changed. 29 objects affected: [bin.shift~], [bpbank], [compress~], [conv~], [drunkard~], [duck~], [free.rev~], [freeze~], [gain~], [gain2~], [graph~], [mix2~], [mix4~], [mono.rev~], [oscbank~], [out~], [out2~], [out4~], [out8~], [phaser~], [plate.rev~], [pvoc.freeze~], [pvoc.live~], [resonbank~], [resonbank2~], [spectrograph~], [stereo.rev~], [stretch.shift~] & [vocoder~] 
- [savechange] object deleted (using something based on [canvas.setname] for what that other object did now).


Improvements/fixes:
- A new [else] object now allows the ELSE library to be loaded as a regular lib, via Startup, using [declare -lib else] or by loading the object itself (this does nothing but add the path to the search paths and print library info on Pd's terminal window)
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
- 5 new objects for a total of 370: [else], [canvas.pos], [canvas.pos], [canvas.zoom] & [canvas.setname].
**Next Release: ELSE 1.0 Beta 27**
----------------------------------------------------------------

Breaking changes:
- [pic]: argument order has changed, now you should use flags anyway.
- [canvas.active] no bang input, removed visibilty outlet (this is now in a separate object)

Improvements/fixes:
- [blocksize~] / [sr~] / [nyquist]: fixed potential risky issues that could crash Pd.
- [dir]: fixed bugs where it wasn't loading directories quite right and the behaviour of the open flag - improved documentation.
- [play.file~]: fixed opening files as messages and arguments.
- fixed a regression bug in [keyboard] where it was just not working
- fixed a bug in [canvas.active] where in Linux it did deactivate in a wrong way
- fixed 'clip' function in [rescale] and [rescale~].
- added ZOOM support for [canvas.mouse], also added zero and reset methods. Fixed the output order of outlets!
- [slider2d] and [circle]: improved efficiency by including the [limit] object. Fixed the way [savechange] was being used. Because of the ZOOM support in [canvas.mouse], these objects also now work properly in ZOOM mode!
- [circle]: improved mouse interaction, added bgcolor and 'no-clip' mode.
- [range.hsl]: improved a bit; management when in ZOOM (still has known issues).
- [function] & [note]: added 'dirty' flag for when things changed so it asks you if you wanna save it.
- [function]: Implemented ZOOM capability! Fixed outline color of dots to foreground's (it was always black), fixed a bug where setting receive name repeatedly made the object disappear.
- [pic]: fixed and improved many things, added dirty flag, now clicking on it sends a bang, added send/receive symbols, added outline mode, now when you're in edit mode you can see an outline and the inlet/outlet. There's also a handy properties windows now! Implemented ZOOM capability, but this doesn't mean the picture gets zoomed.
- 2 new objects for a total of 366 (228 signal and 138 control objects): [canvas.edit], [canvas.vis]

**Next Release: ELSE 1.0 Beta 28**
----------------------------------------------------------------

Breaking changes:
- [out~] has been renamed to [out2~] & [out1~] was renamed to [out~] and is now a mono input to stereo output abstraction (you cannot set a mono output channel anymore).
- With the new feature of inlet~ where it can take control messages (as of Pd 0.51), several objects had their inlet messages changed. 29 objects affected: [bin.shift~], [bpbank], [compress~], [conv~], [drunkard~], [duck~], [free.rev~], [freeze~], [gain~], [gain2~], [graph~], [mix2~], [mix4~], [mono.rev~], [oscbank~], [out~], [out2~], [out4~], [out8~], [phaser~], [plate.rev~], [pvoc.freeze~], [pvoc.live~], [resonbank~], [resonbank2~], [spectrograph~], [stereo.rev~], [stretch.shift~] & [vocoder~] 


Improvements/fixes:
- With the new feature of inlet~ where it can take arguments, several objects got improvements. 11 objects affected: [allpass.filt~], [bl.imp~], [bl.imp2~], [bl.saw~], [bl.saw2~], [bl.sine~], [bl.square~], [bl.tri~], [bl.vsaw~], [bl.wavetable~] & [crusher~].
- [graph~]: added an outlet for the input signal come out to.
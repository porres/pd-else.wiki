**Beta 18**

Breaking changes:
- [plateverb~] renamed to [plate.rev~] to conform with the standard of reverb objects in else. All messages are now sent to a secondary inlet and a new "clear" method was included.
- [randf]/[randf~]/[randi~]/[randi] renamed to [rand.f]/[rand.f~]/[rand.i~]/[rand.i] to conform with the standard of random objects in else that now includes a new [rand.seq] object.

Improvements/fixes:
- [biplot] now works for cascading.
- [keyboard] now works properly in a subpatch
- [meter~] and [meter2~] now have a release hardcoded to 2 seconds
- fixes to [display] and [any2symbol]
- fixes to "clip" function in [rescale]/[rescale~] 
- [player~], [gran.player~] and [pvoc.player~] now have a new 'range' parameter to set a sample range. 
- finished [fdn.rev~] - this was quite experimental in the last release, so in practice it counts as a new object.
- 30 new objects for a total of 324: [spectrograph~], [pick], [sort], [rand.seq], [regroup], [scramble], [trigger2]/[t2], [avg], [mov.avg], [merge], [unmerge], [router], [selector], [meter], [note], [allpass.filt~], [phaser~], [mono.rev~], [stereo.rev~], [echo.rev~], [giga.rev~], [free.rev~], [chorus~], [maxpeak~], [compress~], [duck~], [expand~], [slew~], [above] and [above~] (the [above~] object is the same as the [past~] object that had been removed in ELSE 1.0 beta 11).
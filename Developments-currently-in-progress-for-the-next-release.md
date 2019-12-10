**Next Release: ELSE 1.0 Beta 27**
----------------------------------------------------------------

Breaking changes:
- [canvas.active] no bang input, removed visibilty outlet (this is now in a separate object)
- a lot more, just wait for it

Improvements/fixes:
- fixed 'clip' function in [rescale] and [rescale~].
- [slider2d] and [circle]: improved efficiency by including the [limit] object. Fixed the way [savechange] was being used.
- [circle]: improved mouse interaction, added bgcolor and 'no-clip' mode.
- 2 new objects for a total of 366 (228 signal and 138 control objects): [canvas.edit], [canvas.vis]
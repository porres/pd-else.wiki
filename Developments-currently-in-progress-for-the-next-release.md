**Next Release: ELSE 1.0 Beta 26**
----------------------------------------------------------------

Breaking changes:
- [slider2d] has a new argument order because it now includes an independent x/y size. By default it doesn't work with jump on click but a new steady mode.
- [canvas.mouse] is now not responsive while in 'edit mode' ([mouse] still is)
- [window] renamed to [canvas.active]

Improvements/fixes:
- [slider2d]: included send/receive names, independent x/y sizes, an option to hide coordinate lines, a grid option, colors for background and foreground, an 'init' option, a steady mode (default [jump on click now setable]), shift key now offers fine tuning, new [savechange] object offers a better management of saving changes.
- [canvas.mouse] has a new argument for 'position mode'.
- [canvas.active] has a new outlet for 'visibility'.
- [receiver] now always has an inlet, fixed a bug where dollarzeros were not expanded, and added a clear method.
- [lastvalue] new inlet to set initial/last value.
- [args] has a new depth argument.
- [unmnerge] fixed a bug where the number of outlets argument wasn't really happening.
- [match~] new list method resets arguments
- 3 new objects for a total of 364 (228 signal and 136 control objects): [circle], [limit] and [savechange]
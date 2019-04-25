**Beta 19**

Breaking changes:
- [function] arguments have changed, so patches may break.

Improvements/fixes:
- fixed a bug in [function] where it didn't load its args in beta 17
- fixed a couple of bugs in [dir] where the open message crashed Pd.
- added a symbol arg to [dir] to specify directory to open.
- [function] now saves its args with the patch (still in progress, as it needs to take other args)
- 2 new objects for a total of 326: [message] and [lfnoise].
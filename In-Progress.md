**Beta 19**

Breaking changes:
- [function] arguments have changed, so patches may break.

Improvements/fixes:
- fixed a bug in [function] where it didn't load its args
- fixed a couple of bugs in [dir] where the open message crashed Pd.
- added a symbol arg to [dir] to specify directory to open.
- [function] now saves its args with the patch (still in progress, as it needs to take other args)
- 1 new object for a total of 325: [message].
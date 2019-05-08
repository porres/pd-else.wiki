**Beta 20**

Breaking changes:
- [changed] - removed the 'set' method
- [setmess] - designed changed dramatically, it almost got deleted and renamed

Improvements/fixes:
- [pick] - this was worthless, now it's fixed
- [rand.seq] - fixed a bug where lists with '0' crashed Pd.
- [message] - now you can set a message to store vias the main (hot) inlet and a new (cold) one.
- [loop] - new -b flag sets it to output bangs instead of floats
- [changed] - new inlet sets internal state instead of the 'set' method
- [function] - new float and 'i' method that reads the function, fixes to binding receive names, ability to save unexpanded send/receive names
- [note] - now it allows saving unexpanded receive names
- [envgen~] - new inlet sets envelope
- [dir] - fixed a bug with the dump message where it leaked file handles
- [args] - has been rewritten and now contains a built in break function.
- [slider2d] - new methods allow setting independent x/y range
- 3 new objects for a total of 329: [stack], [dollarzero] and [receiver].
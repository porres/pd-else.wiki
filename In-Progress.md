**1.0 Beta 9**

Updates with breaking changes:
- [graph~]: new design, and you can now set a "skip" parameter that reflects on the refresh rate. The changed parameters are saved with the patch.
- [rescaled]/[rescaled~]: "factor" method changed to "exp", new behaviour for extra arguments
- [inlet2~] removed because it crashed on windows
- [oscbank~] reverted back to version from 1.0 beta 7 because [inlet2~] was removed 

Updates:
- random number generator (noise) from supercollider ported by Matt Barber, brown~ and gray~ now use it
- fixed [lfo]
- [args] now sets args
- [dir] now can get the directory from parent patches
- [player~]/[sampler~] can search and open files in the same folder as the parent patch, thanks to the [dir] update
- clicking on [player~]/[sampler~] opens files, clicking on [e]/pi is the same as "bang"
- added "retrigger" to [adsr~]
- 30 new objects (for a total of 211): [count], [mrms~], [schmitt], [schmitt~], [hot], [crusher~], [quantizer], [quantizer~], [int~], [rint], [rint~], [pinknoise~], [ffdelay~], [mavg~], [suspedal], [voices], [mono], [openfile], [colors], [pic], [hex2dec], [dec2hex], [click], [properties], [car2pol], [car2pol~], [mag], [mag~], [pol2car] & [pol2car~].

(in progress)
- [pinknoise~] from SC

**Beta 10**
- new objects: [message] / [envgen~]
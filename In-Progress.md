**1.0 Beta 9**

Breaking changes:
- [graph~]: new method, bla bla bla 
- [inlet2~] removed because it crashed on windows
- [oscbank~] reverted back to version from 1.0 beta 7 because [inlet2~] was removed 

Improvements:
- fixed [lfo]
- [args] now sets args
- [dir] now can get the directory from parent patches
- [player~]/[sampler~] can search and open files in the same folder as the parent patch, thanks to the [dir] update
- clicking on [player~]/[sampler~] opens files, clicking on [e]/pi is the same as "bang"
- added "retrigger" to [adsr~]
- 30 new objects (for a total of 211): [count], [mrms~], [schmitt], [schmitt~], [hot], [crusher~], [quantizer], [quantizer~], [int~], [rint], [rint~], [pinknoise~], [ffdelay~], [mavg~], [suspedal], [voices], [mono], [openfile], [colors], [pic], [hex2dec], [dec2hex], [click], [properties], [car2pol], [car2pol~], [mag], [mag~], [pol2car] & [pol2car~].

(in progress)
- more examples to [suspedal] 
- [pinknoise~] from SC

**Beta 10**
- new objects: [message] / [envgen~]
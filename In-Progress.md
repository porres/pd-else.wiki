**Beta 15**

Breaking changes:
- [elapsed~] renamed to [detect~], and new options added (hz/bpm)
- [envelope] renamed to [function]
- [sampler~] renamed to [play.file~]
- [pshift~] renamed to [pitch.shift~]
- [coin]/[coin~] 2nd argument now sets a new parameter (total chance) instead of seed
- [freqshift~] renamed to [freq.shift~]
- [sig2float~] is now a compiled object and "start" and "stop" messages are now sent to the main left inlet. Float in the right inlet now syncs the output.
- [xgate2~] inlets were swapped

Improvements:
- [allpass.2nd~] - help file fix
- [tempo]/[tempo~] - can now set time in ms and have a subdivision parameter
- [envgen~] - bug fix
- [coin]/[coin~] - added -seed flag, 2nd outlet for negative cases and a total chance parameter
- [any2symbol]/[order] - fixed stack overflow for large lists.
- [timed.gate~] - added 'ms' method
- [graph~] - fixed range message
- [sig2float~] is now a compiled object with many new features (such as: offset, sync and more), there's also a [s2f~] alias.
- 15 new objects for a total of 286: [moses~], [drunkard], [drunkard~], [stretch.shift~], [gran.player~], [pvoc.player~], [pvoc.live~], [rec.file~], [vocoder~], [freeze~], [pvoc.freeze~], [bin.shift~], [spread~], [impulse], and [pulse].
**Beta 10**

Updates with breaking changes:
- [togedge~] changed to [status~], added an argument
- [rotate~] is now multichannel and 1st argument now represents number of channels
- [sawtooth~] renamed to [saw~]
- [triangular~] renamed to [tri~].

Other Updates:
- [fbdelay~] added 4 point interpolation instead of linear, added samps mode and -gain flag
- [lfo] frequency bug fixed
- [sr~] now sets the sample rate and outputs when sample rate changes
- [nyquist~] outputs when sample rate changes
- [elapsed~] triggered in negative to positive transition, -ms flag
- 36 new objects, for a total of 247 objects: [panic], [sysrt.in], [sysrt.out], [controlin], [controlout], [atouchin], [atouchout], [programin], [programout], [pitchin], [pitchout], [pbendin], [pbendout], [noisegate~], [bpm], [coin], [table~], [randpulse2~], [bl.imp~], [bl.imp2~], [bl.saw~], [bl.saw2~],  [bl.sine~], [bl.square~], [bl.tri~], [bl.vsaw~], [bl.wavetable~], [initmess], [status], [crossover~], [drive~], [shaper~], [blocksize~], [wavetable~] & [nbang].
- many bug fixes, featuring objects like [ramp~], [dir], [player~] and others.

(In progress)
- [pic] update
- new object: [envgen~]

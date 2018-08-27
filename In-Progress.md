**Beta 11**

Breaking changes:
- [past~] - this was deleted!
- [accum~] - this was basically deleted, and a new proper accumulator is named as [add~] (the [accum~] behaviour is still kinda possible using [ramp~])
- [mrms~] - renamed to [mov.rms~] and -abs flag was added
- [mavg~] - renamed to [mov.avg~]
- [pluck~] - trigger now determines output amplitude
- [downsample~] - default frequency argument now is pd's sample rate, not 0
- [vsaw~] - width is now from 0 to 1 to be more like [square~] 
- [decay2~] - normalization factor added, plus bang and float methods

Improvements:
- [pulsecount~] - added "max" argument
- [decay~] - bang and float methods
- [clipnoise~] - added seed and made it a compiled object 
- [changed2~] - added 2nd outlet like cyclone/change~ 
- [rescale]/[rescale~] - added clip method/flag
- [player~] - fix for windows
- [shaper~] - addition of a DC filter
- [graph~] - added graph range parameter
- 13 new objects (for a total of 258): [median], [add], [bangdiv], [coin], [power], [power~], [envelope~], [svfilter~], [tremolo~], [rm~], [sequencer], [norm~] and [freqshift~]

(In progress)
- new object: [envgen~]

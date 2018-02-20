**For 1.0 Beta 8**
- renamed [tdel~]/[tdel2~]/[tgate~] to [trig.delay~]/[trig.delay2~]/[timed.gate~]
- [metro~] object has been renamed to [tempo~] and now includes a new swing feature
- [loop] now can also count backwards, has a secondary bang outlet and a new step parameter
- [ramp~] has a secondary bang outlet
- [asr~] has a status outlet like [adsr~]
- [sr~] and [nyquist~] now also report period (in sec and ms)
- [dust~] and [dust2~] are now actual clones of supercollider's
- 13 new objects for a total of 177: - [lorenz~] / [lfo] / [toany] / [fromany] / [tempo] / [window] / [togedge~] / [biquads~] / [lop.bw~] / [hip.bw~] / [fbsine2~] / [player~] / [pack2]

**Remaining:**
- [autofade~] has a different (broken backwards compatibility) structure and is now multichannel (in progress)

**For 1.0 Beta 9**
- new [envgen~] object
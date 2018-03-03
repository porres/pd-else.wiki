**For 1.0 Beta 8**

Breaking changes:

- renamed [tdel~]/[tdel2~]/[tgate~] to [trig.delay~]/[trig.delay2~]/[timed.gate~]
- [metro~] object has been renamed to [tempo~] and now includes a new swing feature
- [dust~] and [dust2~] are now actual clones of supercollider's
- [autofade~] is now multichannel, has a bang outlet and the inlet configuration changed

Improvements:

- [loop] now can also count backwards, has a secondary bang outlet and a new step parameter
- [asr~] has a status outlet like [adsr~]
- [ramp~] has a secondary bang outlet
- [sr~] and [nyquist~] now also report period (in sec and ms)
- fixed bugs in [changed] where it wasn't really changing
- 17 new objects for a total of 181: - [slider2d] / [mtx~] / [mtx.ctl] / [lorenz~] / [lfo] / [toany] / [fromany] / [tempo] / [window] / [togedge~] / [biquads~] / [lop.bw~] / [hip.bw~] / [fbsine2~] / [player~]  / [autofade2~] / [pack2]

**For 1.0 Beta 9**
- new [envgen~] object
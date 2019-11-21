**Next Release: ELSE 1.0 Beta 25**
----------------------------------------------------------------

Breaking changes:
- [sequencer] and [sequencer~] have been simplified and some methods are gone, the 'goto' method is now a float method.
- [slider2d] does not clip values anymore to be compliant with pd vanilla's slider behaviour.

Improvements/fixes:
- actually include [canvas.wname] (accidentally, it wasn't really included in the last release) 
- fixed bug in [rms~]/[peak~]/[vu~]/[meter~]/[meter2~]/[meter4~]/[meter8~] for Linux where the output was just wrong...
- fixed [display] not correctly loading default arguments
- 1 new object for a total of 359: [timed.gate] 
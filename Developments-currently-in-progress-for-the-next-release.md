**15th Release Candidate of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

This library/tutorial pack version needs at least Pd version 0.57-1 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v.1.0-rc15/README.md for more details (also available as a PDF in the download). You can also download ELSE directly via Pd (in Help => Find Externals). You can also download the latest hardcore bleeding edge from github actions for the main platforms. Note that the ELSE library is still in an experimental stage ("Release Candidate" phase at this point), this means some changes may occur to some of the objects and backwards compatibility is not guaranteed for future releases until the final stable release is made available.

When you download else via Pd or here you also get ELSE with the "Live Electronics Tutorial". Just find the 'Live-Electronics-Tutorial' folder inside the 'else' folder! The "Live Electronics Tutorial" follows the same version of the library, it is compatible to the same version of ELSE and it has its own repository, available in: <https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-rc15>! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it. 


--------------------------------------
RELEASE NOTES:
--------------------------------------

Please support me on Patreon https://www.patreon.com/porres
You can follow me on instagram as well if you like... I'm always posting Pd development stuff over there https://www.instagram.com/el.locus.solus/ 

--------------------------------------
CHANGELOG:
--------------------------------------

**LIBRARY:**

Breaking changes:
- [ikeda~], [latoocarfian~], [lincong~], [logistic~], [quad~], [standard~], [lorenz~], [fbsine2~] and [henon~] - by adding multichannel support to thse chaotic generators, a list input now sets frequency and not coeffs. Some other changes happened to make them all more consistent.
- [ikeda~], removed 2nd signal output for consistency and added a builtin DC Offset filter for usable audio range.
- [arpeggiator]: there's a new unsorted mode now by default, "up/down" message/flag renamed to "forward/rev". You can sort now via a new 'sort' message/flag.
- [pm2~]/[pm4~]/[pm6~] and [pm6.m~]: detuning used to be applied to the frequency before ratio multiplication, which was wrong. Now it's applied later and allows you to set a fixed frequency if the ratio is 0. The level inputs now also affect modulation level within the matrix, as it should have been from the start but I fucked that up - the [pm6.m~] was also fixed by this by extension.
- [adsr~] disabled the newly included idea of an '-imp' flag/message. It still works, but expect errors to tell you to change. Now there's a new system based on "minimum sustain time" (see below).
- [asr~] should have been made as [adsr~] in the last release and I guess I forgot about it. Now it like the new [adsr~] above anyway... the main difference is that it's back into "immediate release" by default.
- [mov.avg~] / [mov.rms~], removed right signal inlet.
- [pulsecount~] is now indexed from 0.
- [drive~] mode 1 has been removed and is now a new mode in [power~].
- [power~] the power parameter is now inversed (1/p) for the default mode.
- [properties] deleted (I never used it and now all GUIs in ELSE that would use this are compiled)
- [seq8.m~] deleted and replaced by a new [seq.m~] module
- [stretch.shift~] renamed to [gran.live~] but can still be created with the old name.
- [notedur2ratio] has been renamed to [dur2beat] but can still be created with the old name. Also, support for list was added.
- [stack] has been renamed to [deque], but can still be created with the old name. Also, support for list was added. It now reports "-1" when empty, also improved the right outlet output.
- [del.in~] removed outlet to help with order of execution (just use [ffdelay~])
- [phaser~] / [phaser.m~] / [flanger~] / [flanger.m~] have been refactored to conform to a more faithful implementation
- [rec] has been simplified yet some more (it was already a simplified version of [cyclone/mtr]), no more independent track playing and things like that. The idea is that you should use more objects for independent track manipulations. I just hope no one was doing anything like it, cause I also think it doesn't make much sense... if you recorded a bunch of channels for a performance, you probably want them in sync. The "record" message has been renamed to "rec" so now it still works for backwards compatibility but gives an error.
- [duck~] renamed to [sidechain~] cause that's what it actually is.
- [lop2~] renamed to [lop3~]
- [lowpass~]/[highpass~] default Q is now sqrt(0.5) (arguably not a breaking change).
- [note] deleted 'bg' message, now we have a "transparent" mode as other guis.
- [canvas.zoom] deleted, but just because it is useless and ineffective in 0.57
- [pic]/[button] renamed 'latch' to 'gate'
- [vca~]/[vca2~]/[vca.m~]/[vca2.m~] gain is now in dB

Enhancements/fixes/other changes:
- browser plugin has been revamped and now you can disable it via preferences.
- [sfload] fixed loading files with different sample rates and fixes threaded mode.
- [op] made it a compiled object, added "!-" and "!/".
- [op~] allow lists as arguments and added "log", "min", "max", "pow", "*", "-", "+", "/", "!-" and "!/".
- [scales] fixed a bug and added support for scale names.
- [compress~] fixed setting size.
- [flanger~] / [flanger.m~] added new paramneters (delay, width) and more refactoring.
- [drive~] added 6 new more soft clipping modes.
- [delace~] fixed an error with no input.
- [power~] added a new mode which used to be mode 1 in [drive~]
- [hann~] improved initialization.
- [lcm] is now a compiled object.
- [retrieve] has been updated to work on 0.57-0 and above, and now it doesn't crash Pd if the gui object has no outlet.
- [bicoeff] added args to filter type to set it via messages. Added staesaving and a bang method, plus several other improvements in the code (for instance, calculations are now done on the C-side). Changing bandwidth now only affects horizontal axis change (so it doesn't affect the gain). Improved cursor management.
- expanded maximum number of channel from 64 to 4096 in table playing objects like [tabplayer~], [tabreader~], [tabwriter~], etc...
- [out~]/[out2~]/[out4~]/[out.mc~] - added [clip~ -1 1] before the output as a safe guard
- [ctl.in] fixed listening controller 0.
- [bl.square~] fixed waveform for width 0 and width 1. Fixed width arg not working.
- [bl.vsaw~] fixed waveform and width arg not working.
- [superosc~]: fixed loading args/flags and added a sync mode, sync message and a sync inlet. Also added a mixmode, mix value, plus spread value/spreadcurve. Also also added setting number of oscillators. Also also also added detuning mode. And also also also also
added a sine wave with waveshaping.
- [superosc.m~], fixed loading args/flags and added a sync mode, sync message
- [pulsecount~] added a second outlet for "page" count and new messages to set page number and maximum pages, plus a set message to set the count.
- [tempo~] added 'start/stop', 'sync', 'tempo', 'swing' and 'set' messages. The swing method takes an extra 'cycle' parameter which is also set as the 3rd argument, which forces a compensation at the given cycle number. A 2nd outlet was added to output phase. A lot is going on, just check the help file...
- [osc.send] fix reconnect to the same address/port after disconnecting
- [tempo] added, 'sync', 'tempo', 'swing' (and 'cycle') and 'set' methods. This is also now a compiled object and can now freeze/stop/pause when bpm = 0 like [tempo~].
- [bpm] - added list support and a beat length parameter.
- [mono] improved management by sending note off messages of previously pressed notes. Added a bang output for trigger/retriggering
- [mono~] fixed impulse retrigger values, which were always normalized
- [voices] - added 'noteoff' method to free the voice with noteoff release 
- [rand.u] added a 'hold' parameter to hold values from the last sequence and prevent them from appearing early on the next sequence of unrepeated random numbers. Also added an offset parameter.
- [changed~], added a 2nd argument to set initial value
- Improved [crossover~], it is now a 4th order filter. The last one didn't sound good when adding the lowpass and highpass output.
- [shaper~] added a clip function.
- [grain.live~] fixed annoying errors/warnings at initialization 
- fixed [timed.gate~]: control trigger and 2nd output when in retrigger mode.
- fixed retriggering in [gatehold] and [gatehold~]
- [rec.file~]: fixed 'set' message.
- fixed [samps2ms] and [ms2samps] which I fucked up with again and I can't believe the amount of headaches this has given me. Many other objects were broken because of this like [pvoc.player~] and [pvoc.live~]. Also, I added list support for [samps2ms] and [ms2samps].
- [keyboard] fixed crash with the -tgl flag
- [graph~] fix saving the state, loading args and setting size.
- [midi] fixed improper timing issues when driven by external clock.
- [midi.learn], forget now also deactivates the midi learn activation, added 'deactivate' message.
- [sequencer] added support for strings inside quotes, to support "C-2" (a quarter flat note without thinking it is a chord). 
- [score]/[score2]: added '-k', '-speed' and '-loop' flags. Add 'bar' method to set starting bar number. Add key modifiers to click and open/save files. Added 'beat' syntax for beat length. Added fractional notation and note duration syntax for setting the timetag in [score].
- [separate] fixed a bug where the symbol ended with the separator
- [notedur2ratio] added list support
- [dec2frac] fixed initialization with default argument
- [sfont~] fixed some crashes when trying to load invalid programs
- [mix~] added flag and message to set control gain values in dB (signal input is still only linear)
- [phaser~] added signal inlets to set Q and wet.

- [adsr~] fixed a bug when jumping to the release phase before the sustain phase. 
- [adsr~]/[asr~]: fixed initialization with flags. Added 'minsustain' / 'maxsustain' for advanced control of sustain time and to allow the object to be triggered as a one shot envelope via impulses. 
- [adsr~], [decay~], [asr~] and [envgen~]: add 'normalization' method
- [adsr~]/[asr~]/[envgen~]: Added a new inlet for time multiplier. 
- [decay~]: Now you can also feed it gate inputs and not just impulses. Fixed retriggering in control mode.
- [car2pol~]/[pol2car~] now have extra MAX named aliases: [cartopol~]/[poltocar~]. This serves to better integrate things in PlugData, and cyclone now carries these objects borrowed from ELSE.
- [car2pol]/[pol2car] are now compiled objects with extra MAX named aliases as well, but perfectly interchangeable (exactly the same thing).
- [play.file~], fixed 'set' message when no files are opened or playing. Fixed output when channels mismatch. Also fixed some memory leaks. Now it warns when Pd's and file's sample rates differ.
- [sample~] fixed 'save <symbol>' message. Added threaded option.
- made players (like player~/pvoc.player~) threaded, so they work better and faster when loading large files.
- [envelope~] now the phase input is clipped from 0-1 (arguably a breaking change). 
- [tabgen] fix "apply gauss", added logistic and cauchy distributions. 
- [blockize~], added more features to be consistent with [sr~]/[nyquist~], such as var symbol name.
- [op~] fixed some results for multichannel opeartions.
- [tremolo~] fixed depth parameter and added signal input for rate/depth.
- [vibrato~] added signal input for rate/depth.
- [quantizer~] now allows more multichannel combinations.
- [del.out~] added 'set' message to change the delay line name.
- [ffdelay~] fixed setting the delay size with arguments.
- [comb.rev~] added -size flag.
- [resonbank~],[resonbank2~], [bobank~] added db gain amp message/flag.
- [allpass.filt~] is now a compiled object and has many new multichannel features. There's also a new feedback inlet, suited for implementing phasers.
- [sender]/[receiver]: there's a new feature that allows [receiver] to "learn" which [sender] is sending values (like MIDI-learn), plus 'forget' and 'deactivate' messages. A new outlet outputs the learnt symbol. It can listen to [sender] and built-in send names in [knob] for that. A new '-local' flag makes [sender] and [receive] work locally within a single patch window, so even other objects with the same name on different windows will be independent.
- [plaits~] (and [plaits.m~] by extension) fixed tuning as it was detuned about 4.5 cents upwards (arguably a breaking change). It also now uses the proper Pd sample rate for things like converting to delay time and stuff. This is still ongoing as some engines were not SR aware. Use a SR of 48khz to be "safe". We now use a hardware accurate timing for the envelopes. I removed a silly trigger delay that made no sense in the Pd port so now the object is more responsive (it used to wait a block of audio). Not only that, but clever hacks were made so the object was sample accurate for triggering! Another feature is that we can finally trigger the object with impulses. For last, I also removed an unnecessary 16bit quantization, because this is Pd (this also took care of a micro DC-Offset). I also figured out some missing features, cause the docs was misleading and simply missing info (so now I documented how mod amount affects when inputs are not patched. One example is how to do pitch envelope on the bassdrum engine)! You also get MC support (see it listed below). I can't believe I'm still getting this object right (see [plait.m~] changes also in MERDA below).

GUI objects:

- [lua] updated pdlua to a new version that also loads luajit (faster). There are countless new features for lua support, mostly for graphics, specially allowing a properties window and image formats support.
- [scope3d~] is now also a .luajit code instead of .pd_lua, which is faster and more efficient. It now has theme/transparency and properties as well.
- [circle] is now a single '.luajit' code with properties window and not an abstraction that loaded circle.pd_lua as a dependency. It also adapts to the theme and has transparency levels.
- [display], [mtx.ctl], [drum.seq], [slider2], [multi.vsl], [range.hsl] and [zbiplot] are not abstractions anymore, but objects coded in luajit (faster with more features, like choosing colors from preferences, set transparency and adapt to theme). Specially [zbiplot] has many new features and is basically a new object that can also deal with higher orders and cascading, plus a new visual overall.
- All GUIs improved to use Pd colors for selection and stuff, properties have been improved as well and standardized.
- [scope~] added a new 'auto' mode that automatically detects the frequency and adapts the display to fit the waveform.
- [knob] / [note] and [scope~] have been adapted to work with the new zooming system for 0.57. Earlier versions cannot resize via the handle in 0.57 and above.
- [knob]: Many things besides the new "send learn" feature mentioned above. Improved properties. Fixed reporting "control+click". Fixed saving send/receive/var names with spaces. The display number format changed. Added a 'reload' message to reload the load value (and added alt/option+click for this same feature). Fixed mouse wheel scrolling for Windows/Linux. Now when changing the focused window the knob is deactivated and stops receiving mouse scrolling and arrow keys when controlling another patch window. Fixed outline color at initialization. Added a 'default' value which can be different than arc start and now double clicking resets to it. Added 'dirty' message to allow setting the patch dirty when changing things via messages. Plus other significant improvements to the properties and I can't believe I'm still improving and adding things to this object...
- [note] Improvements to properties, like being able to use a dropmenu for system installed fonts. Fixed support for "\". Added text selection, adeed copy/cut/paste/click and drag to select/double-click to select/undo. Added theme and symbol colors (hex and names).
- [scope~] added line width, transparency, theme and symbol colors (hex and names), plus colors message for all colors.
- [colors]: added Pd colors support
- [messbox]: fixed a loadbang issue and a paste error
- [button]: added resize handle, symbol colors, theme and properties
- [numbox~]: added color symbols, theme and transparency
- [function]: fixed not deleting dots on windows (or out of macOS), added theme, transparency, loadbang, symbol colors (hex and names), properties and a resizing handle.
- [bicoeff]: now we hide inlet/outlet in edit mode as other GUIs, added theme, transparency, loadbang, symbol colors (hex and names), properties and a resizing handle. Fixed displacing.
- [messbox]: now we hide inlet/outlet in edit mode as other guis, added color symbols, resize handle and properties, fixed paste error and other issues
- [popmenu]: added symbol colors (hex and names).
- [pad]: added theme, symbol colors (hex and names), properties and a resizing handle.
- [else] now detects and reports if it's loaded in pd-l2ork correctly (and ELSE is in the process of being incorporated into Pd-L2ork, yay!)

MC Support

- Expanded MC support to [vsaw~] and [xfade.mc~].
- Fixed MC init on [rampnoise~], [stepnoise~], [randpulse~] and [randpulse2~].
- Added MC support to: [vocoder~], [brickwall~], [add~], [lop3~], [svfilter~], [sidechain~], [xselect~], [biquads~], [comb.rev~], [allpass.rev~], [gran.live~], [pvoc.live~], [pvoc.freeze~], [echo.rev~], [allpass.filt~], [crossover~], [filterdelay~], [ffdelay~], [fbdelay~], [revdelay~], [comb.filt~], [lop.bw~], [hip.bw~], [del.in~], [del.out~], [lfnoise~], [pluck~], [plaits~], [gendyn~], [damp.osc~], [blip~], [resonator~], [resonator2~], [xmod~], [xmod2~], [pitch.shift~], [drunkard~], [morph~], [hann~], [rms~], [noisegate~], [expand~], [compress~], [mov.avg~], [mov.rms~], [shaper~], [meter~], [tremolo~], [vibrato~], [norm~], [above~], [detect~], [schmitt~], [status~], [pulsecount~], [pulsediv~], [trighold~], [toggleff~], [gate2imp~], [tempo~], [pimpmul~], [sh~], [downsample~], [batch.rec~], [play.file~], [tabplayer~], [tabwriter~], [tabreader~], [envelope~], [oscnoise~], [lowpass~], [lowshelf~], [highpass~], [highshelf~], [bandpass~], [resonant~], [bandstop~], [eq~], [brown~], [ikeda~], [latoocarfian~], [lincong~], [logistic~], [standard~], [fbsine2~], [henon~], [lorenz~], [quad~], [power~], [drive~], [drive.m~], [vcf.m~], [phaser~], [phaser.m~], [flanger~], [flanger.m~], [crush~], [crush.m~], [chorus~], [chorus.m~], [rm~] and [rm.m~].

M.E.R.D.A: 

- Improved MC support (see above). Now when you control/command + click on knobs, besides MIDI-Learn, you also learn from [else/knob] and data coming from [else/sender] objects (this allows you to design your own set of controls amongst all parameters from all modules, which can be minimized in this case). The [vcf.m~] module is now based on the new [moog~] object, with all its features - also added keyboard tracking; [vco.m~]: Added new oscillators (shark~ and bl.saw2~) and number boxes for detuning and fine tuning. [pluck.m~]/[plaits.m~] improved MIDI management (like voice resizing) and now midi mode outputs a single channel. [pluck.m~]/[pm6.m~]: fixed an amplitude burst bug. The [seq.8m~] object has been replaced by a new [seq.m~] object with up 16 slots and many pages, check it out, it's awesome and has lots of new features. Fixed detaching on [lfo.m~], allow gates to sync it. Added attenuverters to [phaser.m~]. Fixed initialization for [adsr.m~] and [sfont.m~]. The [adsr.m~] module also has the new features from [adsr~]. Now all attenuverters are logarithmic and you can see ALL Values from All modules (many of the hidden values before now show when hovering the mouse). Watch out for some minor breaking changes and note that this project is still at an alpha stage: The PWM range is now 0-1 and transposition has been standardized from -24 to 24 semitones in oscillators (and decimal values are allowed for microtones). Plus some other other minor bug fixes.

NEW OBJECTS:

- 85 new objects: [formlet~] (similar to an old [resonant2~] object that was deleted earlier), [formant~], [paf~], [vosim~], [formfm~], [packet~], [batch.write.mc~], [ping.pong.mc~], [tabreader.mc~], [player.mc~], [pvoc.player.mc~], [gran.player.mc~], [bassdrum~], [limit~], [conv.filt~], [moog~], [lop2~], [bp2~], [hip2~], [bp2bank~], [eqbank~], [dcblock~], [svfilter2~], [pvretune~], [gatenorm], [gatenorm~], [tanh], [atan2~], [hz2bpm], [bpm2hz], [sign], [sign~], [keytrack], [keytrack2], [keytrack~], [keytrack2~], [shark~], [fbdelay2~], [streamin~], [streamout~], [gatemin~], [gatemin], [closebang], [scales2], [intervals], [beat2ms], [ms2beat], [notes.on], [sortnote], [unique], [filter], [reorder], [elapsed], [robin], [listspread], [shift], [fonts], [lsystem], [messcoll], [mutli.hsl], [range.vsl], [incdec], [nlist.insert], [nlist.delete], [nlist.append], [nlist.prepend], [nlist.define], [nlist.depth], [nlist.flat], [nlist.get], [nlist.iter], [nlist.len], [nlist.set], [nlist.sweep], [nlist.dive], [nlist.walk], [dict.define], [dict.add], [dict.delete], [dict.get], [dict.has], [dict.keys], [dict.set] and [dict.size]. Plus [seq.m~].

Objects count: total of 670 (364 signal objects [286 of which are MC aware] and 306 control objects)! 

- 395 coded objects (236 signal objects / 159 control objects [including lua])
- 250 abstractions objects (104 signal objects / 146 control objects)
- 25 MERDA modular abstractions (24 audio / 1 control)

--------------------------------------

**TUTORIAL:**
- New examples and revisions to add the new objects, features and breaking changes in ELSE. 
- Revised section on envelopes and buffer/playing. 
- Revised subtractive synthesis examples, added new examples for keyboard pitch tracking, self-oscillating filters. Swapped the basic filter and synthesis parts.
- Revised filters, added a new example for convolution, a new section for nonlinear and state variable filters  and more...
- Added a new section for formant synthesis. 
- Added a new example for nested Allpass reverberators.
- Number of examples: 641!

--------------------------------------
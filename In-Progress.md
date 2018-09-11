**Beta 12**

Breaking changes:
- [power] and [power~] objects removed, cause now [pow] and [pow~] have been fixed for Pd 0.49

Improvements:
- [envelope] - added flags (send/receive/duration/min/max) & methods (send/receive), fix bug where duration from args wasn't right
- [function~] - automatic normalizing overall duration to 1
- [envgen~] - added legato/retrigger/init/suspoint/maxsustain and signal input
- 6 new objects (for a total of 265): [hann~], [comb.rev~], [ms2samps], [ms2samps~], [samps2ms] & [samps2ms~].
**Beta 12**

Breaking changes:
- 

Improvements:
- [envelope] - added flags (send/receive/duration/min/max) & methods (send/receive), fix bug where duration from args wasn't right
- [function~] - automatic normalizing overall duration to 1
- [envgen~] - added legato/retrigger/init/suspoint/maxsustain and signal input
- 4 new objects (for a total of 265): [ms2samps], [ms2samps~], [samps2ms] & [samps2ms~].
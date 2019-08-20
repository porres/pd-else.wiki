**Next Release: ELSE 1.0 Beta 23**
----------------------------------------------------------------

Breaking changes:
- [glide2~] renamed to [lag~]
- [slew~] renamed to [glide2~] (sorry, old names and structure didn't make sense! I don't know what I was thinking...)

Improvements/fixes:
- [asr~]/[adsr~] have an optional log mode.
- [glide~]/[glide2~] have an exponential parameter like [rescale~]/[envgen~].
- fixed missing symbol/list selector in [separator]. 
- fixed [rint~] (this was useless, sorry). 
- fixed [graph~] bug where dim message did reset range.
- 6 new objects for a total of 342: [lag2~], [common.div], [factor], [mouse], [range.hsl] & [button].
**Next Release: ELSE 1.0 Beta 22**
----------------------------------------------------------------

Breaking changes:
- [dir]: the 3rd outlet now reports 'n' number of found files, the open flag is now reported on a new 4th outlet. Moreover, [dir] now needs to 'reopen' to reload the contents of a directory.

Improvements/fixes:
- [dir] can now specify a file format to browse in the directory, fixed a bug where the output wasn't sorted, new 'reopen' message. 
- [sort] is now a compiled object that can also sort symbols. 
- [spectrograph~], new 'dim' method to set dimensions and ability to set the object with flags and save the properties with the patch.
- [function], fixed a bug where using the flags corrupted the object when saving, new (and considered nicer) dot design.
- [envgen~], new 'exp' method/flag to set exponentiality of line segments.
- [rescale]/[rescale~], negative exponentials are allowed, in the same way as in [envgen~].
- 3 new objects for a total of 336: [sum], [slice] and [stream].
**Next Release: ELSE 1.0 Beta 21**
----------------------------------------------------------------

Breaking changes:
- [loop] - the 2nd outlet was removed (painful change, but I got convinced that just using trigger to send a bang after the loop is finished is a better design choice).

Improvements/fixes:
- [loop] - new float inlet set number of iterations. 
- [mtx.ctl] - New import/export/flush methods. Improvements under the hood. It can now keep/save its parameters as regular GUIs do. A new embed method saves the contents within the object.
- [slider2d] - fixed a bug that didn't save its parameters/arguments right.
- [graph~] - new 'dim' method/flag sets dimension.
- [sort] - new outlet to spit indexes and better and more efficient design under the hood. 
- [play.file~] - fixed a regression bug where it didn't play if you only had 1 argument.
- [unmerge] - fixed selector output, now a symbol/list selector is output.
- [merge]/[unmerge] - added a -trim flag. 
- [routetype] - can now handle pointers.  
- [display] - now it can print pointers.
- [function] - fixed a bug that triggered a tcl error.
- [voices] - added a new 'voices' method that only works for list mode and resets the number of voices.
- 4 new objects for a total of 333: [reverse], [rotate], [iterate] and [drum.seq].
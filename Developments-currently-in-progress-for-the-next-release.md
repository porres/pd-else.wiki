**Final Release of ELSE 1.0-0 (with Live Electronics Tutorial):**
---------------------------

This library/tutorial pack version needs at least Pd version 0.57-1 or above!

See downloads below in the "assets" tab and check the readme https://github.com/porres/pd-else/blob/v.1.0-0/README.md for more details (also available as a PDF in the download). You can also download ELSE directly via Pd (in Help => Find Externals). You can also download the latest hardcore bleeding edge from github actions for the main platforms.

When you download ELSE via Pd or here you also get ELSE with the "Live Electronics Tutorial". Just find the 'Live-Electronics-Tutorial' folder inside the 'else' folder! The "Live Electronics Tutorial" follows the same version of the library, it is compatible to the same version of ELSE and it has its own repository, available in: <https://github.com/porres/Live-Electronic-Music-Tutorial/releases/tag/v1.0-0>! This tutorial heavily uses the objects from the ELSE library and it's a nice counterpart to it. 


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
- [resonator2~] renamed to [modal~], there's a new [resonator2~] object now (klatt resonator).
- similarly [resonbank~] is now [modalbank~] and we have a new [resonabnk2~] object.

Enhancements/fixes/other changes:
- [op], fixed default arg to '+'
- [sfont~] now frees the previous soundfont on 'open'
GUI:
MC Support:
M.E.R.D.A: 


NEW OBJECTS:

- 2 new objects: [resonator2~] and [resonbank2~].

Objects count: total of 672 (366 signal objects [288 of which are MC aware] and 306 control objects)! 

- 396 coded objects (237 signal objects / 159 control objects [including lua])
- 251 abstractions objects (105 signal objects / 146 control objects)
- 25 MERDA modular abstractions (24 audio / 1 control)

--------------------------------------

**TUTORIAL:**
- New examples and revisions to add the new objects, features and breaking changes in ELSE. 
- Number of examples: 641!

--------------------------------------
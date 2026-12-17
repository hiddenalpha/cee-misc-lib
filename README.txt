
Cee Misc Lib
================

Personal garbage library to keep my snippets and tools somewhere.

For license see "./LICENCE.txt".

Releases:
https://hiddenalpha.ch/slnk/id/1:b60e212

Other Builds:
https://github.com/hiddenalpha/cee-misc-lib/releases



## Stats For Nerds

Taken at 2026-10-03.

github.com/AlDanial/cloc
-------------------------------------------------
Language          files   blank   comment    code
-------------------------------------------------
C                   204    9020      6030   66539
Lua                  74    1431       669   11337
C Headder            92    2247      1909    3664
HTML                 20     138         0    1516
Text                 15     286         0     957
Bourne Shell          4      33        10     118
JavaScript            3      25         0      84
Java                  2      28         2      78
Assembly              3      21        51      29
-------------------------------------------------
SUM:                417   13229      8671   84322
-------------------------------------------------






## How to fix broken OpenGL inside VMs

VMs usually are not made for hardware acceleration in mind. But for
testing of some simpler OpenGL apps, it is still desirable to have a
working OpenGL API available. Be aware that this is a SOFTWARE
implementation. So it won't make anything "faster".

Can be found at https://github.com/pal1000/mesa-dist-win/releases

. unpack files (inside desired VM). Run "systemwidedeploy.cmd" and make your choice. For me
the 1st option works perfectly fine.

[Source](https://thomas.inf3.ch/2019-06-12-opengl-kvm-mesa3d/index.html)



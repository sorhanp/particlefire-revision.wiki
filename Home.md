[cppbeginners]:https://courses.caveofprogramming.com/p/c-beginners
[johnpurcell]:https://github.com/caveofprogramming
[googleC++]:https://google.github.io/styleguide/cppguide.html
[wiki]:https://github.com/sorhanp/particlefire-revision/wiki
[license]:https://github.com/sorhanp/particlefire-revision/blob/master/LICENSE
[blog]:https://sorhanp.github.io/
[repo]:https://github.com/sorhanp/particlefire-revision
[sdl]:https://www.libsdl.org/
[performance_overview]:https://github.com/sorhanp/particlefire-revision/wiki/Performance-overview
[issue]:https://github.com/sorhanp/particlefire-revision/issues

# The Particle Fire Simulation Revision

This is the wiki for the [Particle Fire Simulation revision][repo] using [SDL-library][sdl] and written in C++ -programming language, demonstrating color pixel access and box blur algorithm. This program is part of the [C++ Tutorial for Complete Beginners][cppbeginners] course by [John Purcell][johnpurcell]. To read about other topics of the same course, please see entries on this [blog][blog], which is used to document the learning progress. This version of the program is modified so that it [performs more efficiently][performance_overview] and the code itself is commented and stylized using [Google C++ Style Guide][googleC++] as much as possible to make the code bit more readable to users.

Purpose of this wiki is to document the whole program as completely as possible. Please [leave a issue][issue] if you there is information missing about specific parts of the program. The code and this wiki are made available as GNU GPLv3 see [License][license] for more information. Program’s code is free to use, modify and distribute as long as it is at terms of the license. This documentation aims to provide essential learning tools to **box blurring** technique used in the program as well as how different parts of **pixels access** work on SDL.
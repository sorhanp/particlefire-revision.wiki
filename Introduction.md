[cppbeginners]:https://courses.caveofprogramming.com/p/c-beginners
[sdl]:https://www.libsdl.org/
[boxblur]:https://en.wikipedia.org/wiki/Box_blur
[Cartesian_system]:https://en.wikipedia.org/wiki/Cartesian_coordinate_system
[debian]:https://www.debian.org/
[brackets]:http://brackets.io/
[gcc]:https://www.gnu.org/software/gcc/
[setup]:https://sorhanp.github.io/programming/2018/10/31/Out-with-the-old-in-with-the-new.html
[virtualbox]:https://www.virtualbox.org/
[visualstudio]:https://visualstudio.microsoft.com/
[googleC++]:https://google.github.io/styleguide/cppguide.html
[wiki_optimizing]:https://en.wikibooks.org/wiki/Optimizing_C%2B%2B/Writing_efficient_code/Performance_improving_features
[blog]:https://sorhanp.github.io/
[screens]:https://github.com/sorhanp/particlefire-revision/wiki/Screenshots-of-the-program

The Particle Fire Simulation Revision is a program that displays colorful display of fire particles upon launch. Users can change the display resolution, limit the frames per second, change the number of particles on the screen and set how fast they change Red, Green, Blue (RGB) -color channel’s value. For example screen capture see [screenshots of the program][screens].

Most of the program was written on the [C++ Tutorial for Complete Beginners][cppbeginners] course on section called Developing a Program: the Particle Fire Simulation. Section featured 17 lectures ranging from 5 to 30 minutes, where the lecturer went through how to use C++ libraries, in this case [Simple DirectMedia Layer][sdl], creating a basic program that shows pixels on the screen using that library, creating particles, setting pixel color values on the screen etc. Lecture also included how to make the program as object oriented and several algorithms such as blurring the screen using technique called [**box blur**][boxblur] and setting the particles on the screen using [**Cartesian coordinate system**][Cartesian_system]. I wrote most of the program on my [Debian-Linux][debian] using [Brackets][brackets] as code editor and [gcc as my compiler][gcc]. You can read more of my setup [here][setup]. I run my Debian through [VirtualBox][virtualbox] and because of that the performance, especially on graphical program like this, is not optimal. So when the program was ready I transferred it to my native Windows-platform that I run on my PC. On Windows I used [Visual Studio][visualstudio] to edit, test and optimize the code more.

As stated above I made my own changes to the program when porting my code from Linux to Windows. My aim was to make the code as readable as possible so I used [Google C++ Style Guide][googleC++] on parts that I saw most fitting. It is not used 100 % through the project because I have my own preferences on some of the matters, such as naming variables, but I will get on to that later when I go through each part of the program. To be more understandable I also made sure that the code is well commented. During the course I also noticed that the program was not as well optimized as it could be so my second goal after good code was to make the program perform faster. That is something I’m always been interested in and I read through many code optimization sources such as this [Wikibook][wiki_optimizing]. That is also the reason why I uploaded this code to GitHub. I wanted to hear is there something I could do better. Since I’m still quite new in to the programming community any feedback is **more than** welcome. Third and last object was to made good documentation of the program, making sure that I understand what is going on and not just blindly write what the lecturer is telling me to write (documenting my courses and learning it is something that I have been doing with my [blog][blog] all the way from the beginning).
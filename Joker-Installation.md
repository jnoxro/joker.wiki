[Wiki under construction: to be updated & improved]

Joker is uploaded to git with the necessary source files to be compiled as a standalone program with [main.cpp](https://github.com/jnoxro/joker/blob/master/joker/src/main.cpp) allowing for user control.

### Pre-compiled Binaries

Although building Joker from source on your own system is recommended, pre-compiled binaries for your system may be available on the [Releases](https://github.com/jnoxro/joker/releases) page. 

Binaries are available for:

-**Ubuntu (20.04.1 LTS)**: Binary runs on a clean install of 20.04.1 LTS, other Ubuntu versions or Linux distros may require installation of dependencies to run.

### Compiling from source - **not currently working in many cases graphicsmagick needs built in certain ways - working on it**

Joker can be compiled from source using cmake, download the latest code from the main [repo page](https://github.com/jnoxro/joker)

`mkdir Build`

`cd Build`

`cmake ..`

`make`

This will produce a 'joker' executable within the Build folder.

By default -O3 compiler optimizations are applied. 




## Use Joker in another C++ Project

As detailed above, other than the standard C++ libraries, only GraphicsMagick is used. 

Add the Joker source files to your project. [main.cpp](https://github.com/jnoxro/joker/blob/master/joker/src/main.cpp) provided in the Joker source files can be used as an example of usage.

Any program using GraphicsMagick must call in main:

`InitializeMagick(NULL);`

or 

`InitializeMagick(*argv);`

[GraphicsMagick](http://www.graphicsmagick.org/README.html#installation) 1.3.35 is currently being used in development
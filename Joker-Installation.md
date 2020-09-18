[Wiki under construction: to be updated & improved]

Joker is uploaded to git with the necessary source files to be compiled as a standalone program as well as a static library

### Pre-compiled Binaries

Although building Joker from source on your own system is recommended, pre-compiled binaries for your system may be available on the [Releases](https://github.com/jnoxro/joker/releases) page. 


### Compiling from source 

Joker can be compiled from source using cmake, download the latest tagged code from the main [repo page](https://github.com/jnoxro/joker)

From within the joker project file, run the following commands in terminal:

`mkdir Build`

`cd Build`

`cmake ..`

optional cmake -D flags:

- GM_VERSION=x.x.x specify a specific version on GraphicsMagick to be downloaded (default is 1.3.35)
- GM_SOURCE=x provide an alternative (relative) filepath to a GraphicsMagick archive which you have downlaoded elsewhere (default is /External/download/GraphicsMagick-${GM_VERSION}.tar.gz - where ${GM_VERSION} is the version above)

eg: `cmake -DGM_VERSION=1.3.34 ..`

`make`

This will produce a 'jk' executable within the Build folder which can be ran with `./jk` from within /Build.

`make install` - this may require sudo

This will install the joker libraries and executable to /usr/local. Joker can now be invoked with `jk` in terminal.




## Use Joker in another C++ Project

The above installation instructions will install the joker library and header files into /usr/local/lib and /usr/local/include/joker. 

GraphicsMagick libraries and header files will also be available, located within the joker project files; /External/install/gm/usr/local/lib and /External/install/gm/usr/local/include/GraphicsMagick

in your C++ project point you compiler and linker to the above directories and use the following within your code:

`#include "joker.h"`

`#include "Magick++.h"`

The following line needs to be present within `int main` to initialise GraphicsMagick:

`InitializeMagick(NULL);`

The following shared libraries will also need to be linked added (linker flags shown in brackets):

- jpeg (`-ljpeg`)
- m (`-lm`)
- pthread (`-lpthread`)
- gomp (`-lgomp`)

[GraphicsMagick](http://www.graphicsmagick.org/README.html#installation) 1.3.35 is currently being used in development
#Build instructions:
BidiRenderer's dependencies are Qt (version 4 or 5), FreeType, FriBidi, and HarfBuzz.

#Building On Linux:
Install the dev packages of the dependencies.

On Ubuntu for example:
```
sudo apt-get install qt-sdk libfreetype6-dev libfribidi-dev libharfbuzz-dev
```

edit the file BidiRenderer.pro and set the variables:

```
FREETYPE_INCLUDEPATH

FREETYPE_LIBS

HARFBUZZ_INCLUDEPATH

HARFBUZZ_LIBS

FRIBIDI_INCLUDEPATH

FRIBIDI_LIBS
```

`FREETYPE_INCLUDEPATH` should point to the directory where ft2build.h is located. `HARFBUZZ_INCLUDE_PATH` should point to the path of hb.h, and `FRIBIDI_INCLUDEPATH` to the path of fribidi.h

if you have pkg-config you can find these directories by running:
```
pkg-config --cflags freetype2
pkg-config --cflags harfbuzz
pkg-config --cflags fribidi
```

Similarly, for `FREETYPE_LIBS`, `HARFBUZZ_LIBS`, and `FRIBIDI_LIBS` run:
```
pkg-config --libs freetype2
pkg-config --libs harfbuzz
pkg-config --libs fribidi
```
Now you can open BidiRenderer.pro with Qt Creator and build from there. Or if you prefer to work from a terminal, cd to where you placed the source files then:
```
qmake
make
```

Alternatively, to avoid cluttering the source folder with build files you can do the build from a different direcory. Say for example you have cloned the repository to ~/BidiRenderer, you can create a folder ~/build-BidiRenderer, cd to it then:
```
qmake ../BidiRenderer
make
```


#Building on Windows:
You can build on Windows using either the MinGW version of Qt, or the Visual Studio version. The other dependencies however can be a bit trickier.

##For the Visual Studio version of Qt:
Building the dependencies from source with Visual Studio is not straightforward. Fortunately you can find prebuilt versions online, I got mine from:

(http://www.gisinternals.com/release.php)

I was using the 32-bit version of Visual Studio 2013. So that page took me to:

(http://www.gisinternals.com/query.html?content=filelist&file=release-1800-gdal-1-11-1-mapserver-6-4-1.zip)

And from there I downloaded

```
release-1800-gdal-1-11-1-mapserver-6-4-1.zip
release-1800-gdal-1-11-1-mapserver-6-4-1-libs.zip
```

The "libs" zip file contains the headers and library files we need. Let's say you extracted it to `C:\deps`, so now you should have the directories:

```
C:\deps\include
C:\deps\libs
```

You should then set the variables in BidiRenderer.pro as follows:

```
FREETYPE_INCLUDEPATH = C:\deps\include
FREETYPE_LIBS = -LC:\deps\lib -lfreetype2411
HARFBUZZ_INCLUDEPATH = C:\deps\include\harfbuzz
HARFBUZZ_LIBS = -LC:\deps\lib -lharfbuzz
FRIBIDI_INCLUDEPATH = C:\deps\include
FRIBIDI_LIBS = -LC:\deps\lib -lfribidi
```

Now you can open BidiRenderer.pro with Qt Creator. Or, from the command line:
```
qmake
nmake
```

Or, if you have the Visual Studio addin of Qt, you can open BidiRenderer.pro from within Visual Studio:
From the menu
```
Qt5 -> Open Qt Project File (.pro)
```

When you try to run the application after building, it will complain about a missing fribidi.dll. You can find it in the other zip file. Just extract it to the same directory as BidiRenderer.exe


##For the MingW version of Qt:
You can build the dependencies from source using MingW + MSys, and you will need pkg-config.
The only issue I had, as far as I can remember, was caused by a missing pkg.m4 while building FriBidi. I downloaded the source archive of pkg-config and extracted pkg.m4 to `<MinGW root>\share\aclocal`



You can build Colobot: Gold Edition by using Microsoft Visual Studio 2013 or later since [0.1.5-alpha](https://github.com/colobot/colobot/tree/colobot-gold-0.1.5-alpha) version. It is an alternative for people who want to use Microsoft's IDE and typical Windows environment instead of pretended Linux environments.

# Preparations

You need to install and download a couple of things. 

## IDE

Install updated [Microsoft Visual Studio 2013](https://www.visualstudio.com/) (or later). It is much recommend to have the most up-to-date version of MSVC2013 because of C++11 features Colobot uses. Earlier editions will probably not be able to compile the source code of the game. Also note that there is currently a pre-compiled dependencies package available only for MSVC2013, so if you want to use the 2015 edition for example, you will probably need to get and compile all necessary third-party libraries by yourself.

## CMake

Standard [CMake](http://www.cmake.org/) installation should be sufficient.

## Python 2

This is optional. You need [Python](https://www.python.org/) to install translations.

## Libraries

This is the most problematic part. You need to have all necessary dependencies. Unfortunately, due to the lack of a package management system in Windows, they must be built and installed manually. Just follow the list in [`INSTALL.md`](https://github.com/colobot/colobot/blob/dev/INSTALL.md#compiling-on-linux) if you need to.

There is, however, a much easier way. TerranovaTeam prepared packages with all the necessary dependencies. Download one of them, unpack it and add the folder to your `PATH`.

* piotrdz's package for MSVC2013, 32-bit: [download](http://www.speedyshare.com/ApU57/colobot-msvc-libs.zip)
* Simbax's package for MSVC2013, 32-bit: [download](https://dl.dropboxusercontent.com/u/16682532/Colobot/colobot-dependencies-msvc2013.zip)

# Building

1. Unpack the downloaded package (or create your own) to some directory (e.g. `C:\Dev\colobot-dependencies-msvc2013`).
1. If you want to have music, copy `bin\oggenc.exe` file to a directory which is included in your `PATH`. If you won't do it and you have the music submodule in your local repository, it will result in errors during installation.
1. Use `cmake-gui` or a command line in order to build Colobot, preferably in some other than source code directory (e.g. `colobot-repo\build`).
1. Run `cmake` with at least these variables set:
    * `Visual Studio 12 2013 generator` (or similar if you have an other version installed)
    * `CMAKE_PREFIX_PATH` = path to the directory where you unpacked colobot-dependencies-msvc2013
    * `CMAKE_BUILD_TYPE` = `Release` or `Debug`
    * You can also add other configuration variables of course.
    * You may need to set `BOOST_STATIC` to `1` or other variables depending on the used package or your environment.
1. Open generated `colobot.sln` file using Microsoft Visual Studio.
1. Change the configuration type from `Debug` to `Release`. (TODO: Is it necessary?)
1. Right click on the solution in the `Solution Explorer` and set `INSTALL` to be built (in `Configuration Properties`.)
1. Build solution (`F7`).
1. Colobot will be probably installed to `C:\Program Files\colobot`. Copy there all DLL files from the package.
1. You can finally enjoy/test/develop the game with your own Windows build!

# Tips and common problems

## Long compilations times

Set all `convert*` projects to not be built for better future compilation times (you only need to convert them once, but Visual Studio would convert them every time which takes some time).

## PATH

If you encounter problems like "something not found" then make sure that you added proper paths to the `PATH` environment variable.

TODO: instructions on how to set it


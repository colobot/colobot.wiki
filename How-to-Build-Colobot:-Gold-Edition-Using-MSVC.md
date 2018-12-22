You can build Colobot: Gold Edition by using Microsoft Visual Studio 2013 or later since [0.1.5-alpha](https://github.com/colobot/colobot/tree/colobot-gold-0.1.5-alpha) version. It is an alternative for people who want to use Microsoft's IDE and typical Windows environment instead of pretended Linux environments.

**Note**: there is a new way of building Colobot in MSVC by using `vcpkg` but it currently only works in the [dev branch](https://github.com/colobot/colobot/commits/dev) and MSVC2017 (since the CMake projects support).

# New Way

With a nice C++ package manager from Microsoft and VS >=2015 support for CMake projects, the prebuilt packages are no longer needed.

## Installing tools and dependencies

**Note** that the guide assumes _static linking_ in order to avoid problems with DLLs. For _dynamic linking_, use triplet without `-static` suffix and remove the `-D?_STATIC` variables from  `CMakeSettings.json`. You'll probably encounter some issues, for example some DLLs not copied automatically to the build folder.

Do the following:

1. Install [Visual Studio](https://www.visualstudio.com/) with at least the following workloads:
	1. Desktop development with C++ (for fundamental C++ tools)
	1. Linux development with C++ (it provides the CMake support among other things)
	1. Python development (unless you already have Python >=2.7 installed)
	1. Game development with C++ // someone should check if it's actually needed for Colobot
	![screenshot](https://i.imgur.com/cca9zMB.png)
1. Follow the [vcpkg installation instructions](https://github.com/Microsoft/vcpkg) and in the root of the directory where you downloaded it, run this command:
	
	`vcpkg.exe install boost sdl2 sdl2-ttf sdl2-image glew libpng libwebp tiff gettext libsndfile libvorbis libogg openal-soft physfs --triplet x86-windows-static`
	
	*Note:* For x64 support, change to `--triplet x64-windows-static` in the command above.
	![screenshot](https://i.imgur.com/sg7Rd8b.png)
1. Clone or download the [Colobot source code](https://github.com/colobot/colobot), preferably using [git](https://git-scm.com/). You also need [Colobot data source](https://github.com/colobot/colobot-data). *Note:* This way is currently supported only by *dev* branch. For any other branch, you must use the old way or wait until the next release.

Unfortunately, the necessary command line tools need to be installed manually. Download the following in form of ZIPs:

* [gettext](https://mlocati.github.io/articles/gettext-iconv-windows.html) (take content of `bin/`) obligatory
* [oggenc](http://www.rarewares.org/ogg-oggenc.php) (rename `oggenc2.exe` to `oggenc.exe`) for converting music
* [wget](https://eternallybored.org/misc/wget/) for downloading music, if you don't care just remember to add `-DMUSIC=0` to CMake parameters (in the next section)
* [rsvg-convert](https://opensourcepack.blogspot.com/2012/06/rsvg-convert-svg-image-conversion-tool.html) for desktop icons
* [xmlstarlet](https://sourceforge.net/projects/xmlstar/files/) (rename `xml.exe` to `xmlstarlet.exe`) for desktop icons

Create a directory, e.g. `C:\bin`, and put there the `exe` (and `dll` files if needed) of the above programs, then add this directory to the PATH environment variable (read an answer [here](https://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them) if you don't know how or why).

![screenshot](https://i.imgur.com/YBEwsCX.png)
![screenshot](https://i.imgur.com/Tk2m5cV.png)

## Compiling Colobot

1. Open Visual Studio.
1. From the menu choose _File -> Open -> CMake..._, then in the opened dialog select the `CMakeLists.txt` file in the root of the Colobot source code directory. At this point there will be errors in the output window, don't worry about them yet.
![](https://i.imgur.com/q2TzEC8.png)
![](https://i.imgur.com/z8mBJcX.png)
1. _CMake -> Change CMake Settings -> CMakeLists.txt_. A new file `CMakeLists.json` will open with at least 4 configurations (_x86/x64-release/debug_). Set:
	1. `cmakeCommandArgs` to `"-DCMAKE_TOOLCHAIN_FILE={{PATH_TO_VCPKG}}/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x86-windows-static -DBOOST_STATIC=1 -DGLEW_STATIC=1 -DMSVC_STATIC=1"`. You can add other parameters here too, like `-DDEV_BUILD=1` or `-DMUSIC=0`.
	1. `configurationType` to `"Release"` if it is set to `"RelWithDebInfo"` or something else.
![](https://i.imgur.com/WmBeEL6.png)
![](https://i.imgur.com/K1VnjVy.png)
1. In the top toolbar, choose the correct configuration (x86/x64-debug/release). Use "release" if you want a clean build like the one you can download from the official website. For development it is recommended to use "debug".
![](https://i.imgur.com/vqEa6Ey.png)
1. _CMake -> Cache -> Delete Cache Folders_, then _CMake -> Cache -> Generate_. There should be no errors. If there are, you must figure them out yourself. Make sure you've done everything so far correctly. Ask for help the community if you are stuck.
![](https://i.imgur.com/35nvDv2.png)
![](https://i.imgur.com/IRAlqWs.png)
1. Next to the configuration option from step 4 there now should be a button with green arrow. Choose _"colobot.exe (install)"_ (so the data files are generated and copied to the build directory) and click the green arrow. You can also use _Build -> Build Solution_ if you don't want to run the game after the build. You can probably use _"colobot.exe"_ target (without _"(install)"_) later if you don't change the data files frequently.
![](https://i.imgur.com/2CIJ7Sr.png)
![](https://i.imgur.com/3tCkEPm.png)
![](https://i.imgur.com/NO8LioA.png)
1. Enjoy the game!
![](https://i.imgur.com/6uHpZzm.png)

## Launching with arguments

Use the menu _CMake -> Debug and Launch Settings -> colobot.exe (install)_ and in the opened file add property `"args": ["-param1", "-param2", ..., "-paramN"]` to the `"configurations"` object.

![](https://i.imgur.com/7ZgKfuI.png)
![](https://i.imgur.com/ZaEk8FP.pngg)

# Old way (master branch, MSVC2013)

_This way should work with Microsoft Visual Studio since 2013 version unless the binary packages are outdated. If they are, you're out of luck and need to build them yourself. It is strongly recommended to use the new way described above as it is much easier and doesn't depend on binary packages of dependencies._

What it comes down to: Just follow the [regular instructions](https://github.com/colobot/colobot/blob/master/INSTALL.md#compiling-on-linux) from the repository, under _"Compiling on Linux"_ section, except the _"apt-get"_ part and other Linux-specific stuff. Follow the guide below for this.

First of all, configuring C++ development environment on Windows is not easy. Make sure you want to do this and consider other options like [MSYS2](https://github.com/colobot/colobot/blob/master/INSTALL-MSYS2.md), MinGW or even setting up Linux on your computer with [dual boot](https://wiki.ubuntu.com/WindowsDualBootHowTo) or on a [Virtual Machine](https://www.virtualbox.org/).

The biggest obstacle here is installing all the necessary dependencies. On any sane Linux system, there is a package manager which usually means that installing all the necessary dependencies is as easy as copy pasting a command. On Windows there is no such package manager out of the box and the ones that exist usually don't have a lot of packages and need some configuration. This means that you need to install every dependency manually and it wouldn't sound so bad except that you probably need to build some of those dependencies yourself.

However, fear not! You're not the only person who worked with MSVC on Colobot. Those people created a package with almost all the things you need to build Colobot. So, if you're not an experienced C++ programmer, you're better off downloading one of those packages instead of trying to make everything work by yourself. Unless you want to learn something.

That said, if you manage to make a working development environment for MSVC without using one of the packages below, then please create such a package, upload it somewhere and post the link in this thread so more people can use it. The first post should list all the working packages available. Let know if you find dead links.

## Available packages

* (From @Simbax ) (tested on MSVC 2013, Win32) [Download](https://colobot.info/files/colobot-dependencies-msvc2013.zip) (Note: set `BOOST_STATIC` to `1` in CMake)
* (From @Simbax ) (tested on MSVC 2015, Win64, debug, dynamic linking) [Download](https://colobot.info/files/colobot-dev-win64-msvc-2015.zip) (Note: set `BOOST_STATIC` to `1` in CMake)
* (From @Smok ) (tested on MSVC 2013, Win32) [Download](https://drive.google.com/file/d/0B-uLg-aU8wQocjl6aEJfcHk4OHM/view?usp=sharing) (Note: set `BOOST_STATIC` to `1` and `MUSIC` to `0` in CMake)

## Content which should be provided in the packages

* All necessary files for successful CMake build
* All necessary files for successful compilation of the code
* All necessary files for running the game (e.g. the DLLs)
* Eventually all necessary files for successful build of translations, music etc.
* Instructions for installing if they are different than the ones below

## Instructions

1. Of course, you must install [Visual Studio](https://www.visualstudio.com/) first, preferably the version the package was tested on, but it might work on newer versions too. Make sure it's at least 2013. During the installation you will probably be asked what components to install, obviously choose C++.
1. Download ZIP of the [source code](https://github.com/colobot/colobot) of Colobot on any branch you want (`master` for stable builds, `dev` for newer builds), or preferably clone it with [git](https://git-scm.com/) (this is not a tutorial about git, read [the book](https://git-scm.com/book/en/v2) if you want to use it), especially if you want to [contribute](https://github.com/colobot/colobot/blob/master/CONTRIBUTING.md) to our project. Unpack it anywhere you want, in the guide it is assumed to be a `colobot-repo` directory.
1. Install [CMake](http://www.cmake.org/).
1. Download one of the packages listed above and unpack it to some directory (e.g. `C:\Dev\colobot-dependencies`).
1. In the package there should be a folder `bin`. Add the path to it to the `PATH` environment variable. Read an answer [here](https://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them) or google it if you don't know how or why.
1. Create `colobot-repo\build` directory or anywhere you want to keep the "dirty" build temporary files. This folder is also where there will be a project you can open with Visual Studio. `cd` to it if you are using command line or open it with `cmake-gui` if you prefer the GUI.
1. Run `cmake` with variables set properly according to the package and your environment (you set them up in the GUI or with parameters to the command line):
	1. Choose the generator which matches your Visual Studio installation (e.g. `Visual Studio 12 2013`)
	1. `CMAKE_PREFIX_PATH` = path to the directory where you unpacked the package, (e.g. `C:\Dev\colobot-dependencies`)
	1. `CMAKE_BUILD_TYPE` = `Release` or `Debug`
	1. You can also add other configuration variables of course, look in the readme files in the repository for more information.
1. Example command: `cmake -G"Visual Studio 12 2013" -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=C:\Dev\colobot-dependencies -DCMAKE_INSTALL_PREFIX=C:\Dev\colobot-bin ..`
1. Hopefully the build is successful, otherwise you must fix any errors (you can probably ignore warnings unless you don't want to) yourself. Common errors are wrong paths, wrong values, or simply the package doesn't work with the Visual Studio version you are using. You can safely delete the `build` if you want to start fresh. Anyway, after successful CMake run you can open the generated `colobot-repo\build\colobot.sln` file using Visual Studio.
1. In the Visual Studio, set the correct build preset in the toolbar (e.g. Debug 64-bit or Release 32 bit, depending on your system and the package). The should be several projects listed in sidebar.
1. Build Colobot the first time using the `INSTALL` project. It should build and "install" the game to the chosen directory (`CMAKE_INSTALL_PREFIX`), which you can set in CMake. Note: if you encounter problems during copying files to the installation directory (but everything builds correctly), then make sure you have proper privileges for writing in the installation directory (`C:/Program Files` is not one of such places). If everything is good, there should be `colobot.exe` in the installation directory, so go ahead and run it.
1. If you want to run the game directly from MSVC (e.g. for debugging) you should set the `colobot` project as the main one. You may also need to edit the debug settings in order to add some parameters or to set the working directory to the one where you have the data files installed (e.g. using the `INSTALL` project).
1. You should finally enjoy/test/develop the game using your own Windows build.

If you encounter any issues, please make a separate thread or ask for help on our IRC channel. Make sure to contain information about which package did you use and what you already did in order to solve the problem.
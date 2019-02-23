# Step by step

1. Merge or cherry pick all changes for release to `dev` branch. **Note:** update `colobot-data` submodule too.
1. Run Jenkins build on `dev` (should be automatic) and ensure that all builds are green.
1. Run release-specific tests on the debug builds and fix any found critical last-minute bugs.
1. Tag the head commit on `master` with next version and replace other places with the version. Create release on GitHub. The following script should do all this work assuming you're in `colobot` repository and have `data` submodule. 
	```
	python3 tools/release.py
	```
1. Build manually release packages:
    1. for Windows (x86/x86_64, installer/portable)
    1. for Linux (x86_64 AppImage portable)
    1. we don't have OS X owner
1. Test all the builds (https://trello.com/b/Rem6EIdP/release-tests).
1. Fix unacceptable found bugs and repeat above steps if necessary.
1. Upload packages on `colobot.info`.
1. Prepare Polish and English change log based on commit history.
1. Release news on the main website, Facebook, Twitter and Reddit.
1. Party and hope there are no issues.

Package maintainers for Linux distributions should update the packages in various distributions.
Suggestion: we could use [Open Build Service](https://openbuildservice.org/) to support more distributions and to provide updates quicker to the Linux players.

## General build guide

Edit `CMakeLists.txt` (uncomment and commment appropriate lines):
```
# Used on official releases
set(COLOBOT_VERSION_RELEASE_CODENAME "-alpha")
# Used on unreleased, development builds
#set(COLOBOT_VERSION_UNRELEASED "+alpha")
```

Use flags

`-DCMAKE_BUILD_TYPE=Release -DOFFICIAL_COLOBOT_BUILD=1`

In case of portable builds `-DPORTABLE=1 -DPORTABLE_SAVES=1`.

## Building AppImage

**Note:** Preferably use some LTS version of Ubuntu to ensure that AppImage works on as most systems as possible (the older the better).

1. Build with flags
	```
	-DCMAKE_BUILD_TYPE=Release -DPORTABLE=1 -DPORTABLE_SAVES=1 -DOFFICIAL_COLOBOT_BUILD=1
	```
1. Run the following from the `build` directory:
	```
	wget https://github.com/linuxdeploy/linuxdeploy/releases/download/continuous/linuxdeploy-x86_64.AppImage
	chmod +x linuxdeploy-x86_64.AppImage
	./linuxdeploy-x86_64.AppImage -e colobot --output appimage --appdir colobot.AppDir -d desktop/colobot.desktop -i ../desktop/colobot.svg
	```
1. Put the AppImage to one folder with generated `data` and zip it.

## Building on Windows

**IMPORTANT.** physfs must be patched with the following commit https://hg.icculus.org/icculus/physfs/rev/ece6769c0676 until a new version is released. See [#1210](https://github.com/colobot/colobot/issues/1210)

WIP

Use the following patch

```
diff --git a/CMakeLists.txt b/CMakeLists.txt
index 234c201a..daf9c50c 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -350,34 +350,34 @@ endif()
 ##
 
 # Installation paths defined before compiling sources
-if(PLATFORM_WINDOWS)
-    if(MXE)
+#if(PLATFORM_WINDOWS)
+#    if(MXE)
         # We need to use STRING because PATH doesn't accept relative paths
         set(COLOBOT_INSTALL_BIN_DIR ./ CACHE STRING "Colobot binary directory")
         set(COLOBOT_INSTALL_LIB_DIR ./ CACHE STRING "Colobot libraries directory")
         set(COLOBOT_INSTALL_DATA_DIR ./data CACHE STRING "Colobot shared data directory")
         set(COLOBOT_INSTALL_I18N_DIR ./lang CACHE STRING "Colobot translations directory")
         set(COLOBOT_INSTALL_DOC_DIR ./doc CACHE STRING "Colobot documentation directory")
-    else()
-        set(COLOBOT_INSTALL_BIN_DIR ${CMAKE_INSTALL_PREFIX}/ CACHE PATH "Colobot binary directory")
-        set(COLOBOT_INSTALL_LIB_DIR ${CMAKE_INSTALL_PREFIX}/ CACHE PATH "Colobot libraries directory")
-        set(COLOBOT_INSTALL_DATA_DIR ${CMAKE_INSTALL_PREFIX}/data CACHE PATH "Colobot shared data directory")
-        set(COLOBOT_INSTALL_I18N_DIR ${CMAKE_INSTALL_PREFIX}/lang CACHE PATH "Colobot translations directory")
-        set(COLOBOT_INSTALL_DOC_DIR ${CMAKE_INSTALL_PREFIX}/doc CACHE PATH "Colobot documentation directory")
-    endif()
-elseif(PLATFORM_MACOSX)
-    set(COLOBOT_INSTALL_BIN_DIR ../MacOS CACHE STRING "Colobot binary directory")
-    set(COLOBOT_INSTALL_LIB_DIR ../MacOS CACHE STRING "Colobot libraries directory")
-    set(COLOBOT_INSTALL_DATA_DIR . CACHE STRING "Colobot shared data directory")
-    set(COLOBOT_INSTALL_I18N_DIR i18n CACHE SRING "Colobot translations directory")
-    set(COLOBOT_INSTALL_DOC_DIR doc CACHE STRING "Colobot documentation directory")
-else()
-    set(COLOBOT_INSTALL_BIN_DIR ${CMAKE_INSTALL_PREFIX}/games CACHE PATH "Colobot binary directory")
-    set(COLOBOT_INSTALL_LIB_DIR ${CMAKE_INSTALL_PREFIX}/lib/colobot CACHE PATH "Colobot libraries directory")
-    set(COLOBOT_INSTALL_DATA_DIR ${CMAKE_INSTALL_PREFIX}/share/games/colobot CACHE PATH "Colobot shared data directory")
-    set(COLOBOT_INSTALL_I18N_DIR ${CMAKE_INSTALL_PREFIX}/share/locale CACHE PATH "Colobot translations directory")
-    set(COLOBOT_INSTALL_DOC_DIR ${CMAKE_INSTALL_PREFIX}/share/doc/colobot CACHE PATH "Colobot documentation directory")
-endif()
+#    else()
+#        set(COLOBOT_INSTALL_BIN_DIR ${CMAKE_INSTALL_PREFIX}/ CACHE PATH "Colobot binary directory")
+#        set(COLOBOT_INSTALL_LIB_DIR ${CMAKE_INSTALL_PREFIX}/ CACHE PATH "Colobot libraries directory")
+#        set(COLOBOT_INSTALL_DATA_DIR ${CMAKE_INSTALL_PREFIX}/data CACHE PATH "Colobot shared data directory")
+#        set(COLOBOT_INSTALL_I18N_DIR ${CMAKE_INSTALL_PREFIX}/lang CACHE PATH "Colobot translations directory")
+#        set(COLOBOT_INSTALL_DOC_DIR ${CMAKE_INSTALL_PREFIX}/doc CACHE PATH "Colobot documentation directory")
+#    endif()
+#elseif(PLATFORM_MACOSX)
+#    set(COLOBOT_INSTALL_BIN_DIR ../MacOS CACHE STRING "Colobot binary directory")
+#    set(COLOBOT_INSTALL_LIB_DIR ../MacOS CACHE STRING "Colobot libraries directory")
+#    set(COLOBOT_INSTALL_DATA_DIR . CACHE STRING "Colobot shared data directory")
+#    set(COLOBOT_INSTALL_I18N_DIR i18n CACHE SRING "Colobot translations directory")
+#    set(COLOBOT_INSTALL_DOC_DIR doc CACHE STRING "Colobot documentation directory")
+#else()
+#    set(COLOBOT_INSTALL_BIN_DIR ${CMAKE_INSTALL_PREFIX}/games CACHE PATH "Colobot binary directory")
+#    set(COLOBOT_INSTALL_LIB_DIR ${CMAKE_INSTALL_PREFIX}/lib/colobot CACHE PATH "Colobot libraries directory")
+#    set(COLOBOT_INSTALL_DATA_DIR ${CMAKE_INSTALL_PREFIX}/share/games/colobot CACHE PATH "Colobot shared data directory")
+#    set(COLOBOT_INSTALL_I18N_DIR ${CMAKE_INSTALL_PREFIX}/share/locale CACHE PATH "Colobot translations directory")
+#    set(COLOBOT_INSTALL_DOC_DIR ${CMAKE_INSTALL_PREFIX}/share/doc/colobot CACHE PATH "Colobot documentation directory")
+#endif()
 
 # Subdirectory with sources
 add_subdirectory(src)
```

Make sure MSYS2 packages are up-to-date

Repeat the build process with both mingw32 and mingw64

Copy the required DLLs from MSYS2 (TODO: find that magical one-liner and put it here)

Make sure to use `make install` so that all files are copied properly (especially shaders which are part of the data dir stored inside the code repo)

Package the game along with the data and lang folders into *colobot-gold-X.Y.Z-alpha-win32/64.zip*, test and upload to https://colobot.info/files/releases/X.Y.Z-alpha/

## Building Windows Installer

Setup a directory structure like this:
![directory structure](https://user-images.githubusercontent.com/1517255/53190112-3139fc00-3609-11e9-924c-e125c268cbac.png)
* 32/ - contains the .exe and .dlls for the 32-bit version of the game
* 64/ - contains the .exe and .dlls for the 64-bit version of the game
* common/data/ contains the Colobot data directory
* common/lang/ contains the Colobot lang directory
* icon.ico is the file from https://github.com/colobot/colobot-misc/blob/master/icons/install.ico
* installer.nsi is the installer script from https://pastebin.com/6YVP7vHb, with the version number changed for the current one (TODO: this script should be placed somewhere in the repo, preferrably with a script that does all of this automatically)

After that, install NSIS, right-click the installer.nsi file and select "Compile NSIS script". Rename the output file to *colobot-gold-X.Y.Z-alpha-win-installer.exe*, test it, then upload to https://colobot.info/files/releases/X.Y.Z-alpha/
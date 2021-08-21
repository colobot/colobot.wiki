# Step by step

1. Merge or cherry pick all changes for release to `dev` branch. **Note:** update `colobot-data` submodule too.
1. Run Jenkins build on `dev` (should be automatic) and ensure that all builds are green.
1. Run release-specific tests on the debug builds and fix any found critical last-minute bugs (list `VERSION Pre-Release Tests` https://trello.com/b/Rem6EIdP/release-tests).
1. Tag the head commit on `master` with next version and replace other places with the version. Create release **DRAFTS** on GitHub. The following script should do all this work assuming you're in `colobot` repository on `dev` branch and have `data` submodule also on `dev` branch.
	```
	python3 tools/release.py
	```
	Notes:
	* Make sure to have the GitHub client installed and configured correctly (`hub --version`).
	* Make sure your repository is on branch `dev` and that `data` is also on `dev`.
	* You must update the origin url in `data` submodule to have permission to push.
		```
		git remote set-url origin SSH_OR_HTTPS_URL
		```
	* Make sure your repository is clean, e.g. there are no uncommitted changes. There may be local commits, they will be pushed during the process.
	* It is wise to make a backup of the repository in case something goes wrong unless you want to clone the whole repository again.
	* You can provide version override argument to the script in the form MAJOR.MINOR.REVISION. If not provided, the script will bump the REVISION automatically.
	* When the script asks you if it should push, verify that everything's okay. It will be hard to revert the broken changes once you push it, so don't do that unless you're absolutely 100% sure that everything's okay.
	* In case something _does_ go wrong before the pushing step, you can start clean and use `python3 -m pdb tools/release.py` to debug what went wrong.
	* During pushing step there can still be something that can go wrong:
		* No permission to push. Make sure you have the permissions to push to `master` and `dev` branches. Make sure the origin URL in `data` is correct (see note above). Make sure you have correct SSH key if you're using it. In case some changes were already pushed, you'll have to push the rest manually.  Do not run the script again. If you really have to, then use `--force`.
		* Cannot create draft release on GitHub. You probably forgot to set up your GitHub client so you'll have to create the drafts manually.
1. Build manually release packages:
    1. for Windows (x86/x86_64, installer/portable)
    1. for Linux (x86_64 AppImage portable)
    1. we don't have OS X owner so we can't prepare an OS X release
    
    See below sections for details.
1. Upload packages to `colobot.info/files/releases` with correct format and filenames.
1. Create music archives in `colobot.info/files/music` for FLAC and OGG files. If music hasn't changed then just create symbolic links. The organization of the music files should be clear from the directory structure.
1. Test all the builds (list `VERSION Release Tests` https://trello.com/b/Rem6EIdP/release-tests).
1. Fix unacceptable found bugs and repeat above steps if necessary.
1. Prepare Polish and English change log based on commit history. Avoid technical language as the change log is for the players, split it into categories and sort by importance. Mention all contributors, IDs of issues and pull requests on GitHub if changes were made outside TerranovaTeam.
1. Prepare changes on download page. You need to at least update the version number in two places in the `functions.php` file. You can open the editor in the Wordpress panel using `Appearance -> Editor` and selecting `Theme functions` file in the editor. Don't update it until right before the news release.
1. Release news on the main website, Facebook, Twitter and Reddit.
1. Publish drafts on GitHub. Remember to provide link to release notes in the description.
1. Party and hope there are no issues.

Package maintainers for Linux distributions should update the packages in various distributions.
Suggestion: we could use [Open Build Service](https://openbuildservice.org/) to support more distributions and to provide updates quicker to the Linux players.

## General build guide

* Build the `master` branch. Once built, make sure the version number in the main menu is `MAJOR.MINOR.REVISION-alpha`.
* For major releases it is recommended to update the splash screens.
* Use at least flags `-DCMAKE_BUILD_TYPE=Release -DOFFICIAL_COLOBOT_BUILD=1`.
* Always delete cache before release build and start from scratch in order to ensure that every CMake variable is set correctly.

## Building AppImage

1. Use the **oldest** still supported Ubuntu LTS. Since it's not likely you have it, you'll probably use a virtual machine and the next steps assume that it is the case. Prepare bidirectional clipboard (for convenience) and a shared folder or other way to copy file from guest to host.

	@MrSimbax: I used Oracle VirtualBox and had some problems to get the shared folders and clipboard to work.
	1. First, do the updates in the step below and reboot.
	1. In Settings of a virtual machine in General -> Advanced tab select Bidirectional clipboard and drag and drop.
	1. In Shared Folders tab create a new shared folder. Don't check Read-only, check Automount.
	1. When running VM, select Devices -> Mount CD with additional guest tools... When asked for download, download. This is very important to use the tools for your VirtualBox version, so don't bother installing them from the repos in Ubuntu like some websites suggest.
	1. `sudo apt-get install build-essential linux-generic-headers`
	1. `sudo /media/$USER/VBox_GAs_<VERSION>/VBoxLinuxAdditions.run`
	1. `sudo adduser $USER vboxsf`
	1. `sudo reboot`
1. Update your installation.
	```
	sudo apt-get update
	sudo apt-get upgrade
	sudo reboot
	```
1. Prepare repository.
	```
	sudo apt-get install git
	git clone https://github.com/colobot/colobot.git --recursive
	cd colobot
	```
1. Apply patches if needed. If you're merging branches based on `dev` branch then you need to `git revert` the post-release commit.
1. Install dependencies. Make sure to also install dependencies for creating the desktop file. CMake should give you a warning if you miss anything.
	```
	sudo apt-get install build-essential cmake libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsndfile1-dev libvorbis-dev libogg-dev libpng-dev libglew-dev libopenal-dev libboost-dev libboost-system-dev libboost-filesystem-dev libboost-regex-dev libphysfs-dev gettext git po4a vorbis-tools librsvg2-bin xmlstarlet python
	```
1. Build Colobot.
	```
	mkdir build
	cd build
	cmake -DCMAKE_INSTALL_PREFIX=./AppDir/usr -DUSE_RELATIVE_PATHS=1 -DCMAKE_BUILD_TYPE=Release -DOFFICIAL_COLOBOT_BUILD=1 -DDESKTOP=1 ..
	make install -j`nproc`
	```
1. To reduce the size of AppImage and not duplicate binaries inside, move the game binary from to appropriate place inside `AppDir`.
	```
	mkdir -p AppDir/usr/bin/ && mv AppDir/usr/games/colobot AppDir/usr/bin/ && rmdir AppDir/usr/games/
	```
1. Generate AppImage.
	```
	wget https://github.com/linuxdeploy/linuxdeploy/releases/download/continuous/linuxdeploy-x86_64.AppImage
	chmod +x linuxdeploy-x86_64.AppImage
	VERSION=MAJOR.MINOR.PATCH-alpha ./linuxdeploy-x86_64.AppImage -e AppDir/usr/bin/colobot --appdir AppDir --output appimage
	```
1. Copy the AppImage to your shared folder so you can access it from host machine.
	```
	cp Colobot-VERSION-x86_64.AppImage <PATH_TO_YOUR_SHARED_FOLDER>/
	```

## Building on Windows

**IMPORTANT.** physfs must be patched with the following commit https://hg.icculus.org/icculus/physfs/rev/ece6769c0676 until a new version is released. See [#1210](https://github.com/colobot/colobot/issues/1210) unless new version (`>3.0.1`) is released. You can either download the whole repository at this revision or download the raw version of diff and patch the `3.0.1` sources. Add `-DPHYSFS_LIBRARY=<PATH_TO_libphysfs.dll.a> -DPHYSFS_INCLUDE_PATH=<PATH_TO_PHYSFS_src>` arguments to CMake.

1. Build with flags
	```
	-DCMAKE_BUILD_TYPE=Release -DOFFICIAL_COLOBOT_BUILD=1 -DPORTABLE=1
	```
	In case of portable builds add `-DPORTABLE_SAVES=1`. Use `1` not `ON` or anything like that or it won't work.
	
	@MrSimbax: I recommend adding `-DCMAKE_INSTALL_PREFIX=./install` so all the files for distribution are in one folder. 
1. Make sure MSYS2 packages are up-to-date
	```
	pacman -Syuu
	```
1. Use `make install -j<NUMBER_OF_CORES>` not only `make`.
1. Repeat the build process with both mingw32 and mingw64 in separate build directories.
1. Copy the required DLLs from MSYS2. Refer to `INSTALL-MSYS2.md` for a one line script that can do that.
	
	@MrSimbax: I had problems with the one liner to not find my patched `libphysfs.dll`. Copy it to the directory manually and then run the one-liner **again** as the `libphysfs.dll` has its own dependencies. Or just copy it manually even before running the one-liner for the first time.
1. Remove `libCBot.dll.a`.
1. Zip the files, test and upload them to https://colobot.info/files/releases

## Building Windows Installer

1. Basically do the same process as described above but without the `-DPORTABLE_SAVES=1` flag.
1. Setup a directory structure like this:
	![directory structure](https://user-images.githubusercontent.com/1517255/53190112-3139fc00-3609-11e9-924c-e125c268cbac.png)
	* `32/` - contains the .exe and .dlls for the 32-bit version of the game
	* `64/` - contains the .exe and .dlls for the 64-bit version of the game
	* `common/data/` contains the Colobot data directory
	* `common/lang/` contains the Colobot lang directory
	* `icon.ico` is the file from https://github.com/colobot/colobot-misc/blob/master/icons/install.ico
	* `installer.nsi` is the installer script from https://pastebin.com/6YVP7vHb, with the version number changed for the current one (TODO: this script should be placed somewhere in the repo, preferrably with a script that does all of this automatically)
1. After that, install NSIS, right-click the `installer.nsi` file and select "Compile NSIS script".
1. Test the installer file and upload it to https://colobot.info/files/releases
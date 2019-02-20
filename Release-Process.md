# Step by step

1. Merge or cherry pick all changes for release to `master` branch. **Note:** update `colobot-data` submodule too.
1. Run Jenkins build on `master` (should be automatic) and ensure that all builds are green.
1. Run release-specific tests on the debug builds and fix any found critical last-minute bugs.
1. Build manually release packages:
    1. for Windows (x86_64 normal with installator and portable)
    1. for Linux (x86_64 AppImage portable)
    1. we don't have OS X owner
1. Test all the builds (here will be link to public Trello board with test cases).
1. Fix unacceptable found bugs and repeat above steps if necessary.
1. Tag the head commit on `master` with next version and replace other places with the version. Create release on GitHub. The following script should do all this work assuming you're in `colobot` repository and have `data` submodule. 
```
python3 tools/release.py
```
1. Upload packages on `colobot.info`.
1. Prepare Polish and English change log based on commit history.
1. Release news on the main website, Facebook, Twitter and Reddit.
1. Party and hope there are no issues.

Package maintainers for Linux distributions should update the packages in various distributions.
Suggestion: we could use [Open Build Service](https://openbuildservice.org/) to support more distributions and to provide updates quicker to the Linux players.

## Building AppImage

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

WIP

## Building Windows Installator
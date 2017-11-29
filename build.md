# Dependencies

## Linux

`build-essential imagemagick love`

## Cygwin

Run the cygwin setup: https://cygwin.com/setup-x86_64.exe

Install:

* imagemagick
* dos2unix
* git

Once done, run cygwin.

1. Clone this repo: `https://github.com/josefnpat/LD39.git`
2. Change into the directory: `cd LD39`
3. Convert the build script into unix: `dos2unix build.sh`
4. Set up love: https://github.com/josefnpat/roguecraft-squadron/wiki/Cygwin-Setup#5-start-cygwin-up-and-install-l%C3%96ve
5. Run the build script: `sh build.sh`. 

![https://i.imgur.com/2zJuQ5Y.png](https://i.imgur.com/2zJuQ5Y.png)

__ the remainder of this is for montage. it only seems to work on linux__

6. Wait for love to stop. A folder will be opened. Move those files to your repo's build card folder (C:\<CYGWIN INSTALL PATH\home\<username>\LD39\build\cards\):
![https://i.imgur.com/aoaWjOD.png](https://i.imgur.com/aoaWjOD.png)

7. montage is broken on windows, not sure why. Just use the cards that were just made, or use `build/montage.sh`'s params.


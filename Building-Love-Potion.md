## Dependencies
* [devkitARM](http://devkitpro.org/)
* [ctrulib](https://github.com/smealum/ctrulib)
* [3DS Portlibs](https://github.com/devkitPro/3ds_portlibs)
    * libpng
    * libogg
    * libvorbis
    * zlib
* [citro3d](https://github.com/fincs/citro3d)

## Windows

## macOS

## Linux
Before you can install the dependencies, you must define paths for devkitarm, the portlibs, and ctrulib. Place the following inside of `~/.bashrc`:

```bash
#3DS HOMEBREW
export DEVKITPRO=$HOME/devkitpro
export DEVKITARM=$DEVKITPRO/devkitARM
export AEMSTRO=$DEVKITPRO/aemstro
export PATH=$PATH:$DEVKITARM/bin
export PORTLIBS=$DEVKITPRO/portlibs/armv6k
```

Once this has been done, you can save [this code](https://raw.githubusercontent.com/devkitPro/installer/master/perl/devkitARMupdate.pl) in a file named `devkitARMupdate.pl` in `/home/{username}/` or `~`. Open the terminal and navigate to where it was saved. Run `perl devkitARMupdate.pl` and it will install everything except the portlibs for you.

<img src="http://i.imgur.com/ytgSGEn.png" style="center"/>

`Current Path: ~`

To be sure that ctrulib is at its latest, either [clone or download](https://help.github.com/articles/cloning-a-repository/) it. In the terminal, run `cd ctrulib/libctru` and then `make install`. Ctrulib will install to its defined path.

`Current Path: ~/ctrulib/libctru`

Citro3D, however, must be on the `next` branch. On the Citro3D github repository, download the official repository [here](https://github.com/fincs/citro3d/archive/next.zip). Unzip the archive and in terminal, run `cd ../../citro3d-next/` and then `make install`.

`Current Path: ~/citro3d-next/`

Lastly, clone or download the repository containing the 3DS portlibs. In order for some of the portlibs to install, you must install zlib first. Run the following in terminal: `cd ../3ds-portlibs-master/` and then `make zlib && make install-zlib`. Let this finish and for the rest, run them as `make {library} && make install`.

Once everything has been installed, you can navigate to where Love Potion has been downloaded on your computer. Just run `make` in its root folder, and if the game data changes, run `make clean` and rerun `make`.

### Dropbox users
If you are building a CIA version for Custom Firmware, I have built a script that handles generating QR Codes for FBI through Dropbox. Download the `dropbox.py` script from [here](https://www.dropbox.com/download?dl=packages/dropbox.py)<sup>1</sup> and place it inside of `~/Dropbox/`. Now download my fancy python script [here](https://www.dropbox.com/s/sjs11453lnzbrb1/driveqr.py?dl=1). Copy this script to `/usr/local/bin` for easier use. Now you can just run `driveqr.py {filename}` and as long as the file exists in the Dropbox folder, it can grab the share link and generate a QR for FBI. It will automatically copy the URL to the QR so you may paste it in a preferred browser to view and scan.

<sup>1</sup>[Dropbox CLI](https://www.dropbox.com/help/desktop-web/linux-commands)
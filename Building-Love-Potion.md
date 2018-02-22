## Dependencies
* [devkitARM](http://devkitpro.org/)
* [ctrulib](https://github.com/smealum/ctrulib)
* [3DS Portlibs](https://github.com/devkitPro/3ds_portlibs)
    * libogg
    * zlib
* [citro3d](https://github.com/fincs/citro3d)

## Windows
First off, you'll want to download the [devkitPro Updater/Installer](https://sourceforge.net/projects/devkitpro/). If it asks to download an update, be sure to download it! When asked, select the "Download and install" option. You can choose to remove or keep the extra downloaded files, but it is reccomended that they are removed for more storage.

![Select Minimal System and devkitARM](https://i.imgur.com/9osiiqb.png)

Select Minimal System and devkitARM to be installed.

![Install to c:\devkitPro](https://i.imgur.com/vrAEPRG.png)

It is reccomended that you install to the default location at C:\devkitPro for easy access. Remember where you installed it to! Allow it to add itself to the Start Menu for easy access and continue with the installation process. Once the process is done, consider donating to devkitPro and close the installer.

![Be sure that environment variables are correct](https://i.imgur.com/BSSKCpI.png)

Add a DEVKITPRO, DEVKITARM, CC, CXX, environment variable and add the C:\devkitPro\devkitARM\bin folder to your PATH environment variable. The new variables must be formatted with forward slashes and the volume letter (in this case, C) as /c/. **Be sure to set the correct paths to the directories if you did not install them to the default location.** Afterward, either open Windows Explorer and shut it down with Task Manager or restart your computer to ensure that the environment variables are loaded.

![Open MSYS](https://i.imgur.com/iH3o4WP.png)

Open MSYS either through the Start Menu or in devkitPro\msys\msys.bat. This is a terminal, and you will use it to build LovePotion. Type in `$DEVKITPRO`, `$DEVKITARM`, `$CC`, `$CXX`, and `$PATH` and be sure that what you entered is correct.

Download the [3ds-portlibs](https://github.com/devkitPro/3ds_portlibs), open MSYS and go into the directory (with `cd`) where you extracted them. Then run:
```
make zlib && make install-zlib
make libogg && make install
```

You can now build LovePotion! Just use `make` in the directory with LovePotion and you should have your very own LovePotion built!

## macOS

## Linux
Before you can install the dependencies, you must define paths for devkitarm, the portlibs, and ctrulib. Place the following inside of `~/.bashrc`:

```bash
#3DS HOMEBREW
export DEVKITPRO=$HOME/devkitpro
export DEVKITARM=$DEVKITPRO/devkitARM

```

Once this has been done, you can save [this code](https://raw.githubusercontent.com/devkitPro/installer/master/perl/devkitARMupdate.pl) in a file named `devkitARMupdate.pl` in `/home/{username}/` or `~`. Open the terminal and navigate to where it was saved. Run `perl devkitARMupdate.pl` and it will install everything except the portlibs for you.

<img src="http://i.imgur.com/ytgSGEn.png" style="center"/>

`Current Path: ~`

To be sure that ctrulib is at its latest, either [clone or download](https://help.github.com/articles/cloning-a-repository/) it. In the terminal, run `cd ctrulib/libctru` and then `make install`. Ctrulib will install to its defined path.

`Current Path: ~/ctrulib/libctru`

Citro3D, however, must be on the `next` branch. On the Citro3D github repository, download the official repository [here](https://github.com/fincs/citro3d/releases/latest). Unzip the archive and in terminal, run `cd ../../citro3d-next/` and then `make install`.

`Current Path: ~/citro3d-next/`

Lastly, clone or download the repository containing the 3DS portlibs. In order for some of the portlibs to install, you must install zlib first. Run the following in terminal: `cd ../3ds-portlibs-master/` and then `make zlib && make install-zlib`. Let this finish and for the rest, run them as `make {library} && make install`.

Once everything has been installed, you can navigate to where Love Potion has been downloaded on your computer. Just run `make` in its root folder, and if the game data changes, run `make clean` and rerun `make`.

### Dropbox users
If you are building a CIA version for Custom Firmware, I have built a script that handles generating QR Codes for FBI through Dropbox. Download the `dropbox.py` script from [here](https://www.dropbox.com/download?dl=packages/dropbox.py)<sup>1</sup> and place it inside of `~/Dropbox/`. Now download my fancy python script [here](https://www.dropbox.com/s/sjs11453lnzbrb1/driveqr.py?dl=1). Copy this script to `/usr/local/bin` for easier use. Now you can just run `driveqr.py {filename}` and as long as the file exists in the Dropbox folder, it can grab the share link and generate a QR for FBI. It will automatically copy the URL to the QR so you may paste it in a preferred browser to view and scan.

<sup>1</sup>[Dropbox CLI](https://www.dropbox.com/help/desktop-web/linux-commands)
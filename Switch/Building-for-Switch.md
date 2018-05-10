## Dependencies
* [devkitAArch64](http://devkitpro.org/)
* [libnx](https://github.com/switchbrew/libnx)

### [Portlibs](https://devkitpro.org/viewtopic.php?f=13&t=8702)<sup>1</sup>
* sdl2
* sdl2_mixer
* sdl2_ttf
* sdl2_image
* sdl2_gfx
* freetype2

<sup>1</sup>devkitpro pacman will auto install any dependencies these portlibs require, e.g. libpng or libivorbisdec

## Windows
First off, you'll want to download the [devkitPro Updater/Installer](https://sourceforge.net/projects/devkitpro/). If it asks to download an update, be sure to download it! When asked, select the "Download and install" option. You can choose to remove or keep the extra downloaded files, but it is reccomended that they are removed for more storage.

![Select Minimal System and devkitA64](https://i.imgur.com/WelESpD.png)

Select Minimal System and devkitA64 to be installed.

![Install to c:\devkitPro](https://i.imgur.com/vrAEPRG.png)

It is reccomended that you install to the default location at C:\devkitPro for easy access. Remember where you installed it to! Allow it to add itself to the Start Menu for easy access and continue with the installation process. Once the process is done, consider donating to devkitPro and close the installer.

![Be sure that environment variables are correct](https://i.imgur.com/447H1GO.png)

Add a DEVKITPRO environment variable and add the C:\devkitPro\devkitA64\bin folder to your PATH environment variable. The DEVKITPRO variable must be formatted with forward slashes and the volume letter (in this case, C) as /c/. **Be sure to set the correct paths to the directories if you did not install them to the default location.** Afterward, either open Windows Explorer and shut it down with Task Manager or restart your computer to ensure that the environment variables are loaded.

![Open MSYS](https://i.imgur.com/fdp0HBT.png)

Open MSYS either through the Start Menu or in devkitPro\msys\msys.bat. This is a terminal, and you will use it to build LovePotion. Type in `$DEVKITPRO` and `$PATH` and be sure that what you entered is correct. Change directories to the location where you downloaded LovePotion (i.e. `cd /c/path/to/LovePotion`) and in the directory with the Makefile run `make` to build the binaries. Congrats, you built LovePotion!

## macOS

## Linux

Follow [this](http://switchbrew.org/index.php?title=Setting_up_Development_Environment#Unix-like_platforms) to set up a development environment.

Clone the `switch` branch of the LovePotion git repo.

```
git clone -b switch https://github.com/TurtleP/LovePotion.git
```

Move into the `LovePotion` directory.

```
cd LovePotion
```

Compile the code.

```
make
```
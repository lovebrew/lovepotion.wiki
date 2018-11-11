## devkitpro-pacman
- You'll need devkitpro-pacman installed
    - Follow [these](http://switchbrew.org/index.php?title=Setting_up_Development_Environment) instructions from the official switchbrew wiki to do this

### Packages
- Run `sudo (dkp-)pacman -Syyu` to sync and update the package listing<sup>1</sup>
- Install the following via `sudo (dkp-)pacman -S <name>`:
    - devkit-env<sup>2</sup>
    - general-tools
    - 3dstools
    - switch-tools

<sup>1</sup>On Windows, the command is simply `pacman`, and sudo is not required

<sup>2</sup>Only on Linux

## Packaging your Game or Examples<sup>1</sup>

1. Download the latest Switch or 3DS release as a *.elf (if applicable) [here](https://github.com/TurtleP/LovePotion/releases).
2. Place it at the top level of a directory where you will put your personal Love Potion projects.
3. Set the `LOVEPOTION_3DS` and/or `LOVEPOTION_SWITCH` environment variable as an absolute path to the *.elf file(s) (which includes the file at the end of the path) from the last step. This is case-sensitive!
4. Copy the template of choice from the [examples branch](https://github.com/TurtleP/LovePotion/tree/examples) and place it with your Love Potion project (or a separate directory, the `ROMFS` variable can be pointed to it)
5. Run `make`
    - The 3DS makefile can compile cia files via `make cia`, but please read the Makefile for missing components as I will not provide the binaries. 

Once the \*.nro/\*.3dsx is built, you may use ftpd or nxlink/3dslink to transfer it to your device.

All of the examples currently are using the Switch template, but can be easily swapped for the 3DS one.

<sup>1</sup>Windows users: you will need to restart your computer for the change to take effect. macOS and Linux users can run `source ~/.bashrc` for example to update their variables.
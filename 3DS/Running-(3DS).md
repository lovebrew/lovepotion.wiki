### Homebrew Launcher
Games are loaded either from a `game` folder placed in the same directory as a built 3dsx, or
loaded directly from RomFS if Löve Potion is built with a `game` folder in its directory.

To verify, make sure that your SD card is as follows:

```
.
├── boot.3dsx
├── Nintendo 3DS
└── 3ds
    ├── *any other apps*
    └── lovepotion
        ├── game
        │   ├── conf.lua
        │   └── main.lua
        └── lovepotion.3dsx
```

See [here](https://love2d.org/wiki/love) for info about `main.lua` and [here](https://love2d.org/wiki/Config_Files) for `conf.lua`. Currently only the `console`, `version`, and `identity` flags are supported.

There are a ton of ways to run Löve Potion on hardware.
[Start here!](http://smealum.github.io/3ds/)

**Löve Potion** is developed using [Citra](http://citra-emu.org/) and real hardware via homebrew.

### Citra
To run your game in Citra, place your game folder in these locations:

| Platform | Path                            |
|----------|---------------------------------|
| Linux    | `~/.local/share/citra-emu/sdmc` |
| Windows  | `[CITRA-FOLDER]/users/sdmc`     |

### CTR Importable Archive (CIA) File
Please before you build you do the following:

1. Edit the `Makefile`
    - APP_TITLE
    - APP_AUTHOR
    - APP_PRODUCT_CODE
    - **APP_UNIQUE_ID**
        - If not changed *and* unique, you risk overwriting Löve Potion itself or other applications.
    - APP_DESCRIPTION
2. Change contents of `meta`
    - icon.png
    - banner.png
    - jingle.wav

When you build Löve Potion, make sure you have a `game` directory in the root folder. It will be automatically packaged into the application once built as a `*.cia` file. Once created, simply use [FBI](https://github.com/steveice10/FBI) to install it.
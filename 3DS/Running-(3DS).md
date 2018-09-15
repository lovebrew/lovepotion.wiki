### Homebrew Launcher
See [here](https://github.com/TurtleP/LovePotion/wiki/Packaging-Your-Game) for building you game

There are a ton of ways to run Löve Potion on hardware.
[Start here!](http://smealum.github.io/3ds/)

**Löve Potion** is developed using [Citra](http://citra-emu.org/) and real hardware via homebrew.

### Citra
To run your game in Citra, place your game folder in these locations:

| Platform | Path                            |
|----------|---------------------------------|
| Linux    | `~/.local/share/citra-emu/sdmc` |
| Windows  | `%appdata%\Citra\sdmc`     |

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
### Homebrew Launcher
Games are loaded either from a `game` folder placed in the same directory or as part of a built nro.

To verify, make sure that your SD card is as follows:

```
.
├── hbmenu.nro
├── Nintendo
└── Switch
    ├── *any other apps*
    └── lovepotion
        ├── game
        │   ├── conf.lua
        │   └── main.lua
        └── lovepotion.nro
```

See [here](https://love2d.org/wiki/love) for info about `main.lua` and [here](https://love2d.org/wiki/Config_Files) for `conf.lua`. Currently only the `console`, `version`, and `identity` flags are supported.

There is only one (reliable) way to run Löve Potion (at least on hardware) at the moment.
[Start here!](https://switchbrew.github.io/nx-hbl/)

### Ryujinx
To run your game in Ryujinx, place your game folder in these locations:

| Platform | Path                            |
|----------|---------------------------------|
| Linux    | `~/.config/RyuFS/sdmc` |
| Windows  | `%appdata%\RyuFS\sdmc`     |

**Löve Potion** is developed using [RyujiNX](https://zoltx23.github.io/ryujinx-emu/), [Yuzu](http://yuzu-emu.org/) and real hardware via homebrew.
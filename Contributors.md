### Hall of Fame
* [VideahGams](https://github.com/videah)
    * Original contributions
    * Inspiration for 3DS Homebrew
* [Mik Embley](https://github.com/mikembley)
    * Creating the Switch no game assets
* [rweichler](https://github.com/rweichler)
    * LuaJIT for 3DS

### Contributors
* [notquiteapex](https://github.com/aqex71)

### Debuggers
* [MarcusD](https://github.com/MarcuzD)
* [916253](https://github.com/916253)
* [7 v 1](https://github.com/afriendlytrashcan)
* [Val](https://github.com/valliantstorme)
* [Seddi](https://github.com/Seddigirl)

### Contributing

Anyone can contribute to LövePotion, but there are a few guidelines.

<p align="center">
    <img src="https://imgs.xkcd.com/comics/standards.png"/>
</p>

### Pull Requests

* Tabs (length of four (4)) for indentation, no spaces please.
* Keep [Allman braces](https://pbs.twimg.com/media/CXlB_kpVAAA0pDM.png) for consistency.
* If a statement is a single line, omit braces:
```cpp
if (something)
  printf("Woah!\n");
else
  printf("Feels bad\n");
```
* Class objects **require** a wrapper. This is due to how the Lua C API works.
    * For an example, please look at the `filesystem` module, specifically file.(cpp/h) and wrap_file.(cpp/h) 
* Modules are simply namespaces with C functions
* All C++ object methods should be CamelCase, while wrappers e.g. wrap_file.(cpp/h) use camelCase.
* C++ objects must be in Titlecase

* If you add an external library, please add the respective license to the license folder.
* Test *all* changes! If it improves performance, make sure it actually improves performance!

### Issues

* Please only create issues for Love Potion as a whole.
    * If you need help or want to chat you may contact me on Discord or Twitter.
* Confirm the bug you are posting does indeed exist and you're not doing anything wrong.
* Please state what version of Love Potion you are using (semi-stable or unstable/git)
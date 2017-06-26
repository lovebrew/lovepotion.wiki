### Hall of Fame
* [VideahGams](https://github.com/videah)
    * Original contributions
    * Inspiration for 3DS Homebrew
* Mik Embley
    * Contributing to the original version
* [rweichler](https://github.com/rweichler)
    * LuaJIT for 3DS

### Debuggers
* [MarcusD](https://github.com/MarcuzD)
* [916253](https://github.com/916253)

### Contributing

Anyone can contribute to LövePotion, but there are a few guidelines.

<p align="center">
    <img src="https://imgs.xkcd.com/comics/standards.png"/>
</p>

### Pull Requests

* Tabs for indentation, no spaces please.
* Keep Allman braces for consistency.
* Class objects **require** a wrapper. This ensures they work as intended.
    * For an example, please look at the `filesystem` module, specifically file.(cpp/h) and wrap_file.(cpp/h) 
* Module objects do not require a wrapper. They should be **singletons** if access is needed.
* All C++ object methods should be CamelCase, while wrappers e.g. wrap_file.(cpp/h) use camelCase.
* C++ objects must use the `love` namepace, much like the official version of LOVE.

* If you add an external library, please add the respective license to the license folder.
* Test *all* changes! If it improves performance, make sure it actually improves performance!

### Issues

* Please only create issues for Love Potion as a whole.
    * If you need help or want to chat you may contact Videah or myself on Discord or Twitter.
* Confirm the bug you are posting does indeed exist and you're not doing anything wrong.
* Please state what version of Love Potion you are using (semi-stable or unstable/git)
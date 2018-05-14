_love.keyboard.setTextInput(enable)_ - Displays the Software Keyboard to enter text. 
>The callback `love.textinput(text)` is then called on entering text with `OK` and the text is passed as the argument

_love.system.getLanguage()_ - Returns the system's language

_love.system.getRegion()_ - Returns the system's region

_love.system.getWifiStrength()_ - Returns the WiFi signal strength

_love.system.getWifiStatus()_ - Returns `true` if there is an internet connection, `false` otherwise

_love.system.getUsername()_ - Returns the system's username

## 3DS
_love.graphics.newFont(path)_ Loads a png atlas with .json configuration instead of the .ttf normally supplied.
>Use [this](https://github.com/andryblack/fontbuilder) to build the font

- Usage: `myFont = love.graphics.newFont("myFont.ttf")`

_love.graphics.newImage(path)_ requires loading a .t3x file, extension modification is not required.

- Usage: `myImage = love.graphics.newImage("myImage.png")`

This was done to ensure compatibility. To convert these to t3x, use devkitpro-pacman to install the tex3ds tool and [this](https://github.com/TurtleP/Convert3x) to recursively convert them when loading it to your 3DS application. Please note, tex3ds only converts *.png files.

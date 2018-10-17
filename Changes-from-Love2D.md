_love.keyboard.setTextInput(enable)_ - Displays the Software Keyboard to enter text. 
>The callback `love.textinput(text)` is then called on entering text with `OK` and the text is passed as the argument

_love.system.getLanguage()_ - Returns the system's language

_love.system.getRegion()_ - Returns the system's region

_love.system.getWifiStrength()_ - Returns the WiFi signal strength

_love.system.getWifiStatus()_ - Returns `true` if there is an internet connection, `false` otherwise

_love.system.getUsername()_ - Returns the system's username

## [Gamepad Buttons](https://love2d.org/wiki/GamepadButton)
- Directional Pad (D-Pad) buttons
  - left joycon buttons 
  - 3DS D-Pad.
- Start (`start`)
  - Same button on the 3DS
  - Renamed to `plus`, referring to the button on the right joycon
- Select (`select`)
  - Same button on the 3DS
  - Renamed to `minus`, referring to the button on the left joycon
- Bumpers
  - `l` and `r` for both devices
  - `zl` and `zr` are also available
    - On 3DS, this is n3DS exclusive unless someone has a circle pad pro accessory

## 3DS
_love.graphics.newFont(path)_ - Loads a png with .json configuration instead of the .ttf normally supplied.
>Use [this](http://www.angelcode.com/products/bmfont/) to build the font and [bmfnt2json](https://www.npmjs.com/package/bmfont2json) to get the json file.

- Usage: `myFont = love.graphics.newFont("myFont.ttf")`

_love.graphics.setScreen(screen)_ - Sets the current screen (as a string) to render to: top or bottom.
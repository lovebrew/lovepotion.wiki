_love.keyboard.setTextInput(enable)_ - Displays the Software Keyboard to enter text. 
>The callback `love.textinput(text)` is then called on entering text with `OK` and the text is passed as the argument

_love.system.getLanguage()_ - Returns the system's language

_love.system.getRegion()_ - Returns the system's region

_love.system.getWifiStrength()_ - Returns the WiFi signal strength

_love.system.getWifiStatus()_ - Returns `true` if there is an internet connection, `false` otherwise

_love.system.getUsername()_ - Returns the system's username

_love.graphics.newFont(path)_ Loads a png atlas with .json configuration instead of the .ttf normally supplied.
>Use [this](https://github.com/andryblack/fontbuilder) to build the font

### 3DS
_love.system.getModel()_ - Returns the model of 3DS

#### Missing stuff
- Canvases
- love.image
- love.math
- love.touch
- love.event.*
  - love.event.quit only
- Shaders
- Decoding Wave audio files
  - Plays ogg vorbis only
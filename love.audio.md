## Types

_Source_ - An object that plays audio

### Methods

_Source:play()_ - Play the source

## Module Functions

_love.audio.stop()_ - Stops all audio

_love.audio.play(Source)_ - Plays the specified source

_love.audio.newSouce(path, type)_ - Loads and returns a new `Source` object. Type can be "static" or "stream". Default is "static"

#### Example: load and play audio
```lua
function love.load()
    mySound = love.audio.newSource("mySound.ogg")
    mySound:play()
end
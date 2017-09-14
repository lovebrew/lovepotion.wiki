## Types

_Source_ - An object that plays audio

### Methods

_Source:play()_ - Play the `Source`

_Source:setLooping(enable)_ - Set whether the `Source` should loop once done

_Source:stop()_ - Stop playing the `Source`

_Source:isPlaying()_ - Returns `true` if it's playing, `false` otherwise

_Source:setVolume(volume)_ - Sets the volume of the `Source`. 0 for muted and 1 for full volume.

## Module Functions

_love.audio.stop()_ - Stops all audio

_love.audio.play(Source)_ - Plays the specified source

_love.audio.newSouce(path, type)_ - Loads and returns a new `Source` object. Type can be "static" or "stream". Default is "static"

_love.audio.setVolume(volume)_ - Sets the master volume between 0 (no audio) and 1 (max audio)

#### Example: load and play audio
```lua
function love.load()
    mySound = love.audio.newSource("mySound.ogg")
    mySound:play()
end
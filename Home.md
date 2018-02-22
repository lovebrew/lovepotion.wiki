## Welcome to the LovePotion wiki!
As you probably know by now, LÖVE is a framework for making 2D games in the Lua programming language. It can be used in anything from friendly open-source hobby projects, to evil, closed-source commercial ones. This wiki will refer to what is implemented specifically on Love Potion which will follow the official API. Please note that not _all_ functions of LOVE will be able to be implemented, such as shaders.

## Hello World
This is the full source for 'hello world' in Love Potion. Running this code will produce white text on a black background.

### 3DS
```lua
function love.draw()
    love.graphics.setScreen('top')
    love.graphics.print('Hello World!', 100, 100)
end
```

### Switch
```lua
function love.load()
    print('Hello World!')
end
```
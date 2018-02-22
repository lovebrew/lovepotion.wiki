## Welcome to the LovePotion wiki!
As you probably know by now, LÖVE is a framework for making 2D games in the Lua programming language. It can be used in anything from friendly open-source hobby projects, to evil, closed-source commercial ones. This wiki will refer to what is implemented specifically on Love Potion which will follow the official API. Please note that not _all_ functions of LOVE will be able to be implemented, such as shaders<sup>1</sup>.

## Hello World
This is the full source for 'hello world' in Love Potion.

### 3DS

Running this code will produce white text on a black background.

```lua
function love.draw()
    love.graphics.setScreen('top')
    love.graphics.print('Hello World!', 100, 100)
end
```

### Switch

Currently, there is no graphics module for Switch yet.
Instead, this prints "Hello World!" on start up.
```lua
function love.load()
    print('Hello World!')
end
```

<sup>1</sup>3DS version only
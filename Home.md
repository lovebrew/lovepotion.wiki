## Welcome to the Löve Potion wiki!
As you probably know by now, LÖVE is a framework for making 2D games in the Lua programming language. It can be used in anything from friendly open-source projects, to evil, closed-source proprietary ones. This wiki will refer to what is implemented specifically on Love Potion which will follow the official API. Please note that not _all_ functions of LÖVE will be able to be implemented, such as shaders<sup>1</sup>.

## Hello World
This is the full source for 'hello world' in Löve Potion.

```lua
function love.draw()
    love.graphics.print('Hello World!', 400, 300)
end
```

<sup>1</sup>3DS version only
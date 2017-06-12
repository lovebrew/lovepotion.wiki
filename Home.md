## Welcome to the LovePotion wiki!
As you probably know by now, LÖVE is a framework for making 2D games in the Lua programming language. It can be used in anything from friendly open-source hobby projects, to evil, closed-source commercial ones. This wiki serves as a bridge between the official<sup>1</sup> and unofficial 3DS version found here.

## Hello World
This is the full source for 'hello world' in Love Potion. Running this code will white text on a black background.

```lua
function love.draw()
    love.graphics.setScreen('top')
    love.graphics.print('Hello World!', 100, 100)
end
```

<sup>1</sup>PC (Windows, Mac, Linux), Android, and iOS
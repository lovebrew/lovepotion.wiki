## Hello World
This is the full source for 'hello world' in Love Potion. Running this code will display white text on a black background.

```lua
function love.draw()
    love.graphics.setScreen('top')
    love.graphics.print('Hello World!', 100, 100)
end
```
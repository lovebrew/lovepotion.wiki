| Function | Description                     | Parameter(s) |
|----------|---------------------------------|------------|
| love.load()  | This function is called exactly once at the beginning of the game. |
| love.update(dt)  | Callback function used to update the state of the game every frame.| Delta time (dt) |
| love.draw()    | Callback function used to draw the screen every frame.|
| love.keypressed(key) | Callback function triggered when a key is pressed. | [Key](https://github.com/TurtleP/LovePotion/wiki/Key-Constants) Pressed |
| love.keyrele### ased(key) | Callback function triggered when a key is released. | [Key](https://github.com/TurtleP/LovePotion/wiki/Key-Constants) Released |
| love.mousepressed(x, y, button) | Callback function triggered when the screen is touched. | X, Y coordinates |
| love.mousereleased(x, y, button) | Callback function triggered when the screen is untouched. | X, Y coordinates |
| love.textinput(text) | Callback function triggered on closing the Software Keyboard | Text from the Keyboard |

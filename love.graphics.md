## Types

_Image_ - An object representing an image file

### Methods

_Image:getWidth()_ - Returns the image's width

_Image:getHeight()_ - Returns the image's height

## Module Functions

_love.graphics.newImage(path)_ - Creates and returns a new `Image` object from the specified path

_love.graphics.getWidth()_ - Returns the current screen's width

_love.graphics.getHeight()_ - Returns the screen height

_love.graphics.setScreen(screen)_ - Sets the current screen to either "top" or "bottom"

_love.graphics.set3D(enable)_ - Sets whether to enable Super Stable™ 3D

_love.graphics.setDepth(depth)_ - Sets the depth of Super Stable™ 3D

_love.graphics.setColor(red, green, blue, alpha)_ - Sets the color used for drawing (alpha is optional)

_love.graphics.setBackgroundColor( red, green, blue )_ - Sets the background color

_love.graphics.line(x, y, endX, endY)_ - Draws a line

_love.graphics.rectangle(mode, x, y, width, height)_ - Draws a rectangle either in 'fill' or 'line' mode at a specified x, y, width, and height

_love.graphics.circle(mode, x, y, radius, segments)_ - Draws a circle either in 'fill' or 'line' mode with a specified x, y, radius, and optional number of segments

_love.graphics.points(points)_ - Draws points from either a table of x, y coordinates or a table containing a table of x, y coordinates, `{x, y, ..}` and `{ {x, y}, {...} }` respectively

_love.graphics.draw(Image, x, y)_ - Draws an `Image` at x, y 
## Types

_File_ - An object representing an empty file

### Methods

_File:open(mode)_ - Open the file for operating in "r" (read) or "w" (write) mode

_File:read()_ - Read the file's contents and returns the data

_File:write(data)_ - Write _data_ to the file

_File:flush()_ - Flushes any buffered written data in the file to disk

_File:close()_ - Close the file

_File:getSize()_ - Get the file's size in Bytes

_File:isOpen()_ - Returns if the file is currently open

_File:getMode()_- Returns the `mode` the file was opened with

## Module Functions

_love.filesystem.newFile(path)_ - Creates and returns an new `File` object

_love.filesystem.setIdentity(identity)_ - Sets the game identity

_love.filesystem.getIdentity()_ - Returns the game identity

_love.filesystem.getSaveDirectory()_ - Returns the save directory. This is set to `sdmc:/3ds/data/LovePotion/{identity}/`

_love.filesystem.getSize(path)_ - Returns the size of the file from the given path in Bytes

_love.filesystem.isFile(path)_ - Returns `true` if the path points to a file, `false` otherwise

_love.filesystem.isDirectory(path)_ - Returns `true` if the path points to a directory, `false` otherwise

_love.filesystem.getDirectoryItems(path)_ - Returns an array of the directory contents listed at _path_

_love.filesystem.read(path)_ - Reads the file specified at _path_ and returns the data

_love.filesystem.write(path, data)_ - Creates a new file at _path_ and writes _data_ to it

_love.filesystem.load(path)_ - Loads, but does not run the Lua file pointed at _path_

#### Examples

```lua
function love.load()
    myFile = love.filesystem.newFile("test.txt")
    myFile:open("w")
    myFile:write("What is love?")
    myFile:flush()
    myFile:close()

    myFile:open("r")
    print(myFile:read()) --would print "What is love?"
    myFile:close()
end
```

```lua
function love.load()
    love.filesystem.write("test.txt", "this is a test :D")
    print(love.filesystem.read("test.txt")) --would print "this is a test :D"
end
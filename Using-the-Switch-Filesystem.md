# Using the filesystem
Files present in your game directory will be written to the RomFS and embedded in your .NRO file. To access these files, and other files on the system you can use the [Love2D filesystem module](https://love2d.org/wiki/love.filesystem). 

# Volumes
By default, filesystem calls will be relative to root of the Switch's SD card. If you would like to access files stored in the RomFS, you may use "romfs:/" to specify the volume like so:

`love.filesystem.getDirectoryItems("romfs:/MySprites")`

# Use of trailing slashes in LovePotion
One important distinction between Love and LovePotion is that LovePotion does allow the use of trailing slashes after a directory name. For example:

```
love.filesystem.getDirectoryItems("romfs:/MySprites/") -- Will be nil even if /MySprites/ exists
love.filesystem.getDirectoryItems("romfs:/MySprites") -- Will be valid if /MySprites/ exists
```
This is not the intended behavior of the program, this bug will be fixed soon (hopefully)
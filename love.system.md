## Module Functions

_love.system.getLanguage()_ - Returns the 3DS system's language

_love.system.getPowerInfo()_ - Returns battery percentage and charge state ("battery" or "charging")

_love.system.getProcessorCount()_ - Returns the amount of processor cores for the 3DS system

_love.system.getModel()_ - Returns the model of the 3DS

_love.system.getWifiStrength()_ - Returns the strength of Wifi (0-3)

_love.system.getWifiStatus()_ - Returns `true` if there is an internet connection, `false` otherwise

_love.system.getOS()_ - Returns the Operating System name, "Horizon"

_love.system.getRegion()_ - Returns the 3DS system's region, e.g. "USA", "Korea", or "Europe"

## Debug Functions

_love.system.getLinearMemory()_ - Returns remaining linear memory. Useful to keep track of image/audio memory usage
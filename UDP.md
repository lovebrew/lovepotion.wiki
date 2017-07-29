## Types

*UDP* - An object for a UDP socket

## Methods

*socket.udp()* - Creates a new User Datagram Protocol socket.

**Server**

*socket:setsockname(ip, port)* - Sets the server to bind to. If IP is `*`, it binds to `INADDR_ANY` which takes any address from clients

*socket:receivefrom()* - Receives data, much like `receive`, but returns IP and Port values from the sender

*socket:sendto(datagram, ip, port)* - Sends a string over the socket to a specified client

**Client**

*socket:setpeername(ip, port)* - Sets the client to connect to. If IP is `localhost`, it binds to `127.0.0.1` which is the local address

*socket:send(datagram)* - Sends a string over the socket to the connected peer (server)

**Both**

*socket:receive()* - Receives data sent through the socket

*socket:setoption(option, enable)* - `Option` can either be `broadcast` or `dontroute`. Enabling `broadcast` lets unconnected sockets see data without a proper peer or server. Enabling the ability for `dontroute` makes the socket bypass standard routing facilities

*socket:settimeout(enable)* - Just enables or disables the blocking flag if zero or non-zero, respectively 
 
*socket:close()* - Close the socket

## Example

In this example, we'll set up a client and server on the 3DS. From there, every second we ping the server with 'ayylmao' which it receives, echoing the data, ip, and port it came from. If the console is enabled, you can see the print statements, or you can set up a way to draw the data on the screen with `love.graphics.print`

```lua
--main.lua
require 'server'
require 'client'

function love.load()
    myServer = newServer()
end

function love.update(dt)
    clientObject:update(dt)
    myServer:update(dt)
end

function love.draw()

end

function love.keypressed(key)
    if key == "start" then
	clientObject:close()
	myServer:close()

	love.quit()
    end
end
```
```lua
--client.lua
local socket = require 'socket'
local client = socket.udp()
client:settimeout(0)

local timer = 1

clientObject = {}
local status = client:setpeername("localhost", 25545)

print("Client Status: " .. status)

function clientObject:update(dt)
    timer = timer - dt
    if timer < 0 then
	sent = client:send("ayylmao")

	if sent then
	    print("Sent " .. sent .. "B")
	end
        timer = 1
    end
end

function clientObject:close()
    client:close()
end
```
```lua
--server.lua
local socket = require 'socket'
local server = socket.udp()
server:settimeout(0)

function newServer()
    local serverObject = {}
    local status = server:setsockname("*", 25545)

    print("Server Status: " .. status)

    function serverObject:update(dt)
        data, ip, port = server:receivefrom()
        if data and data ~= "" then
	    print("Recv: { " .. data .. ", " .. ip .. ", " .. port .. " }")
	end
    end

    function serverObject:close()
	server:close()
    end

    return serverObject
end
```
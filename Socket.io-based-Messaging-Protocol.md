## Modules using Socket.io
1. Webserver
1. Routing Processor (RP)
1. vis.js based webpage

## Messaging Protocol
The Routing Processor (RP) and the vis.js webpage will connect to the webserver socket and join as rooms/channels (See Reference below for information on rooms). The RP will join the room as 'rpsock'...

On network creation the Routing Processor will send a JSON message {'load_network', ...

For each user initiated action in the web browser, the client would send a JSON message of the format {'command': command_string, 'data': data_value} where the command_string and data_value depends on the user action.

For details regarding the supported user actions and the command/data spec, please take a look at the Software Architecture Specification (SAS) here:
https://github.com/bunneydude/DOGE/blob/master/docs/DOGE%20SAS.docx

## Reference:
* Pyhon socket.io library: https://pypi.python.org/pypi/socketIO-client
* Socket.io rooms and namespaces: http://socket.io/docs/rooms-and-namespaces/
 
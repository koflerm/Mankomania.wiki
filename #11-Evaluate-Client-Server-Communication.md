# Java or Node.js
The program language for the server will be selected.
The client programming language is Java.

# Connection Evaluation
1. The client connects to the server via a socket connection.
2. The client can send a "search for players" request to the server.
3. The server response back available players.
4. If all clients are ready, the server creates a game session for the players.

*The game starts*

# Possible Implementation
![image](https://user-images.githubusercontent.com/62890716/162609673-959aac5c-84ee-4c31-9343-30715077290b.png)

Source: https://socket.io/docs/v3/rooms



# Connection-Methods:

Client joins a lobby:
> Client emits to server: "join-room" (event)

> Server emits to all clients: args[0] lobbyID; args[1] String-Array with the IDs of the clients in the lobby.

Client is ready:
> Client emits to server: "readyForGame" (Event)

> Server emits to all clients, when all the clients are ready: "startGame" (event)

Client leaves game:
> Client calls "disconnect", "off" and "close" (Socket.IO-Methods).

# // This wiki is deprecated

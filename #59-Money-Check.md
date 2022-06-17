# Current Player
If one player has money <= 0\
`socket.emit("WINNER", lobby)`

# Players
`socket.on('WINNER', (socketID))`

# Server
`socket.on('WINNER', (room))`

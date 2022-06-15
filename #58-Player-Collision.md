# Player Collision
If the current player role dice and lands on the same field where another player is, the current player will pay(lose) 10 000 Euros multiple by the amount of players on the field.

## Emit to Server
If the current players finished its move, check the positions of the other players. If no one is on the same field, do nothing.\
If we have a collision make a new array and save the socketID of the players with same position in the array (except the the current player).\
Decrease the the amount of money of the current player with 10 000 Euros multiple by the length of the array and increase the amount of money of the players on the same field (except the current player) by 10 000 Eros each. \
`socket.emit('PLAYER_COLLISION',lobby, colArr);`\
lobby --> room id\
colArr --> array with the players who are on the same field except the current player\

## Listen to Server
`socket.on('PLAYER_COLLISION', (socket,collision))`\
socket --> current playerID\
collision --> array with the players who are on the same field except the current player\
Decrease the the amount of money of the current player with 10 000 Euros multiple by the length of the array\
Increase the amount of money of the players on the same field (except the current player) by 10 000 Eros each. \

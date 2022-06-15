# Auction
[Singleplayer]

first pay itemprice
second get itemprice * n
socket.emit('AUCTION', difference)


# Race
[Mulitplayer]
4 * [0 - 9] matrix
random player index  + 1 field
Winner --> + 50 000
Loser --> - 50 000

# Stock
[Singleplayer but with multiplayer elements]\
## Current Player
If the stock wheel turns black for the stock, if the player has the stock, he will increase the amount of money (20000 * countForChoosenStock)

If the stock wheel turns red for the stock, if the player has the stock, he will decrease the amount of money (20000 * countForChoosenStock)\

red --> false\
black --> true\

`const stock = {`
`stockName = "NameOfStock",`
`status: true/false`
`}`

lobby --> room\
Client will send event to server `socket.emit('STOCK', lobby,  stock)`\


## Player
`socket.on('STOCK', socket, stock )`\
stock --> `const stock = {`
`stockName = "NameOfStock",`
`status: true/false`
`}`\

socket --> player who activated the stock minigame

Player will read the stock argument and ckeck if he has the stock. If he has the stock, check the status.\
red --> false\
black --> true\

True --> -20000 * amountOfStock
False --> +20000 * amountOfStock
 
UI Stuff --> Dialog usw.

## Server
`socket.on('STOCK', room, stock  )`\
Server will update the player object\
`socket.to(room).emit(‘STOCK’, socket.id, stock)`



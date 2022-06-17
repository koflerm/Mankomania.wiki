# Auction
[Singleplayer]

## Current Player
Player pay(loose) itemprice\
Player get the mulitplicator\
Player calculate the amountFromTheBank = itemprice * mulitplicator\

Player update the player object (money) with the amountFromTheBank(+) 
Player create an object\
 ` let auctionObject = {`
                `itemprice: itemprice,`
                `multiplicator: multiplicator,`
                `moneyFromTheBank: moneyFromTheBank,`
                `difference: -itemprice + moneyFromTheBank,`
                `moneyToSet:  players[socket.id].money`
            `}`\

`socket.emit('AUCTION' , lobby, auctionObject)`

## Players
`socket.on('AUCTION', socket, auctionObject)`\
socket --> socketID of the current player
auctionObject--> auchtionObject
Players set the money of the player(socket) with moneyToSet.

## Server
`socket.on('AUCTION', (room, auctionObject))`
room --> lobbyID\
auctionObject--> auchtionObject
Server update the player object with moneyToSet

`socket.to(room).emit(‘AUCTION’, socket.id, difference)`
# Race
[Mulitplayer]
## Current Player
## Players
## Server

4 * [0 - 9] matrix
random player index  + 1 field
Winner --> + 50 000
Loser --> - 50 000

# Stock
[Singleplayer but with multiplayer elements]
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



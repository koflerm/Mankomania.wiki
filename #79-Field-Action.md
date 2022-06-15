Events for Fields:\
Field 1  --> socket.emit('GET_MONEY', 5000)\
Field 2  --> socket.emit('LOSE_MONEY', 170000)\
Field 3  --> socket.emit('LOSE_MONEY', 50000)\
Field 4  --> socket.emit('LOSE_MONEY', 100000)\
Field 5  --> socket.emit('GET_MONEY', 10000)\
Field 6  --> socket.emit('LOSE_MONEY', 100000)\
Field 7  --> socket.emit('LOSE_MONEY', 50000)\
Field 8  --> socket.emit('RACE')\
Field 9  --> socket.emit('GET_MONEY', 10000)\
Field 10 --> socket.emit('GET_MONEY', 50)\
Field 11 --> socket.emit('GET_MONEY', 5000)\
Field 12 --> socket.emit('LOSE_MONEY', 100000)\
Field 13 --> socket.emit('LOSE_MONEY', 50000)\
Field 14 --> socket.emit('LOSE_MONEY', 50000)\
Field 15 --> socket.emit('LOSE_MONEY', 50000)\
Field 16 --> socket.emit('GET_MONEY', 50)\
Field 17 --> socket.emit('LOSE_MONEY', 100000)\
Field 18 --> socket.emit('LOSE_MONEY', 50000)\
Field 19 --> socket.emit('GET_MONEY', 50000)\
Field 20 --> socket.emit('GET_MONEY', 50)\
Field 21 --> socket.emit('LOSE_MONEY', 50000)\
Field 22 --> socket.emit('GET_MONEY', 10000)\
Field 23 --> socket.emit('STOCK')\
Field 24 --> socket.emit('LOSE_MONEY', 100000)\
Field 25 --> socket.emit('LOSE_MONEY', 50000)\
Field 26 --> socket.emit('LOSE_MONEY', 40000)\
Field 27 --> socket.emit('LOSE_MONEY', 50000)\
Field 28 --> socket.emit('LOSE_MONEY', 70000)\
Field 29 --> socket.emit('LOSE_MONEY', 50000)\
Field 30 --> socket.emit('RACE')\
Field 31 --> socket.emit('LOSE_MONEY', 150000)\
Field 32 --> socket.emit('GET_MONEY', 50)\
Field 33 --> socket.emit('LOSE_MONEY', 30 000)\
Field 34 --> socket.emit('RACE')\
Field 35 --> socket.emit('LOSE_MONEY', 30000)\
Field 36 --> socket.emit('GET_MONEY', 10000)\
Field 37 --> socket.emit('GET_MONEY', 50)\
Field 38 --> socket.emit('LOSE_MONEY', 5000)\
Field 39 --> socket.emit('LOSE_MONEY', 50000)\
Field 40 --> socket.emit('LOSE_MONEY', 50000)\
Field 41 --> socket.emit('GET_MONEY', 20000)\
Field 42 --> socket.emit('AUCTION')\
Field 43 --> socket.emit('LOSE_MONEY', 80000)\
Field 44 --> socket.emit('GET_MONEY', 50)\
Field 45 --> socket.emit('GET_MONEY', 50)\
Field 46 --> socket.emit('LOSE_MONEY', 100000)\
Field 47 --> socket.emit('LOSE_MONEY', 100000)\
Field 48 --> socket.emit('LOSE_MONEY', 100000)\
Field 49 --> socket.emit('LOSE_MONEY', 100000)\
Field 50 --> socket.emit('LOSE_MONEY', 100000)\
Field 51 --> socket.emit('LOSE_MONEY', 100000)\
Field 52 --> socket.emit('LOSE_MONEY', 100000)\
Field 53 --> socket.emit('LOSE_MONEY', 20000)\
Field 54 --> socket.emit('LOSE_MONEY', 50000)\
Field 55 --> socket.emit('GET_MONEY', 10000)\
Field 56 --> socket.emit('RACE')\
Field 57 --> socket.emit('GET_MONEY', 10000)\
Field 58 --> socket.emit('LOSE_MONEY', 60000)\
Field 59 --> socket.emit('LOSE_MONEY', 50000)\
Field 60 --> socket.emit('GET_MONEY', 50)\
Field 61 --> socket.emit('LOSE_MONEY', 100000)\
Field 62 --> socket.emit('LOSE_MONEY', 100000)\
Field 63 --> socket.emit('LOSE_MONEY', 200000)\
Field 64 --> socket.emit('LOSE_MONEY', 50000)\
Field 65 --> socket.emit('LOSE_MONEY', 50000)\
Field 66 --> socket.emit('LOSE_MONEY', 10000)\
Field 67 --> socket.emit('GET_MONEY', 10000)\
Field 68 --> socket.emit('LOSE_MONEY', 100000)\

Client:\
socket.on('GET_MONEY', (socket,amount))\
socket --> socketID who got money\
amount--> amount of money\
Client will increase money with amount\

socket.on('LOSE_MONEY', (socket,amount))\
socket --> socketID who got money\
amount--> amount of money\
Client will decrease money with amount\
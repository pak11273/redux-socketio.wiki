# Create a socket.io server 
    // server root
    // server.js
    // config.js
    // socketServer
       // index.js

````javascript
// server.js
import express from 'express'
import http from 'http'
const app = express()
const server = http.createServer(app)

import socketServer from './socketServer'

server.listen(3000, function() {
  logger.log('listening on port ' + 3000)
})

socketServer(server)

// socketServer/index.js
import io from 'socket.io'

export default server => {
  const socketServer = io(server)

  socketServer.on('connection', socket => {
    console.log('User ' + socket.id + ' connected')

    socket.emit('connection', {nsp: 'global'})

    socket.on('disconnect', () => {
      console.log('user disconnected')
    })
  })
}
````

On connection to the global namespace we send back an object with the nsp property 'global'.  We will use this property to keep track of what namespaces we are connected to.  
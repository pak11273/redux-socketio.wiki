# Create a socket-server 

````javascript
import io from 'socket.io'

export default server => {
  const socketServer = io(server)

  socketServer.on('connection', socket => {
    console.log('User ' + socket.id + ' connected')

    socket.emit('connection', {nsp: 'global'})

    // socket.on('message', body => {
    //   socketServer.emit('message', {
    //     body
    //   })
    // })

    socket.on('disconnect', () => {
      console.log('user disconnected')
    })
  })
}
````
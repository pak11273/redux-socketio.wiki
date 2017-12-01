# Instantiate the client and pass it on to the middleware

Wherever you create your store include the client.  This is where we will instantiate the client and pass it in the middleware.

    // app root
    // services
       // socketio
          // index.js
    // store.js

````javascript
// store.js
import Socket from './services/socketClient/index.js'
import {createStore, applyMiddleware, compose} from 'redux'
import ioMiddleware from 'redux-socketio'
const socketClient = new Socket()
socketClient.connect()

const store = createStore(
    ... 
    applyMiddleware(ioMiddleware(SocketClient))
    ... 
)

...
export default store
````
# Instantiate the client and pass it on to the middleware

Wherever you create your store include the client.  This is where we will instantiate the client and pass it in the middleware.

    // app root
    // store.js



````javascript
import socketClient from './socketClient'
const socketClient = new SocketClient();
const store = configureStore(initialState, socketClient, apiClient);
````
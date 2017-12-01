# Instantiate the client and pass it on to the middleware

Wherever you create your store include the client.  This is where we will instantiate the client and pass it in the middleware.

    // app root
    // services
       // socketClient
          // index.js
    // store.js

````javascript

// store.js
import Socket from './services/socketClient/index.js'

const socketClient = new Socket();
const store = configureStore(initialState, socketClient, apiClient);
````
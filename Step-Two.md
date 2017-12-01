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

const socketClient = new Socket();
import ioMiddleware from 'redux-socketio' // TODO: currently grabbing from npm globally(npm link redux-socketio), need to unlink once  it's production ready

// redux-dev tools requirement
const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose

// OPTION: add this line to your middleware args if you want to use redux logger
// createLogger({collapsed: true}),
const store = createStore(
  rootReducer,
  /* preloadedState, */ composeEnhancers(
    applyMiddleware(ioMiddleware(SocketMgr), thunk, promise())
  )
)

````
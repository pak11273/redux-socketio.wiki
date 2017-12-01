# Create reducer for socketio

    // app root
    // services
       // socketio
          // index.js
          // reducer.js
          // actions.js
          // types.js


````javascript
// reducer.js
import {LOAD_SOCKET_NSP} from './types.js'

export default (state = {}, action = {}) => {
  switch (action.type) {
    case LOAD_SOCKET_NSP:
      return {
        ...state
      }
    default:
      return state
  }
}

````
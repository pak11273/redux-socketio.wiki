# Create reducer for socketio

    // app root
    // services
       // socketio
          // index.js
          // reducer.js
          // actions.js
          // types.js


````javascript

// types.js
const LOAD_SOCKET_NSP = 'utter/socketMgr/LOAD_SOCKET_NSP'

export {LOAD_SOCKET_NSP}


// action.js
import {LOAD_SOCKET_NSP} from './types.js'

const loadSocketNsp = socket => {
  return {
    type: LOAD_SOCKET_NSP,
    socket
  }
}

export {loadSocketNsp}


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
![image](https://user-images.githubusercontent.com/2309184/33489022-43ba99bc-d678-11e7-911a-c1d69ed791e8.png)


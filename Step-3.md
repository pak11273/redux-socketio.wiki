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
const CONNECT = 'utter/socketio/CONNECT'
const CONNECT_SUCCESS = 'utter/socketio/CONNECT_SUCCESS'
const CONNECT_FAIL = 'utter/socketio/CONNECT_FAIL'

export {
  CONNECT,
  CONNECT_SUCCESS,
  CONNECT_FAIL
}

// action.js
import {
  CONNECT,
  CONNECT_FAIL,
  CONNECT_SUCCESS
} from './types.js'

const socketConnect = socket => {
  return {
    type: 'socket',
    types: [CONNECT, CONNECT_SUCCESS, CONNECT_FAIL],
    promise: socket => socket.connect()
  }
}

// reducer.js
import {CONNECT, CONNECT_FAIL, CONNECT_SUCCESS} from './types.js'

export default (state = {nsp: []}, action = {}) => {
  switch (action.type) {
    case LOAD_SOCKET_NSP:
      return {
        ...state
      }
    case CONNECT:
      return {...state, status: 'connecting'}
    case CONNECT_FAIL:
      return {...state, status: 'connection failed'}
    case CONNECT_SUCCESS:
      let nsp = state.nsp.concat(action.result.nsp)
      return {
        ...state,
        nsp,
        status: 'connected'
      }
    default:
      return state
    }
}


````



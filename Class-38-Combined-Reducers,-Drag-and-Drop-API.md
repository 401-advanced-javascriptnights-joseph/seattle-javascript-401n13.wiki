### combineReducers(reducers)
* The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore
* The resulting reducer calls every child reducer, and gathers their results into a single state object. The state produced by combineReducers() namespaces the states of each reducer under their keys as passed to combineReducers()

### arguments
* reducers (Object): An object whose values correspond to different reducing functions that need to be combined into one.

### Returns
* (Function): A reducer that invokes every reducer inside the reducers object, and constructs a state object with the same shape.

**Any reducer passed to combineReducers must satisfy these rules:**
* For any action that is not recognized, it must return the state given to it as the first argument.
* It must never return undefined. It is too easy to do this by mistake via an early return statement, so combineReducers throws if you do that instead of letting the error manifest itself somewhere else.
* If the state given to it is undefined, it must return the initial state for this specific reducer. According to the previous rule, the initial state must not be undefined either. It is handy to specify it with ES6 optional arguments syntax, but you can also explicitly check the first argument for being undefined.

Resources:
* https://redux.js.org/api/combinereducers
* https://github.com/atlassian/react-beautiful-dnd
* https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API

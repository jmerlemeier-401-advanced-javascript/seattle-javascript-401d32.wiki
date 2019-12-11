### Async logic with function currying
* Thunk is a function that runs a subroutine.
* Why do we care? 
  * Redux uses { actions }: basic objs to mod state.
  * If we need to run logic prior to actions being dispatched, we need to turn action creators into curried functions.  

#### Implementation
* import thunk from 'redux-thunk';
* get this middleware in './store/index.js'

```js
import { createStore, combineReducers, applyMiddleware } from redux;
import thunk from 'redux-thunk';


const store = () => createStore(reducers, applyMiddleware(thunk));
```
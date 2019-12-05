### combineReducers(reducers) --- imported from 'redux';
👍 this helper function takes in an {obj of reducers}.  
👍 This function can be passed to createStore.  
👍 It calls all reducers inside the reducer obj (the one it takes as an argument).

"The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore." [link](https://redux.js.org/api/combinereducers)

Example 

```js
rootReducer = combineReducers({potato: potatoReducer, tomato: tomatoReducer})
// This would produce the following state object
{
  potato: {
    // ... potatoes, and other state managed by the potatoReducer ...
  },
  tomato: {
    // ... tomatoes, and other state managed by the tomatoReducer, maybe some nice sauce? ...
  }
}
```
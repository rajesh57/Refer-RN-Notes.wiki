**Redux Basic** 

Predictable state container for JavaScript apps, and a very valuable tool for organizing application state. It managing application’s state with a single global object called Store.

![redux-data-flow](https://user-images.githubusercontent.com/1791931/102633353-381ff000-4148-11eb-9e65-6f02e0475db6.gif)

- Action 
- Reducer
- Store 
- Dispatch 

**[ARSD]**

--------------------------------------------------------------------------------------------------------
**Action** 

Its is plain java script object it tell Reducer to modify the state

It contain TYPE and PAYLOAD (optional) property tell to Reducer command the specific operation

Example 
```js
 const actionExample = () => {
  type: "SPLIT_NAME",
  paylod: "rajesh"
};
```

**Reducer** 

A reducer is a pure function that takes the current state and an action as arguments and returns a new state.

Example 
```js
const reducer = (state, action) => {
  switch(action.type) {
   case:"SPLIT_NAME" 
     return action.payload.split(' ');
 }
 return state;
}

```

**Store** 

A store is a state container which holds the application’s state. Redux can have only a single store in your application.

When create a redux store create it expect to pass atleast one reducer function 


Example 
```js

const store = Redux.createStore(reducer);

```

**Dispatch** 

dispatch is a function of the Redux store. dispatch action to store perform some action

This is the only way to trigger a state change. 


Example 
```js

store.dispatch(actionExample);

```

**Middleware**

Middleware is the suggested way to extend Redux with custom functionality. 

Middlewares are used to dispatch async functions. We configure Middleware's while creating a store.

Example 
```js

const store = createStore(reducers, initialState, middleware);

```

**Connect**

Connect is a function that communicates with the Provider.

**mapStateToProps**

* This is  called when you want to get the value of the global state from your component
*  It connects redux state to props of react component.
*  This means that any time the store is updated, mapStateToProps will be called. The results of mapStateToProps must be a plain object, which will be merged into the component’s props.


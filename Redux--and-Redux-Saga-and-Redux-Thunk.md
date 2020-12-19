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


Example1 
```js

const store = Redux.createStore(reducer);

```

Example2
```js
import React from 'react'
import { render } from 'react-dom'
import { Provider } from 'react-redux'
import { createStore } from 'redux'
import rootReducer from './reducers'
import App from './components/App'

const store = createStore(rootReducer)
 render (
   <provider store="{store}">
     <app>
   </app></provider>,
   document.getElementById('root')
 )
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

*  This is  called when you want to get the value of the global state from your component
*  It connects redux state to props of react component.
*  This means that any time the store is updated, mapStateToProps will be called. The results of mapStateToProps must be a plain object, which will be merged into the component’s props.

**mapDispatchToProps**

*  It connects redux actions to react props
*  if you want to change the value of global state you need an action. mapDispatchToProps is used to bind action in your component.

Example 
```js

import React, { Component } from 'react-native';
import { connect } from 'react-redux';
import PropTypes from 'prop-types';

class ItemsContainer extends Component {
  constructor(props) {
    super(props);
    const { items, filters } = props;
    this.state = {
      items,
      filteredItems: filterItems(items, filters),
    };
    this.filterItems = this.filterItems.bind(this);
  }

  componentWillReceiveProps(nextProps) {
    const { itmes } = this.state;
    const { filters } = nextProps;
    this.setState({ filteredItems: filterItems(items, filters) });
  }

  filterItems = (items, filters) => {
    /* return filtered list */
  };

  render() {
    return <View>/*display the filtered items */</View>;
  }
}

/*
define dispatch methods in propTypes so that they are validated.
*/
ItemsContainer.propTypes = {
  items: PropTypes.array.isRequired,
  filters: PropTypes.array.isRequired,
  onMyAction: PropTypes.func.isRequired,
};

/*
map state to props
*/
const mapStateToProps = state => ({
  items: state.App.Items.List,
  filters: state.App.Items.Filters,
});

/*
connect dispatch to props so that you can call the methods from the active props scope.
The defined method `onMyAction` can be called in the scope of the componets props.
*/
const mapDispatchToProps = dispatch => ({
  onMyAction: value => {
    dispatch(() => console.log(`${value}`));
  },
});

/* clean way of setting up the connect. */
export default connect(mapStateToProps, mapDispatchToProps)(ItemsContainer);


```

--------------------------------------------------------------------------------------------------------

### Generator Function

 Its is an function that can be passed and resumed,instead of executing function at a one pass.

Example 
```js

function *myGeneratorFunction() {
  let first = yield "first value";
  let second = yield "second value";
  return "third value";
}

const test = myGeneratorFunction();
console.log(test.next()); // {value:"first value", done:false}
console.log(test.next()); // {value:"second value", done:false}
console.log(test.next()); // {value:"third value", done:true}
```

--------------------------------------------------------------------------------------------------------
 
### Redux Saga

It a middleware library, handling side effect of React app.

It allows to write the asynchronous code that looks like synchronous 

It easy to test

**Saga Helpers  and Effect Creators:**

**Saga Helpers**

 - takeEvery :  

Takes every matching action and runs the instructed saga, can run concurrent takes.

```js
function* testAction() {
 yield takeEvery(‘ACTION’, workerSagaToRun)
}
```

 - takeLatest :  

Takes every matching action and runs the instructed saga, but cancels any previous saga task if it is still running.

```js
function* testAction() {
 yield takeLatest(‘ACTION’, workerSagaToRun)
}
```

**Effect Creators**

- Call:

  runs a function if its returns a promise, pause the saga until the promise is resolved.

- Put:
 
dispatches an action in to store.

- Select:
 
it returns the full state of the application

- take: 

wait for a redux action/actions to be dispatched into the store

- fork:

 performs a non-blocking call to a generator or a function that returns a promise. It is useful to call fork on each of the sagas you want to run when you start your application since it will run all the sagas concurrently.

```js
function* testAction() {
const response = yield call(testFun)
 yield pul(actionToDispatch(response))
}

```

Code Setup :

// Root Saga:
/ single entry point to start all Sagas at once

```js
export default function* rootSaga() {
  yield all([
    helloSaga(),
    watchIncrementAsync()
  ])
}

```

// Inital Saga setup
```js

import {createStore, applyMiddleware} from 'redux';
import createSagaMiddleware from 'redux-saga';
import rootSaga from  './sagas'
import reducer from  './reducer'

const sagaMiddleware = createSagaMiddleware(); // create saga middleware
const store = createStore(reducer, applyMiddleware(sagaMiddleware)); // mount it on store
sagaMiddleware.run(rootSaga)   // run saga

```

##  React Native Hooks:

1. **useState** 

const [state, action] = useState('');

- its allow to use the state variable in the functional component

-  useState contains two opbects first is 'state' second is 'action' update the current state


#### Example
```js
import React, { useState } from 'react';
import { Text, View, TextInput } from 'react-native';

const App = (props) => {
  const [name, setName] = useState("")

    return (
      <View style={styles.container}>
        <TextInput 
          onChangeText={text => setName(text)}
          value={name}
          placeholder="enter here"
        />
      </View>
    );
}

export default App;

```
--------------------------------------------------------------------------------------------------------

2. **useEffect**

- Side effect of functional component 
- its replacement of React lifecycle method componentDidMount, componentDidUpdate and componentWillUnMount
- Its called every time component first render and after update the component 

#### Example : useEffect run every render
```js

useEffect(()=> {
console.log('this is called every render');
});

```
#### Example : useEffect run only first render
```js

useEffect(()=> {
console.log('this is called only first render');
},[]);

```

#### Example : useEffect run every X change
```js
const [X, setX] = useState(0);

useEffect(()=> {
console.log('this is called every X change');
},[X]);

```

#### Example : useEffect with clean up
```js

useEffect(()=> {
  console.log('some taks here');
 return()=> {
  console.log('component unmount here');
 }'
});

```

--------------------------------------------------------------------------------------------------------

3. **useContext**
 
- Context provide the way of pass data through the component tree with out using props
 
- PROVIDER : Data that can be access sub components (Consumers)

- CONSUMER : Subcribes to the provider to get access to the data it holds

#### Example: 
 
This example pass the value from App.js to Child2 component 

#### App.js 
```js
import React from 'react';
import { View, Text } from 'react-native';
import ChildComp1 from './ChildComp1';

export const NameContext = React.createContext();

const App = ({name}) => {
  return (
    <View>
     <Text>This App comp</Text>
       <NameContext.Provider value = {name}>
        <ChildComp1/>
       </NameContext.Provider>
    </View>
  );
}

App.defaultProps = {
 name: 'Rajesh';
}
export default App;
```

#### ChildComp1.js 
```js
import React from "react";
import {View, Text} from 'react-native';
import ChildComp2 from './ChildComp2';
const ChildComp1 = () => {
  return (
      <View>
        <ChildComp2/>
     </View>
  ); 
}
export default ChildComp1;
```

#### ChildComp2.js 
```js
import React, {useContext} from "react";
import {View, Text} from 'react-native';
import NameContext from './App';

const ChildComp2 = () => {
  const name = useContext(NameContext);
  return (
      <View> 
       <Text> Name display from App : {name} </Text>
     </View>
  ); 
 
}
export default ChildComp2;
```
--------------------------------------------------------------------------------------------------------

3. **useReducer**
 
- it used for state managemnt also useState is build using useReducer

Array reduce 
 1. array.reduce(reducer, initialValue)
 2. singleValue = reducer(accumulator, itemValue)
 3. reduce method returns a single value

useReducer
 1. useReducer(reducer,initalValue)
 2. newState = reducer(currentState, action)
 3. useReducer returns a pair of values [newState, dispatch]

- When use 'useState' or When use 'useReducer' 

useState:                                                        
  - state variable is (number, String, Boolean)                     
  - one or two state transitions                                    
  - No business logic                                               
  - Local state  
                                                 
useReducer:
   - state variable is object or array
  - Too many state transitions
  - complex business logic
  - Global state

#### Example

```js
import React, { useReducer, useEffect } from 'react'
import axios from 'axios'

const initialState = {
	loading: true,
	error: '',
	post: {}
}

const reducer = (state, action) => {
	switch (action.type) {
		case 'FETCH_SUCCESS':
			return {
				loading: false,
				post: action.payload,
				error: ''
			}
		case 'FETCH_ERROR':
			return {
				loading: false,
				post: {},
				error: 'Something went wrong!'
			}
		default:
			return state
	}
}

function demoApp() {

	const [responseData, dispatch] = useReducer(reducer, initialState);
        // returns new state and dispatch (action)

	useEffect(() => {
		axios
			.get(`https://jsonplaceholder.typicode.com/posts/1`)
			.then(response => {
				dispatch({ type: 'FETCH_SUCCESS', payload: response.data })
			})
			.catch(error => {
				dispatch({ type: 'FETCH_ERROR' })
			})
	}, [])
	return (
		<div>
			{responseData.loading ? 'Loading' : responseData.post.title}
			{responseData.error ? responseData.error : null}
		</div>
	)
}

export default demoApp

```
--------------------------------------------------------------------------------------------------------
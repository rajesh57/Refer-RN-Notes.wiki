##  React Native Hooks:

React Hooks available to use from React version 16.8.0

1. **useState** 
2. **useEffect**
3. **useContext**
4. **useReducer**
5. **useCallback**
6. **useMemo**
7. **useRef**
8. **useImperativeHandle**
9. **useLayoutEffect**
10. **customHook**

--------------------------------------------------------------------------------------------------------
1. **useState** 

const [state, action] = useState('');

- its allow to use the state variable in the functional component

-  useState contains two opbects first is 'state' second is 'action' update the current state


#### Example
```js
import React,{ useState,useEffect } from 'react';
import { View,Text,TextInput,TouchableOpacity,StyleSheet } from 'react-native';

// Component Props
type Props = {
   name: string;
   amount: number;
}
const MyComp:React.FC<Props>= ({ name, amount }: Props) => {

  //Setting State
  const [myname, setMyName] = useState('Rajesh');
  const [myValue, setMyValue] = useState(0);

  // LifeCycle Methos
  useEffect(() => {
    console.log('use effect called');
  }, []);
  
 // This is called only when dependencies changed.
  const useMyCall = useCallback(()=> {
        setMyValue(myValue + 1)
  },[myValue]);

  // Button action
  const buttonIncreaePress = () => {
     setMyValue(myValue + 1)
  }

  const buttonDecreasePress = () => {
     setMyValue(myValue - 1)
  }

  return (
    <View style={styles.container}>
      <Text>
        {myname}
      </Text>
      <TextInput 
          onChangeText={text => setName(text)}
          value={name}
          placeholder="enter here"
        />
         <Text>
          {myValue}
         </Text> 

        <TouchableOpacity onPress={useMyCall} style={styles.buttonStyle}>
         <Text>
          Increase Value
        </Text>      
       </TouchableOpacity>

        <TouchableOpacity onPress={buttonDecreasePress} style={styles.buttonStyle}>
         <Text>
          Decrease Value
        </Text>      
       </TouchableOpacity>

    </View> 
   );
};

// Styles
const styles = StyleSheet.create({
  container: {
    flex: 1,
    flexDirection: 'row'
  },
  buttonStyle: { backgroundColor: 'green' }
});

export default MyComp;

```

  **Simple API Example:**

```js
import React, { useEffect, useState } from 'react';
import { FlatList, Text, View } from 'react-native';

const  App = () => {

  const [isLoading, setLoading] = useState(true);
  const [data, setData] = useState([]);
  console.log(data);

  useEffect(() => {
    fetch('https://raw.githubusercontent.com/adhithiravi/React-Hooks-Examples/master/testAPI.json')
      .then((response) => response.json())
      .then((json) => setData(json))
      .catch((error) => console.error(error))
      .finally(() => setLoading(false));
  }, []);

  const renderItem1 = ( {item}) => {
    return ( <Text> 
          {`rajesh ${item.title}`}
        </Text>);
   }

  return (
    <View style={{ flex: 1, padding: 24 }}>
      {isLoading ? <Text>Loading...</Text> : 
      ( <View style={{ flex: 1, flexDirection: 'column', justifyContent:  'space-between'}}>
          <Text style={{ fontSize: 18, color: 'green', textAlign: 'center'}}>{data.title}</Text>
          <Text style={{ fontSize: 14, color: 'green', textAlign: 'center', paddingBottom: 10}}>Articles:</Text>
          <FlatList
            data={data.articles}
            keyExtractor={({ id }, index) => id}
            renderItem={renderItem1}
          />
        </View>
      )}
    </View>
  );
};

export default App;

```

--------------------------------------------------------------------------------------------------------

2. **useEffect**

- Side effect of functional component 
- its replacement of React lifecycle method componentDidMount, componentDidUpdate and componentWillUnMount
- Its called every time component first render and after update the component.
- its called after component visually updated 
- its is an asynchronus update of the component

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

4. **useReducer**
 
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

5. **useCallback**

 -  useCallback returns memorized callback.
 -  This hook used for the function will change if one of the dependencies has changed.
 -  Why this hook required: Useful when passing callbacks to optimized child component unnecessary renders
 -  It used for performace optimization 
 -  It used for caches the function
#### Example
```js

 // Syntax 
 useCallback(() => {}, []);
 // it accept arrow function and dependencies array

// This example only render specific child component 

import React, { useState, useCallback } from 'react'
import Count from './Count'
import Button from './Button'
import Title from './Title'

function ParentComponent() {
	const [age, setAge] = useState(25)
	const [salary, setSalary] = useState(50000)

	const incrementAge = useCallback(() => {
		setAge(age + 1)
	}, [age])

	const incrementSalary = useCallback(() => {
		setSalary(salary + 1000)
	}, [salary])
        
        const incrementSalary = useCallback(()=> {
             return salary;
         },[]) // if its empty array as dependencies. it will return old value of  salary
               // useCallback return memorized version.

	return (
		<div>
			<Title />
			<Count text="Age" count={age} />
			<Button handleClick={incrementAge}>Increment Age</Button>
			<Count text="Salary" count={salary} />
			<Button handleClick={incrementSalary}>Increment Salary</Button>
		</div>
	)
}

export default ParentComponent

```

--------------------------------------------------------------------------------------------------------

6. **useMemo**
 -  useMemo returns memorized value that is result of function parameter.

 -  It used for caches the result of invoked function 
 -  It also avoid re-render of child component when State and Props doesn't change.
 -  It used for performance optimization

#### Example
```js

 // Syntax 
 useMemo(() => {}, []);
 // it accept arrow function and dependencies array

```

```js

 // example:
 function testFun() {
  return 'rajesh';
}

const memoResult = useMemo(testFun,[])
console.log(memoResult) // rajesh
console.log(memoResult()) // TypeError
```

--------------------------------------------------------------------------------------------------------

7. **useRef**

The “ref” object is a generic container whose **current** property is mutable and can hold any value
  
Example we can use:
   Textinput
  Timer and clear

#### Example focus the the input field.
```js

import React, { useRef, useEffect } from 'react'

function FocusInput() {

	const inputRef = useRef(null);

	useEffect(() => {
		inputRef.current.focus()
	}, []);

	return (
		<div>
	          <input ref={inputRef} type="text" />
		</div>
        )
}

export default FocusInput

```

#### Example Timer
```js
function Timer() {
  const intervalRef = useRef();

  useEffect(() => {
    const id = setInterval(() => {
      // ...
    });
    intervalRef.current = id;
    return () => {
      clearInterval(intervalRef.current);
    };
  });
  // ...
}

```
--------------------------------------------------------------------------------------------------------
8. **useImperativeHandle**

- useImperativeHandle used for customizing Ref
- it is used for forwardRef

--------------------------------------------------------------------------------------------------------


9. **useLayoutEffect**

- its called before component visually updated 
- its is an synchronously update of the component
- useLayoutEffect is synchronously run after a render but before the screen is updated


99% of the time, useEffect is the right choice. If your code is causing flickering, switch to useLayoutEffect

--------------------------------------------------------------------------------------------------------
8. **customHook**

We can create endless of custom hooks based on the scenarios 

--------------------------------------------------------------------------------------------------------

**React native Performance Improvement**


Referece: [https://blog.logrocket.com/optimize-your-react-native-app-performance/](https://blog.logrocket.com/optimize-your-react-native-app-performance/)

--------------------------------------------------------------------------------------------------------

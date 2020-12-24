##  React Native Hooks:

1.**useState** 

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

**useEffect**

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
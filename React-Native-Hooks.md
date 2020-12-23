##  React Native Hooks:

**useState** 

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

# React native Basics:

**Component** - Widget of the source it can be text. Image ect …
          -  It is the function and returns some JSX 

**React Element** -  Simple java script object describing what’s going to appear on the screen.

#### Example
```js
   var App = React.createElement(
    'h1',            /* Element Type */
    'null',          /* Props or Attributes */
   'Hello World'     /* Children as String */
 );

```

```js
  var App = (
      {  
        type: 'h1',
        props: {
            children: "Hello World"
         }
      }
   );
```

**React Component** - It is a function or class that accepts an input and returns a React element.

#### Functional Component:

- Used for presenting static Data 
- stateless component its accept the data and display on the screen
- Can’t handle fetching data
- We can use React Hooks in functional component,useEffect(), useState hook can be used to replicate lifecycle behaviour

#### Example
```js
     const className = () => {
         return (
           <Text> Hi This RN </Text>
         );
   }

```

#### Class Component:
- It is regular ES6 classes that extends component class
- StateFull component implement logic and state
- must have render() method
- pass the props tp class component and access them with this.props

**Example:**

```js
import React form 'react';
import {Text} from 'react-native'

class classNamehere extends Component {
   
   constructor(props){
    super(props); 
    this.state = {
       testName:'rajesh';
    }
   }
}

render() {
   return (
      <Text>{ this.state.testName}</Text>
     );
}
 
export default classNamehere
```

**So why to use functional components insted of class component?**

- Functional component are much easier to read and test because they are plain JavaScript functions without state or lifecycle-hooks
- It has less code which makes it more readable
- It will get easier to separate container and presentational components because you need to think more about your component’s state if you don’t have access to setState() in your component


#### React Native Component Life cycle methods:
   **Mounting methods**
         1. constructor()
             First method called when screen load. it used for create a States
         2. componentWillMount()  : Deprecated after RN 0.60
              called after constructor methods it used for async calls
         3. render()
              its used for render the UI
         4. componentDidMount()
            its called after render() it used for netwotk calls

   **Updating methods**
             This methods used for update value of Props and State. this is called automatically when component re-render
         

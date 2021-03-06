# React native Basics:

****Component** - Widget of the source it can be text. Image ect …**
          **-  It is the function and returns some JSX **
--------------------------------------------------------------------------------------------------------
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

--------------------------------------------------------------------------------------------------------

**Pure Component** 

 - Pure component is not re-render when parent componet re-render
 - it only re-render pure componet state or props changed 
 - When props or state changes, PureComponent will do a shallow comparison on both props and state.
 

--------------------------------------------------------------------------------------------------------
**React Component** - It is a function or class that accepts an input and returns a React element.
--------------------------------------------------------------------------------------------------------

#### Higher order Component(HOC):
- It is a component.It takes another component as an argument.
- Then, it returns a new component.

#### Example
```js
     import React from 'react';
 
    const higherOrderComponent = (WrappedComponent) => {    // Take in a component as argument WrappedComponent
        class HOC extends React.Component {
         render() {
          return <WrappedComponent />;    // And return another component
        }
  }
  return HOC;
};

```
--------------------------------------------------------------------------------------------------------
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
--------------------------------------------------------------------------------------------------------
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

--------------------------------------------------------------------------------------------------------
#### React Native Component Life cycle methods:
   **Mounting methods**

         - constructor()
             First method called when screen load. it used for create a States

         - componentWillMount() : Deprecated after RN 0.60
              called after constructor methods it used for async calls

         - render()
              its used for render the UI

         - componentDidMount()
            its called after render() it used for netwotk calls

   **Updating methods**
             This methods used for update value of Props and State. this is called automatically when component re-render

         - componentWillReceiveProps(nextProps) : Deprecated after RN 0.60
             This is called when parent component passed new props.

         - shouldComponentUpdate(nextProp, nextState)
             its called every time before screen or paranet componet re-renders
             By passing false stop re-rendering 

         - componentWillUpdate(nextProp, nextState) : Deprecated after RN 0.60
             its called before re-rendering when new state and props is received for updating

         - componentDidUpdate(prevProp, prevState)

   **Unmounting methods**

         - componentWillUnmount()
              its called when component removed from DOM

   **Error handling methods**
          
         - componentDidCatch(error, info)
               Find error between javascript code.

**Example:**

```js
/*Example of Reac Native Life Cycle*/
import React, { Component } from 'react';
import { Text, View } from 'react-native';

class CustomComponent extends Component {
  constructor() {
    super();
    console.log('Constructor Called.');
  }

  componentWillMount() {
    console.log('componentWillMount called.');
  }

  componentDidMount() {
    console.log('componentDidMount called.');
  }

  componentWillReceiveProps(nextProp) {
    console.log('componentWillReceiveProps called.', nextProp);
  }

  shouldComponentUpdate(nextProp, nextState) {
    console.log('shouldComponentUpdate called.');
    return true;
  }

  componentWillUpdate(nextProp, nextState) {
    console.log('componentWillUpdate called.');
  }

  componentDidUpdate(prevProp, prevState) {
    console.log('componentDidUpdate called.');
  }

  componentWillUnmount() {
    console.log('componentWillUnmount called.');
  }

  componentDidCatch(error, info) {
    console.log('componentDidCatch called.');
  }

  render() {
    return (
      <View style={{ justifyContent: 'center', alignItems: 'center' }}>
        <Text>Language is: {this.props.name}</Text>
      </View>
    );
  }
}

export default class App extends Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: 'center' }}>
        <CustomComponent name="C" />
      </View>
    );
  }
}
```
--------------------------------------------------------------------------------------------------------
  #### Props

  - Props stands for "Properties"
  - Using Props pass the data from the Parent to Child component 
  - Props immutable - Unchangable inside the component 
  - It used for comminication between the component 
 
  #### State

  - State used for data that is going to change
  - Its a JS object which contains data related to the component 
  - State is mutable - accessble only inside the component it cannot be accessed by child component 
  - State is must initialied when component created 
  - State updated using setState() method 

--------------------------------------------------------------------------------------------------------
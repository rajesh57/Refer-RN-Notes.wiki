# React native Basics:

Component - Widget of the source it can be text. Image ect …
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
- Can’t handle fetching data
- easy to write

#### Example
```js
     const className = () => {
         return (
           <Text> Hi This RN </Text>
         );
   }

```


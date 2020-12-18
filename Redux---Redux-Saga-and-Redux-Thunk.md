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


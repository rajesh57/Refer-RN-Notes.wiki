
### Redux Thunk 

It is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.

Thunk is a function which optionaly takes some parameters and returns another function, it takes dispatch and getState functions and both of these are supplied by Redux Thunk middleware.

```js
 
export const thunkName = parameters => (dispatch, getState) => {
// You can write your application logic here
};

```

Example: 

```js
 
import axios from "axios";
import GET_LIST_API_URL from "../config";

const fetchList = () => {
   return (dispatch) => {
     axios.get(GET_LIST_API_URL)
     .then((responseData) => {
     dispatch(getList(responseData.list));
    })
   .catch((error) => {
    console.log(error.message);
    });
  };
};

const getList = (payload) => {
   return {
    type: "GET_LIST",
    payload
   };
}

export {
  fetchList
}

```
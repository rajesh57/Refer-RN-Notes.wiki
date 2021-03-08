
### Redux Thunk 

It is a middleware that lets you call action creators that return a function instead of an action object. 

dispatching standard actions, Redux-Thunk middleware allows you to dispatch special functions, called thunks.

standard actions is javascript object it contain TYPE and PAYLOAD (optional) params.

const action =()=> {

 type:call_api,

 payload:data

}

Thunk is a function which optionaly takes some parameters and returns another function, it takes dispatch and getState functions and both of these are supplied by Redux Thunk middleware.

```js
 
export const thunkName = parameters => (dispatch, getState) => {
// You can write your application logic here
};

```

Example: 

```js
 
iimport * as api from 'api';

import { loginRequest, loginSuccess, loginFailure } from './loginActions';

export const loginThunk =

(name: string, password: string) =>

(dispatch: Function) => {

   dispatch(loginRequest());

   try {

      api.login(name, password);

   }catch (err) {

     dispatch(loginFailure(err));

     return;

   }

   dispatch(loginSuccess());

};

```

call a login API with a username and password. The thunk first dispatches an action indicating that the request is starting. It then makes the call. Finally, it dispatches either a success action or a failure action depending on whether or not the API call succeeded.

React native Clean Architecture: ( Redux Saga Middleware)

1. Data Layer (Infrastructure )

     It contains all the network API calls and Caching mechanisms 

We build our own Generic API layer for making all  the APIs. 
Able to pass request URL, Header, Http method ()

2. Application Layer 
     
     All the business logic and use case build this layer

We build as a Core Saga 

    1. Actions 

    2. Reducer 

    3. Saga (Call API form here)

    4. Types (Enties)

    5. Serializer  (Convert plain object in to json api format)

    6.deserializer (JSON format response convert in to Object (camelCase key pair )and put it to store)

    7.selectors (It is a function that used for select sub set of data from large data collection, We can use it different use cases)
  

3. Presentation Layer: 
   
    Container component (Screens, Sub component )

    The Screen component connect to Redux.

export default connect(mapStateToProps,mapDispatchToProps(ScreenName);
  
We build FlowSaga it contain watchFlowSaga (watchFlowSaga added in to Root Saga)
From Flow Saga we are can call Core Saga API by dispatch action

<img width="626" alt="Screenshot 2021-07-27 at 13 50 15" src="https://user-images.githubusercontent.com/1791931/127156461-1ad46842-3a62-4f08-adc1-f72cb41615f0.png">

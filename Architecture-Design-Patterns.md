
#### Clean Architecture:
 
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

--------------------------------------------------------------------------------------------------------

#### MVC (Model-View-Controller)

<img width="388" alt="Screenshot 2021-08-25 at 20 23 40" src="https://user-images.githubusercontent.com/1791931/130852270-6e9c089a-4504-46ef-8d26-b56d5a7d4128.png">


    The **Model** contains the things that are used to handle the data of the application. The models are used to parse the request and response with the server's API. Things like persistence, model objects, parsers, managers, and networking code reside here.

    The **View** is treated as the face of the application. The object like UILabel and UITextField are the view objects that present the data on the screen. The view doesn't contain any domain-specific logic.

    The **controller** is used as the mediator between the Model and the view via the delegation pattern. The controller doesn't need to know the concrete view it is working for. However, the controller contains the business logic to present the data that is parsed by the model and displayed by the view objects.

--------------------------------------------------------------------------------------------------------


#### MVC (Model-View-Controller)

<img width="544" alt="Screenshot 2021-08-25 at 20 27 40" src="https://user-images.githubusercontent.com/1791931/130852740-5265d457-3a2b-432a-bb99-489558c78eec.png">

    **Model**: It contains the application data. It is responsible for data parsing and data persistence.

    **View**: It is responsible for displaying the model data on the screen, including the visual elements and controls. It is the subclass of UIView and highly reusable.

    **ViewModel**: It contains the business logic that transforms the model data into the values and passes it to the view. In MVVM, all the business logic, including data manipulation, takes place at ViewModel.


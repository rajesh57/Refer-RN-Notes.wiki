## iOS Native module communication

_#import "React/RCTBridgeModule.h"(NativeModules)_ -  This protocal used communication send from Javascript code to Native iOS code.

_RCT_EXTERN_MODULE()_ will make your module accessible in JavaScript, you can pass it an optional argument to specify its name.

_RCT_EXTERN_METHOD()_ will expose your method to JavaScript, only the methods you export using this macro will be accessible in JavaScript.

#### Example


_Step: 1_

```js
 // <ProjectName>-Bridging-Header.h

#import "React/RCTBridgeModule.h"
#import "React/RCTEventEmitter.h"

```


_Step: 2_

```js
// ModuleName.m
#import "React/RCTBridgeModule.h"
#import "React/RCTEventEmitter.h"

@interface RCT_EXTERN_MODULE(ModuleName, NSObject)
// this is how we expose the promise to the javascript side.

RCT_EXTERN_METHOD(functionWithPromise: (RCTPromiseResolveBlock)resolve rejecter: (RCTPromiseRejectBlock)reject)
@end

```


_Step: 3_

```js
// ModuleName.swift
// objc - attribute used for wtrite a method in swift and expose to use in Objetive-c 

@objc(ModuleName)
class ModuleName: NSObject {
  @objc
  func constantsToExport() -> [AnyHashable : Any]! {
    return ["projectName": "ModuleName"]
  }

  @objc
  func functionWithPromise(
    _ resolve: RCTPromiseResolveBlock,
    rejecter reject: RCTPromiseRejectBlock
  ) -> Void {
    if (//something bad happens) {
      let error = NSError(domain: "", code: 200, userInfo: nil)
      reject("ERROR_FOUND", "failure", error)
    } else {
      resolve("success")
    }
  }
}

```

_Step: 4_

Then on the Javascript side you can access it like this: 

```js
import { NativeModules } from 'react-native'

NativeModules.Counter.functionWithPromise()
    .then(res => console.log(res))
    .catch(e => console.log(e.message, e.code))

```
--------------------------------------------------------------------------------------------------------

_#import "React/RCTEventEmitter.h"(NativeEventEmitter)_-  RCTEventEmitter used send event from Native iOS to Javascript code (React native side)

#### Example

_Step: 1_

```js
#import "React/RCTBridgeModule.h"
#import "React/RCTEventEmitter.h"@interface RCT_EXTERN_MODULE(Counter, RCTEventEmitter)

```

_Step: 2_

```js
// Counter.swift@objc(Counter)
class Counter: RCTEventEmitter {   
  
  @objc
  func increment() {
    count += 1
    print("count is \(count)")    sendEvent(withName: "onIncrement", body: ["count": count])
  }


  // we need to override this method and
  // return an array of event names that we can listen to
  override func supportedEvents() -> [String]! {
    return ["onIncrement"]
  }

  // you also need to add the override attribute
  // on these methods
  override func constantsToExport() { ... }
  override static func requiresMainQueueSetup() { ... }  ...}

```

_Step: 3_

```js
//subscribe to this event from JS
// App.js

import {
  NativeModules,
  NativeEventEmitter
} from 'react-native';

// instantiate the event emitter
const CounterEvents = new NativeEventEmitter(NativeModules.Counter)

// subscribe to event
CounterEvents.addListener(
  "onIncrement",
  res => console.log("onIncrement event", res)
)

NativeModules.Counter.increment()

```

Reference: https://teabreak.e-spres-oh.com/swift-in-react-native-the-ultimate-guide-part-1-modules-9bb8d054db03


--------------------------------------------------------------------------------------------------------
_11/13/2023 WIP_

## Goal

The goal is to implement our own library that will be used in Firefox iOS initially to solve the architecture problem we have in the app where we have a main ViewController which is handling too much logic and the MVVM pattern used in the rest of the app doesn’t solve this problem. We are looking into Redux where the information flows in only one direction also to solve many race conditions issues present on the app. 

The main idea is that information always only flows in one single direction. We don’t have communication between individual view controllers, we don’t have individual delegator callback blocks. Information flow is structured and set in one very specific way. It is important that actions are dispatched on a single thread and new states are processed sequentially. There should be only one global thread-safe instance of a store.


## Components

### Actions
Are a declarative way of describing a state change. Actions don’t contain any code, they are consumed by the store and forwarded to reducers. Reducers will handle the actions by implementing a different state change for each action. Are used to express intended state changes. Actions don’t contain functions. Instead, they provide information about the intended state change. For example, the user to be deleted in a `DeleteUser` action. 

### Middlewares
Middleares are responsible to produce state side effects or use dependencies. A good example of middleware are: API calls, access storage, or log events to Firebase. Every time an action is dispatched it should go through all middlewares together with a state. Based on that the middleware can (but doesn’t have to) dispatch a new action(s) asynchronously.

### Reducers
Provide pure functions, that based on the current action and the current app state, create a new app state. Reducers are the only place in which you should modify the application state. Reducers take the current application state and an action then return the new transformed application state. The best practice is to provide many small reducers that each handle a subset of your application state.

### State
**State** is a data structure (should always be a struct). You have only one data structure that defines the entire application state including the UI state and any model state you use in your app.

### Store
Stores your entire app state in the form of a single data structure. This state can only be modified by dispatching Actions to the store. Whenever the state of the store changes, the store will notify all observers.

### Store Subscribers
Store subscribers are types that are interested in receiving state updates from a store. Whenever the store updates its state it will notify all subscribers by calling the newState function on each. Ideally, most of the subscribers should only be interested in a tiny portion of the overall app state. It’s important to allow the possibility of subscribing only to the portion of the app state as important for the subscriber.

## App integration
### Redux implementation
The implementation is located in [BrowserKit/Sources/Redux](https://github.com/mozilla-mobile/firefox-ios/tree/main/BrowserKit/Sources/Redux).

## Usage in project
The architecture was first introduced in [ThemeSettings](https://github.com/mozilla-mobile/firefox-ios/tree/main/Client/Frontend/Settings/ThemeSettings)

### AppState
The app state is located at [GlobalState](https://github.com/mozilla-mobile/firefox-ios/tree/main/Client/Redux/GlobalState)
AppState contains an array of `ActiveScreenState` and the reducer handles two actions: `showScreen` which adds the screen passed in to the array and `closeScreen` which removes it. The implementation of ActiveScreenState's reducer loops through the active screens array with the current state and action and the reducer of this ScreenStateType that can handle that action will return a new state.

For every new screen that uses Redux we need to add a case to `AppScreenState` and `AppScreen` enums and implement the related case in each reducer.

![AppState](https://github.com/mozilla-mobile/firefox-ios/assets/18538058/8aa62183-f5b4-4af1-8fee-c208935f75ec)

### ViewState
Should always be a struct representing a model of the state needed by the view to represent the UI. 
It has the following requisite to implement
* Needs to conform to `ScreenState` and `Equatable`.
* Need to provide an initializer that builds the state from AppState like: `init(_ appState: AppState)`
* Includes the reducer implementation for the state like: `static let reducer: Reducer<Self> = { state, action in }` all the actions handled by the reducer should be added using switch-case and it will return a new state.


### Adding and dispatching actions to the store
### Handling side effects trough Middleware
### Getting store updates with new state



## Testing
In Redux architecture, middlewares is the only type of object allowed to perform side-effects, so it's the only place where the testability can be challenging. Too improve testability, the middleware should use as few external dependencies as possible. If it starts to use too many, consider splitting in smaller middlewares, this will also protect you against race conditions and other problems, will help with tests and make the middleware more reusable.
Also, all external dependencies should be injected in the initialiser, so during the tests you can replace them with mocks.

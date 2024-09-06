# How to Add Redux to a new place

### Introduction
So you want to add a Redux action and are unsure of what to do. Well, you've come to the right place! For a more comprehensive discussion of Redux in our application, take a look at this [bad boy](https://github.com/mozilla-mobile/firefox-ios/wiki/Redux). This page will only be concerned with the nitty gritty details of how to become the greatest Redux-master the world has every known... for your particular feature.

### Process Overview
To add a new Redux component, you'll need to do the following things:

1. Create an action
2. Create a state
3. Create a middleware (this is optional, depending on what you're implementing)
4. Add the required connections to turn your component into a fully operational battleship

Below, you'll find templates for the work that needs doing.

## Actions

The action 

```swift
final class ExampleAction: Action {
    override init(windowUUID: WindowUUID, actionType: any ActionType) {
        super.init(windowUUID: windowUUID, actionType: actionType)
    }
}

enum ExampleActionType: ActionType {
    case anExmapleActionForExample
}
```

## States

```swift
import Redux

struct ExampleState: ScreenState, Equatable {
    var windowUUID: WindowUUID
    var exampleProperty: Bool

    init(appState: AppState, uuid: WindowUUID) {
        guard let exampleState = store.state.screenState(
            ExampleState.self,
            for: .exampleFeature,
            window: uuid
        ) else {
            self.init(windowUUID: uuid)
            return
        }

        self.init(
            windowUUID: exampleState.windowUUID,
            exampleProperty: exampleState.exampleProperty
        )
    }

    init(windowUUID: WindowUUID) {
        self.init(
            windowUUID: windowUUID,
            exampleProperty: false
        )
    }

    private init(
        windowUUID: WindowUUID,
        exampleProperty: Bool
    ) {
        self.windowUUID = windowUUID
        self.exampleProperty = exampleProperty
    }

    static let reducer: Reducer<Self> = { state, action in
        guard action.windowUUID == .unavailable || action.windowUUID == state.windowUUID else { return state }

        switch action.actionType {
        case ExampleActionType.anExmapleActionForExample:
            return ExampleState(
                windowUUID: state.windowUUID,
                exampleProperty: true
            )
        default:
            return ExampleState(
                windowUUID: state.windowUUID,
                exampleProperty: false
            )
        }
    }
}
```

## Connections

### The View Controller
```swift
import Redux
class ExampleViewController: UIViewController, StoreSubscriber {
    typealias SubscriberStateType = ExampleState

    private var exampleState: ExampleState

    init() {
        subscribeToRedux()
    }

    deinit {
        unsubscribeFromRedux()
    }

    // MARK: - Redux
    func subscribeToRedux() {
        store.dispatch(
            ScreenAction(
                windowUUID: windowUUID,
                actionType: ScreenActionType.showScreen,
                screen: .exampleFeature
            )
        )

        let uuid = windowUUID
        store.subscribe(self, transform: {
            return $0.select({ appState in
                return ExampleState(appState: appState, uuid: uuid)
            })
        })
    }

    func unsubscribeFromRedux() {
        store.dispatch(
            ScreenAction(
                windowUUID: windowUUID,
                actionType: ScreenActionType.closeScreen,
                screen: .exampleFeature
            )
        )
    }

    func newState(state: ExampleState) {
        menuState = state
        // do stuff here
    }
}
```

### AppScreen
Add your feature to the `AppScreen` enum. Note that, generally, you can think of features as things that come on screen at some point, hence the terminology. But this is not exhaustive. Basically, at some point you need to register your feature with Redux, and this is how you define the feature to register.

```swift
enum AppScreen {
    ....
    case exampleFeature
    ....
}
```

### ActiveScreenState && ActiveScreenStates
You'll have to add your feature to the `AppScreenState` & `ActiveScreenStates` enums.
```swift
enum AppScreenState: Equatable {
    ...
    case exampleFeature(ExampleState)
    ...

    static let reducer: Reducer<Self> = { state, action in
        switch state {
        ...
        case .exampleFeature(let state):
            return .exampleFeature(ExampleState.reducer(state, action))
        ...
        
        }
    }

    var associatedAppScreen: AppScreen {
        switch self {
        ...
        case .exampleFeature: return .exampleFeature
        ...
        }
    }

    var windowUUID: WindowUUID? {
        switch self {
        ...
        case .exampleFeature(let state): return state.windowUUID
        ...
        }
    }
}
```

### ActiveScreenStates
You'll also have to add your feature to `ActiveScreenStates`s `updateActiveScreens` function so it knows what to return.
```swift
    private static func updateActiveScreens(action: Action, screens: [AppScreenState]) -> [AppScreenState] {
      
        switch action.actionType {
        ...
        case ScreenActionType.showScreen:
            let uuid = action.windowUUID
            switch action.screen {
            ...
            case .exampleFeature:
                screens.append(.exampleFeature(ExampleState(windowUUID: uuid)))
            ...
        default:
            return screens
        }

        return screens
    }
}
```

### AppState
You'll also need to add your feature in the `screenState`'s return in the `AppState` file.
```swift
    func screenState<S: ScreenState>(_ s: S.Type,
                                     for screen: AppScreen,
                                     window: WindowUUID?) -> S? {
        return activeScreens.screens
            .compactMap {
                switch ($0, screen) {
                ...
                case (.exampleFeature(let state), .exampleFeature): return state as? S
                ...
                }
```

## Middlewares (Optional)
To implement a middleware, you'll declare it in the following way.

```swift
import Redux

final class ExampleMiddleware {
    private let logger: Logger
    private let telemetry = ExampleTelemetry()

    init(logger: Logger = DefaultLogger.shared) {
        self.logger = logger
    }

    lazy var exampleProvider: Middleware<AppState> = { state, action in
        switch action.actionType {
        case ExampleActionType.anExampleActionForExample:
            self.telemetry.exampleActionActioned()
        default:
            break
        }
    }
}
```

### Middleware Connections
Once more in the `AppState` file, you'll need to come down and add your middleware to the middlewares portion of the store.
```swift
let store = Store(state: AppState(),
                  reducer: AppState.reducer,
                  middlewares: [
                    ...,
                    ExampleMiddleware().exampleProvider,
                    ...
                  ]
```




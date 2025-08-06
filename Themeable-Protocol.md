Conforming to Themeable and implementing the protocol requirements automatically helps your view subscribe to theme updates in the app (e.g. light mode, dark mode, private mode).
## How to use `Themeable`
### Step 1: Conform to `Themeable`

Your `UIViewController`- or `UIView`-inheriting type should conform to `Themeable`.

```swift
class MyViewController: UIViewController, Notifiable { 
	...
	init(notificationCenter: NotificationProtocol = NotificationCenter.default) {
            ...
            self.notificationCenter = notificationCenter
        }
}
```

Upon initialization of your type, you should also pass in a `NotificationProtocol`, which will be used by the `Themeable` `listenForThemeChanges()` method. A `NotificationProtocol` is a thin wrapper for `NotificationCenter.default` which allows unit tests to mock out the notification center.

### Step 2: Add the required properties
You will also need to add the protocol's required properties to your class:
```swift
var currentWindowUUID: WindowUUID?
var themeManager: ThemeManager
var themeListenerCancellable: Any?
```

Optionally, you may override the following properties, which already have default values of `false`:
```swift
var shouldUsePrivateOverride: Bool
var shouldBeInPrivateTheme: Bool
```

### Step 3: Add the required methods

Next, you will need to implement the `applyTheme()` method. In this method you should apply the current theme to the view hierarchy. For example:

```swift
public func applyTheme() {
	let theme = themeManager.getCurrentTheme(for: currentWindowUUID)
	
	titleLabel.textColor = theme.colors.textPrimary
	descriptionTextView.textColor = theme.colors.textSecondary
	descriptionTextView.backgroundColor = .clear
}
```

Use `applyTheme()` to setup apply the theme colors to any labels, buttons, background views, spinners, borders, shadows colors, etc.

### Step 4: Setup theme observation

And lastly, you need to set up the observers for theme changes.

You will normally call the following in a `UIViewController`'s `viewDidAppear` method, or a `UIView`'s `init` method. For example:

```swift
override public func viewDidLoad() {
	super.viewDidLoad()
	setupLayout()

	listenForThemeChanges(withNotificationCenter: notificationCenter)
	applyTheme()
}
```

> 📝 It is not necessary to remove the theme observer upon `deinit`.

### Step 5: Conform child views to `ThemeApplicable`

Views held inside a `Themeable` `UIViewController` should conform to the `ThemeApplicable` protocol, which also requires an `applyTheme()` method implementation.

When a theme update is posted to the `NotificationCenter`, these views will also automatically update to the new theme.

❗ The developer is responsible for calling `applyTheme()` once upon child view or cell initialization/configuration in order to set the correct starting theme.

## History of Themeable

As of the summer of 2025, the `Themeable` protocol's underlying implementation was updated to resolve Swift 6.0 strict concurrency errors related to under-specified protocol conformance. View controllers and views are now isolated to the main actor, so the compiler was not happy that the properties and methods of `Themeable` were not also explicitly isolated.

The previous implementation of `Themeable` used one of the older `NotificationCenter` `addObserver()` methods ([see the Apple docs](https://developer.apple.com/documentation/foundation/notificationcenter/addobserver(forname:object:queue:using:))), which required developers to remember to call `removeObserver()` before their class was deallocated. In practice, developers rarely remembered to do this, and when they did, it was not done correctly (e.g. calling `removeObserver()` on `self` instead of on the `themeObserver` property registered by the protocol).

The new implementation of `Themeable` no longer causes strict concurrency warnings for Swift 6.0, and it also does *not* require developers to remember to call `removeObserver()` when a listening type is deallocated.

>  📝  In the future, `Themeable`'s underlying implementation should be improved, especially for use with SwiftUI.

## Background Implementation Details

The old implementation of `Themeable` required developers to remember to remove the theme observer when the conforming class was deallocated. The new `Themeable` implementation has changed its underlying theme observer implementation to use the Combine variant of `addObserver()` ([see the Apple docs](https://developer.apple.com/documentation/combine/routing-notifications-to-combine-subscribers)). Now, a developer only has to store the publisher's `themeListenerCancellable` property and does not have to remember to remove the observer before the observing type is deallocated. The theme observation ends automatically when the parent type is deallocated and the `Cancellable` no longer holds a strong reference to the publisher.

You might also note that the `themeListenerCancellable` is an `Any` type instead of a `Cancellable`. This type erasure avoids developers having to import Combine in our view-related files.

## Multi-window on iPad

For some additional information about theming with multiwindow on iPad, please view the [Theming system](https://github.com/mozilla-mobile/firefox-ios/wiki/Theming-system#supporting-multiple-ipad-windows) Wiki page.
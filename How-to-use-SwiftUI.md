Currently, we cannot adopt SwiftUI universally across the project because Firefox still supports iOS 15. Many of the critical SwiftUI APIs that enable modern UI development were only introduced in iOS 16 and later. Since iOS 15 lacks these capabilities, relying exclusively on SwiftUI would either limit functionality or require extensive workarounds. Until we are able to drop support for iOS 15, we need to continue using a mix of UIKit and SwiftUI to ensure feature completeness and maintain compatibility for all supported versions.

## SwiftUI vs UIKit
When faced with the choice between SwiftUI and UIKit, refer to the attached decision tree diagram to determine the appropriate approach for your specific project needs.
![SwiftUI Decision Tree](https://github.com/mozilla-mobile/firefox-ios/assets/8919439/d8d2a196-9afb-4ce9-bb19-d1c667bd9fc4)

## Applicable Areas for SwiftUI Adoption
SwiftUI should be prioritized for:
* New Features & Screens with native components (Example: Any new settings screens or preference panel that aligns with the decision tree)
* UI Components with Minimal Refreshes (Example: Static screens such as About pages and settings sub-pages)
* Self-Contained Components (Example: Circular progress indicators, autofill message cards)
* Existing UIKit Components that we can refactor (Example: Alert modals, bottom sheets, and simple lists)
* Refactoring Current Views
    * Only if:
        * UX is aligned with existing flows.
        * Accessibility (VoiceOver, text scaling) is fully supported.
        * Refactoring does not introduce instability and improves maintainability.
        * Works well with our app flow and does not introduce frequent refreshes.

## Areas Where UIKit Should Be Retained
SwiftUI should not be used in areas requiring:
* Frequent UI Updates & Refreshes
    * Views that update often, such as real-time data displays, should remain in UIKit.
* Highly Customized UI Components
    * Components that require deep customization beyond SwiftUI’s capabilities should stay in UIKit.
* Accessibility Constraints
    * If full accessibility (VoiceOver, Dynamic Type, etc.) is not easily achievable in SwiftUI, UIKit should be used.

## Tips and tricks
### Themening
Theming should utilize @Environment(\.themeManager) from EnvironmentValues. For more details see [Themeing: SwiftUI View](https://github.com/mozilla-mobile/firefox-ios/wiki/Theming-system#b-swiftui-view)

### Localization
If a string should be included in our localization process use `Text("Example string")` to exclude it (e.g. in previews) used `Text(verbatim: "Example string")` instead.
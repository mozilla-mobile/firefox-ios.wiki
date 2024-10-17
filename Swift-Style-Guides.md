This page is a work in progress.
Many of the style rules we follow are covered by Swiftlint and we are working on adding more.

Some rules we've worked out we all like: 

 * Selectors: `#selector(ClassName.methodName)` is clearer than `#selector(methodName)`.
 * Type inference: `.white` is better than `UIColor.white`.
 * Only use `self` if required.
 * Always use an explicit `return`. As a team, we voted against enabling [implicit_return](https://realm.github.io/SwiftLint/implicit_return.html) for swiftlint.
* Use `final` for classes that are not designed to be subclassed. This allows for compiler optimizations and clarifies the intent regarding the class's use and inheritance. It's a good practice to default to `final` and only remove it when you explicitly need subclassing. [More on this here](https://github.com/swiftlang/swift/blob/main/docs/OptimizationTips.rst#advice-use-final-when-you-know-the-declaration-does-not-need-to-be-overridden).
* When creating font types for our UI elements, use `FXFontStyles` to specify the font instead of calling directly `DefaultDynamicFontHelper`. 
* When working with switch statements, make sure to add an extra line between cases for easier readability.
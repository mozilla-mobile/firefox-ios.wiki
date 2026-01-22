# iOS XCUI Test Test Automation Efficiency (TAE) Architecture
## Overview
Our automation framework for Firefox iOS has evolved from a monolithic, screen-graph-based structure (MappaMundi) toward a modular Page Object Model (POM) combined with a Navigation Registry. This refactor improves maintainability, readability, reduces flakiness, and enables observability.

This guide is designed to get started quickly with writing automated tests. By the end of this guide, you will understand how to create locators, build page objects, write tests, and follow best practices for test automation.

## Why the Refactor?
1. **Maintainability**: Decouples screens and transitions for modularity.  Each screen is independent, making it easier to update when the UI changes.
2. **Readability**: Abstraction through POM improves clarity and reduces selector duplication.  Tests become more readable and easier to understand.
3. **Performance and Stability**: Centralized waits and stabilization utilities reduce test flakiness and improve reliability. 
4. **Observability Ready**: Prepares for metrics, reporting, and AI-based test classifications to better understand test results and failures.

## Architecture Overview
The TAE (Test Automation Efficiency) framework is built on a **Modular Page Object Model (POM)**. This architecture separates the **intent** of the test from the **implementation** of the UI.

❌ **Legacy Approach (Non-TAE)**

**The Problem**: The test is "noisy." It is filled with `AccessibilityIdentifiers`, manual waits (`mozWaitForElement`), and direct interactions with `app.tables.cells`. If the UI hierarchy changes, this test (and every other test like it) will break.

<img width="817" height="487" alt="Screenshot 2026-01-22 at 10 55 55" src="https://github.com/user-attachments/assets/a81b4071-b326-49bf-adb7-a7f2bcb4f13a" />

✅ TAE Approach

**The Benefit**: The test focuses on the **User Journey**. We use Page Objects (`toolbarScreen`, `settingScreen`) to hide the complexity. The test is readable, maintainable, and stable.

<img width="809" height="421" alt="Screenshot 2026-01-22 at 10 57 10" src="https://github.com/user-attachments/assets/cfc597e0-c413-4cad-bcd2-0c0ab28f18b9" />

**Key Structural Components**

To achieve the clean code seen above, the framework is organized into specific layers. Each layer has a single responsibility:

<pre>
XCUITest/
   |-- PageScreens
   |	|-- HistoryScreen.swift
   |	|-- LibraryScreen.swift
   |	|-- ……
   |-- Selectors
   |	|-- SelectorShortcuts.swift
   |	|-- SelectorHelper.swift
   |        |-- HistorySelectors.swift
   |	|-- LibrarySelectors.swift
   |-- Utils
   |        |-- FxUserState.swift
   |	|-- NavigationRegistry.swift
   |	|-- registerLibraryPanelNavigation.swift
   |	|-- …….
   |	|-- FxScreenGraph.swift
   |-- PrivateBrowsingTests.swift
   |-- ……..
</pre>

### Key components
* **Page Screens**: Represents a specific UI view. It contains the logic for how to interact with that screen (e.g., `tapSettings()`) and how to verify it (e.g., `assertButtonExists()`).
* **Selectors**: Centralizes element lookups. This separates the "What" from the "How." We use `SelectorShortcuts` to keep definitions readable.
* **Utils**: Contains the "Engine" of the framework, including the **Navigation Registry** (handling screen transitions) and **User State** (managing settings/logins).
* **Test Files**: The high-level scripts that orchestrate the Page Objects to validate a feature.

### How the Layers Interact
1. **Tests** call **Page Screen** to perform actions.
2. **Page Screens** use **Selectors** to find elements.
3. **Selectors** use **SelectorHelper** to translate identifiers into real `XCUIElements`

# Understanding Selectors
## What is a selector?
A selector is a data object that describes how to find a UI element in your application. It contains information about the element type, its identifier, and additional metadata like description and grouping.
Think of a selector as a recipe for finding an element. Instead of manually searching for an element every time, you define the selector once and reuse it across your tests.

## SelectorHelper: The Engine
The SelectorHelper is the core utility that powers all element lookups in your Page Object Model architecture. It defines how a Selector is translated into a real XCUIElement or XCUIElementQuery.
SelectorHelper implements the logic behind different strategies, such as:
* buttonById - Find a button by its accessibility identifier
* staticTextByLabel - Find static text by its label
* anyById - Find any element type by its accessibility identifier
* predicate - Use custom NSPredicate for complex queries
This design keeps your element definitions completely declarative. Tests and Screens never need to know if something is a button, cell, or static text. SelectorHelper handles that translation and ensures that all waits and queries behave consistently.

## SelectorShortcuts.swift: The developer API
The SelectorShortcuts file builds on top of SelectorHelper and acts as the developer-friendly layer for defining selectors. It provides a rich set of static helper methods that make defining selectors fast, readable, and consistent.
Common shortcut methods include:
* buttonByLabel() - Find a button by its visible label
* buttonById() - Find a button by its accessibility identifier
* switchById() - Find a toggle switch by its identifier
* navigationBarByTitle() - Find a navigation bar by its title
* anyIdOrLabel() - Find any element by identifier or label
* textFieldById() - Find a text field by its identifier

💡 Tip: Always use shortcuts instead of writing raw predicates. They are more maintainable and consistent.

### Why use Selector Strategy?
1. **Consistency Across Tests**: All tests use the same locator strategy for the same elements, reducing discrepancies and making tests more reliable.
2. **Maintainability**: When UI identifiers or element types change, you only need to update the shortcut definition in one place rather than hunting through dozens of test files.
3. **Readability**: Compare these two approaches:

Without shortcuts:

<img width="1076" height="194" alt="Screenshot 2026-01-16 at 10 58 08" src="https://github.com/user-attachments/assets/a1b7ab37-65be-4d13-8a6d-adacaddb4cb4" />

With shortcuts:

<img width="824" height="82" alt="Screenshot 2026-01-16 at 11 01 17" src="https://github.com/user-attachments/assets/be7de28c-5716-4138-9fc0-83422e8735cb" />

The shortcut version is self-documenting and much easier to understand. For example, when we define this kind of shortcut

<img width="1118" height="370" alt="Screenshot 2026-01-16 at 11 03 56" src="https://github.com/user-attachments/assets/c7a4f86f-80b0-47e3-a537-f55f7b046e31" />

Then, in the Selector class, we can use it in this way

<img width="999" height="186" alt="Screenshot 2026-01-16 at 11 04 24" src="https://github.com/user-attachments/assets/1a65a56e-4dd3-45a2-bf58-fdf7e9b17af8" />

When the original test used: `app.staticTexts["No passwords found"])`

4. **Type Safety and Grouping**: Each selector includes metadata like description and groups, making it easier to organize, search, and document UI elements.
5. **Reduced Boilerplate**: Common patterns (finding by ID, label, or predicate) are abstracted into simple method calls, reducing code duplication.

### Creating new Shortcuts

<img width="952" height="639" alt="Screenshot 2026-01-16 at 11 06 36" src="https://github.com/user-attachments/assets/e6061863-a00d-4271-bf18-801ecb73d82d" />

For the available Shortcut Methods see the appendix of this document.

# How to create Selectors
## Step by step guide
Creating selectors involves three main steps: finding the accessibility identifier, defining the selector, and using it in a page object.

**Step 1: Find the Accessibility Identifier**
Before you can create a selector, you need to know the accessibility identifier of the element you want to interact with. There are several ways to find this:
1. **Using Xcode Accessibility Inspector**:
   Open Xcode and run the app on a simulator or device. Go to Xcode menu → Open Developer Tool → Accessibility Inspector. Use the inspector   
   to hover over elements and see their accessibility identifiers.
2. **Check the Source Code**:
   Look in the app's source code for AccessibilityIdentifiers. Most teams maintain a centralized file (e.g., AccessibilityIdentifiers.swift)  
   that lists all identifiers.
3. **Ask the Developer**:
   If an element doesn't have an accessibility identifier, work with developers to add one. Good accessibility identifiers are essential for 
   robust test automation.

⚠️ Important: Accessibility identifiers should be unique, descriptive, and stable across app versions. Avoid using generated IDs or labels that change frequently.

**Step 2: Define the Selector**
Once you have the accessibility identifier, create a selector file for your screen. Follow this structure:

**Example: ToolbarSelectors.swift**
<pre>
import XCTest

// Define the Selectors names
protocol ToolbarSelectorsSet { 
    	var TABS_BUTTON: Selector { get }
	var URL_BAR: Selector { get }
	var MENU_BUTTON: Selector { get }
}

struct ToolbarSelectors: ToolbarSelectorsSet {
    private enum IDs { // Define the variables containing the Accessibility Identifiers and labels names
        static let tabsButton = AccessibilityIdentifiers.Toolbar.tabsButton
	static let urlBar = AccessibilityIdentifiers.Toolbar.urlBar
	static let menuButton = AccessibilityIdentifiers.Toolbar.menuButton
    }

// Define the Selectors using the proper shortcut
    let TABS_BUTTON = Selector.buttonId(
        IDs.tabsButton,
        description: "Toolbar tabs button",
        groups: ["toolbar"]
    )

    let URL_BAR = Selector.textFieldById(
        IDs.urlBar,
        description: "URL bar text field",
        groups: ["toolbar"]
    )

    let MENU_BUTTON = Selector.buttonId(
        IDs.menuButton,
        description: "MAin menu button",
        groups: ["toolbar"]
    )
}
</pre>

Use best practices
* Use Descriptive Names
* Always Include Meaningful Descriptions
* Use Groups for Organization

**Understanding the Selector Structure**
* **Protocol (ToolbarSelectorsSet)**: Defines the contract for what selectors are available. This allows for easy mocking in tests.
* **Private enum IDs**: Centralizes the accessibility identifier strings. This makes it easy to update if identifiers change.
* **Selector properties (TABS_BUTTON, etc.)**: The actual selector definitions using shortcuts from SelectorShortcuts.
* **Description**: A human-readable description for debugging and error messages.
* **Groups**: Optional tags for organizing and filtering selectors (useful for reporting).

## Choosing the Right Selector Type
Different UI elements require different selector types. Here's a quick reference:
* **Buttons**: buttonById() or buttonByLabel()
* **Text Fields**: textFieldById()
* **Switches/Toggles**: switchById()
* **Static Text**: staticTextByLabel()
* **Navigation Bar**: navigationBarByTitle()
* **Table Cells**: cellById()
* **Any Element**: anyById() or anyIdOrLabel() (use when element type might change)

💡 Tip: Prefer using specific types (button, textField, etc.) over generic ones (any) when possible. This makes your tests more robust to UI changes.

# Building Page Object
## What is a Page Object
A Page Object is a class that encapsulates all the interactions with a specific screen in your application. It provides methods for actions (tap, type, swipe) and assertions (verify element exists, check text content).
Think of a Page Object as a remote control for your screen. Instead of manually finding and clicking buttons, you call methods like `tapTabsButton()` or `assertMenuButtonExists()`.

## Creating a Page Object
Here's how to create a page object for the Toolbar screen:

<pre>
import XCTest

// Define the Screen class
final class ToolbarScreen {        
    private let app: XCUIApplication
    private let sel: ToolbarSelectorsSet

//Init the class
    init(app: XCUIApplication, selectors: ToolbarSelectorsSet = ToolbarSelectors()) {
        self.app = app
        self.sel = selectors
    }   

// MARK: Actions
// Define the functions that interacts with the UI using the selectors and the BaseTestCase methods

    func assertTabsButtonExists(timeout: TimeInterval = TIMEOUT) {
        let btn = sel.TABS_BUTTON.element(in: app)
        BaseTestCase().mozWaitForElementToExist(btn, timeout: timeout)
    }

   func typeInURLBar(_ text: String, timeout: TimeInterval = TIMEOUT) {
        let field = sel.URL_BAR.element(in: app)
        BaseTestCase().mozWaitForElementToExist(field, timeout: timeout)
        field.tap()
        field.typeText(text)
    }

   func tapMenuButton(timeout: TimeInterval = TIMEOUT) {
        let btn = sel.MENU_BUTTON.element(in: app)
        BaseTestCase().mozWaitForElementToExist(btn, timeout: timeout)
        btn.tap()
    }

   // MARK: Assertions

   func assertTabsButtonExists(timeout: TimeInterval = TIMEOUT) {
        let btn = sel.TABS_BUTTON.element(in: app)
        BaseTestCase().mozWaitForElementToExist(btn, timeout: timeout)
    }
    
    func assertURLBarContains(_ text: String, timeout: TimeInterval = TIMEOUT) {
        let field = sel.URL_BAR.element(in: app)
        BaseTestCase().mozWaitForElementToExist(field, timeout: timeout)
        XCTAssertTrue(field.value as? String ?? "").contains(text)
    }
}
</pre>

## Page Object Best Practice
1. **Separate Actions from Assertions**: Use MARK comments to group related methods.
2. **Always Wait for Elements**: Use _mozWaitForElementToExist_ before interacting with elements to reduce flakiness.
3. **Use Descriptive Method Names**: Method names should clearly describe what they do (e.g., _tapTabsButton_ instead of tap).
4. **Keep Page Objects Focused**: Each page object should represent a single screen or component.
5. **Make Timeouts Configurable**: Allow custom timeouts for slow operations while using sensible defaults.

# Naming Conventions
Consistent naming conventions are crucial for maintainability and team collaboration. Here are the standards we follow.

## Test File Naming
**Format**: FeatureTests.swift or FeatureNameTests.swift
**Examples**: PrivateBrowsingTests.swift, BookmarksTests.swift, TabTrayTests.swift
**Use PascalCase**: Each word starts with a capital letter.
**Be Descriptive**: The file name should clearly indicate what feature it tests.

## Test Method Naming
Test method names should follow the pattern: **test_ActionOrScenario_ExpectedResult**
* **Start with test_**: This is required by XCTest to recognize it as a test method.
* **Use Underscores**: Separate words with underscores for better readability.
* **Be Specific**: Describe what the test does and what it expects.
* **Avoid Generic Names**: Don't use names like test_Feature or test_Scenario1.

## Selectors and Page Object Naming
* **Selector Constants**: Use UPPER_SNAKE_CASE for selector properties (e.g., TABS_BUTTON, URL_BAR).
* **Page Object Classes**: Use PascalCase with 'Screen' suffix (e.g., ToolbarScreen, BookmarksScreen).
* **Selector Files**: Match the page object name with 'Selectors' suffix (e.g., ToolbarSelectors.swift).
* **Method Names**: Use camelCase starting with a verb (e.g., tapTabsButton, assertMenuButtonExists).

## Test Structure: Arrange-Act-Assert
Good tests follow the AAA pattern:
1. **Arrange**: Set up the initial state and verify preconditions.
2. **Act**: Perform the action you want to test.
3. **Assert**: Verify that the expected outcome occurred.
Using comments to mark these sections makes your tests easier to read and understand.

# Best practices and Tips
## General Best Practices
* **One Assertion Per Test (When Possible)**: Tests should verify one thing. This makes failures easier to diagnose.
* **Tests Should Be Independent**: Each test should be able to run in any order without depending on other tests.
* **Use setUp and tearDown**: Initialize common objects in setUp() and clean up in tearDown().
* **Keep Tests Fast**: Minimize unnecessary waits and navigation. Fast tests = faster feedback.
* **Don't Use Sleep**: Never use sleep() or hardcoded delays. Always use proper waits like mozWaitForElementToExist.
* **Write Descriptive Failure Messages**: Custom assertion messages help identify failures quickly.
* **Test Happy Paths and Edge Cases**: Cover both normal workflows and error scenarios.
* **Review and Refactor**: Regularly review tests for duplication and opportunities to improve.

## Common Pitfalls to avoid
* **Hardcoding Delays**: Using sleep() makes tests slow and unreliable. Use proper waits instead.
* **Brittle Selectors**: Using text labels that change frequently or generated IDs makes tests fragile.
* **Overly Complex Tests**: Tests that do too much are hard to debug when they fail.
Duplicate Code: Not using page objects leads to duplicated selectors and logic across tests.
* **Ignoring Flaky Tests**: Address flakiness immediately. Flaky tests reduce confidence in your test suite.
* **Not Using Version Control**: Always commit your tests and selectors to version control.

# Appendix
## Available Shortcut Methods
**By Identifier (ID)**
<pre>
- anyId(_ id:) - Finds any element type with the specified identifier.
- buttonId(_ id:) - Finds  button with the specified ident.
- staticTextId(_ id:) - Finds static text with the specified identifier.
- textFieldId(_ id:) - Finds a text field with the specified identifier.
- imageId(_ id:) - Finds an image with the specified identifier.
- switchById(_ id:) - Finds a switch/toggle with the specified identifier.
- tableCellById(_ id:) - Finds a table cell with the specified identifier.
- cellById(_ id:) - Finds a generic cell with the specified identifier.
- linkById(_ id:) - Finds a link with the specified identifier.
- navigationBarId(_ id:) - Finds a navigation bar with the specified identifier.
- searchFieldById(_ id:) - Finds a search field with the specified identifier.
</pre>

**By Label (Text Content)**
<pre>
- staticTextByLabel(_ label:) - Finds static text matching the exact label.
- buttonByLabel(_ label:) - Find  a button by its label or identifier.
- cellByLabel(_ label:) - Finds a cell by its label.
- tableCellByLabel(_ label:) - Finds a table cell by its label or identifier.
- linkStaticTextByLabel(_ label:) - Finds static text within a link by exact label.
- navigationBarByTitle(_ label:) - Finds a navigation bar by its title (identifier or label)
</pre>

**By ID or Label (Flexible)**
<pre>
- anyIdOrLabel(_ value:) - Finds any element matching identifier OR label.
- buttonIdOrLabel(_ value:) - Find  a button matching identifier OR label.
- switchByIdOrLabel(_ value:) - Finds a switch matching identifier OR label.
</pre>

**Partial Text Matching**
<pre>
- staticTextLabelContains(_ text:) - Finds static text where the label contains the specified text.
- cellStaticTextLabelContains(_ text:) - Finds static text in cells containing the specified text (case-insensitive).
- buttonLabelContains(_ text:) - Finds a button whose label contains the specified text (case-insensitive).
</pre>

**Specialized Shortcuts**
<pre>
- collectionViewIdOrLabel(_ value:) - Finds a collection view by identifier or label.
- tableIdOrLabel(_ value:) - Finds a table by identifier or label.
- firstTable( ) - Finds the first table in the view hierarchy.
- tableFirstMatch( ) - Returns a first match strategy for tables.
- tableOtherById(_ id:) - Finds an "other" element within tables by identifier.
- webViewOtherByLabel(_ label:) - Finds an "other" element in web views by label or identifier.
- alertByTitle(_ title:) - Finds an alert containing the specified title (case-insensitive).
- springboardPasscodeField( ) - Finds the system passcode field on the springboard.
</pre>
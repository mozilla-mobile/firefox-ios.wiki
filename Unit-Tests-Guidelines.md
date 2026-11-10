Unit tests help ensure that individual pieces of code work correctly, improve reliability, and allow safe refactoring. The following guidelines cover common practices to follow while writing unit tests in our project. Please visit our other [unit test wiki](https://github.com/mozilla-mobile/firefox-ios/wiki/Why-and-how-to-write-unit-tests) prior to reading this one as it gives a more foundational overview.

# General checklist
When creating a PR or writing tests, here are some questions to ask yourself and guidelines to follow:

**Created a View Controller class?**
At a minimum check for memory leaks

**Created a Coordinator class?**
At a minimum check for router presentation calls and ensuring the coordinator gets deinit properly (as well as removed from the parent coordinator). Leaks testing can also be done here.

**Created Redux architecture?** 
Add state tests, middleware tests, dependencies that lives in the middleware

**Fixed a bug?** 
Write tests for it that fails without your change and passes with your change (depending on the urgency, case by case basis)

**Have you used Xcode Tooling to confirm if you are merging in valuable tests?** Run tests repeatedly, check code coverage (see more about [xcode testing tools](https://cyndichin.github.io/blog/xcodetestingtools)).

# Guidelines
## 1. Setup/Teardown
Proper setup and teardown methods ensure that each test starts with a clean environment and doesn't affect other tests.

### Do:
Use setup to initialize test data common to multiple tests.
Use teardown to clean up or reset shared resources so that tests are independent. For teardown, ensure that we cleanup operations before calling the superclass’s cleanup method. 

🔥 Note: In terms of order, tear things down in opposite / reverse order from how it was set up. This avoids dangling references or unexpected side effects. In the example below, if the subject under test (sut) depends on something, it should be destroyed before that dependency disappears.

```swift
override func setUp() {
    super.setUp()
    // Initialize common resources, e.g., mock services, test data
    apiClient = MockAPIClient()
    database = InMemoryDatabase()
    sut = MyService(apiClient: apiClient, database: database)
}

override func tearDown() {
   // Clean up after each test, e.g., release mocks, reset state
   sut = nil
   database = nil
   apiClient = nil
   super.tearDown()
}
```
### Avoid:
Sharing mutable state between tests without proper isolation. Complex setup methods that make it difficult to understand the test. Keep setup simple and focused and call super class teardown method last. 

## 2. Choosing Assertions
Assertions verify that the result of the code under test is as expected. Choose more meaningful and specific assertions for readability.

### Do:

Use specific assertions to make tests readable and add meaningful failure messages if it provides additional clarity.

```swift
XCTAssertEqual(user.age, 30)
XCTAssertTrue(isValid)

let unwrappedValue = try XCTUnwrap(optionalValue)
XCTAssertEqual(unwrappedValue, "expected value")
```
### Avoid:
Using generic assertions like XCTAssertTrue without meaningful messages or context.

```swift
XCTAssertTrue(user.age == 30)
XCTAssertEqual(isValid, true)

let unwrappedValue = optionalValue!
XCTAssertEqual(unwrappedValue, "expected value")
```

## 3. Forced Unwrapping
Swift’s forced unwrapping (!) can lead to runtime crashes which can disturb our workflow when running test suites.

### Do:
Use optional bindings (if let, guard let) to safely unwrap optionals. 

```swift
guard let unwrappedValue = optionalValue else {
    XCTFail("Optional value should not be nil")
    return
}
XCTAssertEqual(unwrappedValue.description, "Hello")
```

### Avoid:
Force-unwrapping optionals in tests, which can lead to tests crashing if the value is nil rather than failing gracefully.

```swift
XCTAssertNotNil(optionalVal)
XCTAssertEqual(optionalVal!.description, "Hello")
```

## 4. Mocking External Dependencies
When testing units that interact with external services, databases, or APIs, mocks or stubs should be used to simulate these interactions. See [more](https://github.com/mozilla-mobile/firefox-ios/wiki/Why-and-how-to-write-unit-tests) in our other unit test wiki.

### Do:
Mock external services or APIs to isolate the code under test.

```swift
class MockService: Service {
    func fetchData() -> Data {
        return Data()  // Return mock data
    }
}

func testViewModel_WithMockService() {
    let mockService = MockService()
    let viewModel = ViewModel(service: mockService)
    
    XCTAssertEqual(viewModel.data.count, 0)  // Test logic using mock service
}
```
### Avoid:
Testing real APIs, databases, or other external dependencies in unit tests (this belongs in integration tests).

```swift
func testViewModel_WithRealService() {
    let realService = RealService()  // Avoid using real services in unit tests
    let viewModel = ViewModel(service: realService)
    
    XCTAssertEqual(viewModel.data.count, 0)  // Unreliable test depending on external service
}
```

## 5. Testing with DispatchQueue
Flaky unit tests can often result from asynchronous code. When testing asynchronous code, `XCTestExpectation` might take longer to be fulfilled than anticipated on the CI pipeline, leading to test failures. One way to make tests more reliable is by converting them to synchronous tests using a `DispatchQueueInterface`. This approach is mostly used in the case of calls to `DispatchQueue`, such as `DispatchQueue.main.async`, but it can also accommodate custom queues. Below are the steps to implement this method:

#### Step 1: Modify Production Code
In your production code, replace the concrete `DispatchQueue` type with a `DispatchQueueInterface`. Use dependency injection to pass in the appropriate queue. For example, you can define the queue as a parameter with a default value, like `DispatchQueue.main`, ensuring that the production code functionality remains unchanged.
```swift
Class Example {
    public func exampleFunction(queue: DispatchQueueInterface = DispatchQueue.main) {
        queue.async {
            // Do async work on the main queue
        }
    } 
}  
```

#### Step 2: Mock the Dispatch Queue in Tests
In your tests, pass a `MockDispatchQueue` to replace the default `DispatchQueue.main`. Since `MockDispatchQueue` does not execute asynchronous code, the test will run quickly and reliably.
```swift
    let mockQueue = MockDispatchQueue()
    func testExample() {
        let subject = Example()
        subject.exampleFunction(queue: mockQueue)
        // Assert test results
    }
```

## 6. Testing with the Store
When testing components that interact with the Redux global store, tests should ensure that the setup and teardown of the store are correctly handled.

### Do:
The test class should conform to the `StoreTestUtility` protocol. Feel free to use the `StoreTestUtilityHelper` to help setup and teardown. See [PR](https://github.com/mozilla-mobile/firefox-ios/pull/22172/files#diff-093f9a9ec9dfa13bd569f4e98c48c5fbcf2ad5092fb6f9422be57c5f6ed51200) with example of using the store to test.

```swift
class MyTest: XCTestCase, StoreTestUtility {
    let storeUtilityHelper = StoreTestUtilityHelper()

    override func setUp() {
        super.setUp()
        setupTestingStore()
    }

    override func tearDown() {
        resetTestingStore()
        super.tearDown()
    }
}
```

### Avoid:
Not using the protocol and not having the compile errors where we require the store to be reset. By not resetting the store, there may be side effects for other tests that rely on the store and other middlewares. Our tests should be isolated and therefore, cleanup the state of the store to be what it was originally.

### Mocking the Store
When testing interactions with the store, you often don't need the actual store. If you just want to confirm that your code is calling the store as expected you can use `MockStoreForMiddleware`.

`MockStoreForMiddleware` allows you to test that your middleware is dispatching the actions you expect when you expect them.
```swift
class MockStoreForMiddleware<State: StateType>: DefaultDispatchStore {
    var dispatchedActions: [Redux.Action] = []
    var dispatchCalled: (()-> Void)?
    ...
    func dispatch(_ action: Redux.Action) {
        var dispatchActions = dispatchCalled.withActions
        dispatchActions.append(action)

        dispatchCalled = (dispatchCalled.numberOfTimes + 1, dispatchActions)
        dispatchCalledCompletion()
    }
}
```
**dispatchedActions** records all actions dispatched to the mock store. Check this property to ensure that your middleware correctly dispatches the right action(s), and the right count of actions, in response to a given action.

**dispatchCalled** is called every time an action is dispatched to the mock store. Used to confirm that a dispatched action completed. This is useful when the middleware is making an asynchronous call and we want to wait for an expectation to be fulfilled.

In `StoreTestUtilityHelper` you can use `setupTestingStore(with mockStore: any DefaultDispatchStore<AppState>)` to set up a mock store. You will still want to reset the testing store in the teardown by calling `resetTestingStore`

Example test using `MockStoreForMiddleware`:
```swift
    func exampleTest() {
        let subject = ExampleMiddleware()
        let action = ExampleAction(windowUUID: .XCTestDefaultUUID, actionType: ExampleActionType.typeUnderTest)
        let expectation = XCTestExpectation(description: "Example action typeUnderTest dispatched")

        mockStore.dispatchCalledCompletion = {
            expectation.fulfill()
        }

        subject.functionUnderTest()

        wait(for: [expectation])

        let actionCalled = try XCTUnwrap(mockStore.dispatchedActions.first as? ExampleAction)
        let actionType = try XCTUnwrap(actionCalled.actionType as? ExampleActionType)

        XCTAssertEqual(mockStore.dispatchedActions.count, 1)
        XCTAssertEqual(actionType, ExampleAction.ExampleAction) 
        XCTAssertEqual(actionCalled.typeUnderTest.count, 3)
    }
```

#### What else?
* It doesn't end with testing dispatch! You can validate any store functionality you want! ✨
* You can expand the existing mock if needed or add a new mock to fit your needs, just follow a similar pattern.

## 7. Testing with Dates
Using concrete Date values can lead to flaky or brittle tests, especially if they depend on the current date/time (i.e. `Date()`) or compare time intervals. A better approach is to abstract time using dependency injection or test doubles (e.g., mocks, stubs). 

### Do:

Pass in dates so that the caller has full control and can guarantee that our test with the same input date will always produce the same output. 

```swift
func greeting(for date: Date) -> String {
    let hour = Calendar.current.component(.hour, from: date)

    switch hour {
    case 0..<12:
        return "Good morning"
    case 12..<18:
        return "Good afternoon"
    default:
        return "Good evening"
    }
}
```

### Avoid:
Calling Date() directly in logic you intend to test. Keep it in outside logic layers to ensure test predictability.

```swift
func greeting() -> String {
    let now = Date()
    let hour = Calendar.current.component(.hour, from: now)

    switch hour {
    case 0..<12:
        return "Good morning"
    case 12..<18:
        return "Good afternoon"
    default:
        return "Good evening"
    }
}
```

When writing tests, we also want to use a specific test dates and avoid relying on `Date()` in general. If we want to test in different time zones, it should be intentional.  

## 8. Testing with URLs
In some tests, we have inconsistencies in which URL we want to test with. In general, we want to default to the following. 

### Do:
Use `URL(string: "https://www.example.com")!` when testing with a dummy url. 

### Avoid:
Using inconsistent and random URLs when the default one above suffices.

## 9. Testing Errors in Async Context

When testing async functions that throw, hand-written do/catch blocks can be repetitive and inconsistent, especially when testing with non-Equatable types. Instead, use shared helpers to:

* Assert that a specific non-Equatable error type is thrown
* Assert that a specific Equatable error value is thrown
* Optionally inspect associated values on the error

These helpers are defined in our test utilities (see [PR #31038](https://github.com/mozilla-mobile/firefox-ios/pull/31038)).

* assertAsyncThrows(ofType:_:)
* assertAsyncThrowsEqual(_:_:)

### Do:

Use `assertAsyncThrowsEqual` when the error type is `Equatable` and you care about the exact value.

```swift
enum NetworkError: Error, Equatable {
    case offline
    case invalidStatus(Int)
}

func loadData() async throws -> String {
    throw NetworkError.offline
}

func test_loadData_throwsOffline() async {
    await assertAsyncThrowsEqual(NetworkError.offline) {
        _ = try await loadData()
    }
}
```

Use `assertAsyncThrows(ofType:verify:)` when you want to assert the type and then inspect details (like associated values).

```swift
func alwaysBadStatus() async throws -> String {
    throw NetworkError.invalidStatus(500)
}

func test_loadData_throwsInvalidStatus500() async {
    await assertAsyncThrows(ofType: NetworkError.self) {
        _ = try await alwaysBadStatus()
    } verify: { error in
        guard case .invalidStatus(let code) = error else {
            XCTFail("Expected invalidStatus error")
            return
        }
        XCTAssertEqual(code, 500)
    }
}
```

This keeps tests:

* Focused on behavior rather than do/catch boilerplate
* Consistent in how they assert thrown errors
* Easier to scan and maintain

**Avoid:**

Writing ad-hoc do/catch blocks in each test to validate errors or making errors Equatable just for testing.

```swift
// Avoid:
func test_loadData_manualDoCatch() async {
    do {
        _ = try await loadData()
        XCTFail("Expected error")
    } catch let error as NetworkError {
        XCTAssertEqual(error, .offline)
    } catch {
        XCTFail("Unexpected error: \(error)")
    }
}
```

Overall, we prefer the shared helpers instead of repeating error handling logic in every async test.

## 10. Testing with Locale

Using `Locale.current` or `Locale.preferredLanguages` directly in logic makes tests brittle and environment-dependent. Tests can start failing (or silently changing behavior) based on the developer’s machine, CI configuration, or device language/region.

Instead, we introduce a `LocaleProvider` abstraction (see [PR #31018](https://github.com/mozilla-mobile/firefox-ios/pull/31018)) so that code can depend on an interface and tests can control locale explicitly.

### Do:

Inject a `LocaleProvider` into logic that depends on locale, and use `SystemLocaleProvider` in production.

```swift
final class GreetingService {
    private let localeProvider: LocaleProvider

    init(localeProvider: LocaleProvider = SystemLocaleProvider()) {
        self.localeProvider = localeProvider
    }

    func greeting() -> String {
        switch localeProvider.localeRegionCode {
        case "FR":
            return "Bonjour"
        case "JP":
            return "こんにちは"
        default:
            return "Hello"
        }
    }
}
```

In tests, use `MockLocaleProvider` to control the locale:

```swift
func test_greeting_usesFrenchForFRRegion() {
    // Given
    let mockLocaleProvider = MockLocaleProvider(
        current: Locale(identifier: "fr-FR"),
        preferredLanguages: ["fr-FR"],
        localeRegionCode: "FR"
    )
    let service = GreetingService(localeProvider: mockLocaleProvider)

    // When
    let result = service.greeting()

    // Then
    XCTAssertEqual(result, "Bonjour")
}
```

This makes locale-dependent behavior:

* Deterministic (tests always run with the same locale)
* Easy to extend (add new region/language behavior)
* Centralized (all platform locale usage goes through SystemLocaleProvider)

### Avoid:
Calling `Locale.current`, `Locale.preferredLanguages`, or `Locale.current.regionCode` directly inside logic that you intend to test.

```swift
// Avoid:
final class GreetingService {
    func greeting() -> String {
        switch Locale.current.regionCode {
        case "FR":
            return "Bonjour"
        default:
            return "Hello"
        }
    }
}
```

This couples behavior to the runtime environment, makes tests flaky across machines, and makes it hard to intentionally test different locales or regions. Use `LocaleProvider` instead.

## 11. Testing for Memory Leaks
A unit test can pass functionally while still leaking memory. Therefore, we have added a memory leak check helper in tests. This helps catch retain cycles early and gives confidence that objects de-initialize correctly. Tracking objects for deallocation in tests gives us a lightweight way to catch these issues before they ship.

**XCTest**

For XCTestCase, use the `trackForMemoryLeaks` helper method in our `TestKit` under `XCTestExtension` file, see code here:
https://github.com/mozilla-mobile/firefox-ios/blob/672acc28a3ea7edc46d8cccbbc1a850914ad6a44/BrowserKit/Sources/TestKit/XCTestExtension.swift#L9

Example:
```swift
    func createSubject(file: StaticString = #filePath,
                       line: UInt = #line) -> ExampleType {
        let subject = ExampleType()
        trackForMemoryLeaks(subject, file: file, line: line)
        return subject
    }
```

**Swift Testing**

For Swift Testing suites, use `SwiftTestingHelper` in `TestKit`, see code here: https://github.com/mozilla-mobile/firefox-ios/blob/main/BrowserKit/Sources/TestKit/SwiftTestingHelper.swift

Example:
```swift
@Suite
struct ExampleTests {
    let testHelper = SwiftTestingHelper()
     
    // add tests here with createSubject() called

    private func createSubject() -> ExampleType {
        let subject = ExampleType()
        testHelper.trackForMemoryLeaks(subject)
        return subject
    }
}
```

**Do not track Redux middlewares for memory leaks**

Do not call `trackForMemoryLeaks` on Redux middlewares. Our middleware pattern registers provider closures with the store, and those closures strongly capture self. The store keeps the middleware alive, so the leak check always fails, even though the test and the production code are correct.

It is possible to work around this by resetting the middleware's provider to an empty one before the test ends, but we decided not to, for two reasons:
- It exists only to satisfy the leak check. It changes how the test sets up the middleware, so the test no longer matches production.
- The extra helper and teardown steps add complexity for little benefit, because the check only reports the retain cycle the middleware pattern already has.

Instead, test the middleware's behavior (the actions it dispatches and the state it produces) and leave leak tracking off. Keep tracking the objects a middleware depends on, such as view models, managers and services, in their own tests.


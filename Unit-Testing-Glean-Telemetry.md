# Unit Testing Glean Telemetry

We should unit test our telemetry using a mock instead of relying on the Glean dependency directly.

## Background Context
Previously, we were unit testing our telemetry using Glean directly. However, we want to stop depending on Glean for our unit tests since relying on Glean caused flaky and unreliable tests that would crash. We created a `GleanWrapper` protocol that allows us to mock the dependency of Glean in unit tests. 

* The `DefaultGleanWrapper` is a concrete wrapper that abstracts Glean from our application and conforms to the `GleanWrapper` protocol. It is used in production. 
* The `MockGleanWrapper` is a struct that also conforms to the `GleanWrapper` protocol, but does not depend on Glean and is used for unit testing.

## Setup Telemetry for Unit Testing
For our new telemetry, we are creating specific structs related to a feature or project. We want to used dependency injection so that we can test this struct using a mock. In production, we initialize our `gleanWrapper` using the `DefaultGleanWrapper()`, which abstracts Glean. Then we call the appropriate methods in `gleanWrapper` specified by the product requirements. See below as an example of what a telemetry struct should look like.

```swift
struct ExampleTelemetry {
    private let gleanWrapper: GleanWrapper

    init(gleanWrapper: GleanWrapper = DefaultGleanWrapper()) {
        self.gleanWrapper = gleanWrapper
    }

    func sendExampleTelemetry(value: Bool) {
        let exampleExtra = GleanMetrics.Example.ButtonTappedExtra(value: value)
        gleanWrapper.recordEvent(for: GleanMetrics.Example.buttonTapped, extras: exampleExtra)
    }
}
```

## Using MockGleanWrapper in the Tests
When testing the methods in the telemetry struct, we want to inject the `MockGleanWrapper` in the initializer. Instead of using `DefaultGleanWrapper`, we want to rely on the mock, which we can test to verify what methods are being called and what values are being sent.

```swift
final class ExampleTelemetryTests: XCTestCase {
    var gleanWrapper: MockGleanWrapper!

    override func setUp() {
        super.setUp()
        gleanWrapper = MockGleanWrapper()
    }

    override func tearDown() {
        gleanWrapper = nil
        super.tearDown()
    }

    func testExample_withExtraIsTrue_sendsCorrectEvent() throws {
        let subject = createSubject()

        subject.sendExtraTelemetry(value: true)

        let savedEvent = try XCTUnwrap(
            gleanWrapper.savedEvent as? EventMetricType<GleanMetrics.Example.ButtonTappedExtra>
        )
        let savedExtras = try XCTUnwrap(
            gleanWrapper.savedExtras as? GleanMetrics.Example.ButtonTappedExtra
        )
        let expectedMetricType = type(of: GleanMetrics.Example.buttonTapped)
        let resultMetricType = type(of: savedEvent)
        let message = TelemetryDebugMessage(expectedMetric: expectedMetricType, resultMetric: resultMetricType)

        XCTAssert(resultMetricType == expectedMetricType, message.text)
        XCTAssertEqual(gleanWrapper.recordEventCalled, 1)
        XCTAssertEqual(savedExtras.value, true)
    }

    func testExample_withExtraIsFalse_sendsCorrectEvent() throws {
        let subject = createSubject()

        subject.sendExtraTelemetry(value: false)

        let savedEvent = try XCTUnwrap(
            gleanWrapper.savedEvent as? EventMetricType<GleanMetrics.Example.ButtonTappedExtra>
        )
        let savedExtras = try XCTUnwrap(
            gleanWrapper.savedExtras as? GleanMetrics.Example.ButtonTappedExtra
        )
        let expectedMetricType = type(of: GleanMetrics.Example.buttonTapped)
        let resultMetricType = type(of: savedEvent)
        let message = TelemetryDebugMessage(expectedMetric: expectedMetricType, resultMetric: resultMetricType)

        XCTAssert(resultMetricType == expectedMetricType, message.text)
        XCTAssertEqual(gleanWrapper.recordEventCalled, 1)
        XCTAssertEqual(savedExtras.value, false)
    }

    func createSubject() -> ExampleTelemetry {
       return ExampleTelemetry(gleanWrapper: gleanWrapper)
    }
}
```

Note: Currently, this example is testing that our mock is being called properly with the proper extra values, but we also want to create tests for when an action has been taken and causes the appropriate telemetry event to be sent.

## Resources
* https://github.com/mozilla-mobile/firefox-ios/pull/23925
* https://github.com/mozilla-mobile/firefox-ios/pull/24061

# Architecture

This page is intended as a brief description of our general architecture philosophies within the code base and links to some topics elaborating on how to incorporate them into contributions.

Much of the code in this project is very old and has decayed significantly since it was first written. This can make it difficult to work with in many spots because it’s hard to read and difficult to foresee all the impacts a code change might have. The development team is currently making active efforts to modernize and improve the codebase in order to make it easier to work with and maintain.

## Architecture

### BrowserKit

One of the steps we have taken is to introduce a local Swift package called BrowserKit. This package contains several libraries that take on specific responsibilities within the app. Read more about when and how to add to this package here:

- [Working with BrowserKit](https://github.com/mozilla-mobile/firefox-ios/wiki/Working-with-BrowserKit)

### Modern Swift Tools - SwiftUI & Swift Concurrency

We want to encourage the use of new technologies in the codebase where it makes sense. The codebase currently has some SwiftUI and some Swift Concurrency and we plan to use more of these patterns going forward. However we do need to be careful with how we use these technologies as they can do more harm than good when used carelessly. See the SwiftUI page and Concurrency writeup below on details for how we want to incorporate these technologies going forward.

At this point in time we do not use Combine.

- [How and When to use SwiftUI](https://github.com/mozilla-mobile/firefox-ios/wiki/How-and-When-to-use-SwiftUI)

### Concurrency Guidelines

The migration to Swift 6 does not mean you cannot continue to use GCD and completion handlers. In fact, you can and should continue to use GCD where it makes sense.

What we want to enforce is local *consistency.*

### Swift Concurrency vs. GCD Rules

- Avoid mixing GCD and Concurrency
    - When working with old APIs and legacy code built on completion handlers, queues, thread locks, semaphores, etc., **continue to use GCD**
    - When working with code that uses Strict Concurrency (actors, async, await, Tasks) then **continue to use Swift Concurrency**
- *Never* mix low-level threading synchronization tools (e.g. locks, semaphores) with Swift Concurrency
- Use checked continuations to bridge GCD to Swift Concurrency
- Avoid calling asynchronous (`async`) code in synchronous contexts
    - This is usually a recipe for misuse of `Task {}`and we want to avoid unstructured concurrency
- *Never try to wait *for asynchronous (`async`) code called *in synchronous contexts*
    -   There’s no safe way to wrap asynchronous code so you can call it from synchronous code and wait for the result ([learn more](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/#Defining-and-Calling-Asynchronous-Functions))


### Extensions

In the current codebase there are many anti-patterns used consistently throughout that we are trying to move away from. One of these anti-patterns is the overuse of extensions. Please see the page below for more info on which use cases are acceptable and which use cases we would like to move away from.

- [When to use extensions](https://github.com/mozilla-mobile/firefox-ios/wiki/When-To-Use-Extensions)

## Patterns

Some patterns we are using in the project are Redux and the coordinator pattern.

### Navigation & Coordinators

Coordinators are used to navigate in all the main areas of the codebase. See the link below on how to make use of these during development.

- [Navigation & Coordinators](https://github.com/mozilla-mobile/firefox-ios/wiki/Navigation-&-Coordinators)

### Redux

Redux is integrated in all the main areas of the application, although some places still need improvement to be consistent. See more info in the link below on what it is and how we intend to use it.

- [Redux](https://github.com/mozilla-mobile/firefox-ios/wiki/Redux)
- [How to implement](https://github.com/mozilla-mobile/firefox-ios/wiki/Redux-%E2%80%90-How-to-Implement)
- [Guidelines + FAQs](https://github.com/mozilla-mobile/firefox-ios/wiki/Redux-Guidelines---FAQs)

### Event Queue

The Event Queue is an API for managing enqueued actions that can depend upon or more events or states in the app. 

- [Event Queue](https://github.com/mozilla-mobile/firefox-ios/wiki/Event-Queue)

### Other

#### Which `UserDefaults` to use?

In some areas of the application, there are a mix of ways on how we save basic persistent data. Specifically, there are cases where we save through `UserDefaults.standard` and other cases we use `profile.prefs` / `NSUserDefaultsPrefs`. Although we want to eventually refactor or investigate `Profile`, in the meantime here are our guidelines in when to use which in general.

- Use `profile.prefs` as the default if possible
- Use `UserDefaults.standard` if it's something that's core to app functionality and might need to get used outside of when `profile.prefs` is available

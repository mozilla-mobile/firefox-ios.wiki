# How to create a BrowserKit package

Due to our project structure, we need to ensure certain steps are followed for newly created packages to ensure test coverage is properly gathered. We’ll go through the steps of adding a false new package called `AnExample` to our `BrowserKit`.

## 1. How to create a `BrowserKit` package

The first step is to add your package under the `Package.swift` file. You can configure the package in that file as other packages are done. 

```
    products: [
        .library(
            name: "AnExample",
            targets: ["AnExample"]),
```

Ensure there’s a `target` and a `testTarget` under the `targets` definition.

```
    targets: [
        .target(
            name: "AnExample",
            dependencies: ["Common"],
            swiftSettings: [
                .unsafeFlags(["-enable-testing"]),
            ]),
        .testTarget(
            name: "AnExampleTests",
            dependencies: ["AnExample"],
            swiftSettings: [
            ]
        ),
```

You should then ensure the folders exists with the same name under `Sources` and `Tests`.

Sources files

Tests files

You can then create the scheme for that target under Product \> Scheme \> New Scheme

New scheme

Edit scheme

Now this is where things get a fun and why [this PR](https://github.com/mozilla-mobile/firefox-ios/pull/32107) needed to be done.

The tests scheme `AnExampleTests` gets auto-created here (note that the `Test` checkmark is in gray, which is an issue we need to fix as if you try to add this target to the unit test plan, the coverage isn’t gathered properly). Let’s go step by step through this to solve all problems.

## 2. Add the package to the unit test plan 

Select the unit test plan in the Project Navigator, ensure your package is added by using the `Choose Targets` button.

Then go to the Unit test configuration and under `Code Coverage` make sure the target is added too.

Now at this point, the tests and code coverage isn’t working, and we’re a bit working against Xcode, and it’s auto scheme generation for tests targets. There might be a better way to do this, if you find it, please update this tutorial.

## 3. Fix the `xcscheme`

Xcode created the `BrowserKit/.swiftpm/xcode/xcshareddata/xcschemes/AnExample.xcscheme` but there’s no `<CodeCoverageTargets>` defined. We also should have `codeCoverageEnabled = "YES"`   and `onlyGenerateCoverageForSpecifiedTargets = "YES"` enabled. This means the `TestAction` should be:

```
   <TestAction
      buildConfiguration = "Debug"
      selectedDebuggerIdentifier = "Xcode.DebuggerFoundation.Debugger.LLDB"
      selectedLauncherIdentifier = "Xcode.DebuggerFoundation.Launcher.LLDB"
      shouldUseLaunchSchemeArgsEnv = "YES"
      codeCoverageEnabled = "YES"
      onlyGenerateCoverageForSpecifiedTargets = "YES">
      <CodeCoverageTargets>
         <BuildableReference
            BuildableIdentifier = "primary"
            BlueprintIdentifier = "AnExample"
            BuildableName = "AnExample"
            BlueprintName = "AnExample"
            ReferencedContainer = "container:">
         </BuildableReference>
      </CodeCoverageTargets>
      <Testables>
         <TestableReference
            skipped = "NO">
            <BuildableReference
               BuildableIdentifier = "primary"
               BlueprintIdentifier = "AnExampleTests"
               BuildableName = "AnExampleTests"
               BlueprintName = "AnExampleTests"
               ReferencedContainer = "container:">
            </BuildableReference>
         </TestableReference>
      </Testables>
   </TestAction>
```

Once you’ve made the modification, close Xcode, clean derived data and reopen Xcode. Following this step, you should be able to run the test with the test button when your new scheme is created.

Running our tests from the scheme

## 4. Fix Xcode test scheme auto-generation

If we look into the diff of the `UnitTest.xctestplan` the `containerPath` under the `testTargets` needs to be `"container:..\/BrowserKit"` otherwise the unit tests are not found, and we get an error that tests are not found.

```none
    {
      "target" : {
        "containerPath" : "container:",
        "identifier" : "AnExampleTests",
        "name" : "AnExampleTests"
      }
    },
```

Error under the UnitTest.xctestplan  

We should also ensure the `firefox-ios/Client.xcodeproj/xcshareddata/xcschemes/Fennec.xcscheme` has the right inclusions. 

Go to Fennec \> Edit Scheme and add `AnExampleTests` under the `Build` target.

### 4.1 Let’s ensure the following changes are all present in the diff of `Fennec.xcscheme`.

The `BuildActionEntry` should be added under the `BuildActionEntries`.

```
         <BuildActionEntry
            buildForTesting = "YES"
            buildForRunning = "NO"
            buildForProfiling = "NO"
            buildForArchiving = "NO"
            buildForAnalyzing = "NO">
            <BuildableReference
               BuildableIdentifier = "primary"
               BlueprintIdentifier = "VoiceSearchKit"
               BuildableName = "VoiceSearchKit"
               BlueprintName = "VoiceSearchKit"
               ReferencedContainer = "container:../BrowserKit">
            </BuildableReference>
         </BuildActionEntry>
```

It should include our new scheme under the  `CodeCoverageTargets` as a `BuildableReference`.

```
         <BuildableReference
            BuildableIdentifier = "primary"
            BlueprintIdentifier = "AnExample"
            BuildableName = "AnExample"
            BlueprintName = "AnExample"
            ReferencedContainer = "container:../BrowserKit">
         </BuildableReference>
```

Lastly the `TestableReference` should also be added under `TestPlans`

```
         <TestableReference
            skipped = "NO">
            <BuildableReference
               BuildableIdentifier = "primary"
               BlueprintIdentifier = "AnExampleTests"
               BuildableName = "AnExampleTests"
               BlueprintName = "AnExampleTests"
               ReferencedContainer = "container:../BrowserKit">
            </BuildableReference>
         </TestableReference>
```

Apart from modifying the file manually, I haven’t found a way yet to modify this from the Xcode interface. Once you’ve made the modifications, close Xcode, clean derived data and reopen Xcode. The tests shouldn’t be missing anymore.

## 5. Test the package for code coverage

We have a CI Danger check to ensure certain files have code coverage. If the code coverage isn’t gathered properly, the check will fail. One sure way to check if your package has code coverage gathered is to run the unit tests locally, then open the Report Navigator, select `Coverage` and double-check your package code coverage is properly gathered.

If the code coverage isn’t gathered properly, then double-check the previous steps in this procedure to ensure you haven’t missed any.

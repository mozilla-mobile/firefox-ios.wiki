# Summary

The purpose of this document is to show anyone who works within Bitrise to do the following **common tasks**:
* identify issues reported, 
* (re)trigger builds 
* unblock common issues. 
Bitrise grants us the ability to identify common causes of errors and permits reruns targeting failing workflows.

# What does a workflow failure look like?

This section illustrates the common failures that could occur at different stages in the pipeline and how we could investigate those failures. Every PR must pass Bitrise before merging.

## build_applications

This stage performs the following:
* Builds the app (Firefox or Focus)
* Identifies lint issues
* Finds warnings
* Runs unit tests

Here is an example pipeline that fails at build_applications and no workflows from run_tests are run.
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/1.png)

### Investigating the Failure

This stage could fail due to one of the steps or Bitrise related issues.

You can determine the cause of the failure by opening the logs:
1. Click the workflow’s name (`firefox_configure_build` or `focus_configure_build`). 
1. Open the _Tests_ tab for any unit test failures.  
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/2.png)
1. Click _Build Log_ for information for build failures, Swiftlint failures and any Bitrise errors.
The same steps could be applied for focus_configure_build.  
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/3.png)

The same steps could be applied for `focus_configure_build`.

### Common workflow remediation

#### Build Errors

1. Ensure the supported version of Xcode is installed and invoked. See [README](https://github.com/mozilla-mobile/firefox-ios/blob/main/README.md) of the repository for the currently supported version.
   ```
   $ xcodebuild -version
   ```
1. Build the app using the command line.
   ```
   $ cd firefox-ios/
   $ xcodebuild build-for-testing -project Client.xcodeproj -scheme Fennec -configuration Fennec -sdk iphonesimulator -destination 'platform=iOS Simulator,name=<device>,OS=<iOS version>'
   ```

#### Swiftlint/Warnings

1. Run `swiftlint` on the command line.

#### Unit Tests

1. Run the unit tests in question using the command line.
   ```
   $ cd firefox-ios/
   $ xcodebuild test -target Client -scheme Fennec -destination 'platform=iOS Simulator,name=<device>,OS=<version>' -only-testing:<test>
   ```
1. If the unit tests in question passes, run the same tests repeatedly.
   ```
   $ xcodebuild test -target Client -scheme Fennec -destination 'platform=iOS Simulator,name=<device>,OS=<version>' -test-iterations 100 -only-testing:<test>
   ```

If the unrelated unit tests fail intermittently, please retrigger the pipeline (see [Retrigger the complete pipeline](#retrigger)).

For any issues that are not covered above, please message @mobiletest on Slack.

## run_tests workflow

`run_tests` consists of the XCUITest in the Smoke Tests suite running in parallel. The smoke tests consist of the key functionalities of the app.

### How to remediate the failures?

1. Click the failed workflow’s name under run_tests from the pipeline’s page.  
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/4.png)
1. Identify the test’s name.  
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/5.png)
1. You could also click the _View Test Reports_ button to open up the Test Reports. From there you can get more detailed information about the error.
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/5-1.png)
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/5-2.png)
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/5-3.png)
1. Run the particular test using command line command locally.
   ```
   xcodebuild test -target Client -scheme Fennec -destination 'platform=iOS Simulator,name=<device>,OS=<version>' -only-testing:XCUITests/<file>/<test> -test-plan Smoketest<number>
   ```
   For this example, the file would be `CreditCardsTest`s and the test would be `testAutofillCreditCardsToggleOnOff`.
1. For more information on the test failure reported by Bitrise, you may check the Build log. Scroll down to read the relevant section of the log.  
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/6.png). 
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/7.png)
1. If the smoke test passes locally on your computer, please [rebuild the unsuccessful workflow](#rebuild) instead of rebuilding the whole pipeline.

In the event that the issue persists, please ping @mobiletest on Slack if you are unsure.

# Rerun the pipeline and workflows

We can re-run the failing pipeline or workflow without committing a change to the branch.

## <a id="rebuild"></a> Rebuild only unsuccessful workflows from Bitrise

If one of the workflows for smoke tests fails, you may run just the failed workflow. (See [Test Retries](#retries) for an explanation on how we handle intermittently failing tests.)
1. Open the pipeline’s page on Bitrise.
1. Open the _Rebuild_ dropdown menu and select _Rebuild unsuccessful Workflows_.  
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/8.png)
1. Open [Bitrise Firefox iOS](https://app.bitrise.io/app/6c06d3a40422d10f) page. Locate the _Manual Approval Builds_ section.
1. Click _Approve and run Build_ button for your PR.

⛔Important: Please do not re-run any part of the builds via Github. These links from Github do not invoke Bitrise properly.  
![Screenshot from Github](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/9.png)

## <a id="retrigger"></a> Retrigger the complete pipeline

If the pipeline fails on `build_applications` or earlier, you may retrigger the whole pipeline. An example use would be when a unit test fails intermittently.
1. Open the pipeline’s page on Bitrise.
1. Open the _Rebuild_ dropdown menu and select _Rebuild entire Pipeline_.  
![Screenshot from Bitrise](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/10.png)
1. Go back to [Bitrise Firefox iOS](https://app.bitrise.io/app/6c06d3a40422d10f) page. Locate the _Manual Approval Builds section.
1. Click _Approve and run Build_ button for your PR.

⛔Important: Please do not re-run any part of the builds via Github. These links do not invoke Bitrise properly.  
![Screenshot from Github](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/12.png)

# Tips and Tricks

## Ensure `bitrise.yml` is Valid

If the Bitrise pipeline fails before the stages are run, there may be a syntax error in the `bitrise.yml` file. We can do a sanity check on this file by using [Bitrise CLI](https://app.bitrise.io/cli).
1. Install bitrise using brew: `brew update && brew install bitrise`.
1. Run bitrise validate bitrise.yml.

## <a id="retries"></a> Test Retries

UI tests could be flaky due to its complexity, the nature of the framework and the external assets outside our control.

In order to prevent flaky issues, we have set up a re-try mechanism.

If a test fails, it runs again up to 3 times. Once it passes, Bitrise general check will be green ✅ and the PR unblocked to be merged.

NOTE that the github check when there is a re-try is not updated and remains red. However, the test run in Bitrise is green as well as the general check.

![Screenshot from Github](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/13.png)

If the UI test fails 3 out of 3 times, both the test run check is red and the Bitrise general check. This will block the PR to be merged.

At this point, it will be necessary to debug the test and understand why the changes in the PR are causing its failure.

Please feel free to contact @mobiletest whenever you are in this situation and you are unsure about what to do.

## Enable Manual Approval Builds Button

When a PR is created, the PR may need approval to run Bitrise. From the [Bitrise Firefox iOS](https://app.bitrise.io/app/6c06d3a40422d10f) page on Bitrise, you may click _Approve and run Build_ button for the PR’s entry to start a build.

![Screenshot from Github](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/13-1.png)

If the _Manual approval builds_ button does not appear or does not work for some reason, you may close and reopen the PR or fetch the changes from main to the branch.

### Close and Reopen PR

1. Go to the PR’s page on Github.
1. Write a brief comment and click Close pull request.  
![Screenshot from Github](http13-1s://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/14.png)
1. Write a brief comment and click Reopen pull request.  
![Screenshot from Github](https://storage.googleapis.com/mobile_test_assets/public/bitrise-retry-doc-img/15.png)
1. Go to [Bitrise Firefox iOS](https://app.bitrise.io/app/6c06d3a40422d10f) page on Bitrise. Scroll down to the list of running and recent pipelines to ensure that the pipeline is running.

### Fetch changes from main

1. Open a terminal.
1. `cd` to the Firefox iOS repository.
1. Merge the latest changes from main to your branch.
1. Go to the [Bitrise Firefox iOS](https://app.bitrise.io/app/6c06d3a40422d10f) page on Bitrise.
1. Scroll down to the list of running and recent pipelines to ensure that the pipeline is running.  
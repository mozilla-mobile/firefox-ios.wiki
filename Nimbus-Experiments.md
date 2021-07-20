## What is this?

Nimbus is Mozilla's platform for experimentation. This can take the form of A/B tests, different layouts, etc. While Nimbus can act as a feature flag, it is not meant to be a feature flag system, and is in fact a robust experimentation platform. (For feature flags, please see the `FeatureFlagsManager.swift` class.) Any experiment should be temporary, and, once results are in, the application code should be updated to remove the experiment and hard-code what is desired.

## How to use it

Some external documentation on Nimbus features can be found [here](https://experimenter.info/feature-variables-and-me/). However, setting things up in code is fairly simple.

### Setting up an experiment

First, you must create the experiment feature ID and the experiment branches. This is done in `ExperimentConstants.swift`. Add a case in the `NimbusFeatureID` enum, and then add an enum in the `NimbusExperimentBranch` enum to identify your experiment and it's related branches, etc.

``` swift
enum NimbusFeatureID {
    ...
    case exampleExperiment = "example-experiment"
}

enum NimbusExperimentBranch {
    ...
    enum ExampleExperiment {
        static let control = "exampleExperimentControl"
        static let variation = "exampleExperimentVariation"
    }
}
```

The next step is for the class wherein the experiment takes place to adopt the `UserResearch` protocol. This gives access to the `experiments` variable, which returns `Experiments.shared` in a mockable way. Following this, the class must conform to the protocol by implementing the `setupExperiment()` function. Here, you'll define your experiment values, whether it's through branches, variables, etc. It's recommended to have a variable to which to store these settings; this variable will be temporary, and will be removed at the same time as the experiment is, once it is over. Here is an example:

``` swift
class ACoolView {
    ...
    // In this example, our branches return a `true`/`false` value based on the branch.
    var nimbusExperiment: Bool = false

    func setupExperiment() {
        nimbusExperiment = experiments.withExperiment(featureId: .exampleExperment) { branch -> Bool in
                switch branch {
                case .some(NimbusExperimentBranch.ExampleExperiment.control): return true
                case .some(NimbusExperimentBranch.ExampleExperiment.variation): return false
                default: return true
            }
        }
    }
```

That's it! Then proceed to use your `nimbusExperiment` variable to control the flow of what needs to be achieved.

### Testing an experiment

Testing of experiments should be done before merging to `main`. To test an experiment you need to set up a gist with the correct information, tell Nimbus where to get its information from, and then enroll in the test from the app.

#### Setting up the gist

You can use [this gist as a template](https://gist.github.com/electricRGB/aed28bece64ad18027c2550c29ee1c37).

Under the iOS slug, where the "appId" is listed as "org.mozilla.ios.Fennec", look for "branches", which is an array. Copy one of these branches and then paste it twice in the same array. Then update the appropriate fields as discussed in the comments of the code below:

``` json
 "branches": [
            {
              // The "slug" field corresponds to the branch name. Each branch has its own section.
              "slug": "exampleExperimentControl",
              "ratio": 50,
              "feature": {
                "value": {},
                "enabled": true,
                "featureId": "library-section-experiment"
              }
            },
            {
              "slug": "exampleExperimentVariation",
              "ratio": 50,
              "feature": {
                "value": {},
                "enabled": true,
                "featureId": "library-section-experiment"
              }
            }
          ],
          "outcomes": [],
          "arguments": {},
          "probeSets": [],
          "startDate": "2021-04-19T22:40:44.614622Z",
          "targeting": "true",
          "featureIds": [
            "nimbusValidation",
            "library-section-experiment"
          ],
          "application": "org.mozilla.ios.Fennec",
          "bucketConfig": {
            "count": 8000,
            "start": 0,
            "total": 10000,
            "namespace": "nimbus-library-section-ab-test",
            "randomizationUnit": "nimbus_id"
          },
          "schemaVersion": "1.4.0",
          "userFacingName": "Nimbus - Library Section A/B Test",
          "referenceBranch": "a1",
          "proposedDuration": 28,
          "isEnrollmentPaused": true,
          "proposedEnrollment": 7,
          "userFacingDescription": "This experiment shows either the Library or Recently Saved section.",
          "id": "nimbus-library-section-ab-test",
          "last_modified": 1619530368808
        },
```

### Deploying an experiment to production
## What is this?

Nimbus is Mozilla's platform for experimentation. This can take the form of A/B tests, different layouts, etc. While Nimbus can act as a feature flag, it is not meant to be a feature flag system, and is in fact a robust experimentation platform. (For feature flags, please see the `FeatureFlagsManager.swift` class.) Any experiment should be temporary, and, once results are in, the application code should be updated to remove the experiment and hard-code what is desired.

## How to use it

Some external documentation on Nimbus features can be found [here](https://experimenter.info/feature-variables-and-me/). However, setting things up in code is fairly simple.

### Setting up an experiment

First, you must create the experiment feature ID and the experiment branches. This is done in `ExperimentConstants.swift`. Add a case in the `NimbusFeatureID` enum, and then add an enum in the `NimbusExperimentBranch` enum to identify your experiment and its related branches, etc.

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
class ACoolView: UIViewController, UserResearch {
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
}
```

That's it! Then proceed to use your `nimbusExperiment` variable to control the flow of what needs to be achieved.

### Testing an experiment

Testing of experiments should be done before merging to `main`. To test an experiment you need to set up a gist with the correct information, tell Nimbus where to get its information from, and then enroll in the test from the app.

#### Setting up the gist

You can use either use [this gist as a template](https://gist.github.com/electricRGB/aed28bece64ad18027c2550c29ee1c37) or take the JSON recipe from the [experiment website](https://experimenter.services.mozilla.com). If you use the recipe from the website, you just need to add the "data" root node to get the expected format (see template for reference).

##### Modifying the template
Under the iOS slug, where the "appId" is listed as "org.mozilla.ios.Fennec", look for "branches", which is an array. Copy one of these branches and then paste it in the same "branches" array for as many branches that your experiment needs. Then update the appropriate fields as discussed in the comments of the code below:

```
 "branches": [
            {
              // The "slug" field corresponds to the branch name. Each branch has its own section
              // in the "branches" array that you must update. This is the same as what you've
              // defined in the `NimbusExperimentBranche` enum
              "slug": "exampleExperimentControl",
              // The "ratio" field corresponds to what percentage of total participants should be
              // put in this branch of the experiment. This may be 50/50, 90/10, 33/33/34, etc.,
              // but should add up to 100 across all the branches
              "ratio": 50,
              // For a discussion of features, see the Nimbus documentation linked at the top of this page.
              "feature": {
                "value": {},
                "enabled": true,
                // The "featureID" field corresponds to the `NimbusFeatureID` created before. This
                // is how Nimbus know which branch is associated with which feature.
                "featureId": "example-experiment"
              }
            },
            {
              // This is the variation branch of our example
              "slug": "exampleExperimentVariation",
              "ratio": 50,
              "feature": {
                "value": {},
                "enabled": true,
                "featureId": "example-experiment"
              }
            }
          ],
          ...,
          "featureIds": [
            "nimbusValidation",
            // Add the `NimbusFeatureID` to the "featureIds" field. This will let nimbus know that
            // this is a feature to include.
            "library-section-experiment"
          ],
          ...,
          "bucketConfig": {
            ...,
            "namespace": "nimbus-library-section-ab-test",
            ...,
          },
          ...,
          // This updates the text that shows up in the Experiments section in settings for the
          // name and the description that will show up in the Debug Menu
          "userFacingName": "Nimbus - Library Section A/B Test",
          ...,
          "userFacingDescription": "This experiment shows either the Library or Recently Saved section.",
          // Update the "id" and "buckedConfig/namespace" with an appropriate name for the manual
          // test. These should match but don't need to be declared elsewhere.
          "id": "nimbus-library-section-ab-test",
          ...,
        },
        ...,
```

#### Enrolling in experiments and testing

Once you've published this gist, you should copy the URL of the raw file. Now: run the app, go to Settings > Debug Menu > Experiments. Tap the `Edit` button, paste the URL of the raw file in the URL field, reload, and restart the app. When heading back to Experiments in Settings, you should now see your experiment show up. Tapping on it, you'll be presented with a screen with the different branches. Tapping on one of these will enroll you in them. You may then head back to the appropriate location in your app and test your changes.

### Deploying an experiment to production

To be continued...
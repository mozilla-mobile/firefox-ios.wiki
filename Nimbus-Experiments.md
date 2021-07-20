## What is this?

Nimbus is Mozilla's platform for experimentation. This can take the form of A/B tests, different layouts, etc. While Nimbus can act as a feature flag, it is not a feature flag system. Any experiment should be temporary, and, once results are in, the code should be updated to remove the experiment and hard-code what is desired.

## How to use it

Some documentation on features can be found [here](https://experimenter.info/feature-variables-and-me/). However, setting things up in code is fairly simple.

First, you must create the experiment feature ID and the experiment branches. This is done in `ExperimentConstants.swift`. Add a case in the `NimbusFeatureID` enum, and then add an enum

``` swift
enum NimbusExperimentBranch {
    ...

    enum NewExperiment {
        static let control = "newExperimentControl"
        static let treatment = "newExperimentTreatment"
    }
}
```

First, the class wherein the experiment takes place must adopt the `UserResearch` protocol. This gives access to the `experiments` variable, which returns `Experiments.shared` in a mockable way. Following this, the class must conform to the protocol by implementing the `setupExperiment()` function. Here, you'll define your experiment values, whether it's through branches, variables, etc. It's recommended to have a variable to which to store these settings; this variable will be temporary, and will be removed at the same time as the experiment is, once it is over.
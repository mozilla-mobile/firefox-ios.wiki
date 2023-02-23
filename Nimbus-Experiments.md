## What is this?

Nimbus is Mozilla's platform for experimentation. This can take the form of A/B tests, different layouts, etc. Any experiment should be temporary, and, once results are in, the application code should be updated to remove the experiment and hard-code what is desired.

We also use Nimbus as a source of truth for the feature flag system in the app. For feature flags, please see the `FeatureFlagsManager.swift` class.

## How to use it

Some external documentation on Nimbus features can be found [here](https://experimenter.info/feature-variables-and-me/). However, setting things up in code is fairly simple.

### Setting up an experiment

TO BE UPDATED
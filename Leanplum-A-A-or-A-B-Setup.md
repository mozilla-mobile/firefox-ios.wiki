# Goal: 
To be able to run A/A or A/B tests while utilizing Leanplum's platform and gather results. 

## Creating a sample A/B test on Leanplum (LP)

Leanplum allows us to use variable based testing. With Leanplum variables, you can control your app's data remotely without having to resubmit the app to the App Store. Any data type in your app can be tagged as a variable. 

> Before doing any test or configuring them make sure to have minimum `Dev` access on LP platform otherwise you won't be able to add any new variables. 

* Adding a simple LP boolean variable in the iOS app Eg. "etpOnboarding is easy. ```var enableEtpOnboarding = LPVar.define("etpOnboarding", with: false)```
* After adding the variable in code and running the app it gets added to LP's dashboard itself. It works as long as the developer has a device registered in Leanplum dashboard and have access to "Dev". 
* Variables are of type Boolean, Dictionary etc. https://docs.leanplum.com/docs/instrumenting-variables-sample-ios-android
* These variables can be used to then run different type of A/B tests. Eg. "etpOnboarding" is a boolean variable so we can say X% will show true and remaining percentage as false.
* When user makes A/B test on Leanplum they can use these variables those are added in the code to run tests

**Basic Flow**
1. Come up with A/B test you want to run in Leanplum
1. Add variable (iOS + LP dashboard)
1. Configure the A/B test to use the variable
1. Run A/B test and see results


### Important links:
- **Login**: https://sso.leanplum.com/login (Use your mozilla's login) 
- **Leanplum register device**: To sync new or updated variables, preview campaigns, A/B tests, or changes to your app, you need to first register your phone or PC as a test device. https://docs.leanplum.com/docs/register-your-test-device
- **Reference Issue**: https://github.com/mozilla-mobile/firefox-ios/issues/6011

### Deleting variables from LP's dashboard
Deleting variables isn't as trivial as it sounds. We need to use LP's api post to delete the variable.

- **Api**: https://api.leanplum.com/api?action=deleteVars
- **Docs**: https://docs.leanplum.com/docs/preserve-variables
- **cURL request to delete variable**: 

```
curl --location --request POST 'https://api.leanplum.com/api?action=deleteVars' \
--header 'Content-Type: application/json' \
--data-raw '{
    "appId": "APP_ID",
    "clientKey": "CLIENT_KEY",
    "apiVersion": "1.0.6",
    "vars": [
        "YOUR_VARIABLE_NAME", "ANOTHER_VAR_NAME"
    ]
}'
```
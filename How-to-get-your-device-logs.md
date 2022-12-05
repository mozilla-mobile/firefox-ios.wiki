# Device logs
There's different type of logs we can get from our application. If you encounter a crash, you can get your ends on crash reports which are useful to get the stack trace that caused the said crash. If you have no crashes and experience another type of issue it would be useful to get the Firefox logs which are more generic. Firefox logs can help pinpoint certain issues although without certainty. So if you have a crash you can send both type of logs, but if you have no crash the Firefox logs are the best we can get.

## Crash logs
### Get crash logs from Xcode
* Have your physical phone connected to Xcode.
* Open the devices and simulator window under XCode menu `Window -> Devices and Simulator`.
* Select your device in the side bar list.
* Click on `View Device Logs`.
* Sort by processes to find Firefox related logs.

### Get crash logs from iOS settings analytics
* Open the iOS Settings
* Navigate to Privacy & Security > Analytics & Improvements > Analytics Data
* Use the search function and tap in the application name (i.e. `Firefox`)
* Select the desired log
* You can share by clicking the share button at the top of the opened log

## Firefox logs
### Access Firefox logs via Files App on iOS Device
* Launch Firefox on a real device.
* Open Settings.
* Scroll down to `Version` and tap it several times.
* Scroll down and hit "Debug: copy log files to app container". This triggers the logs to be saved into the Documents folder.
* Open the Files App on your iOS device and navigate to "Browse > On my iPhone" > Fennec > Logs. You can see the different logs files here, which you can export using the share menu from Apple. 

### Access Firefox logs via XCode container method
* Launch Firefox on a real device.
* Open Settings.
* Scroll down to `Version` and tap it several times.
* Scroll down and hit "Debug: copy log files to app container". This triggers the logs to be saved into the Documents folder.
* Connect your device via USB.
* Open Xcode.
* Window > Devices. Choose your device.
* Find "Firefox" on the right side.
* Click the three dots icon, and choose "Download Container…". Save it somewhere you can find later. This saves a .xcappdata file.
![Screen Shot 2022-10-24 at 1 57 31 PM](https://user-images.githubusercontent.com/11338480/197593883-d0dded29-29c2-4f84-a457-ad39fddbc736.png)
* Locate the .xcappdata file you just saved and right-click on it to "Show Package Contents".
* Navigate to `AppData/Documents/Logs`, you have all the devices logs there.

### Firefox logs format
Note that logs are currently separated in three categories: 
- Sync to record what's happening with Sync, Accounts, Providers, Storage, and Profiles
- Browser to record what's happening in the front-end and the browser
- Keychain to record interactions with the keychain
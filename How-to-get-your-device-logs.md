# Device logs
There's different type of logs we can get from our application. If you encounter a crash, you can get your hands on crash reports which are useful to get the backtrace to the said crash. This is normally the most useful way to debug a crash. If you have no crashes and experience another type of issue (for example a performance issue) it would be useful to get the Firefox logs which are more generic. Firefox logs can help pinpoint certain issues although without certainty. So if you have a crash you can send both type of logs if you want, but if you have no crash the Firefox logs are the best we can get.

## Crash logs
There's two ways of getting crash logs. The first one you only need your phone and the second you need Xcode.
### Get crash logs from iOS settings analytics
* Open the iOS Settings
* Navigate to Privacy & Security > Analytics & Improvements > Analytics Data

Privacy & Security | Analytics & Improvements | Analytics Data
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://user-images.githubusercontent.com/11338480/207938246-1f73dfd7-f453-4f03-a7ad-65890afa1de1.PNG" width="200">  | <img src="https://user-images.githubusercontent.com/11338480/207938336-72bec429-98fd-4b7f-bd3a-5ca4508280c4.PNG" width="200"> | <img src="https://user-images.githubusercontent.com/11338480/207939134-92c797a2-af64-4df8-9366-5a3e78d00cfe.PNG" width="200"> 
* Use the search function and tap in the name (i.e. in our case it's `Client`). You might have to scroll up to be able to see the search bar.

Search | Result
:-------------------------:|:-------------------------:
<img src="https://user-images.githubusercontent.com/11338480/207939425-457de5f4-d5b2-4115-9ec6-bf63ca5621b8.PNG" width="200"> | <img src="https://user-images.githubusercontent.com/11338480/207939438-2df094f3-7d1d-4edd-9a01-bdc40771fff0.PNG" width="200">

* Select the desired log which in the screenshot is of format `Client-2022-15-XXXXXX.ips`
* You can share by clicking the share button at the top of the opened log

Crash log | Sharing 
:-------------------------:|:-------------------------:
<img src="https://user-images.githubusercontent.com/11338480/207939715-a817eaaf-aa89-44ee-9c4d-b8eabe7f0ff0.PNG" width="200"> | <img src="https://user-images.githubusercontent.com/11338480/207939981-74f156a3-59ce-4719-9671-db695bdb8831.PNG" width="200">

### Get crash logs from Xcode
* Have your physical phone connected to Xcode.
* Open the devices and simulator window under XCode menu `Window -> Devices and Simulator`.
* Select your device in the side bar list.
* Click on `View Device Logs`.
* Sort by processes to find Firefox related logs.

## Firefox logs
There's two ways of getting Firefox logs. The first one you only need your phone and the second you need Xcode.
### Access Firefox logs via Files App on iOS Device
* Launch Firefox on a real device.
* Open Settings.
* Scroll down to `Version` and tap it several times.
* Scroll down and hit `Debug: copy log files to app container`. This triggers the logs to be saved into the Documents folder.
* Open the Files App on your iOS device and navigate to `Browse` > `On my iPhone` > `Fennec` > `Logs`. You can see the different logs files here, which you can export using the share menu from Apple. 

### Access Firefox logs via XCode container method
* Launch Firefox on a real device.
* Open Settings.
* Scroll down to `Version` and tap it several times.
* Scroll down and hit `Debug: copy log files to app container`. This triggers the logs to be saved into the Documents folder.
* Connect your device via USB.
* Open Xcode.
* `Window` > `Devices`. Choose your device.
* Find `Firefox` on the right side.
* Click the three dots icon, and choose "Download Container…". Save it somewhere you can find later. This saves a .xcappdata file.
![Screen Shot 2022-10-24 at 1 57 31 PM](https://user-images.githubusercontent.com/11338480/197593883-d0dded29-29c2-4f84-a457-ad39fddbc736.png)
* Locate the .xcappdata file you just saved and right-click on it to "Show Package Contents".
* Navigate to `AppData/Documents/Logs`, you have all the devices logs there.

### Firefox logs format
#### App version equal or greater than 111
Logs are into one file only called `Firefox.log`. Each new application session will be saved inside the same file.

#### App version less than 111
Logs were separated in three categories: 
- Sync to record what's happening with Sync, Accounts, Providers, Storage, and Profiles called `Sync.log`
- Browser to record what's happening in the front-end and the browser `Browser.log`
- Keychain to record interactions with the keychain `Keychain.log`

Each session created a new file, meaning there will be a lot of files in the Documents folder.
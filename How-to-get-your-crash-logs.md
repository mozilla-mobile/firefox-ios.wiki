## Crash logs
If you encounter a crash in the application, you can get your hands on crash reports which are useful to get the backtrace to the said crash. This is normally the most useful way to debug a crash. 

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
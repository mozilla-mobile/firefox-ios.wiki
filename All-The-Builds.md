Build
=====

Client
-------
`xcodebuild -project Client.xcodeproj -scheme Client clean build`

Aurora
-------
`xcodebuild -project Client.xcodeproj -scheme FennecAurora clean build`

Firefox
-------
`xcodebuild -project Client.xcodeproj -scheme Firefox clean build`

Test
====

Client
-------
`xcodebuild test -project Client.xcodeproj -scheme Client -destination '<device id>'`

Aurora
-------
`xcodebuild test -project Client.xcodeproj -scheme FennecAurora -destination '<device id>'`

Firefox
-------
`xcodebuild test -project Client.xcodeproj -scheme Firefox -destination '<device id>'`

Archive
=======

Aurora
------
`xcodebuild clean archive -archivePath <archive path>  -project Client.xcodeproj -scheme FennecAurora -sdk iphoneos` 

Firefox
-------
`xcodebuild clean archive -archivePath <archive path>  -project Client.xcodeproj -scheme Firefox -sdk iphoneos`

Export
======

Aurora
------
`xcodebuild -exportArchive -archivePath <archive path> -exportFormat 'ipa' -exportPath <export path> -exportProvisioningProfile 'Fennec Aurora'`

Firefox
-------
`xcodebuild -exportArchive -archivePath <archive path> -exportFormat app -exportPath <export path> -exportProvisioningProfile 'Firefox'`  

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

[need to work out how to do this without an explicit device ID]

Client
-------
`xcodebuild test -project Client.xcodeproj -scheme Client -destination 'id=408D4DB6-2B80-4F5B-A33C-F1ECAA222F63'`

Aurora
-------
`xcodebuild test -project Client.xcodeproj -scheme FennecAurora -destination 'id=408D4DB6-2B80-4F5B-A33C-F1ECAA222F63'`

Firefox
-------
`xcodebuild test -project Client.xcodeproj -scheme Firefox -destination 'id=408D4DB6-2B80-4F5B-A33C-F1ECAA222F63'`

Archive
=======

Aurora
------
`xcodebuild clean archive -archivePath ./FennecAurora.xcarchive  -project Client.xcodeproj -scheme FennecAurora` 

Firefox
-------
`xcodebuild clean archive -archivePath ./Firefox.xcarchive  -project Client.xcodeproj -scheme Firefox` 

Export
======

Aurora
------
`xcodebuild -exportArchive -archivePath ./FennecAurora.xcarchive -exportFormat 'ipa' -exportPath ../Builds/Aurora/Aurora-29a`

Firefox
-------
`xcodebuild -exportArchive -archivePath ./Firefox.xcarchive -exportFormat app -exportPath ../Builds/Firefox/Firefox-29a`  

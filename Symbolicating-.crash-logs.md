**Sometimes Xcode fails...**

Sometimes we want to be able to grab a .crash from a device directly to debug an issue bug but without symbolicating the crash, it's very hard to figure out what's going on. Loading the .crash into Xcode and can work for symbolicating a crash but doesn't seem to always work. Here are some tips on how to symbolicate a raw crash log if you're running into issues with Xcode.

**What you need**

1. A .crash log file

2. The .xcarchive of the build the crash was generated from

**How to symbolicate .crash logs**

For the sake of example, the target name for our sample application will be called Client.

* Make sure Xcode is installed on your system

1. Right click on the .xcarchive and select **_'Show Package Contents'_**

2. Copy the **_dSYMs/Client.app.dsym_** and **_Products/Applications/Client_** files into a new folder

3. Copy the .crash log file into the same folder

4. (Optional) Before you try symbolicating you can verify that the .crash was indeed generated from this build by running the following command:

 `xcrun dwarfdump --uuid Client.app/Client`

 The output of this command looks something like:
 
 ```
 UUID: <uuid1> (armv7) Client.app/Client
 UUID: <uuid2> (arm64) Client.app/Client
 ```

 Now, open the .crash log in your favorite text editor and locate the line that starts with 'Binary Images:'. The first line below should contain your target's binary image name and a UUID beside it inside a set of brackets (for example <5451723e95c038029f2a749af0d8b02d>). This UUID should match one of the outputted UUIDs from the dwarfdump command you ran. This also tells you which architecture this .crash should be decoded with.

5. Before you can symbolicate, you will need to know the memory address of your target's binary image. Similar to step 4, underneath the Binary Images: line, you should see your target's binary image listed. The address for the binary image is at the beginning of the line. For example, the address for the binary image for our Client target listed below is 0x1000f8000.

 ```
 Binary Images:
 0x1000f8000 - 0x10036ffff Client arm64  <5451723e95c038029f2a749af0d8b02d> /var/mobile/Containers/Bundle/Application/9EB75E2C-3349-492C-8A10-950FC396E3E3/Client.app/Client
 ```
6. Armed with the address of your target's binary image, grab an address you want to symbolicate from your crash stack. For example, if I wanted to symbolicate line 6 from the sample below:

 ```
Last Exception Backtrace:
0   CoreFoundation                	0x184f542d8 __exceptionPreprocess + 132
1   libobjc.A.dylib               	0x1968b00e4 objc_exception_throw + 60
2   CoreFoundation                	0x184f54198 +[NSException raise:format:arguments:] + 116
3   Foundation                    	0x185e08ed4 -[NSAssertionHandler handleFailureInMethod:object:file:lineNumber:description:] + 112
4   UIKit                         	0x18a059b74 -[UICollectionView _endItemAnimationsWithInvalidationContext:tentativelyForReordering:] + 9932
5   UIKit                         	0x18a05c988 -[UICollectionView _performBatchUpdates:completion:invalidationContext:tentativelyForReordering:] + 352
6   Client                        	0x1001757d4 0x1000f8000 + 514004
 ```

 I would grab the address (0x1001757d4) and run the following command:

 `xcrun atos -o Client.app/Client -arch <architecture> -l <binary image address> 0x1001757d4`

 Which will output the following symbolicated line:

 `Client.TopSitesPanel.(deleteOrUpdateSites in _C9DFE36B31E426C19626C23F17C1D229) (Client.TopSitesPanel)(Shared.Result<Storage.Cursor<Storage.Site>>, indexPath : ObjectiveC.NSIndexPath) -> () (in Client) (TopSitesPanel.swift:143)`

7. As useful as symbolicating a single line is, you probably want to symbolicate a set of addresses instead. You can create a .txt file that lists all of the address you're interesting per a line and feed it to the atos command like so:

 `xcrun atos -o Client.app/Client -arch <architecture> -l <binary address> -f addr.txt`

 This will print out all of the provided addresses symbolicated.
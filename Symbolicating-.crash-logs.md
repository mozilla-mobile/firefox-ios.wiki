Sometimes we want to be able to grab a .crash from a device directly to debug an issue bug but without symbolicating the crash, it's very hard to figure out what's going on. Here are some tips on how to symbolicate a raw crash log.

What you need:

1. A .crash log file
2. The .xcarchive of the build the crash was generated from

How to symbolicate .crash logs:

0. Make sure Xcode is installed on your system
1. Right click on the .xcarchive and selected 'Show Package Contents'
2. Copy the dSYMs/<target name>.app.dsym and Products/Applications/<target name> files into a new folder where <target name> is the name of your application target.
3. Copy the .crash log file into the same folder
4. (Optional) Before you try symbolicating you can verify that the .crash was indeed generated from this build by running the following command:

`xcrun dwarfdump --uuid <target name>.app/<target name>`

The output of this command looks something like:

UUID: <uuid1> (armv7) <target name>.app/<target name>
UUID: <uuid2> (arm64) <target name>.app/<target name>

Now, open the .crash log in your favorite text editor and locate the line that starts with 'Binary Images:'. The first line below should contain your target's binary image name and a UUID beside it inside a set of brackets (for example <5451723e95c038029f2a749af0d8b02d>). This UUID should match one of the outputted UUIDs from the dwarfdump command you ran. This also tells you which architecture this .crash should be decoded with.

5. Before you can sybmolicate, you will need to know the memory address of your target's binary image. Similar to step 4, underneath the Binary Images: line, you should see your target's binary image listed. The address for the binary image is at the beginning of the line. For example, the address for the binary image for our Client target listed below is 0x1000f8000.

```
Binary Images:
0x1000f8000 - 0x10036ffff Client arm64  <5451723e95c038029f2a749af0d8b02d> /var/mobile/Containers/Bundle/Application/9EB75E2C-3349-492C-8A10-950FC396E3E3/Client.app/Client
```
`xcrun atos -o Client.app/Client -arch arm64 -l <binary image address> <address you want to symbolicate>
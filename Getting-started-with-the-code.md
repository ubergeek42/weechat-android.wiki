## Get the Code
You need to get the code first before you can do anything.  Clone it from here:

    $ git clone git://github.com/ubergeek42/weechat-android.git

## Building with ant
If you don't want to use eclipse, or want to automate the build process, you can use ant.(This is how the official releases are created.)

### Update the android build path
The first step is to update the android project configuration so ant knows where your android sdk is installed.

    $ cd weechat-android
    $ android update project --path weechat-android
    Updated local.properties
    Added file weechat-android/proguard-project.txt

### Build the project
The default ant task will build the library, android application, and example client.  Simply run:

    $ ant

The resulting debug apk can then be found in `weechat-android/bin/WeechatAndroid-debug.apk`

##Building and using Eclipse
Eclipse is much more user friendly than ant, and I've tried to make it as simple as possible to get started.

1. Start eclipse.  Point it to the eclipse-ws directory inside the cloned repository for it's workspace.
2. File->Import
3. Under General, choose "General / Existing Projects into Workspace"
4. On the next page, choose Browse for "Select root directory", then choose the eclipse-ws directory.
5. Two projects should show up, and make sure the checkboxes next to them are checked.
6. Leave the rest of the settings alone, then click Finish.

###Running the application
1. Run->Run Configurations
2. Expand "Android Application" on the left, then click on "weechat-android".
3. Click Run at the bottom of the window.  Eclipse will launch the program in your emulator if available, or prompt you where to run it.

### Troubleshooting
Eclipse gets confused sometimes.  If you are left with any build errors, right click on the weechat-android project, and select Properties.  Click on the "Android" section on the left hand side, then under Libraries, click Delete, then Add, and choose the weechat-relay project.  Force a rebuild by choosing Project->Clean.
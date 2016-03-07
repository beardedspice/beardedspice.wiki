1. Read [the regular Developers' Guide](https://github.com/beardedspice/beardedspice#developers-guide) to get a feel for how to do this and some key terms such as _MediaStrategy_.
2. Clone the repository and setup CocoaPods using:
    
    ```
    git clone 'https://github.com/beardedspice/beardedspice.git'
    cd beardedspice
    sudo gem install cocoapods
    pod setup
    pod install
    ```
    
3. Run `cd BeardedSpice/Tabs; sdef /path/to/application.app | sdp -fh --basename applicationName`. For example, `sdef /Applications/Radium.app | sdp -fh --basename Radium`. Notice the new `applicationName.h` file.
  * If this fails with the message `sdp: stdin - zero length data` then the application is not configured for scripting, and you cannot add support for it here.
4. Run `cd ../../; open BeardedSpice.xcworkspace` to open the project in Xcode.
5. Make sure that the new header file is added to the "Tabs" group.
6. Create a TabAdapter and implement all the necessary methods. See the other TabAdapters for examples. It is very similar to the creation of a regular MediaStrategy.
7. Import it at the top of and add it to the `defaultNativeAppClasses` of `NativeAppTabRegistry.m`.
    
    **NOTE:** You do __not__ need to add it to the default preferences plist.
    
8. Profit.
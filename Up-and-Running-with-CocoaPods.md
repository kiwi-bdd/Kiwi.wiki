# Installing Kiwi with Cocoapods (http://cocoapods.org)

Getting Kiwi up and running with CocoaPods is easy.  There are a few things you have to do to your project after adding Kiwi to the Podspec file.


- In Xcode, add a Unit Test target named "KiwiUnitTest" to the application project (Add Target / Cocoa Touch Unit Test Bundle).

- Add the Kiwi reference to the PodFile:
```
    platform :ios
    target :KiwiUnitTest, :exclusive => true do
        pod 'Kiwi'
    end
```

- Run `pod install` from the command line.

- Edit the schema for your primary target (eg. MyProject), add the KiwiUnitTest target to the Tests tab (so you can do cmd-U)

- Add the path to the Main Target's executable to the BundleLoader build setting in the KiwiUnitTest Target : eg. $(BUILT_PRODUCTS_DIR)/MyProject.app/MyProject

- Write some test classes, adding them to the KiwiUnitTest target.
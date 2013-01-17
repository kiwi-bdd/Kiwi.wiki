# WORK IN PROGRESS

# Installing Kiwi 2.0.x with Cocoapods

Getting Kiwi up and running with CocoaPods is easy.  If you have a project that doesn't already have a Unit Test target, there are a few things you have to do to your project after adding Kiwi to the Podspec file.

- Install CocoaPods.  See [http://cocoapods.org](http://cocoapods.org)

- In Xcode 4, add a Unit Test target named "KiwiUnitTest" to the application project (Add Target / Cocoa Touch Unit Test Bundle).

- Add the Kiwi reference to the Podfile:
```
    platform :ios
    target :KiwiUnitTest, :exclusive => true do
        pod 'Kiwi'
    end
```

- Run `pod install` from the command line.

- Open the newly created Xcode Workspace file.

- Edit the scheme for your primary target (eg. MyProject), add the KiwiUnitTest target to the Tests tab (so you can do cmd-U)

- Add the path to the Main Target's executable to the Bundle Loader build setting in the KiwiUnitTest Target : eg. `$(BUILT_PRODUCTS_DIR)/MyProject.app/MyProject`

- Write some test classes, adding them to the KiwiUnitTest target.

- Run the Tests (CMD-U or Product->Test).



***
If you created the Unit Test target when you created the project in Xcode, the Xcode template will already have the BundleLoader value set, as well as the test target added to the Schema.
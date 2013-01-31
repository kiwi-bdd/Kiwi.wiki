## \*\*Work In Progress\*\*

This guide is the starting point for the beginner (or rusty vet) Kiwi user in learning how to get, configure, and use Kiwi 2.0 in their iOS projects. By the end of the guide, you will be familiar with the magic of [Cocoapods](http://cocoapods.org) for dependency management, setting up an Xcode project with test support, and writing simple Kiwi specs.

This guide is written for Xcode 4.5 and iOS 5 and above.

## Step 0: Cocoapods

## Step 1: Add Kiwi to Project

## Step 2: Install Pods

## Step 3: Add a Spec



Getting Kiwi up and running with CocoaPods is easy.  If you have a project that doesn't already have a Unit Test target, there are a few things you have to do to your project after adding Kiwi to the Podspec file.

- Install CocoaPods.  See [http://cocoapods.org](http://cocoapods.org)

- In Xcode 4, add a Unit Test target named "KiwiUnitTest" to the application project (Add Target / Cocoa Touch Unit Test Bundle).

- Create or add the Kiwi reference to the Podfile:
```
    platform :ios
    target :KiwiUnitTest, :exclusive => true do
        pod 'Kiwi'
    end
```

- Run `pod install` from the command line.
- Open the newly created Xcode Workspace file.
- You should be able to start creating specs in the KiwiUnitTest target and running them (cmd-U or Product->Test).
- For logic tests, you are done.
- For application tests, add the path to the Main Target's executable to the Bundle Loader build setting in the KiwiUnitTest Target : eg. `$(BUILT_PRODUCTS_DIR)/MyProject.app/MyProject`

***

If you created the Unit Test target when you created the project in Xcode, the Xcode template will already have the BundleLoader value set, as well as the test target added to the Schema.
## \*\*Work In Progress\*\*

This guide is the starting point for the beginner (or rusty) Kiwi user in learning how to get, configure, and use Kiwi 2.0 in their iOS projects. By the end of the guide, you will be familiar with using CocoaPods for dependency management, setting up an Xcode project with test support, and writing simple Kiwi specs.

This guide is written for Xcode 4.5 and iOS 5 and above.

## Step -1: CocoaPods
#### *<font color="#5674b9">You might need this</font>*

If you have CocoaPods installed, <u>skip this step</u>.

In modern industry standard iOS (and OS X) development, you inevitably end up having to use a few open source libraries (e.g. [AFNetworking](https://github.com/AFNetworking/AFNetworking)) in your projects. This brings with it some additional complexity in the form of library configuration, dependency and version management. CocoaPods helps make this complexity less painful to manage. CocoaPods has momentum behind it as the preferred library management tool for the iOS development community, and Kiwi uses CocoaPods as its official installation method as well. Take a look at it even if you are just developing a project for learning purposes.

To install CocoaPods (more info at [CocoaPods](http://cocoapods.org)):
```
$ [sudo] gem install cocoapods
$ pod setup
```

That's it. CocoaPods is ready to go, you can now add Kiwi and over a thousand other libraries to your project.

If you have fresh new OC X Lion, with fresh new Xcode installation from AppStore, you might need to install Xcode command line tools. To do so, open Xcode, Xcode > Preferences will open a dialog "Downloads", on the Component tab, there it is.
 
## Step 0: Setting Up a Unit Test Target
#### *<font color="#5674b9">You might need to do this too</font>*

Before adding Kiwi to your project (you do have one don't you?), lets make sure it has a **Unit Test Target**. This is a target that is run by Xcode when you use test your product.

If you checked "Add Unit Tests" in the project wizard when creating your project or subsequently added a Unit Test Target to your project, then there should already be a unit test target in your project. You can verify this by clicking on the project in the Project Navigator and looking at the Targets of the project. In addition to the Application Target (which has an icon like the letter 'A'), there should be a Unit Test Target (which has a white boxy icon). If this is so, <u>move on to the next step</u>.

If not, we need to add a Unit Test Target to the project.

1. Select the project in the project navigator
2. Select the menu `File -> New -> Target...` which causes the new target wizard to show up. From there select `Other -> Cocoa Touch Unit Testing Bundle`.
3. Give your Unit Test Target an appropriate name e.g. **AmazingAppTests**. Make sure the **Project** setting accurately reflects the project you want to test and click Finish.
4. The Unit Test Target should now be in your project.

Remember the name of your Unit Test Target (e.g. **AmazingAppTests**) before moving on!

## Step 1: Create/Update Podfile and Install Pods
#### *<font color="#5674b9">You definitely need to do this</font>*
Open terminal, and goto the directory where your project's xcodeproj file is.
Edit (or create) Podfile to indicate library dependencies. Use the target name you created in previous step (e.g., AmazingAppTests)

```
platform :ios
target :AmazingAppTests, :exclusive => true do
   pod 'Kiwi'
end
```
After saving the Podfile, following command will download the libraries and configure your project.

```
$ pod insall
``` 

Done. From now on, always open your project with .xcworkspace instead of .xcodeproj. Close your Xcode and open .xcworkspace to continue. 
 
## Step 3: Test Target Configuration
#### *<font color="#5674b9">You will try this and make a mistake the first time - read carefully</font>*

## Step 4: Write a Spec

## Step 5: Venture Forth
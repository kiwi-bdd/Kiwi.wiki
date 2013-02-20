## \*\*Work In Progress\*\*

This guide is the starting point for the beginner (or rusty) Kiwi user in learning how to use Kiwi in their iOS projects. By the end of the guide, you will be familiar with using CocoaPods and setting up an Xcode project with Kiwi specs.

This guide is written for Xcode 4.5 and iOS 5 and above.

## Step -1: CocoaPods
#### *<font color="#5674b9">You might need this</font>*

If you already have [CocoaPods](http://cocoapods.org) installed, <u>skip this step</u>.

In modern iOS development, you inevitably end up using open source libraries (e.g. [AFNetworking](https://github.com/AFNetworking/AFNetworking)) in your projects. This results in additional complexity in the form of library configuration, dependency and version management. CocoaPods helps make this complexity less painful to manage. CocoaPods has momentum behind it as the preferred library management tool of the community, and Kiwi uses CocoaPods as its official installation method.

Install CocoaPods:
```
$ [sudo] gem install cocoapods
$ pod setup
```

That's it. CocoaPods is ready to go.

Finally, we need to make sure Xcode tools are usable from the command line. Open up Xcode and install or make sure Command Line Tools are installed.
```
Preferences -> Downloads -> Components -> Command Line Tools
```

## Step 0: Setting Up a Unit Test Target
#### *<font color="#5674b9">You might need to do this too</font>*

Before adding Kiwi to your project (you do have one don't you?), lets make sure it has a Unit Test Target. This is a target that is run by Xcode when you use test your product.

If you checked `Add Unit Tests` in the project wizard when creating your project or subsequently added a Unit Test Target to your project, then everything should be good to go. You can verify this by clicking on the project in the Project Navigator and looking at the Targets of the project. In addition to the Application Target, there should be a Unit Test Target. If this is so, <u>move on to the next step</u>.

If not, we need to add a Unit Test Target to the project.

1. Select the project in the project navigator
2. Select the menu
```
File -> New -> Target... -> Other -> Cocoa Touch Unit Testing Bundle
```
3. Give your Unit Test Target an appropriate name e.g. `AmazingAppTests`. Make sure the `Project` setting accurately reflects the project you want to test and click Finish.
4. The Unit Test Target should now be in your project.

Remember the name of your Unit Test Target (`AmazingAppTests` above) before moving on.

## Step 1: Create/Update Podfile and Install Pods
#### *<font color="#5674b9">You definitely need to do this</font>*
The next step is creating or updating the `Podfile` for your project. The `Podfile` describes what libraries CocoaPods will be managing for you. To get Kiwi installed, we will add an entry for Kiwi in the file.

Before moving on, **close** Xcode. You'll be reopening the project later.

Create a new file named `Podfile` in your project directory (the same directory that contains the `.xcodeproj` file), or edit it if it already exists. Adapt the `Podfile` to look like below. Make sure to use the target name you created in previous step (e.g. `AmazingAppTests`).

```
# Podfile

platform :ios

#
# some other entries might already exist in the file
# ...
#

# Add Kiwi as an exclusive dependency for the AmazingAppTests target
target :AmazingAppTests, :exclusive => true do
   pod 'Kiwi'
end
```

Save the `Podfile`, and run the following command. CocoaPods will then download and configure the required libraries for your project.

```
$ pod install
```

Check out the advice CocoaPods gives you and heed it. Henceforth, you shall use the `.xcworkspace` file to work on your project.

```
$ open myproject.xcworkspace
```
 
## Step 3: Test Target Configuration
#### *<font color="#5674b9">You will try this and make a mistake the first time - read carefully</font>*

## Step 4: Write a Spec

## Step 5: Venture Forth
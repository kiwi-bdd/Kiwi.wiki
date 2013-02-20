This guide is the starting point for learning how to use Kiwi in iOS projects. By the end of the guide, you will be familiar with using CocoaPods and setting up an Xcode project with Kiwi specs. This is still a **work in progress**.

Requirements:

Xcode | iOS
------|----
4.5+ | 5.0+

## Step -1: CocoaPods
> If you already have [CocoaPods](http://cocoapods.org) installed, **skip this step**.
>
> In modern iOS development, you inevitably end up using open source libraries (e.g. [AFNetworking](https://github.com/AFNetworking/AFNetworking)) in your projects. This results in additional complexity in library management. CocoaPods makes this less painful and is the preferred library management tool for iOS.

1. Install CocoaPods:
```
$ [sudo] gem install cocoapods
$ pod setup
```

2. Finally, we need to make sure Xcode tools are usable from the command line. Open up Xcode and install or make sure Command Line Tools are installed:
```
Preferences -> Downloads -> Components -> Command Line Tools -> Install
```

## Step 0: Setting Up a Unit Test Target
> If your project already has a Unit Test Target, **skip this step**.
>
> Before adding Kiwi to your project, you need a Unit Test Target that is run by Xcode during testing. If you checked "Add Unit Tests" in the project wizard when creating your project or subsequently added a Unit Test Target to your project, then everything should be good to go.

Select the project in the Project Navigator and observe the targets of the project. If there is already a Unit Test Target, **skip this step**. Otherwise, we need to add one.

| Unit Test Target might already exist | If not, add a Unit Test Target |
|--------------------------------------|--------------------------------|
|![getting-started-with-2 0-targetexists](https://f.cloud.github.com/assets/73557/175099/fa44efc0-7b38-11e2-8afa-e43f2c8c1c4a.png)|![getting-started-with-2 0-addingtarget](https://f.cloud.github.com/assets/73557/175125/7211e584-7b3a-11e2-9f4d-ac152effd4a1.png)|

1. Select the project in the Project Navigator.
2. Add a "Cocoa Touch Unit Testing Bundle" to the project:
```
File -> New -> Target... -> Other -> Cocoa Touch Unit Testing Bundle
```
3. Give your Unit Test Target an appropriate name (e.g. "AmazingAppTests"). Make sure the "Project" setting accurately reflects the project you want to test and click "Finish".
4. The Unit Test Target should now be in your project.

Remember the name of your Unit Test Target ("AmazingAppTests" above) before moving on.

## Step 1: Installing Pods
> The next step is creating or updating the Podfile for your project. It describes what libraries CocoaPods will be managing for you. To get Kiwi installed, we will add an entry for Kiwi in the file.
>

1. First, **close** Xcode. You'll be reopening the project later.
2. Create a new file named `Podfile` in the directory that contains the your `.xcodeproj` file, or edit it if it already exists. Adapt the `Podfile` to look like below. Make sure to use the target name from the previous step.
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

3. Install your project's pods. CocoaPods will then download and configure the required libraries for your project:
```
$ pod install
```

4. Heed the advice CocoaPods provides you. Henceforth, you shall use the `.xcworkspace` file to work on your project:
```
$ open myproject.xcworkspace
```

## Step 2: Test Target Configuration
> We need to make sure your Unit Test Target is configured correctly post-Pod installation.

Your test folder on the project navigator will contain auto-generated .h and .m files. Delete the header file. Open the .m file, and replace the content with something like this ..  to test your luck. 

```
#import "MyAmazingAppBrain.h"
#import "Kiwi.h"

SPEC_BEGIN(Test)

describe(@"test", ^{

    it(@"should", ^{
        MyAmazingAppBrain *testme = [[MyAmazingAppBrain alloc] init];
        [[theValue(3) should] equal:theValue([testme getNumber])];
    });
});

SPEC_END
```

Run your test by hitting Product > Test. 
If you get output something like this, congratulation! Start writing real test cases :) 
```
Executed 1 test, with 0 failures (0 unexpected) in 0.029 (0.031) seconds
```

If Product > 'Test' is deactivated, you might need to work on scheme. 
If you got linking errors when executing your tests, probably you might need to configure build options for your test target. 
```
Bundle Loader : $(BUILT_PRODUCTS_DIR)/MyAmazingApp.app/MyAmazingApp
User Header Search Paths : $(SOURCE_ROOT)/Frameworks/Kiwi/Kiwi
```

    
## Step 3: Write a Spec

## Step 4: Venture Forth

## Feedback
For feedback, email allen@lentor.io.

Making a guide is tough work. The following people made it less tough.
- dimsumthinking
- frosty
- jeffremer
- jonah-carbonfive
- MaxGabriel
- mneorr
- shepting
- sojinkim
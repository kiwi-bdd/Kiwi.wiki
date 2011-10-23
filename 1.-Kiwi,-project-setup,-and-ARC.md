For developers who are having issues setting up Kiwi, here is a little help on setting up Kiwi to work with your projects. The main thing most people stumble on is the header search path and linker flag steps.

In addition, the best way to get Kiwi (as of 1.0) working with an ARC project is to use Kiwi as a static library that is linked with your test target. The steps below illustrate getting this to work. Your actual project can be built with ARC turned on, while Kiwi is built without ARC.

* Assuming you already have a project and workspace with a test target ([official docs here](http://developer.apple.com/library/ios/#DOCUMENTATION/Xcode/Conceptual/ios_development_workflow/135-Unit_Testing_Applications/unit_testing_applications.html) ...
* git clone https://github.com/allending/Kiwi.git <your_Kiwi_directory_here>
* Add Kiwi.xcodeproj to the same workspace as your project (literally drag Kiwi.xcodeproj into the File Navigator section of your project)
* Add the Kiwi/Kiwi folder to your test target's "Header search paths" (otherwise the Kiwi files and symbols will not be available for that target)
* It is best to add the "-all_load" linker flag to your test target's "Other linker flags" (otherwise category methods defined by Kiwi probably won't be linked into the test executable because the linker doesn't expect them to be used)

## Feedback
I'm hoping for better official docs to grow from this page based on actual difficulties you have setting up Kiwi, so ping me @alding or allen at the domain allending.com, for any help you need and I will know where these docs are lacking.

## Thanks
Credit to Wesley Moore, Matt di Pasquale, and dimsumthinking for their help.
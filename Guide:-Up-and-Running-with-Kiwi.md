This guide is meant to be a gentle introduction to setting up Kiwi and static libraries in general for use in your own projects. If you know what you are doing, this guide could be compressed to about 6 lines, but we will go into excruciating detail and fix common build problems as they arise to serve as a learning instrument.

We will start from scratch by setting up an iPhone project that is built with ARC, includes a test target, and is linked with a Kiwi static library.

This guide assumes and uses screenshots of Xcode 4.2 for illustrative purposes. The name of the sample project in the guide below will be PhotoSection, but it should be trivial to adapt for your own use.

# Creating and Examining a New Project.

* Create a new master detail iPhone project in Xcode 4.2, and call it PhotoSection. Make sure that the **Use Automatic Reference Counting** and **Include Unit Tests** options are checked during the project creation phase.

![1](http://allending.github.com/Kiwi/up_and_running_with_kiwi/1_creating_new_project.jpeg)

* Click on the PhotoSection project in the Project Navigator on the left side of Xcode. We can see that Xcode has created an app target called **PhotoSection** and a test target called **PhotoSection Tests**.

![2](http://allending.github.com/Kiwi/up_and_running_with_kiwi/2_xcode_created_test_target.jpeg)

* Xcode also added starter test files called **PhotoSectionTests.h** and **PhotoSectionTests.m**. As you can see, I also did some tidying up of the project groups in the project navigator.

![3](http://allending.github.com/Kiwi/up_and_running_with_kiwi/3_xcode_created_starter_test_file.jpeg)

* Let's examine the test target Xcode created for us. Click on the **PhotoSection Tests** target and then on **Build Settings**.
* Find the **Bundle Loader** setting, and we can see that it is filled in.

![4](http://allending.github.com/Kiwi/up_and_running_with_kiwi/4_examine_test_target_bundle_loader.jpeg)

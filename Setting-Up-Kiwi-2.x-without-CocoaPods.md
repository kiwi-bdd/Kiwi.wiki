The recommended means of adding Kiwi to a project is to use the CocoaPods-based setup described in [[Getting Started with Kiwi 2.0]]. However, if you would prefer to set up Kiwi without using CocoaPods, you can follow the steps described here.

## Summary

These are the steps:

0. Create an Xcode application project with a unit-test target, or add a unit-test target to an existing project.
0. Download Kiwi.
0. Add the Kiwi project to the Xcode workspace.
0. Add the Kiwi headers directory to **User Headers Search Path** of the test target.
0. Add the **libKiwi.a** static library to the test target.
0. Add the `-all_load` or `-force_load libKiwi.a` option to the **Other Linker Flags** of the test target.

## Detailed Instructions

See [[Guide: Up and Running with Kiwi]] for details of setting up a test project and adding the Kiwi library.
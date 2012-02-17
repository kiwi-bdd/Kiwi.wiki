-This guide is meant to be a gentle introduction to setting up Kiwi and static libraries in general for use in your own projects. If you know what you are doing, this guide could be compressed to about 6 pithy lines, but we will go into excruciating detail and fix common build problems as they arise for instructive purposes.
2	 	
-
3	 	
-We will start from scratch by setting up an iPhone project that is built with ARC, includes a test target, and is linked with a Kiwi static library.
4	 	
-
5	 	
-This guide assumes and uses screenshots of Xcode 4.2 for illustrative purposes. Also, I expect that you will be using Clang as the compiler Xcode is using throughout. If you are running Xcode 4.2, this should already be the case.
6	 	
-
7	 	
-The name of the sample project in the guide below will be PhotoSection, but it should be trivial to adapt for your own use.
8	 	
-
9	 	
-# 1. Creating and Examining a New Project
10	 	
-
11	 	
-* Create a new master detail iPhone project in Xcode 4.2, and call it PhotoSection. Make sure that the **Use Automatic Reference Counting** and **Include Unit Tests** options are checked during the project creation phase.
12	 	
-
13	 	
-![1](http://allending.github.com/Kiwi/up_and_running_with_kiwi/1_creating_new_project.jpeg)
14	 	
-
15	 	
-* Click on the PhotoSection project in the Project Navigator on the left side of Xcode. We can see that Xcode has created an app target called **PhotoSection** and a test target called **PhotoSection Tests**.
16	 	
-
17	 	
-![2](http://allending.github.com/Kiwi/up_and_running_with_kiwi/2_xcode_created_test_target.jpeg)
18	 	
-
19	 	
-* Xcode also added starter test files called **PhotoSectionTests.h** and **PhotoSectionTests.m**. As you can see, I also did some tidying up of the project groups in the project navigator.
20	 	
-
21	 	
-![3](http://allending.github.com/Kiwi/up_and_running_with_kiwi/3_xcode_created_starter_test_file.jpeg)
22	 	
-
23	 	
-* Let's examine the test target Xcode created for us. Click on the **PhotoSection Tests** target and then on **Build Settings**.
24	 	
-* Find the **Bundle Loader** setting, and we can see that it is filled in.
25	 	
-* Find the **Test Host** setting, and we can see that it is also filled in.
26	 	
-* These two settings means that the test target that Xcode has created is an **Application Unit Test Target**.
27	 	
-* For our purposes, this is fine.
28	 	
-* You can find more details about what this means in comparison to a **Logic Unit Test Target** at the official Apple documentation [here](http://developer.apple.com/library/ios/#documentation/Xcode/Conceptual/ios_development_workflow/135-Unit_Testing_Applications/unit_testing_applications.html).
29	 	
-
30	 	
-![4](http://allending.github.com/Kiwi/up_and_running_with_kiwi/4_examine_test_target_bundle_loader.jpeg)
31	 	
-
32	 	
-* Click the **PhotoSection** app target and look through its build settings. The target is built with ARC (Automatic Reference Counting) enabled. Kiwi is not written to use ARC internally, but your own projects can be ARC enabled and link to a Kiwi static library without problems.
33	 	
-
34	 	
-![5](http://allending.github.com/Kiwi/up_and_running_with_kiwi/6_examine_app_target_arc_enabled.jpeg)
35	 	
-
36	 	
-* Run the **Test** action through the **Product** menu item, or by using **Cmd-U**. It works fine although we get alerted to a failing test in PhotoSectionTests.m.
37	 	
-* This shows that the test target is working fine, so lets make a quick fix as in the image below to get the test passing. Once you have made the change below run the **Test** action again to verify the issue has been fixed.
38	 	
-* We now have an iPhone project with a working test target. Time to move on to Kiwi.
39	 	
-
40	 	
-![6](http://allending.github.com/Kiwi/up_and_running_with_kiwi/7_fix_xcode_starter_test.jpeg)
41	 	
-
42	 	
-# 2. Adding Kiwi to the Project
43	 	
-
44	 	
-* The best way to use Kiwi in your project is to set up an Xcode workspace that contains both your app project and the Kiwi project, which is what we will guide you through.
45	 	
-* Checkout Kiwi from GitHub somewhere onto your machine.
46	 	
-* Drag the Kiwi.xcodeproj file from OS X Finder directly into Xcode's Project Navigator.
47	 	
-
48	 	
-![7](http://allending.github.com/Kiwi/up_and_running_with_kiwi/8_drag_kiwi_into_workspace_good.jpeg)
49	 	
-
50	 	
-* Xcode will prompt you about creating a workspace. Accept, and create the workspace file somewhere that makes sense. For the example in this guide, we have saved the workspace file in the same directory as the project file.
51	 	
-
52	 	
-![8](http://allending.github.com/Kiwi/up_and_running_with_kiwi/10_xcode_prompts_to_create_workspace.jpeg)
53	 	
-
54	 	
-* Once the workspace has been created, you should also also see Kiwi in the project navigator.
55	 	
-
56	 	
-![9](http://allending.github.com/Kiwi/up_and_running_with_kiwi/11_workspace_created_and_kiwi_added.jpeg)
57	 	
-
58	 	
-* Click on the Kiwi project in the Project Navigator. Then, examine the Kiwi target (you can ignore the KiwiTests and KiwiExamples targets). You will be able to see that the Kiwi target builds a static library with ARC disabled. 
59	 	
-
60	 	
-![10](http://allending.github.com/Kiwi/up_and_running_with_kiwi/12_kiwi_static_library_arc_disabled.jpeg)
61	 	
-
62	 	
-* Make sure that the active target in Xcode is **PhotoSection > iPhone (some version) Simulator**. This should already be the case, but check anyway because adding Kiwi to the workspace would have caused more targets to become available.
63	 	
-
64	 	
-![11](http://allending.github.com/Kiwi/up_and_running_with_kiwi/13_correct_active_target.jpeg)
65	 	
-
66	 	
-# 3. @try-ing to Use Kiwi
67	 	
-
68	 	
-* First, a note. There are a number of configuration issues involved when using Kiwi. For instructional purposes, this guide purposefully fixes these issue only as they are encountered to simulate the typical problems many people face when setting up libraries like Kiwi for iOS projects.
69	 	
-* Now that we have Kiwi in our workspace, let's create a Kiwi spec (or test) file.
70	 	
-* Create a new empty file called **MathSpec.m**. I recommend using the **Other->Empty** file template to avoid the noise present in the other file templates. Note that you do not need a **.h** file because the spec will be completely defined in the **.m**.
71	 	
-* It is neater if **MathSpec.m** is created in the **PhotoSection Tests** group in the Project Navigator.
72	 	
-* _Importantly_, make sure that during the file creation phase, **MathSpec.m** is added to the **PhotoSectionTests** target, and not the **PhotoSection** target. Every spec/test file you ever create should only ever be added to test target, or the compiled source for the spec will end up in your app!
73	 	
-
74	 	
-![12](http://allending.github.com/Kiwi/up_and_running_with_kiwi/14_create_spec_file.jpeg)
75	 	
-
76	 	
-# 4. First Problem - Missing Headers
77	 	
-
78	 	
-* In **MathSpec.m**, add the line `#import "Kiwi.h"` at the top. This is a convenience header that makes all the Kiwi class, function, and macro declarations visible.
79	 	
-* Try running the **Test** action through the **Product** menu item, or by using **Cmd-U** like before.
80	 	
-
81	 	
-![13](http://allending.github.com/Kiwi/up_and_running_with_kiwi/15_add_import_and_test.jpeg)
82	 	
-
83	 	
-* It fails because we are trying to `#import "Kiwi.h"`, but for the current active target **PhotoSection**, no such file is visible to the compiler. We are going to have to tell it where to look.
84	 	
-
85	 	
-![14](http://allending.github.com/Kiwi/up_and_running_with_kiwi/16_fails_no_kiwi_headers.jpeg)
86	 	
-
87	 	
-* Click on the PhotoSection project and the **PhotoSectionTests** target and bring up its build settings.
88	 	
-* Look for the **User Header Search Paths** row, and add the directory that contains Kiwi.h to it as in the image below. On my machine, the path to this directory is `/Users/allen/Work/Kiwi/Kiwi`.
89	 	
-* Try running the **Test** action again. It should succeed without issues this time because Kiwi.h is now visible to the compiler. You should also see some console log output about the test run.
90	 	
-
91	 	
-![15](http://allending.github.com/Kiwi/up_and_running_with_kiwi/17_add_kiwi_to_search_path.jpeg)
92	 	
-
93	 	
-# 5. Second problem - Undefined Symbols
94	 	
-
95	 	
-**In Progress**
96	 	
-
97	 	
-* Add the following code to the almost empty **MathSpec.m** file. It declares and defines a spec which does not have any actual examples/tests.
98	 	
-
99	 	
-        SPEC_BEGIN(MathSpec)
100	 	
-
101	 	
-        SPEC_END
102	 	
-
103	 	
-* Run the **Test** action again. Oops, we seem to have another build failure.
104	 	
-
105	 	
-![16](http://allending.github.com/Kiwi/up_and_running_with_kiwi/19_empty_spec_fails.jpeg)
106	 	
-
107	 	
-* Click on the Xcode Issue Navigator (the fourth icon on the left pane). We see it complaining about undefined symbols (`_OBJC_METACLASS_$_KWSpec", referenced from:` ...).
108	 	
-* The problem is the test target has been compiled, but during the linking phase the source that the `SPEC_BEGIN(MathSpec)` and `SPEC_END` macros expands to compiles into object files that have to be linked against symbols in the Kiwi static library, but the linker cannot find them.
109	 	
-* What we did earlier made the Kiwi headers available to the compiler, but we also need to link the target to the Kiwi static library.
110	 	
-
111	 	
-![17](http://allending.github.com/Kiwi/up_and_running_with_kiwi/20_issue_navigator_undefined_symbol.jpeg)
112	 	
-
113	 	
-* Open the **PhotoSectionTests** target again. This time, open the Build Phases tab.
114	 	
-* libKiwi.a needs to be listed in the **Link Binary With Libraries** table but it is not.
115	 	
-* Click the + symbol, search for **libKiwi.a**, and add it. Note that the reason **libKiwi.a** is listed here is because we added the Kiwi project to the workspace and Xcode sees that the Kiwi project has a target that builds a static library.
116	 	
-
117	 	
-![18](http://allending.github.com/Kiwi/up_and_running_with_kiwi/22_add_kiwi_static_library.jpeg)
118	 	
-
119	 	
-* A **libKiwi.a** item should also show up in the table and in the Project Navigator.
120	 	
-* You can drag the **libKiwi.a** item in the Project Navigator to a group that pleases you like I have.
121	 	
-
122	 	
-![18](http://allending.github.com/Kiwi/up_and_running_with_kiwi/23_kiwi_static_library_added.jpeg)
123	 	
-
124	 	
-* Run the **Test** action again. Success! We are almost done.
125	 	
-
126	 	
-# 6. Final Problem - Missing Category Methods
127	 	
-
128	 	
-* Fill in the **MathSpec.m** file with the contents below.
129	 	
-
130	 	
-        #import "Kiwi.h"
131	 	
-        
132	 	
-        SPEC_BEGIN(MathSpec)
133	 	
-        
134	 	
-        describe(@"Math", ^{
135	 	
-            it(@"is pretty cool", ^{
136	 	
-                NSUInteger a = 16;
137	 	
-                NSUInteger b = 26;
138	 	
-                [[theValue(a + b) should] equal:theValue(42)];
139	 	
-            });
140	 	
-        });
141	 	
-        
142	 	
-        SPEC_END
143	 	
-
144	 	
-* Run the **Test** action like before.
145	 	
-* We don't get a build error now, but the test runs and fails when it seems like it should pass.
146	 	
-
147	 	
-![19](http://allending.github.com/Kiwi/up_and_running_with_kiwi/25_writing_a_spec_fails.jpeg)
148	 	
-
149	 	
-* We will use the Log Navigator to figure out what went wrong. Click on the Xcode Log Navigator (the last icon on the left pane) and the select the top item in the navigator, which should be **Test PhotoSectionTests**.
150	 	
-* This brings up the log for the latest test run.
151	 	
-* It tells us that the test failed because of an `NSInvalidArgumentException ... unrecognized selector sent ...`.
152	 	
-* The problem this time is that Kiwi uses Objective-C category methods extensively and during the linking phase, the linker omitted Kiwi symbols that appeared to be unused from the binary. 
153	 	
-* Fixing this problem requires another visit to the test target build settings.
154	 	
-
155	 	
-![20](http://allending.github.com/Kiwi/up_and_running_with_kiwi/26_log_navigator_unrecognized_selector.jpeg)
156	 	
-
157	 	
-* Open up the build settings of the **PhotoSectionTests** target.
158	 	
-* Look for the **Other Linker Flags** field and fill it with **-all_load**. This will force the linker to load every object from every library it sees, which in our case means that everything from **libKiwi.a** will be loaded into the target binary.
159	 	
-
160	 	
-![21](http://allending.github.com/Kiwi/up_and_running_with_kiwi/27_add_all_load_flag.jpeg)
161	 	
-
162	 	
-* Try out the **Test** action for a final time.
163	 	
-* The spec should run and pass. Everything finally works.
164	 	
-* Writing good specs or tests, another matter entirely.
165	 	
-
166	 	
-![22](http://allending.github.com/Kiwi/up_and_running_with_kiwi/28_finally_works.jpeg)
167	 	
-
168	 	
-# 7. Done
169	 	
-
170	 	
-* This guide is detail heavy on purpose, so here is the 1 minute summary of what needs to be done to get Kiwi to work:
171	 	
-  * Add a test target to your app project.
172	 	
-  * Bring in the Kiwi project into your workspace to make the **libKiwi.a** static library available.
173	 	
-  * Make sure spec/test files are added only to the test target.
174	 	
-  * Add the Kiwi headers directory to your **User Headers Search Path** of the test target.
175	 	
-  * Link the test target with the Kiwi static library.
176	 	
-  * Add the -all_load flag to the **Other Linker Flags** of the test target.
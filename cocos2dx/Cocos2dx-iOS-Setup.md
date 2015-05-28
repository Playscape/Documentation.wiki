In this tutorial we'll be integrating the plugin with a project which targets iOS. 

> - **NOTES**
> - This tutorial assumes we're using OSX, with Xcode 5 installed, and that we already have an app compiling and running on an iOS device

<a name="step1" />
##Step 1, Preparing the workspace
1. Copy the PlayscapePubkitCocos2D-x directory to the same directory so that your project directory layout should look like this:
 1. PlayscapePubkitCocos2D-x
 1. [[Your Project]]

1. Playscape's publishing kit requires the following frameworks:
 1. AdSupport.framework
 1. Security.framework
 1. CoreLocation.framework
 1. SystemConfiguration.framework
 1. StoreKit.framework

1. Next, the kit requires the following all static libraries from PlayscapePubkitCocos2D-x/proj.ios/prebuilt/libraries (5 libraries)

1. Finally, we need to add PlayscapePubkitCocos2D-x/include to the header search paths. After completing this, the app should compile, but fail to run. The rest of this section contains details of how to perform each of the above steps.

###Adding a framework
<img src="./cocos2dx/images/ios_add_framework.png">
<img src="./cocos2dx/images/ios_add_framework_2.png">

1. Select the project.
1. Go to Build Phases.
1. Click the "+" sign.
1. Look for the framework.
1. Click "Add".

###Adding the static libraries

Follow steps 1-3 from previous guide, then:

<img src="./cocos2dx/images/ios_add_static_libs.png">
<img src="./cocos2dx/images/ios_add_static_libs_2.png">

1. Click "Add Other…".
1. Navigate to PlayscapePubkitCocos2D-x/proj.ios/prebuilt/libraries and select all five ".a" files.
1. Click "Open".

Finally, the list of linked binaries should look like:

<img src="./cocos2dx/images/ios_verify_libs.png">

###Adding the static libraries

<img src="./cocos2dx/images/ios_add_header_search_bar.png">

1. Select your project.
1. Select "Build Settings", type "header search" in the search bar to filter the rest of the settings.
1. Double click the value right to "Header Search Paths".
1. Click the "+" sign.
1. On the new row, type "$(SRCROOT)/../../PlayscapePubkitCocos2D-X/include".
You might have to change this path in case your project has directory structure different than that of SimpleGame.

###Adding the static libraries
Copy the contents of PlayscapePubkitCocos2D-x/proj.ios/plists/debug.plist into your own plist. Insert the text just before the closing tag </dict>. You need to set the PlayscapeReporterId value (ask playscape team for this identifier). 
The final release version should contain values from PlayscapePubkitCocos2D-x/proj.ios/plists/release.plist.

[Back to top](#top)

<a name="step2" />
##Step 2, Adding required callbacks
The final steps is to Initialize publishing kit: call to PlayscapeX::onApplicationLaunched at startup using your AppDelegate::applicationDidFinishLaunching

```cpp
// At AppDelegate.cpp

#include "playscape/PlayscapeX.h"
#include "playscape/Report.h"

// ...

using playscape::PlayscapeX;
using playscape::Report;

// ...

bool AppDelegate::applicationDidFinishLaunching()
{
	PlayscapeX::onApplicationLaunched();

	// Just to test the integration:
	Report::getInstance().ReportEvent("Hello world!");

	// ...
}
```

[Back to top](#top)
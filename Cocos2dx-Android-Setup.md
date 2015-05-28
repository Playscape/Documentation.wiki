This document will guide you through the process of configuring your cocos2dx project for Android


> - **NOTES**
> - This tutorial was tested on Eclipse Kepler 4.3 with ADT 22.3 plugin with Cocos2D-x 2.2.3.

<a name="step1" />
##Step 1, Add Required Environment Variables
You must set the following environment variables
<br></br>

1. NDK_PATH path to NDK, we've tested with android-ndk-r9d which is the latest at the time of writing, please go to https://developer.android.com/tools/sdk/ndk/index.html to obtain it
1. COCOS2DX_ROOT path to where your cocos2d-x directory resides.

<a name="step2" />
##Step 2, Preparing the workspace


1. Copy %COCOS2DX_ROOT%/samples/Cpp/SimpleGame to a directory, so we won't ruin the original.
1. Copy the PlayscapePubkitCocos2D-x directory to the same directory so that your project directory layout should look like this:
  1. PlayscapePubkitCocos2D-x
  1. [[Your_Project_Root]]
  1. Copy Google play services from <android-sdk>/extras/google/google_play_services/libproject/google-play-services_lib/ or alternatively,
1. Open Eclipse and choose File > Import from the Import dialog expand Android and choose Existing Android Code Into Workspace. Click Next. <img src="./cocos2dx/images/android_eclipse_preparing_workspace.png">
1. In the Import Projects dialog, enter the path to the directory in which you put the project and click the Refresh button. <img src="./cocos2dx/images/android_eclipse_import_projects_2.png">
1. You will now see 3  projects, import both of them into the workspace by clicking Finish. <img src="./cocos2dx/images/android_eclipse_import_projects_3.png">
1. Repeat the same process for the cocos2dx Android lib project, it is located in %COCOS2DX_ROOT%/cocos2dx/platform/android/java
1. [[Your_Project]] must reference both PlayscapePublishingKitX and libcocos2dx –
right click [[Your_Project]], go to Properties, choose Android from the left pane and on the right, remove any broken references (the ones with red X).

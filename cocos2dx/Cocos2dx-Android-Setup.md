This document will guide you through the process of configuring your cocos2dx project for Android


> - **NOTES**
> - This tutorial was tested on Eclipse Kepler 4.3 with ADT 22.3 plugin with Cocos2D-x 2.2.3.

<a name="step1" />
##Step 1, Add Required Environment Variables
You must set the following environment variables
<br></br>

1. NDK_PATH path to NDK, we've tested with android-ndk-r9d which is the latest at the time of writing, please go to https://developer.android.com/tools/sdk/ndk/index.html to obtain it
1. COCOS2DX_ROOT path to where your cocos2d-x directory resides.

[Back to top](#top)

<a name="step2" />
##Step 2, Preparing the workspace


1. Copy %COCOS2DX_ROOT%/samples/Cpp/SimpleGame to a directory, so we won't ruin the original.
1. Copy the PlayscapePubkitCocos2D-x directory to the same directory so that your project directory layout should look like this:
  1. PlayscapePubkitCocos2D-x
  1. [[Your_Project_Root]]
  1. Copy Google play services from <android-sdk>/extras/google/google_play_services/libproject/google-play-services_lib/ or alternatively,
1. Open Eclipse and choose File > Import from the Import dialog expand Android and choose Existing Android Code Into Workspace. Click Next. <img src="./cocos2dx/images/android_eclipse_preparing_workspace.png">
1. In the Import Projects dialog, enter the path to the directory in which you put the project and click the Refresh button. <img src="./cocos2dx/images/android_eclipse_import_projects.png">
1. You will now see 3  projects, import both of them into the workspace by clicking Finish. <img src="./cocos2dx/images/android_eclipse_import_projects_2.png">
1. Repeat the same process for the cocos2dx Android lib project, it is located in %COCOS2DX_ROOT%/cocos2dx/platform/android/java
1. [[Your_Project]] must reference both PlayscapePublishingKitX and libcocos2dx –
right click [[Your_Project]], go to Properties, choose Android from the left pane and on the right, remove any broken references (the ones with red X). Click Add… and add PlayscapePublishingKitX, libcocos2dx and google-play-services_lib. <img src="./cocos2dx/images/android_eclipse_import_projects_2.png">
1. Edit [[Your Project]]/proj.android/jni/Android.mk:
  1.	LOCAL_C_INCLUDES add path to PlayscapePubkitCocos2D-X/include
  1.	LOCAL_SHARED_LIBRARIES add these libs: playscape_pubkit_cocos2dx_shared gnustl_shared (Figure ‎8 5- Android.mk 2).
  1.	Add PlayscapePubkitCocos2D-X/proj.android/prebuilt to ndk modules import path (Figure ‎8 5- Android.mk 3).
  1.	Import the modules playscape_pubkit and playscape_pubkit_cocos2dx <img src="./cocos2dx/images/android_mk.png">
1. Don't forget to edit SimpleGame/proj.android/build_native.sh and set COCOS2DX_ROOT env var to Cocos2D-x full path.
1. The project is now integrated!

[Back to top](#top)

<a name="step3" />
##Step 3, Configure the project

1. Configure the manifest
   1. Copy these lines:
```C#
<supports-screens
        android:anyDensity="true"
        android:largeScreens="true"
        android:normalScreens="true"
        android:smallScreens="true" />
```
into [[Your_Project_Root]]/proj.android/AndroidManifest.xml outside of 'application' tag, and save the file.

_Notice: PlayScape SDK is merging AndroidManifest files during the build process. Check if in your AndroidManifest exists some duplicated data with PlayscapePubkitCocos2D-X/proj.android/ManifestTemplate/TemplateAndroidManifest.xml. (for instance, com.google.android.gms.ads.AdActivity). If something exists - please, remove it._
 
1. Configure the build
  1. Copy PlayscapePubkitCocos2D-X/build/custom_rules.xml to your project home. Merge the custom_rules.xml file with your own file.
  1. Open on ./[[Your_Project_Root]]/proj.android/ant.properties file and add the following keys:

```C#
// The API key identifies your title in Playscape's backend. 
// You can retrieve the API Key from Playscape's dashboards
playscape.api.key=<your API-Key>

// Should be false by default - unless you know what you're doing
playscape.debug=false

// Our api endpoint
playscape.base.url=https://playscape-backend-prod.appspot.com

//The purpose of the following key is to enable/disable Playscape Publishing Kit Ad system.
//Please set it to false only if you know for sure you don't use the ad system. otherwise, set it to true
//By setting it to false the kit will be integrated without ad networks libraries. This will reduce the size of the integrated kit.
playscape.ads.enabled=false

//The purpose of the following key is to include/exclude armeabi architecture.
//Please set it to false only if you know for sure you don't want to include the armeabi architecture. otherwise, set it to true
//By setting it to false the kit will be remove it from build. This will reduce the size of the integrated kit.
playscape.armebi.include=true

//The purpose of the following key is to include/exclude Playscape Exchange from your game.
//Please set it to false only if you know for sure you don't want to include the Playscape Exchange. Otherwise, set it to true
//By setting it to false the kit will be remove it from build. This will reduce the size of the integrated kit.
playscape.exchange.include=true
```

 The API Key is created when you configure your application in the [Playscape Exchange](http://exchange.playscape.com). To get your API key click on the Apps tab After logging in, Your the API Key is displayed in the game list under the appropriate column:
<br></br>
<img src="./Images/APIKey.png" />
<br></br>

[Back to top](#top)

<a name="step3" />
##Step 4, Build your project

To build your project simply run the following line from the ./[[Your Project]]/proj.android/
```base
ant release
```
[Back to top](#top)
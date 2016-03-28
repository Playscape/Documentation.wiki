<a name="top" />

**Latest version: 1.16 **
<br></br>
## Intro
In this tutorial we'll be setting up the plugin with your Unity project

> **NOTES:**
> - Please note that you need an active account before you can integrate the Publishing Kit
> - The Publishing Kit incorporates additional functionality other than Playscape Exchange. Those features are beyond the scope of this document
> - If you have any questions, please contact us via [support@playscape.com](mailto:support@playscape.com)

<br></br>
<a name="step1" />
##Step 1, Adding the Publishing Kit to your Unity project
In order to add the Publishing Kit to your game please follow the following steps:

1. If you are upgrading from a previous version of the PublishingKit please delete the following folders:
 * /Assets/Plugins/Android/PlayscapeManifestFragments
 * /Assets/Plugins/Android/PlayscapePublishingKit
 * /Assets/Plugins/iOS/libplayscape_pubkit_lib.a
 * /Assets/Plugins/iOS/libplayscape_utils.a
 * /Assets/Plugins/iOS/libpRemoteLogger.a
 * /Assets/Plugins/iOS/playscape_config.plist_fragment
 * /Assets/Plugins/Playscape
 * /Assets/Temp
 * /Assets/StreamingAssets/fonts
 * /Assets/StreamingAssets/level_up_icons
 * /Assets/StreamingAssets/playscape
 * /Assets/StreamingAssets/playscape_bootstrap
 * /Assets/StreamingAssets/WelcomeMessage
1. Unzip the SDK files to a temporary folder<br></br>
1. Import _PlayscapePublishingKit.unitypackage_ as a Custom Package (or drag and drop it to your "Assets" folder under the "Project" Window)
1. Import all the package's items by pressing "All" and then "Import". **IMPORTANT NOTE: If you already have an AndroidManifest.xml file under /Assets/Plugins/Android, uncheck it before pressing "Import"**



[Back to top](#top)


<br></br>
<a name="step2" />
##Step 2, Import Google Play Services
If you haven't done so before, it is required to integrate the Google Play Services, this is due to the usage of some internal tools, which are bundled with Google Play Services. There is an official Unity plugin for that, grab it from: https://github.com/playgameservices/play-games-plugin-for-unity

[Back to top](#top)

<br></br>
<a name="step3" />
##Step 3, Configure the plugin
1. In Unity editor, go to the menu Window > Playscape Publishing Kit Configuration…
1. Configure the two elements
<img src="./Unity/images/setup_project.png" />

| name  | description  |                        
|----|---|
| API-Key | The API key identifies your title in Playscape's backend. You can retrieve the API Key from Playscape's dashboards. |
| EnableAdsSystem| checkbox is used to activate the mediation system. Do not turn this off unless your 100% sure of what you're doing |
| Include Architecture| checkbox is used to include/exclude armeabi architecture. Do not turn this off unless your 100% sure of what you're doing |
<br></br>
 The API Key is created when you configure your application in the [Playscape Exchange](http://exchange.playscape.com). To get your API key click on the Apps tab After logging in, Your the API Key is displayed in the game list under the appropriate column:
<br></br>
<img src="./Images/APIKey.png" />
<br></br>
[Back to top](#top)

<br></br>
<a name="step4" />
##Step 4, Adding Required Prefabs
From the project's browser, drag and drop the PlayscapeManager prefab from the Plugins/Playscape/Resources directory into the Hierarchy of your first scene. 
<img src="./Unity/images/AddPrefab.png" />
This is the bootstrap GameObject of the kit, it will perform required initialization.
<br></br>
[Back to top](#top)


<a name="step6" />
##Step 6, Building your game
### Building for Android
1. In Unity Editor, go to the menu File >Build Settings… 
1. Uncheck Google Android Project if it is checked
1. If you are still in development of the game, check Development Build, otherwise, if releasing, leave it unchecked.
1. Choose your location of the APK file

<img src="./Unity/images/unity_build_screen.png" />

> **Android specific Notes:**
> - By default, manifests are merged automatically, your original manifest file will be renamed to  	AndroidManifest.xml.bak whereas the merged file will be named AndroidManifest.xml and be ready for use. Should the manifest merger fail due to a conflict or an error, you can do the procedure yourself 
manually as follows:
  1. Go to Assets/Plugins/Android/PlayscapeManifestFragments directory.
  1. Open PlayscapeAndroidManifest.xml
  1. Go over each tag EXCEPT <application> in <manifest> and copy to <manifest> in AndroidManifest.xml.
  1. Go over each tag inside <application> and copy to <application> in AndroidManifest.xml.
  1. Open AndroidManifest.xml and replace all instances of PACKAGE_NAME with the package name of your game, e.g com.mycompany.my_game


### Building for iOS
1. In Unity Editor, go to the menu File >Build Settings… 
1. Check Development Build
1. Click on Build choose a path, once the sources are ready compile in Xcode 5.x.
<img src="./Unity/images/unity_ios_build_screen.png" />

> **iOS specific Notes:**
> - When the build is ready, the publishing kit tries to patch the output xcode project, in case you fail to compile on iOS due to linking errors you need to make sure that the following libs are linked with your game:

<img src="./Unity/images/unity_ios_notes.png" />

1. Open Build Phases by clicking on your project on the left pane.
1. Click the (4) + if and add (1) AdSupport.framework and (2) CoreLocation.framework if missing.
1. Make CoreLocation.framework status set to (3) Optional
[Back to top](#top)

[Back to top](#top)
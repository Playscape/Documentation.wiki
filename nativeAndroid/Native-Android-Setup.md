This document will guide you through the process of configuring your Android project

## Plugin Structure

The figure below provides a visual view of the plugin structure

``` txt
PlayscapePubKitAndroid
  |-- docs                  // contains all documentation files
  |-- build
  |   |--' custom_rules.xml // Our custom build step - should be copied in project root
  |   |--' tools            
  |-- ManifestTemplate  
  |   |--' TemplateAndroidManifest.xml // A basic manifest to use - should be merged with developer's AndroidManifest.xml file)
  |-- libproject            // contains the android ant library 
  |   |-- src               
  |   |-- libs              
  |   |-- res               
  |   |-- assets            
  |   |-- gen               
  |   |--` build.xml        
  |   |--' AndroidManifest.xml 
  |   |--' project.properties  
```
<a name="step1" />
##Step 1, Preparing the workspace

1. Copy the PlayscapePubkitAndroid directory to the same directory so that your project directory layout should look like this:
  1. PlayscapePubkitAndroid
  1. [[Your_Project_Root]]
  1. Copy Google play services from <android-sdk>/extras/google/google_play_services/libproject/google-play-services_lib/ or alternatively,
1. Open Eclipse and choose File > Import from the Import dialog expand Android and choose Existing Android Code Into Workspace. Click Next. 

<img src="./nativeAndroid/images/android_eclipse_preparing_workspace.png" width="400px" heigh="521px">

1. In the Import Projects dialog, enter the path to the directory in which you put the project and click the Refresh button. 

<img src="./nativeAndroid/images/android_eclipse_import_projects.png">

1. You will now see 3  projects, import both of them into the workspace by clicking Finish. 

<img src="./nativeAndroid/images/android_eclipse_import_projects_2.png">

1. [[Your_Project]] must reference PlayscapePubkitAndroid/libproject –
right click [[Your_Project]], go to Properties, choose Android from the left pane and on the right, remove any broken references (the ones with red X). Click Add… and add PlayscapePubkitAndroid/libproject and google-play-services_lib. 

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
into [[Your_Project_Root]]/AndroidManifest.xml outside of 'application' tag, and save the file.

_Notice: PlayScape SDK is merging AndroidManifest files during the build process. Check if in your AndroidManifest exists some duplicated data with PlayscapePubkitAndroid/ManifestTemplate/TemplateAndroidManifest.xml. (for instance, com.google.android.gms.ads.AdActivity). If something exists - please, remove it._

1. Configure the build
  1. Copy PlayscapePubkitAndroid/build/custom_rules.xml to your project home. Merge the custom_rules.xml file with your own file.
  1. Open on ./[[Your_Project_Root]]/ant.properties file and add the following keys:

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

To build your project simply run the following line from the ./[[Your Project]]/libproject/
```base
ant release
```
[Back to top](#top)
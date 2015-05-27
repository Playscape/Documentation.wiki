<a name="top" />

**Latest version: 1.6.0**
<br></br>
## Intro
|   |   |                        
|---|---|
| **This document describes the procedure of integrating Playscape Publishing Kit  for Unity into your game. After this simple process you will be able to enjoy Playscape distribution and optimization services** |  [<img src="http://exchange.playscape.com/wp-content/uploads/2015/03/phones.png" width="2000px">](Unity-documentation)


> **NOTES:**
> - Please note that you need an active account before you can integrate the Publishing Kit
> - The Publishing Kit incorporates additional functionality other than Playscape Exchange. Those features are beyond the scope of this document
> - If you have any questions, please contact us via [support@playscape.com](mailto:support@playscape.com)

<br></br>
<a name="step1" />
##Step 1, Adding the Publishing Kit to your Unity project
In order to add the Publishing Kit to your game please follow the following steps:

**1.** Unzip the SDK files to a temporary folder<br></br>
**2.** Import _PlayscapePublishingKit-x.x.x.unitypackage_ as a Custom Package (or drag and drop it to your "Assets" folder under the "Project" Window)

<img src="./unity/images/unity-android-import-package.png" />

**3.** Import all the package's items by pressing "All" and then "Import". If you already have an AndroidManifest.xml file, uncheck it before pressing "Import". 
<img src="./unity/images/unity-android-import-all.png" />

[Back to top](#top)


<br></br>
<a name="step2" />
##Step 2, Import Google Play Services
It is required to integrate the Google Play Services, this is due to the usage of some internal tools, which are bundled with Google Play Services. There is an official Unity plugin for that, grab it from: https://github.com/playgameservices/play-games-plugin-for-unity

[Back to top](#top)

<br></br>
<a name="step3" />
##Step 3, Configure the plugin
`TODO: add an explanation about adding the API key`

The API Key is created when you configure your application in the [Playscape Exchange](http://exchange.playscape.com).<br></br>
To get your API key click on the Apps tab After logging in, Your the API Key is displayed in the game list under the appropriate column:
<br></br>
<img src="./Images/APIKey.png" />
<br></br>
[Back to top](#top)

<br></br>
<a name="step4" />
##Step 4, Adding Required Prefabs
From the project's browser, drag and drop the PlayscapeManager prefab from the Plugins/Playscape/Resources directory into the Hierarchy of your first scene. 
<img src="./Unity/AddPrefab.png" />
This is the bootstrap GameObject of the kit, it will perform required initialization.
<br></br>
[Back to top](#top)

<br></br>
<a name="step5" />
##Step 5, Integrate Playscape Exchange
TODO: Write some text about tapping into the exchange network

<a name="step6" />
##Step 6, Building your game
### Building for Android

### Building for iOS


[Back to top](#top)
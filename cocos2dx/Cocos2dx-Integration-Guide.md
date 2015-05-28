<a name="top" />

**Latest version: 1.6.0**
<br></br>
## Intro
|   |   |                        
|---|---|
| **This document describes the procedure of integrating Playscape Publishing Kit for Cocos2dsx into your game. After this simple process you will be able to enjoy Playscape  distribution and optimization services** |  [<img src="http://exchange.playscape.com/wp-content/uploads/2015/03/phones.png" width="2000px">](Cocos2dsx-documentation)


> **NOTES:**
> - Please note that you need an active account before you can integrate the Publishing Kit
> - The plugin was tested against Cocos2D-X 2.2.3.
> - In iOS, the static libraries of the plugin are linked against stdc++ STL.
> - In Android the static libraries are linked against a shared version of gnustl to avoid overhead.We chose those versions of STL due to Unity being linked against stdc++ in iOS, otherwise Unity's linkage will fail. 
> - If you have any questions, please contact us via [support@playscape.com](mailto:support@playscape.com). 


<br></br>
<a name="step1" />
##Step 1, Setup your environment
The plugin supports both Android and iOS. However, Playscape Exchange, is only supported for Android OS. The figure below provides a visual view of the plugin's structure
<img src="./cocos2dx/images/directory_structure.png">

### Setup for a specific OS
* To setup your environment for Android please follow the [**Android Setup Guide**](Cocos2dx-Android-Setup)
* To setup your environment for iOS please follow the [**iOS Setup Guide**](Cocos2dx-iOS-Setup)

[Back to top](#top)

<br></br>
<a name="step2" />
##Step 2, Integrate Playscape Exchange
Now that your game builds and runs all is left is placing a button that activates the catalog of Playscape Exchange. We recommend adding the button in the main menu, where it gets enough exposure, but doesn't break the flow of the game.

At the top of your source file add the following
```cpp
#include "CatalogX.h"

using namespace playscape::catalog;
```

Then, where the your code handles the click operation add the following call to display the catalog
```cpp
CatalogX::showCatalog();
```
> **IMPORTANT NOTE:**
> - the ability to show Playscape exchange catalog is supported on android only at time of writing, if used in iOS nothing will happen, the calls are NOOP.

[Back to top](#top)
<a name="top" />

**Latest version: 1.11**
<br></br>
## Intro
|   |   |                        
|---|---|
| **This document describes the procedure of integrating Playscape Publishing Kit for Cocos2dsx into your game. After this simple process you will be able to enjoy Playscape  distribution and optimization services** |  [<img src="http://exchange.playscape.com/wp-content/uploads/2015/03/phones.png" width="2000px">](Cocos2dsx-documentation)


> **NOTES:**
> - Please note that you need an active account before you can integrate the Publishing Kit
> - The plugin was tested against Cocos2D-X 2.2.3.
> - In iOS, the static libraries of the plugin are linked against stdc++ STL.
> - In Android the static libraries are linked against a shared version of gnustl to avoid overhead.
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
##Step 2, Integrate Required Features

Based on the service you are using, the following services should be integrated:

| Feature | Exchange | Publishing | Crystal-Ball |
|---|---|---|---|
| [PlayScape Exchange](Cocos2dx-playscape-exchange) | <img src="./Images/must.png" height="15px" width="45px"/> | <img src="./Images/must.png" height="15px" width="45px"/> | <img src="./Images/optional.png" height="15px" width="80px"/> |
|[Analytics](Cocos2dx-Analytics) | <img src="./Images/optional.png" width="80px" height="15px"/>| <img src="./Images/must.png" height="15px" width="45px"/> | <img src="./Images/must.png" height="15px" width="45px"/> |
|[Ad Management](Cocos2dx-Ads)| <img src="./Images/optional.png" width="80px" height="15px"/> | <img src="./Images/must.png" height="15px" width="45px"/> | <img src="./Images/optional.png" height="15px" width="80px"/> |



[Back to top](#top)

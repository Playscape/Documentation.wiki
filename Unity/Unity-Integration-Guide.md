<a name="top" />

**Latest version: 1.11**
<br></br>
**Supported Versions: Unity 4.3-4.6**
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
##Step 1, Setup your project
The list of known issues is available [here](known-issues-latest). Please read it before you start.

The plugin supports both Android and iOS. However, Playscape Exchange, is only supported for Android OS. Using Playscape Exchange functionality from iOS will have no affect. To setup your environment for Android please follow the [**Unity project setup guide**](Unity-Setup-Project)

[Back to top](#top)

<br></br>
<a name="step2" />
##Step 2, Integrate Playscape Exchange
Now that your game builds and runs place a button (or a menu item) that activates the catalog of Playscape Exchange. We recommend adding the button in the main menu, where it gets enough exposure, but doesn't break the flow of the game.

At the top of your source file add the following
```C#
using Playscape.Catalog;
```

Then, where the your code handles the click operation add the following call to display the catalog
```C#
Catalog.get_Instance.showCatalog();
```
> **IMPORTANT NOTE:**
> - the ability to show Playscape Exchange catalog is supported on android only at time of writing, if used in iOS nothing will happen, the calls are NOOP.

[Back to top](#top)

<br></br>
<a name="step3" />
##Step 3, Integrate Analytics - Optional

Adding analytics helps you gain business insights about your game. The full guide is available here:

* [Anatlytics Guide - Unity](Unity-Analytics)

[Back to top](#top)

<br></br>
<a name="step4" />
##Step 4, Integrate Ads - Optional

If your game monetizes users using advertisements you should consider using the ad management component shipped with the SDK. There are two major advatages for using this component:

1. Revenue optimization - our ad subsytem uses multiple ad providers and selects the most profitable one per ad display
1. Business insights - Since this layer is integrated with additional analytic reports, using this system will provide you with ad specific business insights

The full guide is available here:

* [Ad Management - Unity](Unity-Unity-Ads)

[Back to top](#top)
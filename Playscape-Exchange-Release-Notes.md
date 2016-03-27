##1.18 (27/3/2016)
Unity Version: 1.18.593<br>
Cocos2dx Version: 1.18.509<br>
Native-Android Version:1.18.484

This SDK version contains the following:

1. The ad mediation logic was enhanced to yield higher eCPMs.

1. Specific Ad providers can now be disabled. This is an advance feature that can be used reduce the amount of methods and solve the 65K max methods in android. Please consult with Alphagame team directly regarding usage of this feature before using it. (details regarding the usage can be found [here](https://github.com/Playscape/Documentation/wiki/How-to-remove-ad-provider-library))

1. Several bugs were fixed
   1. A few minor issues related to ad networks integration
   1. Session IDs were not reported in consistent manner
   1. Advertising ID was not reported on all event calls
   1. Event data was not purged to log on some edge cases

##1.17 (13/1/2016)
Unity Version: 1.17.411<br>
Cocos2dx Version: 1.17.361<br>
Native-Android Version:1.17.318

The following new features were added in this version:

* Automatic instrumentation of the Facebook events (login, logout, share, submit score, send/receive request)
* Added support for Android 6. Playscape SDK no longer requires dangerous permissions.
* Added ability to disable Playscape exchange and reduce executable size.
* Updated interface of display interstitial (removed parameter kind from original interface)
* Improved interface for custom events. A dictionary is now available to submit extra details for a custom event.
* Fixed unity 5.X bug - Compiler doesn't find the Playscape.Editor library.

##1.16 (8/11/2015)
Unity Version: 1.16.248<br>
Cocos2dx Version: 1.16.216<br>
Native-Android Version:1.16.195

The following issues were fixed in version 1.16:
* Facebook app analytics events are not sent.
* When compiling the app in debug mode the apk is not signed with correct keystore.
* Fix for NativeActivity without layout xml file.
* Fixed issue of crash in native android application on specific devices.

##1.15 (30/09/2015)
Unity Version: 1.15.181<br>
Cocos2dx Version: 1.15.153<br>
Native-Android Version:1.15.129

The following issues were fixed in version 1.15:
* Corrupted messages were sent for level progression API
* Typos in Ads related classes (BannerAd, IntersitialAd, VideoAd) that affected usage of getInstance method.
* Recognizing launch activity in activities hierarchy (in case when launcher activity extends another users activity)
* Show Catalog method throws an exception

##1.14 (10/09/2015)
Unity version: 1.14.160<br>
Cocos2dx version: 1.14.123<br>
Native Android version: 1.14.104<br>


* Added Rate API support in android native SDK.
* Fixed a corrupted unity package that crashes app that are integrated with SDK.
* Fixed issue with no reporting of In App Purchases.
* Fix issues for google play sign in
* Fixed Issue with signing APKs on various device versions.
* Fixed report flow APIs in android native SDK.
* Fixed issue with setting api key during build in android native SDK.

##1.11 (07/07/2015)
* **Support for Unity 5** - This version fixes issues that were found when integrating the publishing with Unity 5.
* **Support for Native Android** - We added support for integration of the publishing kit using Native Android. Up until now the publishing kit support only cocos2dx and unity.
* **Vungle SDK is now updated to Vungle 3.3.0** – Previous Vungle SDK version was identified by Google as contains a security vulnerability that expose users to risk and may be considered dangerous products in violation of the Content Policy and section 4.4 of the Developer Distribution Agreement. This version contains Vungle 3.3.0 SDK version with a fix to the security issue.
* **Reduced SDK Size** - A few improvements were done in the SDK to reduce its size.
* **Added capability to disable ads display in order to reduce publishing kit size further** - This was done in order to reduce further the SDK size. This is relevant only for developers that do not utilize Playscape Publishing kit ad system.

##1.6.2 (07/06/2015)
* **Playscape Exchange catalog** is now shipped together with the Publishing Kit. This feature allows game developers to get free distribution by exchanging traffic with other developers in a way that is automatic and free.
* **Smoother integration process** - the entire configuration package is now downloaded automatically from our backend when the game is built. This reduces errors and speeds up integration, as the manual process of passing over all configuration details via email is now completely automated. 
* **Automated In-App-Purchase** - in previous versions of the Publishing Kit  developers were required to manually setup hooks reporting all IAP activities. In the new version this is done automagically.
* **Automated Facebook activation reporting** - Similarly to the automated IAP reporting, Facebook activation event is now reportied to Facebook SDK. If the Facebook SDK is not included in the project, the publishing kit desegregates gracefully.
* **A whole new Push Notifications system** - This version replaces the old push mechanism that was based on Pushwoosh. The Pushwoosh service was replaced with an proprietary solution that is more reliable, works better and provides better targeting capabilities.
* **Disable Ads** - developers can now completely disable ad display for specific users using one API call. This is extremely useful for selling products such as "disable ads", without having to handle all the different use-cases and flows manually. 

##1.3.1 (26/08/2014)
* (All-Android) 
  - Various internal bug fixes.
* (Unity-Android)
  - Fixed possible NullReferenceException when attempting to show ads from Start().

##1.3.0 (21/08/2014)
* (Cocos2D-X-Android) Added new ads subsystem, please read section 9.4 Using The Ads Subsystem (Cocos2D-X) in the manual
 ** NOTE: If upgrading from 1.1.0, refer to Appendix B – Upgrading from Publishing Kit 1.1.0 (Cocos2D-X) in the manual.

 * (All-Android) - 
    - Millennial Media ads is now operational.
    - Removed MoPub ads provider due to being a heavy hit on performance in Unity games.

##1.2.0 (30/07/2014)
###New Features
* (Unity-Android) Added new ads subsystem, please read section 4.4 Using The Ads Subsystem (Unity) in the manual
 ** NOTE: If upgrading from 1.1.0 or below, refer to Appendix A - Upgrading From 1.1.0 in the manual.

* (All) Added ReportWalletOperation() method to Report class. It will simplify reporting of wallet events.
        It deprecates usage of flow for wallet reporting). 
 
###Bug Fixes
(Cocos2D-X)
    - Added missing user_playscape_reporter_id in user_playscape_config_[release|debug].xml files.
 
##1.1.0a (08/07/2014)
* (Unity-All) Internal remote logger related fixes.
* (Unity) Fixed misplaced unityplayer.ForwardNativeEventsToDalvik meta tag in the generated manifest.


##1.1.0

###New Features
* Cocos2D-X 2.2.3 Support.
    - Pushwoosh push notifications.
    - Chartboost interstitials.
    - Playscape analytics reporting.
    
###Bug Fixes
* (Unity-iOS) Fixed potential crash when using Report.Instance.InitSocial/InitMultiplayer 
              in games that were built with "Script Call Optimization" set to "Fast but no Exceptions" in
              Build Settings.
* (Unity-All) Updated Roll A Ball Multiplayer demo game facebook sdk to 5.1 Beta (April 2014).
* (Unity-All) Various internal bug fixes.

##1.0.1
###Bug Fixes
* (Unity-All) Various internal bug fixes.

##1.0.0
###New Features
* Initial Release. Unity Support.
    - Pushwoosh push notifications.
    - Chartboost interstitials.
    - Playscape analytics reporting.
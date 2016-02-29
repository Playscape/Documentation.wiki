Playscape SDK uses different ad providers. If you won't use some of ad providers which included in Playscape SDK package you can exclude them by following these steps:

##### 1. [Intergate] (https://github.com/Playscape/Documentation/wiki/technical-integration-guide) Playscape SDK 
##### 2. Go to [SDK third-party libs folder] (#sdk-third-party-libs-folder)
##### 3. [Remove] (#remove-providers-you-dont-need) providers you don't need

###### SDK third-party libs folder 

| Provider name | Files to remove |
|---|--- |
| Cococ2D-X | PlayscapePubkitCocos2D-X/proj.android/PlayscapePublishingKitX/libs |
| Unity | $PROJECT_ROOT/Assets/Plugins/Android/PlayscapePublishingKit/libs |
| Android Native | PlayscapePubkitAndroid/libproject/libs |

###### Remove providers you don't need

| Provider name | Files to remove |
|---|--- |
| Vungle | playscape_vungle_wrapper.jar |
|  | vungle-publisher-adaptive-id-3.3.0.jar |
| StartApp | com.startapp.startapp-3.0.jar |
|  | playscape_startapp_wrapper.jar |
| AdMob | playscape_admob_wrapper.jar |
| Chartboost | com.chartboost.chartboost-4.0.0-RELEASE.jar |
|  | playscape_chartboost_wrapper.jar |
| Millenial Media | com.millennialmedia.millennialmedia-ads-5.2.0-RELEASE.jar |
|  | playscape_millennialmedia_wrapper.jar |
| AdColony | com.jirbo.adcolony.adcolony-2.0.6-RELEASE.jar |
|  | playscape_adcolony_wrapper.jar |

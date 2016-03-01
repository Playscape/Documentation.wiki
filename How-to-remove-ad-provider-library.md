Playscape SDK uses different ad providers. If you won't use some of ad providers which included in Playscape SDK package you can exclude them. Also, as ad provider SDKs become larger the [65k methods issue] (https://github.com/Playscape/Documentation/wiki/Solving-Error---Too-many-method-references---max-is-65536) might appear. To fix this issue you can remove some ad providers and decrease method references amount by following next steps:

Steps to remove Ad providers
---
1. [Intergate] (https://github.com/Playscape/Documentation/wiki/technical-integration-guide) Playscape SDK 
2. [Go] (#sdk-third-party-libs-folder) to SDK third-party libs folder
3. [Remove] (#remove-providers-you-dont-need) providers you don't need

SDK third-party libs folder 
---
| Provider name | Files to remove |
|---|--- |
| Cococ2D-X | PlayscapePubkitCocos2D-X/proj.android/PlayscapePublishingKitX/libs |
| Unity | $PROJECT_ROOT/Assets/Plugins/Android/PlayscapePublishingKit/libs |
| Android Native | PlayscapePubkitAndroid/libproject/libs |

Remove providers you don't need
---
| Provider name | Files to remove |
|---|--- |
| Vungle | <ul><li>playscape_vungle_wrapper.jar</li><li>vungle-publisher-adaptive-id-3.3.0.jar</li></ul> |
| StartApp | <ul><li>com.startapp.startapp-3.0.jar</li><li>playscape_startapp_wrapper.jar</li></ul> |
| AdMob | <ul><li>playscape_admob_wrapper.jar</li> |
| Chartboost | <ul><li>com.chartboost.chartboost-4.0.0-RELEASE.jar</li><li>playscape_chartboost_wrapper.jar</li></ul> |
| Millenial Media | <ul><li>com.millennialmedia.millennialmedia-ads-5.2.0-RELEASE.jar</li><li>playscape_millennialmedia_wrapper.jar</li></ul> |
| AdColony | <ul><li>com.jirbo.adcolony.adcolony-2.0.6-RELEASE.jar</li><li>playscape_adcolony_wrapper.jar</li></ul> |

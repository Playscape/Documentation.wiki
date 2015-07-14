<a name="top" />
#Playscape Ad Subsystem

Playscape's publishing kit is delivered with an easy to use ad management system. This sub-system optimizes ad revenues using by using multiple ad providers and a smart backend that selects the right provider based on past performance. The advantage of using this component is as follows:

1. Automatic optimization - ad waterfall (ad provider order) is continuously optimized per app, per operating system, per country and ad placement.
1. Easy-to-use APIs - Ad providers are abstracted with a common, single API layer
1. Reporting - data is collected automatically from all ad providers and presented to the developer in a way that is visible and easy to understand.

## Ad Formats
The system currently supports three types of ad formats:

1. Interstitials - full screen ads
1. Video Ads - video ads are short commercials that when ended give the player the opportunity to download the offered item – usually an app or a game from an appstore or to go to a web page. Currently, there are two types of video ads:
 1. Incentivzed Videos - videos that rewards the user with a certain gift, in return for watching them until the end
 1. Non-incentivized Vidoe = full screen video commercial that do not reward the user with anything
1. Banners - Rectangular ads that appear in a specified area on the screen

## API

First, in any script that uses the Ads API please include the following code at the top of the script
```Java
import com.playscape.api.ads.*;
```

### Interstitial Ads

Interstitials are full screen ads with which the user must interact to continue – either by closing or clicking them which usually leads to an app store or opens a browser app. The Publishing Kit supports two kinds of interstitials – Overlay and Non Overlay:

* Overlay interstitial is a view that’s created above your game view, in that case, pausing and resuming the game is on the developer.
* Non Overlay interstitials are new windows (new Activity in Android) that are opened over your game’s window which means that the operating systems pauses the game for you.

To display an interstitial use the following methods of the **Interstitials** class:

```Java
/** 
* Displays the an interstitial ad
* @param kind The type of interstitial (Overlay, Non-Overlay or Both)
* @param Extra text added with the analytic report of each event related to this ad to indetify it, can be null.
*/
public void displayInterstitialAd(IntersititialAdKind kind, String placement);

/**
* Sets the interstitial ad event listener
* @param eventListener listener which will be called on when the state of the interstitial changes
*/
public void setAdListener(InterstitialAdEventListener eventListener);
```

There are two enumerators you should will be using when implementing the API:

1. **Kind** - which determines the type of overlay that can be displayed in the location. Note that the "**Kind** is meant for advance usage, in order to prevent certain types of interstitials from being displayed. It is advisable to always pass "Both" to the **Display** method
1. **State** - used by the onEnded method to indicate why the intersitial is no longer visible

The two enums are described in details below:

```Java
/**
* Describes the state of the interstitial ad when the ad display has ended
*/
public enum State {
	Failure,		// The ad display has failed
	Skipped,		// The ad was skipped/dismissed
	Clicked,		// The ad was clicked
	Blocked			// An ad was found it wasn't allowed by the system
}

/**
 * Describes the intertitial ad kinds
 */
public enum IntersititialAdKind {
    Overlay,		// an overlay full-screen ad
    NonOverlay,		// a non-overlay full-screen ad
    Both,			// All formats are allowed
    ;
}
```


In order to fully integrate the ad display you will need to listen to interstitial events to either for two purposes:
1. Pausing the game when the interstitial is shown
1. Resuming the game when the interstitial is dismissed or closed

To acheive this, you will have to set the listener using the setAdListener method and implement two methods: **onShown** and **onEnded**

For example, the following code displays an interstitial of all types and indicates that the placement is the main menu of the game. It also sets the listener (for the sake of example), that prints the arguments to the debug console


```Java
// first set the listener
IntersitialAd.getInstance().setAdListener(new InterstitialAdEventListener() {

	// this is triggered when the interstitial ad is shown
    public void onShown(IntersititialAdKind kind) {
        Log.d (TAG, "InterstitialOnShown: " + kind);
    }

	// this is triggered when the interstitial ad is dismissed or closed	
	public void onEnded(State state, IntersititialAdKind kind)  {
        Log.d (TAG, "InterstitialDisplayEnded: " + state + " " + kind);
    }
});
    
IntersitialAd.getInstance().displayInterstitialAd (IntersititialAdKind.Both, "main-menu");
```

[Back to top](#top)

### Video Ads

As described in the intro of this section, the Publishing Kit supports two kinds of videos:

* Non Incentivised – when this kind of video starts, the player cannot cancel it, he must watch it until the end.
* Incentivised – this kind of video is cancellable by the player, a OnDisplayEnded with a state of “Skipped” will be triggered if the video got canceled, otherwise with a state of “Completed” in which case you should give the player an in-game reward for watching the video, e.g a powerup, , unlock some part of the game, grant coins etc…

The following methods are available for managing video display:

```Java

/** 
* Displays the an interstitial ad
* @param kind The type of interstitial (Overlay, Non-Overlay or Both)
* @param Extra text added with the analytic report of each event related to this ad to indetify it, can be null.
*/
public static void displayVideoAd(VideoKind kind, String placement);

/**
* Sets the video ad event listener
* @param eventListener listener which will be called on when the state of the video ends
*/
public void setAdListener(VideoAdEventListener eventListener);
```

When using either the **displayVideoAd** or implementing the event listener two enums are used:

1. **VideoKind** - representing the type of Video being displayed
1. **State** - indicating why the video ad display has ended.

Below is the detailed description of the enums and their values:
```Java
/**
* Describes the state of the video ad when the ad display has ended
*/
public enum State {
	Failure,		// The ad display has failed
	Skipped,		// The ad was skipped/dismissed
	Clicked,		// The ad was clicked
	Blocked			// An ad was found it wasn't allowed by the system
}

/**
 * Describes the video ad kinds
 */
public enum VideoKind {
    NonIncentivised,	// non-incentivized video
    Incentivised		// incentivized video
}
```

The following example shows how to use the methods above, in order to display an incentivized video and print the state of the video and its kind when the display ends. Note the usage of the placement string - it identifies the placement of the incentivized video for later analysis.

```Java
// first set the listener
VideoAd.getInstance().setAdListener(new VideoAdEventListener() {

	// this is triggered when the video ad play ends
	public void onEnded(State state, VideoKind kind)  {
        Log.d (TAG, "Video Display Ended: " + state + " " + kind);
    }
});
    
IntersitialAd.getInstance().displayInterstitialAd (VideoKind.Incentivised, "get-more-coins");
```

[Back to top](#top)

### Banners

Banners are the easiest to use, as no listeners logic is required. Due to the nature of the API provided by the underlying ad networks, you cannot control the absolute coordinates of the ad unit. Instead, you can choose one of several anchors.

The following methods are available to manage Banner ads display:

```Java
/** Displays ad banner 
* @param alignment the banner alignment
* @param placement the banner placement
*/
public void displayBannerAd(BannerAlignment alignment, String placement);

/**
* Hides the banner 
*/
public void hideBannerAd();

/** Determine if ad banner is showing
* @return true if banner is showing, otherwise false
*/
public boolean isBannerShown();
```

Note that you can change the banner’s alignment using the Banners.BannerAlignment enum, this will determine where the banner is placed on the screen. The second argument is sent to Playscape so that the placement of that ad is known and can be analysed.

The following alignment values are available:

```Java
public enum BannerAlignment {
    TopMiddle,			// top-middle position
    TopLeft,            // top-left position
    TopRight,           // top-right position
    BottomMiddle,       // bottom-middle position
    BottomLeft,         // bottom-left position
    BottomRight,        // bottom-right position
    ;
}
```
The example below displays a banner on the top-middle location on the screen, hides it and prints its display state:

```Java
BannerAd.getInstance().displayBannerAd(BannerAlignment.TopMiddle, "ingame");
BannerAd.getInstance().hideBannerAd();

boolean isBannerShown = BannerAd.getInstance.isBannerShown();
Log.d (TAG, "IsBannerShown: + " isBannerShown);
```

[Back to top](#top)

### Disabling/Enabling Ads

Sometimes it is useful to disable/enable ads altogether for a certain user. A typical usage is when a "remove ads" is purchased by a user. You could have implemented this yourself of course, but just to make life easier, we provided the a disable/enable ads methods.

To disable ads use:

```Java
AdsDisplayingManager.disableAds()
```

To enable ads back use:

```Java
AdsDisplayingManager.Instance.enableAds()
```
[Back to top](#top)
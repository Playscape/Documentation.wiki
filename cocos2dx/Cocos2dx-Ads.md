<a name="top" />
#Playscape Ad Subsystem

Playscape's publishing kit is delivered with an easy to use ad management system. This sub-system optimizes ad revenues by using multiple ad providers and a smart backend that selects the right provider based on past performance. The advantage of using this component is as follows:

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
```cpp
#include "InterstitialsX.h"
#include "BannersX.h"
#include "VideosX.h"

using namespace playscape::ads;
```

### Interstitial Ads

Interstitials are full screen ads with which the user must interact to continue – either by closing or clicking them which usually leads to an app store or opens a browser app. The Publishing Kit supports two kinds of interstitials – Overlay and Non Overlay:

* Overlay interstitial is a view that’s created above your game view, in that case, pausing and resuming the game is on the developer.
* Non Overlay interstitials are new windows (new Activity in Android) that are opened over your game’s window which means that the operating systems pauses the game for you.

To display an interstitial use the following methods of the **Interstitials** class:

```cpp
/** 
* Displays the an interstitial ad
* kind - The type of interstitial (Overlay, Non-Overlay or Both)
* placement - Extra text added with the analytic report of each event related to this ad to identify it, can be null.
*/
static void playscape::ads::InterstitialsX::display (Kind kind, const string &placement);

/**
* Sets the interstitial ad event listener
* listener - listener which will be called on when the state of the interstitial changes
*/
static void playscape::ads::InterstitialsX::setListener	(InterstitialListener *listener	);	
```

There are two enumerators you should be using when implementing the API:

1. **Kind** - which determines the type of overlay that can be displayed in the location. Note that the "**Kind** is meant for advance usage, in order to prevent certain types of interstitials from being displayed. It is advisable to always pass "Both" to the **Display** method
1. **State** - used by the onEnded method to indicate why the interstitial is no longer visible

The two enums are described in details below:

```cpp
/**
* Describes the state of the interstitial ad when the ad display has ended
*/
enum playscape::ads::InterstitialsX::State
{
	Failure,		// The ad display has failed
	Skipped,		// The ad was skipped/dismissed
	Clicked,		// The ad was clicked
}

/**
 * Describes the interstitial ad kinds
 */
enum playscape::ads::InterstitialsX::Kind
{
    Overlay,		// Interstitials which are displayed as a view on top of the game, the game isn't paused automatically.
    NonOverlay,		// Interstitials which are opened as a new window e.g Activity in Android, which pause the game.
    Both,			// Both Overlay, and NonOverlay
}
```

In order to fully integrate the ad display you will need to listen to interstitial events to either for two purposes:
1. Pausing the game when the interstitial is shown
1. Resuming the game when the interstitial is dismissed or closed

To achieve this, you will have to set the listener using the setListener method and implement two methods: **onShown** and **onEnded**

For example, the following code displays an interstitial of all types and indicates that the placement is the main menu of the game. It also sets the listener (for the sake of example), that prints the arguments to the debug console

```cpp
// first set the listener
class MyInterstitialListener : public InterstitialListener {
public:
	/// <summary>
	/// Occurs when an interstitial ad is shown on the screen.
	/// </summary>
	void onShown(InterstitialsX::Kind kind) {
		dbgprint("InterstitialsListener.onShown: Kind=%d", (int)kind);
	}
	
	/// <summary>
	/// Occurs when display has ended - either user closed it, clicked it or display failed altogether.
	/// </summary>
	void onEnded(InterstitialsX::State state, InterstitialsX::Kind kind) {
		dbgprint("InterstitialsListener.onEnded: State=%d, Kind=%d", (int)state, (int)kind);
	}	
	
	~MyInterstitialListener() {}
};
// ...
// ...
// ...
InterstitialsX::setListener(new MyInterstitialListener());
    
InterstitialsX::display(InterstitialsX::NonOverlay, "main-menu");
```

[Back to top](#top)

### Video Ads

As described in the intro of this section, the Publishing Kit supports two kinds of videos:

* Non Incentivised – when this kind of video starts, the player cannot cancel it, he must watch it until the end.
* Incentivised – this kind of video is cancellable by the player, a OnDisplayEnded with a state of “Skipped” will be triggered if the video got canceled, otherwise with a state of “Completed” in which case you should give the player an in-game reward for watching the video, e.g a powerup, , unlock some part of the game, grant coins etc…

The following methods are available for managing video display:

```cpp

/** 
* Displays the video
* kind - The type of interstitial (Overlay, Non-Overlay or Both)
* placement - Extra text added with the analytic report of each event related to this ad to identify it, can be null.
*/
static void playscape::ads::VideosX::display(Kind kind, const string &placement);

/**
* Sets the video ad event listener
* listener - listener which will be called on when the state of the video ends
*/
static void playscape::ads::VideosX::setListener(VideoListener *listener);
```

When using either the **displayVideoAd** or implementing the event listener two enums are used:

1. **VideoKind** - representing the type of Video being displayed
1. **State** - indicating why the video ad display has ended.

Below is the detailed description of the enums and their values:
```cpp
/**
* Describes the state of the video ad when the ad display has ended
*/

enum playscape::ads::VideosX::State
{
	Failure,		// The video display has failed
	Skipped,		// The video was skipped/dismissed
	Completed,		// The video was completed
}

/**
 * Describes the video ad kinds
 */
enum playscape::ads::VideosX::Kind
{
    NonIncentivised,	// Video which if player watches until the end shouldn't grant any prizes.
    Incentivised		// Video which if player watches until the end should grant a prize.
}
```

The following example shows how to use the methods above, in order to display an incentivised video and print the state of the video and its kind when the display ends. Note the usage of the placement string - it identifies the placement of the incentivized video for later analysis.

```cpp
class MyVideoListener : public VideoListener {
	/// <summary>
	/// Occurs when an video display has ended - either user skipped it, watched until its end or display failed altogether.
	/// </summary>
	void onEnded(VideosX::State state, VideosX::Kind kind) {
		printf("VideoListener.onEnded state=%d, kind=%d", (int)state, (int)kind);
	}
	~MyVideoListener() {}
};
// ...
// ...
// ...

VideosX::setListener(new MyVideoListener());

VideosX::display(VideosX::Incentivised, "get-more-coins");
```

[Back to top](#top)

### Banners

Banners are the easiest to use, as no listeners logic is required. Due to the nature of the API provided by the underlying ad networks, you cannot control the absolute coordinates of the ad unit. Instead, you can choose one of several anchors.

The following methods are available to manage Banner ads display:

```cpp
/** Displays ad banner 
* alignment the banner alignment
* placement the banner placement
*/
static void playscape::ads::BannersX::display(BannerAlignment alignment, const string &placement);

/**
* Hides the banner 
*/
static void playscape::ads::BannersX::hide();


/** Determine if ad banner is showing
* returns true if banner is showing, otherwise false
*/
static bool playscape::ads::BannersX::isBannerShown();
```

Note that you can change the banner’s alignment using the Banners.BannerAlignment enum, this will determine where the banner is placed on the screen. The second argument is sent to Playscape so that the placement of that ad is known and can be analysed.

The following alignment values are available:

```cpp
public enum BannerAlignment {
    topMiddle,			// top-middle position
    topLeft,            // top-left position
    topRight,           // top-right position
    bottomMiddle,       // bottom-middle position
    bottomLeft,         // bottom-left position
    bottomRight,        // bottom-right position
    ;
}
```
The example below displays a banner on the top-middle location on the screen, hides it and prints its display state:

```cpp
BannersX::display(BannersX::topMiddle, "ingame");
BannersX::hide();

bool isBannerShown = BannersX::isBannerShown();
```

[Back to top](#top)

### Disabling/Enabling Ads

Sometimes it is useful to disable/enable ads altogether for a certain user. A typical usage is when a "remove ads" is purchased by a user. You could have implemented this yourself of course, but just to make life easier, we provided the a disable/enable ads methods.

To disable ads use:

```cpp
AdManagerX::disableAds();
```

To enable ads back use:

```cpp
AdManagerX::enableAds();
```
[Back to top](#top)
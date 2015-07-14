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
 1. Incentivized Videos - videos that rewards the user with a certain gift, in return for watching them until the end
 1. Non-incentivized Video = full screen video commercial that do not reward the user with anything
1. Banners - Rectangular ads that appear in a specified area on the screen

## API

First, in any script that uses the Ads API please include the following code at the top of the script
```C#
using Playscape.Ads;
```

### Interstitial Ads

Interstitials are full screen ads with which the user must interact to continue – either by closing or clicking them which usually leads to an app store or opens a browser app. The Publishing Kit supports two kinds of interstitials – Overlay and Non Overlay:

* Overlay interstitial is a view that’s created above your game view, in that case, pausing and resuming the game is on the developer.
* Non Overlay interstitials are new windows (new Activity in Android) that are opened over your game’s window which means that the operating systems pauses the game for you.

To display an interstitial use the following methods of the **Interstitials** class:

```C#
/// <summary>
/// Displays the an interstitial ad
/// </summary>
/// <param name="kind">The type of interstitial (Overlay, Non-Overlay or Both)</param>
/// <param name="placement">Extra text added with the analytic report of each event related to this ad to indetify it, can be null.</param>
public void Display(Kind kind, string placement);

/// <summary>
/// Occurs when an interstitial ad is shown on the screen.
/// </summary>
public event Action<Kind> OnShown;

/// <summary>
/// Occurs when display has ended - either user closed it, clicked it or display failed altogether.
/// </summary>
public event Action<State, Kind> OnDisplayEnded;	
```
There are two enumerators you should will be using when implementing the API:

1. **Kind** - which determines the type of overlay that can be displayed in the location. Note that the "**Kind** is meant for advance usage, in order to prevent certain types of interstitials from being displayed. It is advisable to always pass "Both" to the **Display** method
1. **State** - used by the OnDisplayEnded event to indicate why the intersitial is no longer visible

The two enums are decribed in details below:

```C#
/// <summary>
/// Kinds of interstitials you can request.
/// </summary>
public enum Kind {
	/// <summary>
	/// Interstitials which are displayed as a view on top of the game, the game isn't paused automatically.
	/// </summary>
	Overlay,
	/// <summary>
	/// Interstitials which are opened as a new window e.g Activity in Android, which pause the game.
	/// </summary>
	NonOverlay,

	/// <summary>
	/// Both Overlay, and NonOverlay
	/// </summary>
	Both
}

/// <summary>
/// The state of an interstitials when display has ended
/// </summary>
public enum State {
	Failure,
	Skipped,
	Clicked
}
```

In order to fully integrate the ad display you will need to listen to interstitial events for two purposes:

1. Pausing the game when the interstitial is shown
1. Resuming the game when the interstitial is dismissed or closed

For example, the following code displays an interstitial of all types, that is displayed in the main-menu of the game. It also sets two listeners (for the sake of example), that print the arguments to the debug console


```C#
// this is triggered when the interstitial ad is shown
Interstitials.Instance.OnShown += (kind) => {
    Debug.Log ("InterstitialOnShown: " + kind);
    GUI.enabled = false;
};

// this is triggered when the interstitial ad is dismissed or closed
Interstitials.Instance.OnDisplayEnded += (state, kind) =>
{
    Debug.Log ("InterstitialDisplayEnded: " + state + " " + kind);
    GUI.enabled = true;
};

Interstitials.Instance.Display (Interstitials.Kind.Both, "main-menu");
```

> IMPORTANT NOTE - For **overlay** interstitials to be closed upon back button (Android only)

```C#
public void Update() {
    if (Input.GetKeyUp(KeyCode.Escape)) {
        if (Interstitials.Instance.OnBackPressed()) {
            return;
        } else {
            Application.Quit();
        }
    }
}
```

[Back to top](#top)

### Video Ads

As described in the intro of this section, the Publishing Kit supports two kinds of videos:

* Non Incentivized – when this kind of video starts, the player cannot cancel it, he must watch it until the end.
* Incentivized – this kind of video is cancellable by the player, a OnDisplayEnded with a state of “Skipped” will be triggered if the video got canceled, otherwise with a state of “Completed” in which case you should give the player an in-game reward for watching the video, e.g a powerup, , unlock some part of the game, grant coins etc…

The following methods are available for managing video display:

```C#
/// <summary>
/// Displays the a video ad
/// </summary>
/// <param name="kind">the type of video to display (incentivized/non-invcentivized)</param>
/// <param name="placement">Extra text added with the analytic report of each event related to this ad, can be null.</param>
public void Display(Kind kind, string placement);

/// <summary>
/// Occurs when an video  display has ended - either user skipped it, watched until its end or display failed altogether.
/// </summary>
public event Action<State, Kind> OnDisplayEnded;
```
When using either the **OnDisplayEnded** event or the **Display** method two enums are used:

1. **Kind** - representing the type of Video being displayed
1. **State** - indicating why the video ad display has ended.

Below is the detailed description of the enums and their values:
```C#
/// <summary>
/// Kind of video ad to display.
/// </summary>
public enum Kind {
	/// <summary>
	/// Video which if player watches until the end shouldn't grant any prizes.
	/// </summary>
	NonIncentivised,
	/// <summary>
	/// Video which if player watches until the end should grant a prize.
	/// </summary>
	Incentivised
}

		
/// <summary>
/// Indicates the state of the ad after it has been displayed
/// </summary>
public enum State {
	Completed,
	Skipped,
	Failed
}
```
The following exmaple shows how to use the methods above, in order to display an incentivized video and print the state of the video and its kind when the display ends. Note the usage of the placement string - it identifies the placement of the incentivized video for later analysis.

```C#
Videos.Instance.OnDisplayEnded += (state, kind) => Debug.Log ("VideosDisplayEnded: " + state + " " + kind);

Videos.Instance.Display (Videos.Kind.Incentivised, "get-more-coins");
```

[Back to top](#top)

### Banners

Banners are the easiest to use, as no listeners logic is required. Due to the nature of the API provided by the underlying ad networks, you cannot control the absolute coordinates of the ad unit. Instead, you can choose one of several anchors.

The following methods are available to manage Banner ads display:

```C#
/// <summary>
/// Display a banner ad.
/// </summary>
/// <param name="alignment">How to position the ad.</param>
/// <param name="placement">Extra text added with the analytic report of each event related to this ad, can be null.</param>
public void Display(BannerAlignment alignment, string placement);

/// <summary>
/// Hide this instance.
/// </summary>
public void Hide();

/// <summary>
/// Determines if banner is shown.
/// </summary>
/// <value><c>true</c> if banner is shown.</value>
public bool IsBannerShown;
```
Note that you can change the banner’s alignment using the Banners.BannerAlignment enum, this will determine where the banner is placed on the screen. The second argument is sent to Playscape so that the placement of that ad is known and can be analysed.

The following alignment values are available:

```C#
/// <summary>
/// alignment of the given banners.
/// </summary>
public enum BannerAlignment {
	/// <summary>
	/// The top middle.
	/// </summary>
	topMiddle,
	/// <summary>
	/// The top left.
	/// </summary>
	topLeft,
	/// <summary>
	/// The top right.
	/// </summary>
	topRight,
	/// <summary>
	/// The bottom middle.
	/// </summary>
	bottomMiddle,
	/// <summary>
	/// The bottom left.
	/// </summary>
	bottomLeft,
	/// <summary>
	/// The bottom right.
	/// </summary>
	bottomRight
}
```
The example below displays a banner on the top-middle location on the scrren, hides it and prints its display state:

```C#
Banners.Instance.Display(Banners.BannerAlignment.topMiddle, "ingame");
Banners.Instance.Hide();

bool isBannerShown = Banners.Instance.IsBannerShown;
Debug.Log ("IsBannerShown: + " isBannerShown);
```

[Back to top](#top)

### Disabling/Enabling Ads

Sometimes it is useful to disable/enable ads altogether for a certain user. A typical usage is when a "remove ads" is purchased by a user. You could have implemented this yourself of course, but just to make life easier, we provided the a disable/enable ads methods.

To disable ads use:

```C#
AdManager.Instance.DisableAds()
```

To enable ads back use:

```C#
AdManager.Instance.EnableAds()
```
[Back to top](#top)
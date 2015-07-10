<a name="top" />
#Playscape Ad Subsystem

Playscape's publishing kit is delivered with an easy to use ad management system. This sub-system optimizes ad revenues using by using multiple ad providers and a smart backend that selects the right provider based on past performance. The advantage of using this componenet is as follows:

1. Automatic optimization - ad waterfall (ad provider order) is continuously optimized per app, per operating system, per country and ad placement.
1. Easy-to-use APIs - Ad providers are abstracted with a common, single API layer
1. Reporitng - data is collected automatically from all ad providers and presented to the developer in a way that is visible and easy to understand.

## Ad Formats
The system currently supports three types of ad formats:

1. Interstitials - full screen ads
1. Video Ads - video ads are short commercials that when ended give the player the opportunity to download the offered item – usually an app or a game from an appstore or to go to a web page. Currently, there are two types of video ads:
 1. Incentivzed Videos - videos that rewards the user with a certain gift, in return for watching them until the end
 1. Non-incentivized Vidoe = full screen video commercial that do not reward the user with anything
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

To display an interstitial:

```C#
Interstitials.Instance.Display (Interstitials.Kind.NonOverlay, "main-menu");
```
Where Kind can be also Interstitials.Kind.Overlay, and the second argument is sent to Playscape so that the placement of that ad is known and can be analysed.

In order to fully integrate the add you will need to listen to interstitial events to either for two purposes:
1. Pausing the game when the interstitial is shown
1. Resuming the game when the interstitial is dismissed or closed

To listen to interstitial events register on the following events:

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
```
> IMORTANT NOTE - For **overlay** interstitials to be closed upon back button (Android only)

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

* Non Incentivised – when this kind of video starts, the player cannot cancel it, he must watch it until the end.
* Incentivised – this kind of video is cancellable by the player, a OnDisplayEnded with a state of “Skipped” will be triggered if the video got canceled, otherwise with a state of “Completed” in which case you should give the player an in-game reward for watching the video, e.g a powerup, , unlock some part of the game, grant coins etc…

To display a video simply call the Display method as follows:

```C#
Videos.Instance.Display (Videos.Kind.Incentivised, "get-more-coins");
```

Note that you can change the kind of video Videos.Kind enum. The second argument is sent to Playscape so that the placement of that ad is known and can be analysed.

To listen to OnDisplayEnded event simply register to an event described below:
```C#
Videos.Instance.OnDisplayEnded += (state, kind) => Debug.Log ("VideosDisplayEnded: " + state + " " + kind);
```

[Back to top](#top)

### Banners

Banners are the easiest to use, as no listeners logic is required. Due to the nature of the API provided by the underlying ad networks, you cannot control the absolute coordinates of the ad unit. Instead, you can choose one of several anchors.

To display a banner refer to the following example:

```C#
Banners.Instance.Display(Banners.BannerAlignment.topMiddle, "ingame");
```
Note that you can change the banner’s alignment using the Banners.BannerAlignment enum, this will determine where the banner is placed on the screen. The second argument is sent to Playscape so that the placement of that ad is known and can be analysed.

You can also determine whether a banner is shown:

bool isBannerShown = Banners.Instance.IsBannerShown;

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
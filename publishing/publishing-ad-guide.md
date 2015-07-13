Ads are a good monetization engine in free to play games. Ad integration is relatively easy and does not require major game design efforts and changes. Although sometimes perceived as intrusive, or "dirty", they are they only way of generating money from "non-paying users" (which consists most of your user-base). For most titles we have seen that the usage of ads drives the user Life-Time-Value (LTV) substantially higher. 

In addition, In contrary to other monetization systems, ads require no effort for localization, pricing optimization, etc. PlayScape's Publishing Kit client-side ad mediation platform serves ads from various ad networks. The ads served in rotation according to CPM optimization algorithms that run on PlayScape's BI system.

The Publishing Kit supports three ad formats:

1. Banners
1. Interstitials
1. Video (incentivized and non-incentivized)

We have seen many implementation of ads across many titles. Each game should have a tailored experience that matches the flow of the game. When building your ad display policy please consider the following guidelines:

1. Implement "Incentivized videos" for minor "goodies" such as "revive", "more lives", "more ammunition", etc. Make sure the value of the incentivized video is well balanced with the game economy and items values. See Appendix 1 for examples
1. Use interstitial ads in between levels\stages and\or when navigating in game menus. Try to present interstitial ads whenever possible and use rules to enforce the frequency (e.g.: present ad on every level end (success or fail) but no less than 60 seconds between ads.). Do not limit the ads to be just "overlay" or "non-overlay" as such limitations can have negative impact of the fill rate potential and total ads revenues. See Appendix 1 for examples
1. Use Banner Ads, place them in a way that will not harm the game experience, but still will be visible and attract the eye (and fingers). See Appendix 1 for examples

The following paragraph provide example of a good ad implementation

### Incentivized Videos

Implement "Incentivized videos" for minor rewards. Place the call-to-action in a clear position that is well integrated into the flow of the game. In the example below, the user is suggested to watch and ad in return for a "start boot" of ammunition. This dialog is displayed every game a session starts. Notice how the call-to-action is clear, but not too intrusive.

<img src ="./publishing/images/publishing-ads-incentivized-video.png"></img>

On top of the "Start Boost" the user is presented with a "daily bonus", allowing the user to get two "ammunition crates" in return for watching a video once a day. This implementation allows the user to get a bonus, but limits it to once a day, so that the IAP incentized it not damaged

<img src ="./publishing/images/publishing-ads-incentivized-video-2.png"></img>

## Interstitial Ads
Interstitial ads are most effective in places that do not interrup the flow of the game (e.g. between levels, when navigating to the menus, etc.). In addition please use the following guidelines:

1. Start display interstitial ads only after the player have completed several in-game scenes.
1. Display the interstitial ads at the end or at the beginning of a scene (level\ Stage).
1. Display interstitial once in every couple of times the user navigates to a menu.
 1. Never display ads in the store
1. Enforce minimum time gap between interstitial ads display of at least 70 seconds.
1. Add "Remove Ads" IAP item and get users to pay for removing interstitial ads.

## Banner Ads
Use Banner Ads, place them in a way that will not harm the game experience, but still will be visible and attract the eye (and fingers). Note that comparing to other ad types, banner ads are least profitable. In addition, banners require the scene and UI design to leave adequate space for their placement.

Below is an example of a banner implementation in "Ninja Chicken". Notice the placement in proximity to the controls:

<img src ="./publishing/images/publishing-ads-banners.png"></img>

## Non-Incentivized Video Ads
Video Ads can be used the same as interstitials. However, as they are long, they are perceived as very intrusive. Use video ads if they can run while long download process or other waits are required.
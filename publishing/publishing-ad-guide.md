Ads are a good monetization engine in free to play games. Ad integration is relatively easy and does not require major game design efforts and changes. Although sometimes perceived as intrusive, or "dirty", they are the only way of generating money from "non-paying users" (which consist of ~97% of your user-base). In many free-to-play games we have seen substantial incrase in user Life-Time-Value (LTV) as a result of proper ads implementation.

In addition, in contrary to other monetization systems, ads require no effort for localization, pricing optimization, etc. PlayScape's Publishing Kit client-side ad mediation platform serves ads from various ad networks. The ads served in rotation according to CPM optimization algorithms that run on PlayScape's BI system.

The Publishing Kit supports three ad formats:

1. Banners
1. Interstitials
1. Video (incentivized and non-incentivized)

We have seen many implementation of ads across many titles. Each game should have a tailored experience that matches the flow of the game. When building your ad display policy please consider the following guidelines:

1. Implement "Incentivized videos" for minor "goodies" such as "revive", "more lives", "more ammunition", etc. Make sure the value of the incentivized video is well balanced with the game economy and items values. 
1. Use interstitial ads in between levels\stages and\or when navigating in game menus. Try to present interstitial ads whenever possible and use rules to enforce the frequency (e.g.: present ad on every level end (success or fail) but no less than 60 seconds between ads.). Do not limit the ads to be just "overlay" or "non-overlay" as such limitations can have negative impact of the fill rate potential and total ads revenues.
1. Use Banner Ads, place them in a way that will not harm the game experience, but still will be visible and attract the eye (and fingers).

The following paragraph provide example of a good ad implementation

### Incentivized Videos

Implement "Incentivized videos" for minor rewards. Place the call-to-action in a clear position that is well integrated into the flow of the game. In the example below, the user is offered to watch and ad in return for a "start boost" of ammunition. This dialog is displayed every time a session starts. Notice how the call-to-action is clear, but not too intrusive.

<img src ="./publishing/images/publishing-ads-incentivized-video.png"></img>

In addition to the "Start Boost" the user is offered a "daily reward", allowing the user to get two "ammunition crates" in return for watching a video once a day. This implementation allows the user to get a reward, but caps the number of times he can get it, so that the IAP incentive it maintained.

<img src ="./publishing/images/publishing-ads-incentivized-video-2.png"></img>

## Interstitial Ads
When implementing interstitial ads in your game, it is important to first design your ad display policy. The goal of such policy is maximizing the number of ad impressions, without making users chrun, due to the friction created by displaying ads. Ad policies are specific to every game, but usually consist of the following parameters:

1. Timing of the first display - since the first play experience is a sensitive flow, it is important no to interrupt it with ads to early. For example, consider displaying ads only after the player has completed N play scenes. 
1. Placements - What are the locations in your game that are most suitable to display ads? These areas should be mapped and given with names. For example, placements can be (but not limited to)
 1. "Level Start/End" - in the core-loop, before or after a level is played
 1. "Main menu" - the main menu of the game. 
1. Display frequency - for every placement, or for the policy as a whole, what's the desired display frequency. This can be measured in time or in fill-rate - out of of the available inventory (e.g. once every three times a level ends).

In addition, re recommend adding a "Remove Ads" IAP item so that users, that are not interested in ads can pay to remove them.

## Banner Ads
Use Banner Ads, place them in a way that will not harm the game experience, but still will be visible and attract the eye (and fingers). Note that comparing to other ad types, banner ads are least profitable. In addition, banners require the scene and UI design to leave adequate space for their placement.

Below is an example of a banner implementation in "Ninja Chicken". Notice the placement in proximity to the controls:

<img src ="./publishing/images/publishing-ads-banners.png"></img>

## Non-Incentivized Video Ads
Video Ads can be used the same as interstitials. However, as they are long, they are perceived as very intrusive. Use video ads if they can run while long download process or other waits are required.
We’re almost there (Yey!!!). To save time and effort please test yourself, and make sure everything you have done works as it should. Use the test plan below to as a reference. Make sure you extend it to test your game-specific features.

# Publishing check-list
Based on our vast experience developing and testing mobile games, the following tests are the basis you should cover before a release. It is more of a check-list than a full-fledge test-plan, but it is a good place to start:

## Performance and device compatibility
1. Devices of various specifications should be tested in order to make sure that the game can perform well on as many different devices as possible. 
 1. Make sure you cover all popular devices and test for the lowest common denominator. 
 1. The ratio between supported and unsupported devices should be reasonable to allow for good distribution and few issues.
1. Make sure there are no crashes, ANRs or other undesired disruptions of game.
1. Validate that resource consumption is not excessive in a way that triggers operating system alerts.
1. If you know of devices that are not covered, make sure those are excluded from the AppStore/Google Play (either manually or automatically)
1. Screen sizes – Make sure the game looks and functions well on various screen layouts (i.e. low, medium and high resolution).
1. Screen orientation – Make sure the device responds to correct screen reorientation (i.e. rotates when flipped, but does not change to landscape if the game supports only portrait mode, and vice-versa). Make sure Landscape orientation supported in both directions.

##Publishing kit integration
Make sure to that the latest version of the Publishing Kit is integrated.

### Analytics
Verify that all relevant analytic events specified are sent (use logcat to validate this). The following events are the minimal set of events that should be integrated:
1. Level Progression
1. Wallet Operations
1. Rate Us

### Ads
 1. Make sure the game displays ads in the desired ad placements and frequency.
 1. For every ad type integrated (interstitial, banner and videos) make sure they are displayed in their appropriate location.
 1. No ad type should display in the wrong location.
 1. If you have a "remove ads" item, make sure purchase of "remove ads" eliminates all ad displays.
 1. Make sure incentivized videos provide the reward if and only if they were viewed through. Make sure and that replaying them more than once does not give more rewards than intended.

### AB Testing
If A/B testing logic was implemented
 1. Make sure user's test group is consistent throughout their lifetime.
 1. Make sure each test group gets the desired, distinguished experience.
 
### Facebook SDK
Make sure that Facebook SDK is packaged with the game. If you have implemented social features cover that the following functionality works:
 1. Facebook Connect
 1. Share \ Brag
 1. Send \ receive goodies
 1. Leaderboards
 1. Incentivized social actions get the desired rewards

### Google Play Game Services
1. Google Plus – Verify connection and sharing work properly.
1. Call to action – Make sure the game includes a clear call-to-action for the player to connect to Google Services, using icons in compliance to Google Guidelines.
1. Achievements and Quests – Make sure achievements properly recorded, displayed on time and reflect the player's actions.
1. Leaderboards – Make sure leaderboards record the player's actions, and display their friends and worldwide score charts.

### User Experience
1. Break your game into features and components and make sure everything work properly an in an intuitive manner`.
1. Onboarding – Measure time from first launch to first interactive play and make sure it does not exceed 30 seconds.
1. Tutorial – If the game requires a tutorial and/or instructions, make sure they are well integrated and that they can be dismissed and resumed without issue.
1. Language – Verify that all game text use proper grammar and spelling. If needed, consult a native speaker. For simple localization, game texts should not be hardcoded in the game, but compiled in an easily accessible file.
1. Sound – Make sure music and sound effects play properly and that their volume can be adjusted or at least muted.
1. Rate us – The "Rate Us" call to action should lead to the specific location for rating the app on the Google Play store (as opposed to the head of the page).
1. Game branding – Studio and Playscape are properly displayed (congruent with screen orientation).
button repeatedly should not minimize the game.
1. Back button – The back button should have an appropriate functionality at every step of the game and meta-game.
1. Exit confirmation (Android) – Exiting the game, whether via the back button or through a menu button, should always feature a confirmation dialogue. Tapping the back 
1. Push notifications – If you have implemented a server/client side push system, make sure push notifications perform as desired: sent, displayed, and trigger the right action.

### Store and In-App Purchases
1. Store – All store actions should be tested and verified, i.e. buy all items and make sure they can be used in the game, try to restore purchases in other device if the game can restore progress on other devices (through Google Play Games or FB), etc. Make sure the prices in the store are the actual costs being billed.
1. Billing – Make sure billing is functional and available (use Google Alpha for test user to avoid actual billing). Make sure non-consumable items cannot be purchased twice (e.g. Remove Ads).

### Technical
1. APK size – Make sure APK and/or IPA size is lower than 50MB.
1. Screen Lock – The game should prevent the screen from locking (it should keep screen on and with high lightning), especially while "thinking", "waiting for things to happen", or if playing with no touch (gyro), etc.
1. Network connectivity – Make sure switching to flight mode (or a general lack of internet connectivity) does not disrupt any offline aspect of the game.
1. Update – Make sure updating from a previous version does not reset/modify progress.
1. Versioning – Each APK \IPA delivered must have an incremented version in order to avoid conflict in the App store and enable easy issues tracking (e.g. 1.03.123 => 1.03.124).



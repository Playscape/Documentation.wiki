The goal of the soft-launch as follows:
* Gather your game's business Key Performance Indicators (KPIs) and estimate its commercial potential
* Producing actionable insights for improving those KPIs.

During the soft-launch process we analyze the core aspects of the game and answer many business questions and study how to improve your title. Amongst the questions we aim to cover:

* **Usage**
 * How sticky is your game? how long can it retain users
 * How immersive is your game?
 * What makes user churn from your title and how can we reduce friction?
* **Monetization**
 * How good is your game in converting users into paying users?
 * Who are your paying users?
 * What do your paying users like and how can we make them pay more?
 * How can we improve average spending and conversions?
 * Is your ad monetization policy profitable"
 * How are you ads monetize comparing to benchmarks from the same genre?
* **Distribution**
 * What's the advertising cost required to get quality installations for your game?
 * How effective is your social system in creating organic distribution for your app?

Answering those questions requires getting a lot of data and analyzing it into useful information. The Publishing Kit contains an analtyics sub-system used for collecting various types of events and sending them to Playscape's data warehouse where events are then processed. Many events are covered by the publishing kit and gathered automatically without any manual coding. The following events, are currently collected manually and you will need to integrate them by yourself (if some of them are related to features that do not exist in your game, please ignore them):

1. Level events – used to analyse user progression throughout the game. They are used to measure you users learning curve and onboarding process. 
1. Wallet events – used to understand and optimize the virtual economy of your title, in cases where a virtual currency system is used. Please see [the detailed description](#wallet-detailed)
1. Rate us – used to understand and optimize the "rate-us" dialog

<a name="wallet-detailed"/>
###Wallet Event - In Depth
Many free2play games are designed with a virtual economy system. Often, that virtual economy is the centric driver for in-app monetization. Such economies are usually using one or more virtual currencies as the basis for trade.<br></br>
A player can earn, spend, and purchase those currencies as an integral part of the game-play. In order to monetize users effectively, the game economy has to be balanced. Crystal Ball wallet tracking helps you to balance your in-game economy by analyzing the relationship between earning, buying and using resources.<br></br>

Every user in your game owns a wallet (even if you haven’t thought about it that way) holding one or more currency types. The balance of the wallet increases when a player gains virtual currency (e.g. by collecting items, receiving bonuses, buying it with real money etc.); this action is addressed as Deposit. The balance of the wallet decreases, when currency is uses or loses currency (e.g. a user buys upgrades, gets robbed, etc.); this action is addressed as Withdraw.<br></br>

By tracking the deposits and withdraws events, our system analyzes the games virtual economy and automatically provides you with optimization insights. This is how it’s done:
Whenever a deposit or withdraw takes place, a “Wallet” event should be reported with the following attributes


|Attribute | Description | Mandatory |
|----------|---|---|
|Operation|Indicates whether the wallet balance was increased or decreased <br></br> **Deposit** – Wallet balance was increased - currency was deposited into the wallet <br></br> **Withdraw** – Wallet balance was decreased - currency was withdrawn from the wallet|Yes|
|transactionID|In case of purchase of virtual currency using hard currency in the app store. The identifier of the transaction as received from the appstore. <br></br> e.g.: for Google Play this is the order ID |Yes (if applicable)|
|Amount |The amount of the virtual currency deposited or withdrawn|Yes|
|currency|The virtual currency of the game, that was deposited or withdrawn. <br></br> e.g.: "Coins", "Diamonds", "Strawberries", etc.|Yes|
|item|The item associated with the action. <br></br> e.g.: <br></br> Name of the item purchased using the virtual currency in case of withdraw: "More lives (3)", "Upgrade Skill", "Feed the beast", etc. <br></br> Name of the IAP items purchased in case of deposit from Store: "Bunch of coins", "Starters Bundle", etc. <br></br> Name of the gain in case of deposit within the game: "Coins Collected", "Daily reward", etc.|Yes|
|result|The result of the action:<br></br> **Success** – the operation completed successfully.<br></br> **Failed** – the operation failed for some reason.<br></br> **Cancel** – the user canceled the operation.|Yes|
|reason|A textual value describing the cause of the failure.<br></br> e.g: "Technical problem (cannot access the Appstore)", "Not enough currency", "Item is locked", etc.|No|
|Source|The component in the game that sourced the deposit or withdraw.<br></br> e.g.: "Level end" (case of level end bonus deposit), "In-game store" (case of purchase in the in-game store), "In-Level upgrade", "AppStore" (case of IAP of currency), etc.|No|
|dealType|Used for analyzing special offers, campaigns, etc.<br></br> e.g.: "Bundle" – player purchased a (discounted) bundle, "SingleItem" - player purchased a single item, "LevelBonus" – the currency was received as an end-of-level bonus, etc.|No|
|flow|The name of the flow associated with the Deposit or withdraw|No|

####Examples:
Player starts playing and gets 500 coins starters bonus for completing the tutorial
```sql
  * Operation=”Deposit”
  * transactionID
  * Amount =”500”
  * Currency= “Coins”
  * Item = “Coins”
  * Result = “Success”
  * reason = ""
  * Source = “tutorial completed”
  * dealType = “Starter bonus”
  * flow = ""
```

Player finishes level 1 and gains 50 coins level bonus, and 32 diamonds that he collected while playing. Note, 
there are 2 different deposit events
```sql
--First event - coin deposit***
    * Operation=”Deposit”
    * transactionID
    * Amount =”50”
    * Currency= “Coins”
    * Item = “Level Bonus”
    * Result = “Success”
    * reason = ""                               --either use null or an empty string
    * Source = “Level Completed”
    * dealType = ""
    * flow = ""

--First event - diamond deposit***
    * Operation=”Deposit”
    * transactionID
    * Amount =32
    * Currency= “Diamonds”
    * Item = “Diamonds collected”
    * Result = “Success”
    * reason = ""                                
    * Source = “Level Completed”
    * dealType = ""
    * flow = ""
```
Player buys “car upgrade” in the in-store shop (garage) using 1000 coins
```sql
    * Operation=”Withdraw”
    * transactionID
    * Amount =1000
    * Currency= “Coins”
    * Item = Car Upgrade
    * Result = “Success”
    * reason = ""
    * Source = Garage
    * dealType = ""
    * flow = ""
```
Player purchases “mountain of coins” (100K coins) in the google play store.
```sql
    * Operation=”Deposit”
    * transactionID = 123456789.987654321 (google transaction Order ID)
    * Amount =100000
    * Currency= “Coins”
    * Item = mountain of coins
    * Result = “Success”
    * reason
    * Source = IAP_Store
    * dealType = 
    * flow
```

 
<a name="top" />

**Latest version: 1.11**
<br></br>
**Supported Versions: Unity 4.3-4.6**
<br></br>
## Intro
|   |   |                        
|---|---|
| **This document describes the procedure of integrating Playscape Publishing Kit  for Unity into your game. After this simple process you will be able to enjoy Playscape distribution and optimization services** |  [<img src="http://exchange.playscape.com/wp-content/uploads/2015/03/phones.png" width="2000px">](Unity-documentation)


> **NOTES:**
> - Please note that you need an active account before you can integrate the Publishing Kit
> - The Publishing Kit incorporates additional functionality other than Playscape Exchange. Those features are beyond the scope of this document
> - If you have any questions, please contact us via [support@playscape.com](mailto:support@playscape.com)

<br></br>
<a name="step1" />
##Step 1, Setup your project
The list of known issues is available [here](known-issues-latest). Please read it before you start.

The plugin supports both Android and iOS. However, Playscape Exchange, is only supported for Android OS. Using Playscape Exchange functionality from iOS will have no affect. To setup your environment for Android please follow the [**Unity project setup guide**](Unity-Setup-Project)

[Back to top](#top)

<br></br>
<a name="step2" />
##Step 2, Integrate Playscape Exchange
Now that your game builds and runs place a button (or a menu item) that activates the catalog of Playscape Exchange. We recommend adding the button in the main menu, where it gets enough exposure, but doesn't break the flow of the game.

At the top of your source file add the following
```C#
using Playscape.Catalog;
```

Then, where the your code handles the click operation add the following call to display the catalog
```C#
Catalog.get_Instance.showCatalog();
```
> **IMPORTANT NOTE:**
> - the ability to show Playscape Exchange catalog is supported on android only at time of writing, if used in iOS nothing will happen, the calls are NOOP.

[Back to top](#top)

<br></br>
<a name="step1" />
##Step 3, Add Analytics

In order to get deeper insights about your title it is recommended that you integrate Playscape Analytics as well. This section explains, in details, the integration process

### Getting Started
To use the API you first need to add the following line at the top of your script:
```C#
using Playscape.Analytics;
```

### Progression
Analyzing user progression is key in understanding the underlying cause of retention, churn and usage. The progression API was built to track level based games, but it can also be used to track progression based on rank (every rank is can be considered as a level). The following methods are used to report progression events:
```C#
///<summary>
/// Reports that a level has started
/// </summary>
/// <param name="level">The name of the level</param>
/// <param name="additionalParams">Additional Params to associate with the event</param>
public void ReportLevelStarted(string level, IDictionary<string, double> additionalParams)

///<summary>
/// Reports that a level has been completed
/// </summary>
/// <param name="level">The name of the level</param>
/// <param name="additionalParams">Additional Params to associate with the event</param>
public void ReportLevelCompleted(string level, IDictionary<string, double> additionalParams)\\///<summary>

/// Reports that a level has failed
/// </summary>
/// <param name="level">The name of the level</param>
/// <param name="additionalParams">Additional Params to associate with the event</param>
public void ReportLevelFailed(string level, IDictionary<string, double> additionalParams)
```
> NOTE: although the level parameter accepts a string it is recommended to use numbers instead of free strings

[Back to top](#top)

### Wallet Operations

Some games make use of a virtual currency system. Currencies can be earned, bought (Deposited) or spent (Withdrawn). When such changes are made to the balance of the user's wallet, the following event should be reported. Using this event our system checks the balance of the economy and finds correlation between VC usage and conversions to paying users
```C#
/// <summary>
/// Reports of  a wallet related operation.
/// </summary>
/// <param name="operation">The operation type</param>
/// <param name="dealType">The deal type</param>
/// <param name="transactionID">The IAP transaction Id associated with the event (if any)</param>
/// <param name="amount">The virtual currency amount</param>
/// <param name="currency">The currency name</param>
/// <param name="source">The component that is the cause of the action</param>
/// <param name="flow">The name of the flow associated with the action (if any)</param>
/// <param name="step">The flow step name associated with the action</param>
/// <param name="item">The item associated with the action</param>
/// <param name="result">The result of the action</param>
/// <param name="reason">The reason for the result in case of a failure</param>
public void ReportWalletOperation(WalletOperation operation, string dealType, string transactionID, double amount, string currency, string  source, string flow, string step, string item, WalletResult result, string reason)
```

[Back to top](#top)

### Custom Flows - OPTIONAL, Advanced

The Report class support the reporting of custom flows, by which you can describe anything that goes on in your game. There are several methods that we should use when integrating flows:
```C#
/// <summary>
/// Registers a new flow and all its steps (Doesn't report anything yet)
/// If the same flow type is registered again then then the previous one is replaced.
/// </summary>
/// <param name="type">The type.</param>
/// <param name="stepNameToId">The step Name To Id</param>
public void RegisterFlow(string type, IDictionary<string, int> stepNameToId);

/// <summary>
/// Creates and starts an instnace of a new flow
/// </summary>
/// <param name="type">The type of the flow previously passed to <see cref="RegisterFlow"/></param>
public FlowInstance StartNewFlow(string type);

/// <summary>
/// Reports a step in the given flow:
/// </summary>
/// <param name="flow">The flow instnace</param>
/// <paparam name="stepName">The name of the current step</param>
/// <param name="stepStatus">The status of the current step</param>
/// <param name="details">Optional details to attach</param>
public void ReportFlowStep(FlowInstance flow, string stepName, string stepStatus, IDictionary<string, double> details);
```
For instance, let us consider an RPG game that has the following quests, in the following order:

1. Save the Butcher
1. Slay Deckard Payne
1. Escape From Hell

And with each completed quest you earn Experience, Gold and Souls and you also graded as either "master" or "n00b". The first thing that has to be done is to register the flow and the related steps:

```c#
// First, we create the steps, in our game the steps are Quests
var stepNameToId = new Dictionary<string, int>();
stepNameToId["SaveTheButcher"] = 1;
stepNameToId["SlayDeckardPayne"] = 2;
stepNameToId["EscapeFromHell"] = 3;
Report.Instance.RegisterFlow("Quests", stepNameToId);
```

Now that the flow is registered you can report instances of that userfrom the logic of the game:

``` C#
var flow = Report.Instance.StartNewFlow("Quests");
// .... This code goes into the event of saving the butcher
var details = new Dictionary<string, double>();
details["xp"] = 1000;
details["gold"] = 50;
details["souls"] = 15;

// .... This code goes into the event of slaying deckard payne
details["xp"] = 200;
details["gold"] = 220;
details["souls"] = 250;
Report.Instance.ReportFlowStep(flow, "SlayDeckardPayne", "n00b", details);

// .... This code goes into the event of escape from hell
details["xp"] = 1200;
details["gold"] = 700;
details["souls"] = 1250;
Report.Instance.ReportFlowStep(flow, "EscapeFromHell", "master", details);
```
That's it... after flows are integrated and reported you can view the funnel on our reports and gain insights

[Back to top](#top)

### Custom Variables - OPTIONAL, Advanced
Custom variables are special key-value pairs which once set, are reported with every subsequent report call. They are used by the system to find correlations between wanted actions and certain segments. There are many variables reported automatically, but this call allows you to extend the default ones with your own.

> NOTE - this is an advanced method and should be used when instructed to do so by Playscape Publishing team

To use custom variables use the method below

```C#
/// <summary>
/// Gets the custom vriables as a CustomVariablesMap instance.
/// (Custom variables contain auxilary data which is sent with each report)
/// </summary>
public CustomVariablesMap CustomVariables { get; private set; }
```

The code example below shows you how this is done
```C#
// Setting custom variables is as simple as using a Dictionary<string, string>
Report.Instance.CustomVariables["Lives"] = "100";
Report.Instance.CustomVariables["Souls"] = "54";
// From now on, every report sent to Playscape will include these variables.
// Reading custom variables is as easy as follows
string myLives = Report.Instance.CustomVariables["Live"];
string mySouls = Report.Instance.CustomVariables["Souls"];
// Unsetting them is as easy as follows
Report.Instance.CustomVariables["Lives"] = null;
Report.Instance.CustomVariables["Souls"] = null;
```
[Back to top](#top)

### Custom Events - OPTIONAL, Advanced

Sometimes you need to report a simple non-flow status report upon a certain event. Report has the ReportEvent method for that purpose which accepts free text:

```C#
Report.Instance.ReportEvent("EventName=ReachedCheckPoint/MonstersAvoided=100/MonstersKilled=200");
```

> NOTE: Although the method accepts a free string we recommend using a key-value schema that is easy to parse

[Back to top](#top)
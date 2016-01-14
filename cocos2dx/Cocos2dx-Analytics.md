<a name="top" />
##Playscape Analytics

Playscape's Publishing Kit enables developers to get deep business insights about their games. This is achieved by sending analytics events to Playscape's data warehouse, where they are later analysed by our team of data experts. While many anatlyic events are gathered automatically, some deeper insights require manual integration. This section explains, in details, the technical integration process:

### Getting Started
The API uses STL's types as parameters; we'll start by including them:
```cpp
#include <map>
#include <string>
#include <vector>
using std::map;
using std::string;
using std::vector;
```

Firstly, at the top of your script file write
```cpp
#include "playscape/Report.h"

using playscape::Report;
```

Now you can access the singleton Report class methods through its method, getInstance like this:
```cpp
Report::getInstance().ReportSocialSubmitScore(42);
```

### Progression
Analyzing user progression is key in understanding the underlying cause of retention, churn and usage. The progression API was built to track level based games, but it can also be used to track progression based on rank (every rank is can be considered as a level). The following methods are used to report progression events:

```cpp
void playscape::Report::ReportLevelStarted(const string &level, const map< string, double > &additionalParams);

void playscape::Report::ReportLevelCompleted(const string &level, const map< string, double > &additionalParams);

void playscape::Report::ReportLevelFailed(const string &level, const map< string, double > &additionalParams);
```

> NOTE: although the level parameter accepts a string it is recommended to use numbers instead of free strings

[Back to top](#top)

### Wallet Operations

Some games make use of a virtual currency system. Currencies can be earned, bought (Deposited) or spent (Withdrawn). When such changes are made to the balance of the user's wallet, the following event should be reported. Using this event our system checks the balance of the economy and finds correlation between VC usage and conversions to paying users
```cpp
/**
 * Reports of a wallet related operation.
 * wallet operation operation (Enum) • Deposit – currency was deposited into the wallet • Withdraw – money was withdrawn from the wallet
 * dealType (String) • A textual identifier of the operation type. Example use-cases o Bundle – the currency was spent for purchasing a (discounted) bundle o SingleItem – the currency was spent for purchasing a single item o LevelBonus – the currency was received as an end-of-level bonus
 * transactionID (String) • The identifier of the transaction as received from the appstore o For example, for Google Play this is the order ID
 * amount (Double) • The amount of the currency deposited or withdrawn
 * currency (String) • Developer defined currency
 * source (String) • The component that is the cause of the action
 * flow (String) • The name of the flow associated with the action
 * item (String) • The item associated with the action
 * result (Enum) • Success – the operation completed successfully • Failed – the operation failed for some reason • Cancel – the user canceled the operation
 * reason (String) • A textual value describing the cause of the failure
 */
 
void playscape::Report::ReportWalletOperation (WalletOperation::e operation, const string &dealType, const string &transactionID, double amount, const string &currency, const string &source, const string &flow, const string &step, const string &item, WalletResult::e result, const string &reason);
```

[Back to top](#top)

### Rate-Us Dialog

As mentioned in the publishing article, optimizing the rate-us dialog and flow can help you increase your game's rating. To track how effective is your dialog in making users rate your games the following methods are available. Make sure you use them to track the rate-us flow in your game.

```cpp
/**
* Reports the diaplay of a rate-us dialog
*/
void playscape::Report::ReportRatingDialogShow();

/**
* Reports a user clicking "yes" (choosing to rate) of a rate-us dialog
*/
void playscape::Report::ReportRatingDialogYes();

/**
* Reports a user clicking "no" (choosing to rate) of a rate-us dialog
*/
void playscape::Report::ReportRatingDialogNo();
```

### Custom Flows - Optional, Advanced

The Report class support the reporting of custom flows, by which you can describe anything that goes on in your game. There are several methods that we should use when integrating flows:
```cpp
/**
 * Registers new custom flow
 * type The flow id
 * stepNameToId The step Name To Id.
 */
void playscape::Report::RegisterFlow(const string &type, const map< string, int32_t > &stepNameToId);

/**
 * Starts registered custom flow
 * type The flow id
 * return a FlowInstance instance later passed to reportFlowStep
 */
FlowInstance playscape::Report::StartNewFlow(const string &type);

/**
 * Reports a step in an instance of a flow
 * flowInstance received from startNewFlow
 * stepName The current step name
 * stepStatus The step status
 * details map with additional parameters
 */
void playscape::Report::ReportFlowStep(const FlowInstance &flow, const string &stepName, const string &stepStatus, const map< string, double > &details);
```
For instance, let us consider an RPG game that has the following quests, in the following order:

1. Save the Butcher
1. Slay Deckard Payne
1. Escape From Hell

And with each completed quest you earn Experience, Gold and Souls and you also graded as either "master" or "n00b". The first thing that has to be done is to register the flow and the related steps:

```cpp
// At the top of the file, include the FlowInstance class.
#include "playscape/FlowInstance.h"
using playscape::FlowInstance;
// First, we create the steps, in our game the steps are Quests
map<string, int> stepNameToId;
stepNameToId["SaveTheButcher"] = 1;
stepNameToId["SlayDeckardPayne"] = 2;
stepNameToId["EscapeFromHell"] = 3;
Report::getInstance().RegisterFlow("Quests", stepNameToId);
```

Now that the flow is registered you can report instances of that userfrom the logic of the game:

```cpp
FlowInstance flow = Report.Instance.StartNewFlow("Quests");

// .... This code goes into the event of saving the butcher
map<string, double> details;
details["xp"] = 1000.0;
details["gold"] = 50.0;
details["souls"] = 15.0;

// Here we report the quest's completion, note that the stepStatus is set to n00b
Report::getInstance().ReportFlowStep(flow, "SaveTheButcher", "n00b", details);

// .... This code goes into the event of slaying deckard payne
details["xp"] = 200;
details["gold"] = 220;
details["souls"] = 250;
Report::getInstance().ReportFlowStep(flow, "SlayDeckardPayne", "n00b", details);

// .... This code goes into the event of escape from hell
details["xp"] = 1200;
details["gold"] = 700;
details["souls"] = 1250;
Report::getInstance().ReportFlowStep(flow, "EscapeFromHell", "master", details);
```
That's it... after flows are integrated and reported you can view the funnel on our reports and gain insights

[Back to top](#top)

### Custom Variables - Optional, Advanced
Custom variables are special key-value pairs which once set, are reported with every subsequent report call. They are used by the system to find correlations between wanted actions and certain segments. There are many variables reported automatically, but this call allows you to extend the default ones with your own.

> NOTE - this is an advanced method and should be used when instructed to do so by Playscape Publishing team

To access custom variables use the methods below

```cpp
void playscape::Report::setCustomVariable(const string &key, const string &value);

const string& playscape::Report::getCustomVariable(const string &key);
```

The code example below shows you how this is done
```cpp
// Setting custom variables is as simple as using a Dictionary<string, string>
Report::getInstance().setCustomVariable("Lives", "100");
Report::getInstance().setCustomVariable("Souls", "54");

// From now on, every report sent to Playscape will include these variables.

// Reading custom variables is as easy as follows
string myLives = Report::getInstance().getCustomVariable("Live");
string mySouls = Report::getInstance().getCustomVariable("Souls");

// Unsetting them is as easy as follows
Report::getInstance().removeCustomVariable("Lives");
Report::getInstance().removeCustomVariable ("Souls");
```
[Back to top](#top)

### Custom Events - Optional, Advanced

Sometimes you need to report a simple non-flow status report upon a certain event. Report has the ReportEvent method for that purpose which accepts free text:

```cpp
std::map<string, string> eventAttrs;
eventAttrs["xp"] = "100";
eventAttrs["gold"] = "1569";
eventAttrs["MonstersAvoided"] = "100";
eventAttrs["MonstersKilled"] = "200";
	
Report::getInstance().ReportEvent("ReachedCheckPoint", eventAttrs);
```

[Back to top](#top)
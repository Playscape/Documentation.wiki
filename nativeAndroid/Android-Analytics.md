<a name="top" />
##Playscape Analytics

Playscape's Publishing Kit enables developers to get deep business insights about their games. This is achieved by sending analytics events to Playscape's data warehouse, where they are later analysed by our team of data experts. While many anatlyic events are gathered automatically, some deeper insights require manual integration. This section explains, in details, the technical integration process:

### Getting Started
To use the API you first need to add the following line at the top of your script:
```Java
import com.playscape.api.report.*;
```

### Progression
Analyzing user progression is key in understanding the underlying cause of retention, churn and usage. The progression API was built to track level based games, but it can also be used to track progression based on rank (every rank is can be considered as a level). The following methods are used to report progression events:
```Java
 /**
 * Reports of a level started operation.
 * @param level The name of a level
 * @param additionalParams Dictionary with additional parameters
 */
public static void reportLevelStarted(String level, Map<String, Double> additionalParams);

/**
 * Reports of a level completed operation.
 * @param level The name of a level
 * @param additionalParams Dictionary with additional parameters
 */
public static void reportLevelCompleted(String level, Map<String, Double> additionalParams);

/**
 * Reports of a level failed operation.
 * @param level The name of a level
 * @param additionalParams Dictionary with additional parameters
 */
public static void reportLevelFailed(String level, Map<String, Double> additionalParams);
```

> NOTE: although the level parameter accepts a string it is recommended to use numbers instead of free strings

[Back to top](#top)

### Wallet Operations

Some games make use of a virtual currency system. Currencies can be earned, bought (Deposited) or spent (Withdrawn). When such changes are made to the balance of the user's wallet, the following event should be reported. Using this event our system checks the balance of the economy and finds correlation between VC usage and conversions to paying users
```Java
/**
* Reports of a wallet related operation.
* @param operation Operation to report (see WalletOperation enum)
* @param dealType A textual identifier of the operation type. Example use-cases
    - Bundle – the currency was spent for purchasing a (discounted) bundle
    - SingleItem – the currency was spent for purchasing a single item
    - LevelBonus – the currency was received as an end-of-level bonus
* @param transactionId The identifier of the transaction as received from the Google play (order ID)
* @param amount The amount of the currency deposited or withdrawn
* @param currency Developer defined currency
* @param source The component that is the cause of the action
* @param flow The name of the flow associated with the action
* @param step The flow step name associated with the action
* @param item The item associated with the action
* @param result The wallet result (see WalletResult enum)
* @param reason A textual value describing the cause of the failure
 */
public static void reportWalletOperation(WalletOperation operation, String dealType, String transactionId, double amount, String currency, String source, String flow, String step, String item, WalletResult result, String reason);
```

[Back to top](#top)

### Rate-Us Dialog

As mentioned in the publishing article, optimizing the rate-us dialog and flow can help you increase your game's rating. To track how effective is your dialog in making users rate your games the following methods are available. Make sure you use them to track the rate-us flow in your game.

```Java
/**
* Reports the diaplay of a rate-us dialog
*/
public static void reportRatingDialogShow();

/**
* Reports a user clicking "yes" (choosing to rate) of a rate-us dialog
*/
public static void reportRatingDialogYes();

/**
* Reports a user clicking "no" (choosing to rate) of a rate-us dialog
*/
public static void reportRatingDialogNo();
```

### Custom Flows - Optional, Advanced

The Report class support the reporting of custom flows, by which you can describe anything that goes on in your game. There are several methods that we should use when integrating flows:
```Java
/**
 * Registers new custom flow
 * @param type The flow id
 * @param additionalParams Dictionary with additional parameters
 */
public static void registerFlow(String type, Map<String, Integer> additionalParams);

/**
 * Starts registered custom flow
 * @param type The flow id
 * @return a FlowInstance instance later passed to reportFlowStep
 */
public static FlowInstance startNewFlow(String type);

/**
 * Reports a step in an instance of a flow
 * @param flowInstance received from startNewFlow
 * @param stepName The current step name
 * @param stepStatus The step status
 * @param additionalParams Dictionary with additional parameters
 */
public static void reportFlowStep(FlowInstance flowInstance, String stepName, String stepStatus, Map<String, Double> additionalParams);
```
For instance, let us consider an RPG game that has the following quests, in the following order:

1. Save the Butcher
1. Slay Deckard Payne
1. Escape From Hell

And with each completed quest you earn Experience, Gold and Souls and you also graded as either "master" or "n00b". The first thing that has to be done is to register the flow and the related steps:

```Java
// First, we create the steps, in our game the steps are Quests
Map<String, Double> stepNameToId = new HashMap<String,Double>();
stepNameToId["SaveTheButcher"] = 1;
stepNameToId["SlayDeckardPayne"] = 2;
stepNameToId["EscapeFromHell"] = 3;
Report.registerFlow("Quests", stepNameToId);
```

Now that the flow is registered you can report instances of that userfrom the logic of the game:

```Java
FlowInstance flow = Report.startNewFlow("Quests");
// .... This code goes into the event of saving the butcher
Map<String, Double> details = new HashMap<String,Double>();
details["xp"] = 1000;
details["gold"] = 50;
details["souls"] = 15;

// .... This code goes into the event of slaying deckard payne
details["xp"] = 200;
details["gold"] = 220;
details["souls"] = 250;
Report.reportFlowStep(flow, "SlayDeckardPayne", "n00b", details);

// .... This code goes into the event of escape from hell
details["xp"] = 1200;
details["gold"] = 700;
details["souls"] = 1250;
Report.reportFlowStep(flow, "EscapeFromHell", "master", details);
```
That's it... after flows are integrated and reported you can view the funnel on our reports and gain insights

[Back to top](#top)

### Custom Variables - Optional, Advanced
Custom variables are special key-value pairs which once set, are reported with every subsequent report call. They are used by the system to find correlations between wanted actions and certain segments. There are many variables reported automatically, but this call allows you to extend the default ones with your own.

> NOTE - this is an advanced method and should be used when instructed to do so by Playscape Publishing team

To access custom variables use the methods below

```Java
/**
 * Sets or adds a custom variable
 * @param key The key to store
 * @param value The value to store
 */
public static void setCustomVariable(String key, String value);

/**
 * Gets custom variable from GMAUX
 * @param key The key for getting value from GMAUX
 * @return The value for given key
 */
public static String getCustomVariable(String key);
```

The code example below shows you how this is done
```Java
// Setting custom variables is as simple as using a Dictionary<string, string>
Report.setCustomVariable("Lives","100");
Report.setCustomVariable("Souls","54");

// From now on, every report sent to Playscape will include these variables.
// Reading custom variables is as easy as follows

string myLives = Report.getCustomVariable("Live");
string mySouls = Report.getCustomVariable("Souls");

// Unsetting them is as easy as follows
Report.setCustomVariable("Lives",null);
Report.setCustomVariable("Souls",null);
```
[Back to top](#top)

### Custom Events - Optional, Advanced

Sometimes you need to report a simple non-flow status report upon a certain event. Report has the ReportEvent method for that purpose which accepts free text:

```Java
Map<String, String> eventAttrs = new HashMap<String, String>();
eventAttrs.put("xp", "100");
eventAttrs.put("gold", "1569");
eventAttrs.put("MonstersAvoided", "100");
eventAttrs.put("MonstersKilled", "200");
      
Report.reportEvent("ReachedCheckPoint", eventAttrs);
```

[Back to top](#top)
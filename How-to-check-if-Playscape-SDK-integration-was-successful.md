After you’ve integrated Playscape SDK you can check if it’s working. For this you should:
- build your game in debug mode
- launch your game 
- call the report event
In logcat you should be able to see:

a. Activation – this event is triggered once a game is installed and activates for the first time.

```
track:/'your_package'/activation/
```

b. Launch – this event is triggered for each launch of the app.


```
track:/'your_package'/Launches/'launches_number'
```

c. Purchase – this event is triggered automatically upon the following scenarios related to purchases in your app:
- Start purchase ```track:/'your_package'/Purchases/'launches_number'```
- Complete purchase ```track:/'your_package'/Purchases/'launches_number'```
- Cancel purchase ```track:/'your_package'/Purchases/'launches_number'```
- Failed purchase. ``` track:/'your_package'/Purchases/'launches_number' ```

Please make sure you test all of the scenarios.

d. Social – this event is relevant if you are integrated with Facebook SDK. If so, we are monitoring automatically the following events:

-  Login 
    - if success: ```track:/'your_package'/Facebook/success/silent='is_silent'/User:'user_id'```
    - if failed ```track:/'your_package'/Facebook/'failed/'reason'```
-  Logout ```track:/'your_package'/Facebook/Logout```
-  Share 
    - if explicit: ```track:/'your_package'/Facebook/Share/Dialog```
    - if implicit: ```track:/'your_package'/Facebook/Share/Auto```
    - if canceled: ```track:/'your_package'/Facebook/Share/Canceled```
-  Submit score
    - if success: ```track:/'your_package'/Facebook/SubmitScore/Success/'your_score'```
    - if failed: ```track:/'your_package'/Facebook/SubmitScore/Failure/RequestFailed```
-  Send/Receive request 
    - if success: ```track:/'your_package'/Facebook/RequestSent/Id:'request_id'/Success/To:'recipient_ids_list'```
    - if failed: ```track:/'your_package'/Facebook/RequestSent/Id:'request_id'/Failure/'reason'```

### 1. Reporting ###

All methods related to reporting feature contains in com.playscape.api.report.Report class. So firstly, at the top of your class file write:
```java
    import com.playscape.api.report.Report;
```

* #### Wallet events ####

    Signature of method related to wallet operation
```java
    public void reportWalletOperation(WalletOperation operation, String dealType, String transactionId, double amount, String currency, String source, String flow, String item, WalletResult result, String reason);
```

  In place where the your code handles the click operation add the following call to report wallet operation

```java
    Report.reportWalletOperation(walletOperation.Deposit, dealType, transactionID, amount, currency, source, flow, step, item, result, reason);
```

  Wallet operations can be (enum that resides in com.playscape.report.utils):

    - WalletOperation.Deposit
    - WalletOperation.Withdraw

  Wallet results can be (enum that resides in com.playscape.report.utils):

    - WalletResult.Success
    - WalletResult.Failed
    - WalletResult.Cancel

* #### Purchase Events ####

     Events will be automatically called not depends on developers implementation. 

* #### Level progression ####
    Signature of methods related to level progression
```java
    public void reportLevelStarted(String level, Map<String, Double> additionalParams);
```
```java
    public void reportLevelCompleted(String level, Map<String, Double> additionalParams);
```
```java
    public void reportLevelFailed(String level, Map<String, Double> additionalParams);
```

In place where the your code handles the click operation add the following call to report level progression
```java
    Report.reportLevelStarted(level, additionalParams);
```
```java
    Report.reportLevelCompleted(level, additionalParams);
```
```java
    Report.reportLevelFailed(level, additionalParams);
```


* #### Custom flows ####

    Signature of methods related to reporting custom flows
    
```java
    public void registerFlow(String type, Map<String, Integer> stepNameDetails);
```
```java
    public FlowInstance startNewFlow(String type);
```
```java
    public void reportFlowStep(FlowInstance flow,
       String stepName,
       String stepStatus,
       Map<String, Integer> stepNameDetails);
```

In place where the your code handles the registering new flow operation add the following call
```java
    Report.registerFlow(type, stepNameDetails);
```
Then, where your code handles stating of new registered flow add the following call
```java
    FlowInstance flow = Report.startNewFlow(type);
```
Then, where your code handles the reporting flow step operation add the following
```java
    Report.reportFlowStep(flow, stepName, stepStatus, stepNameDetails);
```

* #### GMAUX ####

    Signature of methods related to GMAUX variables
```java
    public void setCustomVariable(String key, String value);
```
```java
    public String getCustomVariable(String key);
```

In place where your code needs to add new custom variable to GMAUX add the following call

```java
    Report.setCustomVariable(key, value);
```

Then, where your code needs get stored GMAUX variable add the following
```java
    Report.getCustomVariable(key);
```

* #### Custom analytics ####

    Signature of method related to reporting custom events

```java
    public void ReportEvent(string customEvent);
```

In place where your code handles reporting custom event operation add the following call
```java
    Report.reportEvent(customEvent);
```

* #### Rate Us ####

    Signature of method related to reporting 'Rate Us'

```java
    public void reportRatingDialogShow();
```
```java
    public void reportRatingDialogYes();
```
```java
    public void reportRatingDialogNo();
```

In place where your code handles reporting 'Rate Us' event operation add the following call
```java
    Report.reportRatingDialogShow();
```
```java
    Report.reportRatingDialogYes();
```
```java
    Report.reportRatingDialogNo();
```

1. ### Playscape Exchange Catalog ###

    For showing Playscape Exchange Catalog just add to top of your class:
```java
    import com.playscape.api.exchange.ExchangeManager;
```

Then, where the your code handles the click operation add the following call to display the catalog
```java
    ExchangeManager.getInstance().showCatalog();
```

1. ### Ad mediation ###

    For usage ads related methods at the top of your class file write: (depends on which ad type present in your app)
```java
    import com.playscape.api.ads.AdsDisplayingManager;
```
```java
    import com.playscape.api.ads.BannerAd;
```
```java
    import com.playscape.api.ads.IntersitialAd;
```
```java
    import com.playscape.api.ads.VideoAd;
```

For showing ads requires such parameters as:
  - alignment - How to position the ad. (see com.playscape.api.ads.BannerAlignment)
  - placement - Extra text added with the analytic report of each event related to this ad, can be null.
  - kind - Kind of video/intersititial ad to display. (see com.playscape.api.ads.VideoKind, com.playscape.api.ads.IntersititialAdKind)

Possible values for 'kind':
 - NonIncentivised - Video which if player watches until the end shouldn't grant any prizes.
 - Incentivised - Video which if player watches until the end should grant a prize.

* ### show ads of different types ###

    All these classes were designed according to singleton pattern.

IntersitialAd and VideoAd classes have listeners which will be called during intersititial and video ads lifecycle
```java
    public class IntersitialAd {
        public static void displayInterstitialAd(IntersititialAdKind kind, String placement);
        public void setAdListener(InterstitialAdEventListener eventListener);
    }
```

```java
    public class VideoAd {
       public static void displayVideoAd(VideoKind kind, String placement);
       public void setAdListener(VideoAdEventListener eventListener);
    }
```

```java
    public class BannerAd {
       public static void displayBannerAd(BannerAlignment alignment, String placement);
       
       public static void hideBannerAd();
            
       public static boolean isBannerShown();
    }
```

In place where your code needs to show ad add appropriate call
```java
    IntersitialAd.getInstnace().displayInterstitialAd(alignment, placement);
```
```java
    VideoAd.getInstnace().displayVideoAd(kind, placement);
```
```java
    BannerAd.getInstnace().displayBannerAd(alignment, placement);
    BannerAd.getInstnace().hideBannerAd();
```

* ### enable/disable ads displaying ###

    For use enable/disable ads methods at the top of your source code file add following

```java
    import com.playscape.api.ads.AdsDisplayingManager;
```

Signature of methods disable ads
```java
    public static void enableAds();

    public static void disableAds();

```

Then, where your code handles disabling/enabling operation add following 
```java
    AdsDisplayingManager.enableAds();
```
```java
    AdsDisplayingManager.disableAds();
```
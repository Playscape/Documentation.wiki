### Getting Started
To use the Facebook tracking API you first need to add the following line at the top of your class:
```Java
import com.playscape.api.facebook.*;
```

Than you can check all required events for you goals.

### Facebook Events

```Java
    /**
    *   Reports login into Facebook was successful
    * @param isSilentLogin indicate is login was explicit or implicit
    * @param whichUserLoggedIn indicate which user loggedIn
    */
    public static void trackSocialLogin(final boolean isSilentLogin, String whichUserLoggedIn);
```


```Java
    /**
    *   Reports login into Facebook was failed
    * @param isSilentLogin indicate is login was explicit or implicit
    */
    public static void trackSocialLoginFailed(final boolean isSilentLogin);
```


```Java
    /**
    *   Reports login into Facebook was cancelled
    * @param isSilentLogin indicate is login was explicit or implicit
    */
    public static void trackSocialLoginCanceled(final boolean isSilentLogin)
```

```Java
    /**
    *   Reports logout from Facebook
    */
    public static void trackSocialLogout()
```

```Java
    /**
    *   Reports share with Facebook
    * @param withDialog indicate is share was explicit or implicit
    */
    public static void trackSocialShare(final boolean withDialog);
```

```Java
    /**
    *   Reports share with Facebook was cancelled
    * @param withDialog indicate is share was explicit or implicit
    */
    public static void trackSocialShareCanceled(final boolean withDialog);
```

```Java
    /**
    *   Reports submit score
    * @param score the value of score
    */
    public static void trackSocialSubmitScore(final long score);
```

```Java
    /**
    *   Reports submit score was failed
    * @param score the value of score
    */
    public static void trackSocialSubmitScoreFailed();
```

```Java
    /**
    *   Reports social request sent
    * @param whichRequest created request id
    * @param whichTargetUserId list of target user ids
    * @param uniqueRequestId unique request id which should be the same in this and _trackSocialRequestDetails_ methods
    */
    public static void trackSocialRequestSent(String whichRequest, String whichTargetUserId, final long uniqueRequestId) 
```

```Java
    /**
    *   Reports social request failed
    * @param whichRequest created request id
    * @param failureReason reason of fail
    */
    public static void trackSocialRequestFailed(String whichRequest, String failureReason);
```

```Java
    /**
    *   Reports social request found. Won't be reported if count less or equals to 0
    * @param requestsCount the amount of new requests
    */
    public static void trackSocialRequestsFound(final int requestsCount);
```

```Java
    /**
    *   Reports social request sent
    * @param whichRequest created request id
    * @param whoFromUserId list of target user ids
    * @param uniqueId unique request id
    */
    public static void trackSocialRequestDetails(String whichRequest, String whoFromUserId, final long uniqueId);
```
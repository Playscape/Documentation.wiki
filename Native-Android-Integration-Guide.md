<a name="top" />

**Latest version: 1.x.x**
<br></br>
## Intro
|   |   |                        
|---|---|
| **This document describes the procedure of integrating Playscape Publishing Kit into your native Android game. After this simple process you will be able to enjoy Playscape  distribution and optimization services** |  [<img src="http://exchange.playscape.com/wp-content/uploads/2015/03/phones.png" width="2000px">](Native-Android-documentation)


> **NOTES:**
> - Please note that you need an active account before you can integrate the Publishing Kit
> - If you have any questions, please contact us via [support@playscape.com](mailto:support@playscape.com). 


<br></br>
<a name="step1" />
##Step 1, Setup your environment
The plugin supports Android only. The figure below provides a visual view of the plugin's structure

``` txt
PlayscapePubKitAndroid
  |-- docs                  // (contains all documentation files)
  |-- build
  |   |--' custom_rules.xml // (should be copied in project root)
  |   |--' tools            
  |-- ManifestTemplate  
  |   |--' TemplateAndroidManifest.xml // (should be merged with developer's AndroidManifest.xml file)
  |-- libproject            // contains the android ant library 
  |   |-- src               
  |   |-- libs              
  |   |-- res               
  |   |-- assets            
  |   |-- gen               
  |   |--` build.xml        
  |   |--' AndroidManifest.xml 
  |   |--' project.properties  
```

### Setup for a Android OS
* To setup your environment for Android please follow the [**Android Setup Guide**](Native-Android-Setup)

[Back to top](#top)

<br></br>
<a name="step2" />
##Step 2, Integrate Playscape Exchange
Now that your game builds and runs all is left is placing a button that activates the catalog of Playscape Exchange. We recommend adding the button in the main menu, where it gets enough exposure, but doesn't break the flow of the game.

At the top of your source file add the following
```java
import com.playscape.exchange.ExchangeManager;
import com.playscape.utils.MoDi;
```

Then, in ``` onCreate ``` method add initialization
```java
ExchangeManager.getInstance().init(<Application>,
                <context>,
                MoDi.getInjector(<context>).getInstance(ScheduledExecutorService.class));
```

Then, where the your code handles the click operation add the following call to display the catalog
```java
ExchangeManager.getInstance().showCatalog();
```

[Back to top](#top)
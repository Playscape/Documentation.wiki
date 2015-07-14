<a name="top" />

**Latest version: 1.11**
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
The figure below provides a visual view of the plugin structure

``` txt
PlayscapePubKitAndroid
  |-- docs                  // contains all documentation files
  |-- build
  |   |--' custom_rules.xml // Our custom build step - should be copied in project root
  |   |--' tools            
  |-- ManifestTemplate  
  |   |--' TemplateAndroidManifest.xml // A basic manifest to use - should be merged with developer's AndroidManifest.xml file)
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

<br></br>
<a name="step2" />
##Step 2, Integrate Required Features

Based on the service you are using, the following services should be integrated:

| Feature | PlayScape Exchange | PlayScape Publishing |
|---|---|---|
|[PlayScape Exchange](Android-playscape-exchange)| Must | Must |
|[Analytics](Android-Analytics)| Optional | Must |
|[Ad Management](Android-Ads)| Optional | Must | 

[Back to top](#top)


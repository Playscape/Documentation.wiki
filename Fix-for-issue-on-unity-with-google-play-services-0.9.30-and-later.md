To fix issue you have to perform next steps:

1. Make sure that you use unity 5.3 and google-play-services unity plugin 0.9.31
2. In file located at path `<path_to_your_game>/ProjectSettings/GoogleDependencyGooglePlayGames.xml` add Playscape dependencies:

	```xml
	<dependency>
		<groupId>com.google.android.gms</groupId>
		<artifactId>play-services-analytics</artifactId>
		<version>8.4+</version>
	</dependency>
	<dependency>
		<groupId>com.google.android.gms</groupId>
		<artifactId>play-services-gcm</artifactId>
		<version>8.4+</version>
	</dependency>
	<dependency>
		<groupId>com.google.android.gms</groupId>
		<artifactId>play-services-ads</artifactId>
		<version>8.4+</version>
	</dependency>
	<dependency>
		<groupId>com.google.android.gms</groupId>
		<artifactId>play-services-location</artifactId>
		<version>8.4+</version>
	</dependency>
	```
	
- If you want to add your own dependency from google-play-services. Insert next block in `<path_to_your_game>/ProjectSettings/GoogleDependencyGooglePlayGames.xml`:
	
	```xml
	<dependency>
		<groupId>com.google.android.gms</groupId>
		<artifactId><the_name_of_your_dependecy></artifactId>
		<version>8.4+</version>
	</dependency>
	```

- For instance. If you want to include `login`, `leaderboard` and `achievment` modules. Add next lines into `<path_to_your_game>/ProjectSettings/GoogleDependencyGooglePlayGames.xml`:

	```xml
	<dependency>
		<groupId>com.google.android.gms</groupId>
		<artifactId>play-services-games</artifactId>
		<version>8.4+</version>
	</dependency>
	<dependency>
		<groupId>com.google.android.gms</groupId>
		<artifactId>play-services-auth</artifactId>
		<version>8.4+</version>
	</dependency>
	```

3. Remove next code blocks from `<your_proejct_path>/Assets/Plugins/Android/PlayscapeManifestFragments/PlayscapeAndroidManifest.xml` and `<your_proejct_path>/Assets/Plugins/Android/PlayscapeManifestFragments/PlayscapeWithoutExchangeAndroidManifest.xml`:
	```xml
		<activity
			android:name="com.google.android.gms.ads.AdActivity"
			android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
	```
	
	```xml
		<meta-data
			android:name="com.google.android.gms.version"
			android:value="@integer/google_play_services_version" />
	```
	
4. In Unity open `Window->Playscape->Playscape PubKit Configuration...` and click `Apply Changes` button
5. Build your game
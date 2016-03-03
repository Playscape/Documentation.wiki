# The problem:
The above error is a common error due to a known limitation. You can reference a very large number of methods in a DEX file, but you can only invoke the first 65536. The problem rise mainly due to the fact that the application references many methods, both written by you or bundled inside the libraries’ JAR files.

# Solutions:
- In order to solve this we recommend stripping down google play services JAR that arrives with a lot functionality (most of it, is probably not used). As of writing these page (7/15) the Google play services JAR contains ~24K methods.
- Playscape SDK uses different ad providers. You can [exclude one or more ad providers] (https://github.com/Playscape/Documentation/wiki/How-to-remove-ad-provider-library) to reduce either the APK size or the number of methods.

#How to strip down Google play services JAR:
1. Download the following tool: https://gist.github.com/dextorer/a32cad7819b7f272239b. The tool contain 2 files:
   1. strip.conf - configuration file to mark which libraries to remove or keep.
   1. strip.sh - script that creates a stripped Google play services JAR according to strip.conf.
1. Put Google play services JAR (full jar) in the same directory with the tool you downloaded.
1. Open strip.conf and mark all libraries as false except the following libraries that are required by Playscape publishing kit (mark these as true in strip.conf)
    1. ads
    2. analytics
    3. common
    4. appstate
    5. cast
    6. dynamic
    7. internal
    8. gcm
    9. location
1. In case you are already aware you require other libraries from Google play services JAR mark them as true in strip.conf.
1. Run the script strip.sh. Verify that a new JAR was created in the same folder with the word STRIPPED as a suffix.
1. Replace Google play services JAR in your application folder with the stripped version.
 1. In Unity it is located under [Main App folder]\Assets\Plugins\Android\google-play-services_lib\libs)
 1. In other frameworks, you will need to locate it manually.
1. Build your game.
1. Notice that in some frameworks errors might occur in run-time due to missing methods. When this happens, look at the errors to find the missing dependencies, and include them back by marking the necessary libraries as true in strip.conf. Re-create the stripped Google play services JAR, replace it in your application and build the game again. Repeat the last step until there are your game runs successfully.



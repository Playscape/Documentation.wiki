The problem:
The above error is a common error due to a known limitation. You can reference a very large number of methods in a DEX file, but you can only invoke the first 65536. The problem rise mainly due to the fact that the application references many methods, both written by you or bundled inside the libraries’ JAR files.

The solution:
In order to solve this we recommend stripping down google play services JAR that arrives with a lot functionality (most of it, is probably not used). As of writing these page (7/15) the Google play services JAR contains ~24K methods.



How to strip down Google play services JAR:
1. Download the following tool: https://gist.github.com/dextorer/a32cad7819b7f272239b
1. Put Google play services JAR in the same directory with the tool you downloaded
1. open strip.conf and mark the following libraries required by Playscape publishing kit as true:
1.    1. ads
1.    2. analytics
1.    3. common
1.    4. gcm
1.    5. location
1. In case, you are already aware you require other libraries from Google play services JAR mark them as true in strip.conf.
1. run the script strip.sh
1. replace Google play services JAR in your application folder with the stripped version
1. build your game.
1. in case there are failure, look at the errors and mark the necessary libraries as true in strip.conf. Re-create the stripped Google play services JAR, replace it in your application and build the game again. Repeat this step until there are no errors.






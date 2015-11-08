This article contains the list of issues you should be aware of When using the Publishing Kit. You can expect them to be fixed in an upcoming hot-fix or in the next major version.

#Known Issues - General
* [Too many method references (64K)](Solving-Error---Too-many-method-references---max-is-65536) - In some cases the, and depending on the code of the game, the Android limitation of 64K per DEX file can be exceeded. A workaround is suggested [here](Solving-Error---Too-many-method-references---max-is-65536)

#Known Issues - Version 1.11 
* There are issues when building the SDK on unity for iOS. We are working on releasing a new SDK version that fixes the issues. - It was discovered that it wasn't a real issue but an issue with the build environment.

#Known Issues - Version 1.10
* In Unity, when "Apply Changes" is clicked a warning appears with the following text _"application:name already exists in your manifest... Playscape Publishing Kit will not function properly."_. Please ignore it
* Build & Run does not work properly for Android. Instead, build the APK and install it using ADB
* Unity 5.0 is currently unsupported. Our team is working on creating a compatible version
Pre-Requisites:
Java SDK 1.8+
An installation of an RTI (i.e. PitchRti)
Gradle 5.1+ or an internet connection to download the wrapper dependencies

Steps:
1) Make sure the HLACoders/HLACoders.gradle' "compileOnly files" and "runtime fileTree" values point to your installation of pRTI (or other RTI).

2) Build/compile the project. From the main model-encoders/ folder, run:
/gradlew.bat build

3) Install the libraries to make them accessible to the other projects. From the same model-encoders folder, run:
/gradlew.bat install 



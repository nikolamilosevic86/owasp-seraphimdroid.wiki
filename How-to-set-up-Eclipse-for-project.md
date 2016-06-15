## Requirement

* Android Support Library
* Google Play Services
* Download these libraries using android-sdk-manager. After downloading follow these steps

Go to file->import->Existing android code into workspace

* Select android-sdk-folder ->extras->android->support->v7
* Select appcompat from the list.
* Similarly import google-play-service from android-sdk-folder->extras->google->google_play_service->libproject
* Select google-play-services_lib.
* Import these two projects, then add these to project library as folllows.
* Go to properties of the project.
* Then go to Android
* Click add button
* Add these projects as libraries.
* Build workspace
* Done.
* Start digging.



## API Key

You need to create a debug API key for google maps to work. Follow the steps here to get the key.

You need to generate the SHA1 for your eclipse, to do that enter this command

### For windows

keytool -list -v -keystore "%USERPROFILE%\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android

### for Linux

keytool -list -v -alias androiddebugkey -keystore "~/.android/debug.keystore" -storepass android -keypass android
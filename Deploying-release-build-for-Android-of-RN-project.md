## Creating a self content package with no dependency on the development machine

`react-native bundle --platform android --dev false --entry-file index.android.js \\n  --bundle-output android/app/src/main/assets/index.android.bundle \\n  --assets-dest android/app/src/main/res`


## Create a private key 
I've created it and it's stored in my disk drive. I will share the key but we shall not post it to the internet, neither store it in GIT.

## Build release

`cd android && ./gradlew assembleRelease`

## Alignement

Necessary to have all resources 4 bytes aligned to improve load time and memory consumption: 

`$ANDROID_HOME/build-tools/25.0.1/zipalign  -v -p 4 ./android/app/build/outputs/apk/app-release-unsigned.apk  ./android/app/build/outputs/apk/chemed-release-aligned-unsigned.apk`

To validate use the `-c` argument instead: 

`$ANDROID_HOME/build-tools/25.0.1/zipalign  -v -c -p 4 ./android/app/build/outputs/apk/chemed-release-aligned-unsigned.apk`

## Signing

You should verify if the APK is signed: 

`$ANDROID_HOME/build-tools/25.0.1/apksigner verify ./android/app/build/outputs/apk/chemed-release-aligned-unsigned.apk`

And if not sign it:

`$ANDROID_HOME/build-tools/25.0.1/apksigner sign --ks ~/certificates/chemed/chemed.keystore --out ./android/app/build/outputs/apk/chemed-release.apk ./android/app/build/outputs/apk/chemed-release-aligned-unsigned.apk`

And for that purpose you have to answer to the security questions stored when creating the key. All the answers were stored on my drive...


## Resources
* [Stack overflow question](http://stackoverflow.com/questions/35935060/how-can-i-generate-an-apk-that-can-run-without-server-with-react-native)
* [Generating Signed APK] (https://facebook.github.io/react-native/docs/signed-apk-android.html)
* [React Native documentation] (http://facebook.github.io/react-native/docs/running-on-device.html#3-run-your-app) mention the --configuration that I did not make to work
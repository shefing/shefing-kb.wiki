## Errors, Warnings and Logs

* Error will open what is called a Redbox in full screen using 

        console.error()

* Warning will open Yellow small boxes on the app using

        console.warn() 

* Logs can also be issued, and will be visible using ```react-native log-android``` or from the Chrome console when debugging the app.

        console.log(string str)

Note: we did not succeed to see our logs using log-android, it worked for us only via Chrome....

## Chrome debugging

We can debug a react native app using Chrome debugger (F12 in google chrome).
* From the device (or the emulator), when the app is running click Ctrl^M (or Command D in iOS) to launch the in-app developer menu and select Debug JS remotely. It will open chrome against react native local server on your computer.
* From Chrome, enter the chrome debugger, you will see the app JS code and will be able to debug it!!!

## Additional valuable functionality of in-app developer menu

* Enable live reload to shorten the edit, deploy, run cycle to just edit and run without build deploy
* Enable hot reload this is one step more ambitious: edit and the currently running app, within its context (including authentication and more) will get the new code. Take into account that it's work most of the cases but not all, so do a full reload when it does not work.
Read more about [Hot reloading](https://facebook.github.io/react-native/blog/2016/03/24/introducing-hot-reloading.html) 
* Systrace...

## Resources: [React Native Debugging guide](http://facebook.github.io/react-native/docs/debugging.html)

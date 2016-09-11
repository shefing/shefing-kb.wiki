## Detect input devices
* Call ```getSources``` (See Input Device [getSources reference](https://developer.android.com/reference/android/view/InputDevice.html#getSources)) to identify the game controller device ID so we do not mix it with other input devices such as the screen 

##use the gameControllerSample

When we searched about how to connect to a joystick, we find an app that uses the joystick...
we discovered that it's an [open source app!!] (https://android.googlesource.com/platform/development/+/master/samples/ControllerSample/)

We tried to understood this code and we found a function called processJoystickInput() that was responsible on the wheel and the pedals events (joystick events) the function processed the inputs and found out the power of the wheel the acceleration and the breaks so we printed this data. 

## Resources: [Handling Controller Actions](https://developer.android.com/training/game-controllers/controller-input.html)

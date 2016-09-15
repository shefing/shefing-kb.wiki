## Key concepts
About react main features that are important to know in JavaScript

* [JSX](https://facebook.github.io/react/docs/jsx-in-depth.html) is a way to insert markup (html like) into JavaScript. The interesting idea in JSX is that rather than inserting script in html (like in most web framework PHP, ASP.NET,...) they do make the JS the main thing and the markup a outcome.
* [React components](https://facebook.github.io/react/docs/component-api.html)  that are JS classes inheriting from React Component class to render the JSX/HTML
* [AppRegistry] (https://facebook.github.io/react-native/docs/appregistry.html) is used to define the root class that is the top level component that launch the application. notice: The first arg in the function AppRegistry.registerComponent must be like the name of the package, (the name that you wrote in the command: react-native init <YourName>)

## Additional concepts

 * [Props](https://facebook.github.io/react-native/docs/props.html) are static parameters set at the component instanciation 
 * [State](https://facebook.github.io/react-native/docs/state.html) are dynamic paramters that are changed within the class via setState() function
 * [Style] (https://facebook.github.io/react-native/docs/style.html) that are an alternative to CSS so we stay in pure JS
 * [Height and width and layout] (https://facebook.github.io/react-native/docs/height-and-width.html) based on [CSS3 Flex](http://www.w3schools.com/css/css3_flexbox.asp) or [guide to flexbox] (https://css-tricks.com/snippets/css/a-guide-to-flexbox/) that enable to control the portion of screen used by each sub-component. You can define the flex direction (= primary axis of the layout) and the distribution of the child elements (center, start, end, space around or just between sub-elements)
 * [InputText](http://facebook.github.io/react-native/docs/handling-text-input.html) is a place to input text. Use the function onChangeText or onSubmitEditing to use text input.
 * [ScrollView](http://facebook.github.io/react-native/docs/using-a-scrollview.html) is a generic scrolling container that can host multiple components and views.
 * [ListView](http://facebook.github.io/react-native/docs/using-a-listview.html) Came to be used large lists. the ListView only renders elements that are currently showing on the screen, not all the elements at once. This saves on place of data.
 * [Networking](https://facebook.github.io/react-native/docs/network.html) Based on Web [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) API, or alternately on XMLHttpRequest. Supports websocket and upcoming JS7 await/asynch.

## Weird things to know
React can either render: HTML tags and React component, HTML tag must begin with a lower-case vs.  React compenent that must begin with upper-case letter.

## Native modules 
### Extend FB react Java base class `ReactContextBaseJavaModule`
### Implement the following callbacks
#### `getName` to return the JS class name that is unrelated to the Java class name
#### `getConstants` (optional) will return constant values
#### `@ReactMethod` annotation to mark a method exposed in JS. Note that all methods returns void since React Native bridge is asynchroneous. 
#### Argument mapping is defined [here](https://facebook.github.io/react-native/docs/native-modules-android.html#argument-types)
### Registration is done via subclassing `ReactPackage` and implementing 'createNativeModules'. Other registrations are possible 
### In the `android/app/src/main/java/com/your-app-name/MainApplication.java` you must add your package in addition to React Main Package.
### There is more to learn in the [React documentation: Native modules](https://facebook.github.io/react-native/docs/native-modules-android.html)

## Tools
* [React Web Player](http://dabbott.github.io/react-native-web-player/) enables to write RN code on the browser and to see the result on a dummy device simulator.

## Libraries
* [Lodash](https://lodash.com/) A modern JavaScript utility library delivering modularity, performance, & extras, with arrays,
numbers, objects, strings, etc.

## Auto display

If you run and build your app previous you need to find the apk and use the command adb install <ApkName>, otherwise you need to use the command react-native run-andorid to run and build your app


##  Learning resources
* [React native Documentation](https://facebook.github.io/react-native/docs/getting-started.html)
* [React native Overview] (https://www.youtube.com/watch?v=KWEhFWm0SL8) -good lecture about the basic of react native from Bonnie Eisenman.
* [Thinking in React] (https://facebook.github.io/react/docs/thinking-in-react.html)
* [React native Playground] (https://rnplay.org/) - excellent react native code samples


It is a very useful page to understand the Android architecture and the fundamental differences with a classic linux system. Here are the most important issues
## Least privilege 
Android system implements the principle of least privilege, 
* Each app is running under its own user that is created dynamically so only the app can access the app files and not the other apps. 
* Each app runs within its own JVM for isolation
* But two different apps can share the same user (and therefore the same file access) and run within the same process (JVM?) if they are signed with the same security certificate

## Components
Android apps are composed of components and there are 4 types of components:
* Activities: Interactive components that are related to a user view. One application can be composed of multiple activities and authorised applications can also access other application activities (E.g. Camera app can open a compose email activity). See [Activities developer guide](https://developer.android.com/guide/components/activities.html) for details
*  Services: Non interactive components running in the background, to perform tasks such as playing music in the background or accessing data over the internet w/o blocking the user. See [Services developer guide](https://developer.android.com/guide/components/services.html) for details
* Content providers: that are components to access data such as Contacts content providers that is part of the OS. Content providers expose API's to one or more apps and manage contents via local files, SQLlite, Cloud resources, ... See more in [Content providers developer guide] (https://developer.android.com/guide/topics/providers/content-providers.html).
* Broadcast receiver: Broadcasts are events fired by the OS or by apps to announce other apps that an event occur (screen turned off, battery low, ...) and the receivers are components to handle those broadcasts. They are not related to views but can open notifications to notify the user so they are partially interactive. 

Components are activated through [Intents](https://developer.android.com/reference/android/content/Intent.html) that are asynchronous messages sent from a component to another components (Note that Content Providers don't work with Intent but with [Content resolver](https://developer.android.com/reference/android/content/ContentResolver.html)). The intent define the activity or the service (or the announcement being broadcasted) and a URI to the data to act on. Each component type has its own may to be activated through intents. See more in [Intents and Intent filters](https://developer.android.com/guide/components/intents-filters.html). 

Implicit intents are intents that are routed by the OS to applications that declared through intent filters that they can handle this type of intent. This enable the OS to route email compose to one more more apps that declared (in the manifest file below) in the intent filter node their capacity to handle specific actions.

## Manifest

It's an XML file that declares all components of the application, and additional app specificities:
* User permission required for running the app
* API level to run the app
* The hardware and software features used or required by the app, such as a camera, bluetooth services, or a multitouch screen.
* Libraries used by the app (e.g. Google map APIs

## App resources

Static files such as icon, images, videos, audios used by the application

## Build system
* [Graddle](https://gradle.org/getting-started-android-build/)  has been selected to be the build system for android
* They have a graddlew wrapper that is a shell script download itself with  and all dependencies...
* Very cross platform, powerful scripting language, based on [Groovy](http://www.groovy-lang.org/), with closure, delegates,..
* Declarative orientation but full functional power of groovy underneath
** Task that deals with action, input, output and dependencies
** Dependencies are very smart with ability to ShouldRunBefore/After and MustRunBefore/After, FinalizedBy
* Daemon to avoid launching a JVM every build. Used by Studio and can be used also for command line.

##Debugging via Wi-fi


First connect your device to the computer.
Check your IP address's device:

     adb shell ip -f inet addr show wlan0

Run the tcpip by using:

     adb tcpip 5555

Run this command with the IP address that you got before:

     adb connect device IP address(some likes: 192.168.2.106):5555


## Learning Resources
* [Application Fundamentals](https://developer.android.com/guide/components/fundamentals.html) 
* [Udacity classrooms on graddle] (https://classroom.udacity.com/courses/ud867/lessons/3968239469/concepts/42983789820923) 
* [Android Open Source Project](https://source.android.com/index.html)


# [Application Fundamentals](https://developer.android.com/guide/components/fundamentals.html) 
It is a very useful page to understand the Android architecture and the fundamental differences with a classic linux system. Here are the most important issues
* Android system implements the principle of least privilege, 
** Each app is running under its own user that is created dynamically so only the app can access the app files and not the other apps. 
** Each app runs within its own JVM for isolation
** But two different apps can share the same user (and therefore the same file access) and run within the same process (JVM?) if they are signed with the same security certificate



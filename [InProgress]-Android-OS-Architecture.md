# Android architecture
![](https://developer.android.com/guide/platform/images/android-stack_2x.png)

## Linux kernel
* Already well tested kernel and known to various vendors
* Vendors can develop hardware for Linux kernel easily

## HAL
* HAL provide standard interfaces that expose hardware to Java API Framework
* HAL consist of several libraries, each library implements interfaces for specific type of hardware
----------------> Why HAL is necessary
## Android Runtime
### ART
* ART ensure that several VM will run on low memory devices by executing DEX/ELF files.
* It ensure AOT + JIT compilation
* Better garbage collection
* On Android 9(API 28),  ART also optimize DEX byte-code

###  Core Libraries
* Android run-time also includes core run-time libraries that provide most of the Java 8 functionality

## Native C/C++ libraries
*  Android components such as HAL and Android run-time require native libraries.
* Java API Framework exposes native functionality to Java application by using native libraries(e.g.- OpenGL ES --> OpenGL ES API)
* You can use Android NDK to access some of the native library functionality.

## Java API Framework
* Android OS features is exposed to client APP via Java API Framework
* Different type of managers, content providers and View subsytem is exposed as Java API Framework

## System Apps
* Android comes with default set of application that makes it usable for user by default like - Dialer, SMS, Browser, Settings app.

# Android App
* Each Android app lives in its own security sandbox, protected by the following Android security features:
* The Android operating system is a multi-user Linux system in which each app is a different user.
* By default, the system assigns each app a unique Linux user ID (the ID is used only by the system and is unknown to the app). The system sets permissions for all the files in an app so that only the user ID assigned to that app can access them.
* Each process has its own virtual machine (VM), so an app's code runs in isolation from other apps.
* By default, every app runs in its own Linux process. The Android system starts the process when any of the app's components need to be executed, and then shuts down the process when it's no longer needed or when the system must recover memory for other apps.
* It's possible to arrange for two apps to share the same Linux user ID, in which case they are able to access each other's files. To conserve system resources, apps with the same user ID can also arrange to run in the same Linux process and share the same VM. The apps must also be signed with the same certificate.
* An app can request permission to access device data such as the device's location, camera, and Bluetooth connection. The user has to explicitly grant these permissions.

# App components:
## Activities 
* An activity is the entry point for interacting with the user. It represents a single screen with a user interface.

## Services 
* A service is a general-purpose entry point for keeping an app running in the background for all kinds of reasons. 
* It is a component that runs in the background to perform long-running operations or to perform work for remote processes. 
* A service does not provide a user interface. 

## Broadcast receivers
* A broadcast receiver is a component that enables the system to deliver events to the app outside of a regular user flow
* allowing the app to respond to system-wide broadcast announcements.
* Because broadcast receivers are another well-defined entry into the app, the system can deliver broadcasts even to apps that aren't currently running

## Content providers
* A content provider manages a shared set of app data that you can store in the file system, in a SQLite database, on the web, or on any other persistent storage location that your app can access.
* Through the content provider, other apps can query or modify the data if the content provider allows it.

# Android OS initialization sequence

# ART Run-time vs Dalvik Run-time
 ![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/ART_view.png/658px-ART_view.png)

# Android activity life cycle
* To navigate transitions between activity lifecycle stages, Activity class provide 7 callbacks.
* Following is the activity life cycle 
![](https://developer.android.com/guide/components/images/activity_lifecycle.png)

## onCreate
* onCreate callback is called by system when it first creates the activity.
* User should initialize UI, UI component reference, initialize viewmodel etc.
* onCreate receives the bundle of previous application state if system is restoring the activity state or null if activity is fresh launch.

## onStart
* onStart makes activity visible to user and activity will comes in the foreground state and will be ready for user interaction.
* Initialize all UI specific code

## onResume
* In resume state, activity will be ready to handle user interaction.
* This will be the state until something happens to take away the focus from the application(like incoming call, screen off, user is navigating to other activity etc)
* Use OnResume to initialize component that will be released in onPause(like camera preview).

## onPause
* onPause is the first indication that user is leaving the activity.
* It also means activity is no longer in the foreground for active interaction
* Activity will comes in pause state because of-
** Incoming call, screen power off, another activity launching
** In Android-7 multi window is introduced and only one application will have focus so system pause other application
** A new semi transparent activity(dialog) opens and underlying activity is still partially visible but not in focus.
* Release all resources that is not useful in pause state and unnecessary cause battery drain(like GPS sensor)
* Do not use onPause for saving application state, making network calls or DB opeations

## onStop
* If the activity is no longer visible to user then onStop callback is invoked by system. This can be happen if new activity is completely visible to user.
*  Best time to release all the resource which is not needed for UI update.
* If resource release is happening in onStop instead of onPause then benefit is that in multi window system UI update will happen even if application is without focus.
* Use all CPU intensive operations in onStop
* Activity object is kept in memory but no window manager is associated with it
* From stopped state activity will come back in the running state(onRestart) or in destroy state(onDestroy)
 
## onDestroy
* System call this callback to destroy the activity beacuse-
1.  user is dismissing the activity
2. finish() call
3. Configuration(rotation, multi window) change
* Used to release all resources not release in previous call back methods


## Android Activity launch mode
```
<activity android:launchMode = ["standard" | "singleTop" | "singleTask" | "singleInstance"] ../>
```
### standard
* default launch mode. by default launch a new instance of activity without checking any pre existing  activity instance in task
```
Initial stack : A-->B-->C-->D
Launch D again with standard : A-->B-->C-->D-->D

Initial stack : A-->B-->C-->D-->E
Launch D again with standard : A-->B-->C-->D-->E-->D

Initial stack : A-->B-->C-->E
Launch D again with standard : A-->B-->C-->E-->D
```

### singleTop
* If activity is on top then launch intent will be delivered to it in **onNewIntent()** otherwise it will launch new intent
```
Initial stack : A-->B-->C-->D
Launch D again with singleTop: A-->B-->C-->D-(onNewIntent)

Initial stack : A-->B-->C-->D-->E
Launch D again with singleTop: A-->B-->C-->D-->E-->D

Initial stack : A-->B-->C-->E
Launch D again with singleTop: A-->B-->C-->E-->D
```

### singleTask
* System will instantiate a new task and launch single task activity as a root activityit but if activity is present in any task then launch intent will be delivered to it as "onNewIntent()"
```
No taskAffinity set-

Initial stack : task-1: A-->B-->C-->D
Launch D again with singleTask:  task-1: A-->B-->C-->D-(onNewIntent)

Initial stack : task-1: A-->B-->C-->D-->E
Launch D again with singleTask:  task-1: A-->B-->C-->D-(onNewIntent), E will be destroyed

taskAffinity set = ""

Initial stack : task-1: A-->B-->C-->D
Launch D again with singleTask:  task-1: A-->B-->C-->D-(onNewIntent)

Initial stack : task-1: A-->B-->C
Launch D again with singleTask:  task-1: A-->B-->C
                                 task 2: D
```
### singleInstance
* Same as singleTask but system will not host any other activity in the task.


# Binder
* The Binder transaction buffer has a limited fixed size, currently 1MB per process level

# Intent
* To launch a activity, intent is being used by the user with appropriate startActivity() API.
* Intent will express the desire of user to launch different activity.

## Explicit Intents 
* Mention the  component (via setComponent(ComponentName) or setClass(Context, Class)), which provides the exact class to be run.
* Often used to launch various internal activities

```
 Intent intent = new Intent(this, DisplayMessageActivity.class); 
 intent.putExtra(EXTRA_MESSAGE, "test message");
 startActivity(intent);
```

## Implicit Intents 
* Have not specified a component; instead, they must include enough information for the system to determine which of the available components is best to run for that intent. 

```
//Dial a number
Uri number = Uri.parse("tel:5551234");
Intent callIntent = new Intent(Intent.ACTION_DIAL, number);

// Map point based on address
Uri location = Uri.parse("geo:37.422219,-122.08364?z=14"); 
Intent mapIntent = new Intent(Intent.ACTION_VIEW, location);

//View the web page
Uri webpage = Uri.parse("http://www.android.com");
Intent webIntent = new Intent(Intent.ACTION_VIEW, webpage);
```

## Fetch data from another activity
* use startActivityforResult() API 
``` 
public void startActivityForResult (Intent intent, 
                int requestCode)
```
* use  onActivityResult() API and check resultCode - RESULT_OK or RESULT_CANCELLED
```
protected void onActivityResult (int requestCode, 
                int resultCode, 
                Intent data)
```

# Android services
## Start services
## Bounded services
### Binder based services
### Messenger based services
### AIDL based services (with oneway keyword)
## Android Service life cycle

# MVVM architecture with Room and repository 

# Crash analytics

# Dagger

# Rx Java

# Unt Testing

# JNI

# Native module compilation by NDK

# Android native code sample

# Android source code compilation
# Adding native daemon in Android OS
# Adding native service in Android OS
# Adding system app in Android OS

# Android system permission
* The purpose of a permission is to protect the privacy of an Android user. 
* Android apps must request permission to access sensitive user data (such as contacts and SMS), as well as certain system features (such as camera and internet). 
* Depending on the feature, the system might grant the permission automatically or might prompt the user to approve the request.

## Permission Protection level
### Normal permissions
* Permissions that don't pose much risk to the user's privacy or the device's operation
* If your app lists normal permissions in its manifest the system automatically grants those permissions to your app
* e.g. permission to set the time zone is a normal permission. 

### Signature permissions
* The system grants these app permissions at install time, but only when the app that attempts to use a permission is signed by the same certificate as the app that defines the permission.
* Some signature permissions aren't for use by third-party apps.

### Dangerous permissions
*  Permissions that could potentially affect the user's privacy or the device's normal operation
* If your app lists dangerous permissions in its manifest such as the SEND_SMS permission, the user must explicitly agree to grant those permissions.
* Dangerous permissions require user agreement.

### Special permissions
*  SYSTEM_ALERT_WINDOW and WRITE_SETTINGS are particularly sensitive, so most apps should not use them.  
*  If an app needs one of these permissions, it must declare the permission in the manifest, and send an intent requesting the user's authorization.

### Hardware use feature permissions
* Access to some hardware features (such as Bluetooth or the camera) require an app permission. However, not all Android devices actually have these hardware features. So if your app requests the CAMERA permission, it's important that you also include the <uses-feature> tag in your manifest to declare whether or not this feature is actually required
```
<uses-feature android:name="android.hardware.camera" android:required="false" />
```
* If you declare android:required="false" for the feature, then Google Play allows your app to be installed on devices that don't have the feature. You then must check if the current device has the feature at runtime by calling **PackageManager.hasSystemFeature()**, and gracefully disable that feature if it's not available.
* If you don't provide the <uses-feature> tag, then when Google Play sees that your app requests the corresponding permission, it assumes your app requires this feature. So it filters your app from devices without the feature, as if you declared android:required="true" in the <uses-feature> tag.

## Custom permission
* The system does not allow multiple packages to declare a permission with the same name, unless all the packages are signed with the same certificate. 
* e.g.
```
<permission
      android:name="com.example.myapp.permission.DEADLY_ACTIVITY"
      android:label="@string/permlab_deadlyActivity"
      android:description="@string/permdesc_deadlyActivity"
      android:permissionGroup="android.permission-group.COST_MONEY"
      android:protectionLevel="dangerous" />

```

## Helper command
* Use the "adb -g" option to grant all permissions automatically when installing an app on an emulator or test device
```
$ adb shell install -g MyApp.apk
```
* You can view all the permissions currently defined in the system using the Settings app
*  Check all apps permission by adb shell
```
$ adb shell pm list permissions -s
```
## How to obtain permission via code
* To check if you have a permission
```
if (ContextCompat.checkSelfPermission(thisActivity, Manifest.permission.WRITE_CALENDAR)
        != PackageManager.PERMISSION_GRANTED) {
    // Permission is not granted
}
```
* Show explanation to user why do you want permission
```
    // Should we show an explanation?
    if (ActivityCompat.shouldShowRequestPermissionRationale(thisActivity,
            Manifest.permission.READ_CONTACTS)) {
        // Show an explanation to the user *asynchronously* -- don't block
        // this thread waiting for the user's response! After the user
        // sees the explanation, try again to request the permission.
    } 
```
*  Request permission
```
       // No explanation needed, we can request the permission.
        ActivityCompat.requestPermissions(thisActivity,
                arrayOf(Manifest.permission.READ_CONTACTS),
                MY_PERMISSIONS_REQUEST_READ_CONTACTS)

        // MY_PERMISSIONS_REQUEST_READ_CONTACTS is an
        // app-defined int constant. The callback method gets the
        // result of the request.
```
* Full code to request permission
```
// Here, thisActivity is the current activity
if (ContextCompat.checkSelfPermission(thisActivity,
        Manifest.permission.READ_CONTACTS)
        != PackageManager.PERMISSION_GRANTED) {

    // Permission is not granted
    // Should we show an explanation?
    if (ActivityCompat.shouldShowRequestPermissionRationale(thisActivity,
            Manifest.permission.READ_CONTACTS)) {
        // Show an explanation to the user *asynchronously* -- don't block
        // this thread waiting for the user's response! After the user
        // sees the explanation, try again to request the permission.
    } else {
        // No explanation needed, we can request the permission.
        ActivityCompat.requestPermissions(thisActivity,
                arrayOf(Manifest.permission.READ_CONTACTS),
                MY_PERMISSIONS_REQUEST_READ_CONTACTS)

        // MY_PERMISSIONS_REQUEST_READ_CONTACTS is an
        // app-defined int constant. The callback method gets the
        // result of the request.
    }
} else {
    // Permission has already been granted
}
```
* Handle the permissions request response
```
@Override
public void onRequestPermissionsResult(int requestCode,
        String[] permissions, int[] grantResults) {
    switch (requestCode) {
        case MY_PERMISSIONS_REQUEST_READ_CONTACTS: {
            // If request is cancelled, the result arrays are empty.
            if (grantResults.length > 0
                && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                // permission was granted, yay! Do the
                // contacts-related task you need to do.
            } else {
                // permission denied, boo! Disable the
                // functionality that depends on this permission.
            }
            return;
        }

        // other 'case' lines to check for other
        // permissions this app might request.
    }
}
```
* The user only needs to grant permission once for each permission group. If your app requests any other permissions in that group (that are listed in your app manifest), the system automatically grants them.

# Android CTS

# Java Threading
## wait-notify
## mutex
## Semaphore

# pthread

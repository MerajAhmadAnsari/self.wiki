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

# MVVM architecture with Room and repository 

# Crash analytics

# Dagger

# Rx Java

# Unt Testing

# JNI

# Native module compilation by NDK

# Android native code sample

#Android activity life cycle

# Android Service life cycle

# Android services
## Start services
## Bounded services
### Binder based services
### Messenger based services
### AIDL based services (with oneway keyword)

# Android source code compilation
# Adding native daemon in Android OS
# Adding native service in Android OS
# Adding system app in Android OS

# Android system permission
## Permission category
## How to obtain permission via code

# Android CTS

# Java Threading
## wait-notify
## mutex
## Semaphore

# pthread

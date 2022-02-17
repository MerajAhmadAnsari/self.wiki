# Android OS initialization sequence
![https://javigon.com/2012/08/24/from-poweron-to-android-the-boot-sequence/](https://javigongon.files.wordpress.com/2012/08/bootsequence.png)
* Credit of Image goes to Original author/article - https://javigon.com/2012/08/24/from-poweron-to-android-the-boot-sequence

# Android Primary and Secondary bootloader
```
                          Primary Bootloader(PBL)
                                    |
              ----------------------|----------------------------
              |                                                   |
            Normal Boot                                         EDL mode
              |                                                   | 
              |--------Secondary Bootloader(SBL)                  |-------Programmer(Firhose)
              |  |                                                         (commands via USB)
              |  |-----Android Bootloader(ABOOT)
              |      |
              |      |-----boot.img
              |         |
              |         |-----Linux Kernal
              |         |
              |         |----initramfs
              |            |
              |            |---System.img
              |      
              |--------TrustZone      
```
## Primary Bootloader
* PBL reside within ROM to avoid corruption

### Qualcomm EDL mode
* Special mode in Qualcomm Android device that allows OEM to force flash firmware files.
* Used Sahara/Firehose protocol to accept OEM signed images
* When in EDL mode, device will be detected as "Qualcomm HS-USB QDLoader 9008" over USB connection
* Use fastboot, adb or hardware testing point method to go in EDL mode

## Secondary Bootloader
* Fastboot, download and recovery modes reside in SBL and can be corrupted

# Android System Application Development
## System app vs normal app
* A System application is merely an application which is placed under /system/app folder in an Android device. 
* A non-System application is an ordinary application, which will be installed under /data/app folder, and which is read-write.
* Certain permissions are protected under the “signatureOrSystem” protection level. System applications do not require signing by a platform signature to access these permissions. However, it is necessary for Ordinary applications to be signed before they can utilise these permissions.

## Create sample application by using Android Studio
* Create Application project in Android studio
* Make sure it is working fine

## Update AndroidManifest.xml to set system application UID
* Add **coreApp="true"** and **android:shareUserId="android.uid.system"** in manifest

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.dl.mtputils"
    coreApp="true"
    android:sharedUserId="android.uid.system">
```

## Add "Android.mk" file with below contents
```
LOCAL_PATH := $(call my-dir)
include $(CLEAR_VARS)
LOCAL_MODULE_TAGS := eng
LOCAL_CERTIFICATE := platform
LOCAL_PRIVILEGED_MODULE := true
LOCAL_SRC_FILES := $(call all-java-files-under, src)
LOCAL_PACKAGE_NAME := <Application Name>

LOCAL_PROGUARD_ENABLED := disabled

include $(BUILD_PACKAGE)
```
# Android images

```
Boot.img - Generic imgae + randisk.img.
Ramdisk.img - empty folder that gets mounted on boot. Mounted at /root
System image(GSI) - Generic libs, apps fonts etc. Mounted at /system
System_ext.img - AOSP system module that are not GSI. Mounted at /system_ext
product.img - product group modules. .product
odm.img - Board specfic modules and config. /odm
vendor.img - SOC specfic modules. /vendor
vendor_boot.img- Vendor specfic kernel drivers. /google/redfin-kernal/*.ko
cache.img - empty until first boot. /cache
userdata.img - mostly empty until first boot. /data
metadata.img - keymaster blob that protects the encryption. /metadata
super.img - system.img+system_ext.img+product.img_vendor.img
```

## How a product build happened
* lunch picks the value of "COMMON_LAUNCH_CODES" mentioned in aosp/devices/<vendor><device>/AndroidProducts.mk file
* aosp/devices/<vendor><device>/AndroidProducts.mk  have information about *.mk file which can be used to create build

# Adb app installation
* Automatically assign all runtime permission at the time of installation
```
adb shell install -g PATH_TO_APK_FILE
```

# SEPolicy
## DAC vs MAC
* in DAC, a file is created by user and owner of the file can set the permission
* In MAC, user do not have ontrol but a central authority, OS enforces the control and user can not change it.
* In MAC, every object(file, socket, disk etc) has attached label that can not be changed. When the user tries to touch any file than this is actually process which ius acting on behalf of user. When a user tries to open a file then OS will check DAC and MAC polices also. If a user who is in marketting group can have "marketting" label and when he launches a text editior then "marketting" label will be inherited by text editor an dtext editor can not read every file because of deny policy
## Enforcement levels
* Permissive - SELinux security policy is not enforced, only logged.
* Enforcing - Security policy is enforced and logged. Failures appear as EPERM errors. 
* A policy rule comes in the form: allow source target:class permissions
```
 allow type(process) type(target) : class { }
e.g. - allow untrusted_app app_data_file:file { read write };
it means, "allow" all "apps" to "read and write" files labelled as "app_data_file"
```
* Android uses an attribute named "appdomain" for all the types that covers apps
```
# Associate the attribute appdomain with the type untrusted_app.
typeattribute untrusted_app, appdomain;

# Associate the attribute appdomain with the type isolated_app.
typeattribute isolated_app, appdomain;

allow appdomain app_data_file:file { read write };
```

# Adding native service in Android OS

# Adding native daemon in Android OS

# JNI

# Native module compilation by NDK

# Android native code sample



# Android OS initialization sequence
![https://javigon.com/2012/08/24/from-poweron-to-android-the-boot-sequence/](https://javigongon.files.wordpress.com/2012/08/bootsequence.png)

* Credit of Image goes to Original author/article - https://javigon.com/2012/08/24/from-poweron-to-android-the-boot-sequence/

# Android System Application Development
## Create sample application by using Android Studio

## Update AndroidManifest.xml to set system application UID
```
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
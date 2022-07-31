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

# Fragments
## Benefits of fragments
## problems with fragments
## Headless Fragments

# AsyncTask
## Problem with AsyncTask


# Binder
* Binder is an Android-specific interprocess communication mechanism, and remote method invocation system.
* That is, one Android process can call a routine in another Android process, using binder to indentify the method to invoke and pass the arguments between processes.
* Note that Android does NOT use SysV IPC for interprocess communication
* The binder implementation is in the kernel source at: drivers/android/binder.c, with include file: include/uapi/linux/android/binder.h
* The Binder transaction buffer has a limited fixed size, currently 1MB per process level

# WakeLock
![](https://i-cdn.phonearena.com/images/articles/131311-image/wakelock.jpg)

* WakeLock is PowerManager feature by using which a component(specially backgrond service) can keep CPU awake
* Use it carefully otherwise it will impact battery life
* Need t use permission 
```
<uses-permission android:name="android.permission.WAKE_LOCK" />
```
* Use PowerManager service to acquire wake lock
```
PowerManager powerManager = (PowerManager) getSystemService(POWER_SERVICE);
WakeLock wakeLock = powerManager.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK,
        "MyApp::MyWakelockTag");
wakeLock.acquire();
```
* when done then relase the wake lock
```
wakelock.release()
```
* We can also use **WakefullBroadcastReceiver** to manage partial wakelock. Use it with IntentService and **startWakefulService** to launch the service and release the wakelock by calling CustomWakefullBroadcastReceiver.completeWakeLock(<Original Service Intent>)
```
//Register receiver
<receiver android:name=".MyWakefulReceiver"></receiver>

// create receiver
public class MyWakefulReceiver extends WakefulBroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {

        // Start the service, keeping the device awake while the service is
        // launching. This is the Intent to deliver to the service.
        Intent service = new Intent(context, MyIntentService.class);
        startWakefulService(context, service);
    }
}

// process background operation
public class MyIntentService extends IntentService {
    public static final int NOTIFICATION_ID = 1;
    private NotificationManager notificationManager;
    NotificationCompat.Builder builder;
    public MyIntentService() {
        super("MyIntentService");
    }
    @Override
    protected void onHandleIntent(Intent intent) {
        Bundle extras = intent.getExtras();
        // Do the work that requires your app to keep the CPU running.
        // ...
        // Release the wake lock provided by the WakefulBroadcastReceiver.
        MyWakefulReceiver.completeWakefulIntent(intent);
    }
}


```

# Doze
* If device is unplugged + stationaly + screen off then device will enter in Doze mode.
* In Doze mode system will attempt to save resources by restricting CPU+NW access of applications. System also ignore wake locks

![](https://developer.android.com/images/training/doze.png)

* During small maintenance window app can do their pending sync, alarms, nw access etc
* In certain cases apps can be in whitelist(By using GUI Settings > Battery > Battery Optimization) and ignore Doze mode and access nw by using Partial wake lock also

# Intent
* Intent is description of an operation to be performed.
* It can be used with "startActivity" to launch an "Activity", "broadcastIntent" to send it to any "BroadcastReceiver" componnets and "startService" or "bindService" to communicate with a background "Service"
* If you give Intent to foreign application then foreign application execute this intent with its own permission

## Intent Resolution
* For any intent, system will check all the <intent-filter> decsription in the installed applicatopn packages.
* There are 3 piece of infomration used by PackageMnager - "action", "type" and "categories" for intent resolution.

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

* Any activity can return result
```
// Create intent to deliver some kind of result data
Intent result = new Intent("com.example.RESULT_ACTION", Uri.parse("content://result_uri"));
setResult(Activity.RESULT_OK, result);
finish();
```

## Intent Filters
* specify ACTION, CATEGORY and DATA

# App shortcut
* static, dynamic and pinned type of shortcut can be created by app
* To add shortcut, add <meta-data> tag in Android.Manifest file
```
<meta-data android:name="android.app.shortcuts"
                 android:resource="@xml/shortcuts" /> 
```
* Add res/xml/shortcuts.xml resource
```
<shortcuts xmlns:android="http://schemas.android.com/apk/res/android">
  <shortcut
    android:shortcutId="compose"
    android:enabled="true"
    android:icon="@drawable/compose_icon"
    android:shortcutShortLabel="@string/compose_shortcut_short_label1"
    android:shortcutLongLabel="@string/compose_shortcut_long_label1"
    android:shortcutDisabledMessage="@string/compose_disabled_message1">
    <intent
      android:action="android.intent.action.VIEW"
      android:targetPackage="com.example.myapplication"            
      android:targetClass="com.example.myapplication.ComposeActivity" />
    <categories android:name="android.shortcut.conversation" />
  </shortcut>
  <!-- Specify more shortcuts here. -->
</shortcuts>

```

# PendingIntent
* Intent which allows other applications to execute your application code on your bahlf in some time future
* PendingIntent gives other application same permission/rights/identity like your own application
* PendingIntent is reference to token maintained by system describing original data used to retreive it and owning process even thogh it is killed, can still be usable from other process that have it.
* Use FLAG_CANCEL_CURRENT or FLAG_UPDATE_CURRENT to either cancle or uppdate whatever current PendingIntent is associated with intent that your are supplying
* Main difference between Intent and PendingIntent is that any application which is receiving PendingIntent is working as Middle man and working on behalf of requester application in future, while in Intent receiver application will perform the task immediately.. e.g. Location update whenever location chnages are happenning.
```
--------->Receive information in future and execute certain piece of code in my app and it does not matter whether my app is running in future or not
PendingIntent mIntent = PendingIntent.getService(...);

mLocationClient.requestLocationUpdates(locationRequest, mIntent);

public void onHandleIntent(Intent intent) {   
    String action = intent.getAction();   
    if (ACTION_LOCATION.equals(action)) {       
        Location location = intent.getParcelableExtra(...)   
    }
}
```


# Android services
* A service is component that will run in the background without UI and used for background processing
```
<manifest ... >
  <application ... >
      <service android:name=".ExampleService" android:exported=false/>
  </application>
</manifest>
```
* Application can start services in the background
* Application can also bind with the background service and submit task for background processing
* Service can be spawned to run jobs in background only without sending response back to application or they can send back the response to associated application
* Service runs in the main thread of host application(and cause ANR) and service does not create its own thread nor it will run in a different process unless user specifies it.

## Service Types
### Foreground services
* Perform operation which is noticeable to user(audio service)
* Should display notification
* Sometimes it is better to use WorkManager API instead of foreground services
* A service can run in the background indefinitely even if the host app is destroyed
* use startForground() and stopForeground() API

### Background services
* Normally perform a task that is not noticeable to user(space fragmentation service)
* For idle(not foreground) apps,background services can not be run and system will stop it.
* WorkManager API is recommended way to perform background task

### Bound Services
* If application is associated with service by calling "bindService()" API then it is bounded service
* Used for client-server like architecture and allow sending request and receiving results and also allow IPC
* Bound service will run as long as client is bound to it.

## Create a Started services
* call startService() API to start service
```
Intent intent = new Intent(this, HelloService.class);
startService(intent);
```
* onStartCommand() callback will be get called in service
* Use **Service** and **IntentService** to create started service
* If you are extending "Service" class then ensue a new thread is created inside it for work
* **IntentService** internally create a worker thread in "onStartCommand()" to handle all of start request. Implement **onHandleIntent()** which receive the each start request, manage a queue of incoming intents and stop the service after work.
* WorkManager or JobIntentService is new recommendation
* IntentService provide default implementation of "onBind()" tha returns null.
* In IntentService  no need to override "onStartCommand()"
* In IntentService ctor with super c'tor calling is mandatory
* An operation running on an IntentService can't be interrupted. 
* To stop a service use **stopSelf()** or another component can call **stopService**

## Create a Bounded services
* Steps -
1. Use bindService() to bind to service and unbindService() to unbind.
2. Override onBind() callback  to return a IBinder that define service's interface useful for host app.
3. Return instance of Binder in onBind() callback
4. Client app can use **onServiceConnected()** to receive the binder

### Binder based services
* Create an instance of **Binder**  that contain public API for host app which will return **Service** instance.
* Service will expose public helper API for host app
* Host app will implement **ServiceConnection** for connection callback.
* Best if host app do not want to expose its service functionality to other apps.

### Messenger based services
* If you want to expose service interface for external application then its better to create a interface of service by using Messanger.
* Less complexity then AIDL for IPC as Messenger queues all calls to service( AIDL based service can receive simultaneously request and service need to make mult threaded environment for incoming request)
* Steps-
1. Service implements Handler that receives a callback for each call.
2. Service creates Messenger object by using Handler. Messenger is nothing but reference of Handler
3. Messenger creates an IBinder which service will return from onBind to client apps
4. Clients use IBinder to instantiate Messenger(nothing but Handler reference) and use it for sending  Message object  to service.
5. Service receives the Message object in handleMessage()
6. If you want the service to respond, you need to also create a Messenger in the client. When the client receives the onServiceConnected() callback, it sends a Message to the service that includes the client's Messenger in the replyTo parameter of the send() method.

```
public class MessengerService extends Service {
    /**
     * Command to the service to display a message
     */
    static final int MSG_SAY_HELLO = 1;

    /**
     * Handler of incoming messages from clients.
     */
    static class IncomingHandler extends Handler {
        private Context applicationContext;

        IncomingHandler(Context context) {
            applicationContext = context.getApplicationContext();
        }

        @Override
        public void handleMessage(Message msg) {
            switch (msg.what) {
                case MSG_SAY_HELLO:
                    Toast.makeText(applicationContext, "hello!", Toast.LENGTH_SHORT).show();
                    break;
                default:
                    super.handleMessage(msg);
            }
        }
    }

    /**
     * Target we publish for clients to send messages to IncomingHandler.
     */
    Messenger mMessenger;

    /**
     * When binding to the service, we return an interface to our messenger
     * for sending messages to the service.
     */
    @Override
    public IBinder onBind(Intent intent) {
        Toast.makeText(getApplicationContext(), "binding", Toast.LENGTH_SHORT).show();
        mMessenger = new Messenger(new IncomingHandler(this));
        return mMessenger.getBinder();
    }
}
```

```
Messenger mService;

// Create a service connection-
private ServiceConnection mConnection = new ServiceConnection() {
        public void onServiceConnected(ComponentName className, IBinder service) {           
            mService = new Messenger(service);
            bound = true;
        }

        public void onServiceDisconnected(ComponentName className) {
            mService = null;
            bound = false;
        }
    };

//Client App should use following code to bind service-
bindService(new Intent(this, MessengerService.class), mConnection,
            Context.BIND_AUTO_CREATE);

//Client App should use following code to send Message to service-
  public void sayHello(View v) {
        if (!bound) return;
        // Create and send a message to the service, using a supported 'what' value
        Message msg = Message.obtain(null, MessengerService.MSG_SAY_HELLO, 0, 0);
        try {
            mService.send(msg);
        } catch (RemoteException e) {
            e.printStackTrace();
        }
    }

```

### AIDL based services (with in/out/oneway keyword)
* AIDL based services can expose interfaces for different clients and you need to explicitly handle multi threading in your service.
* Marshaling and un-marshaling is necessary to send-receive data objects if service and clients re running in different process.
* Steps-
1. Create the .aidl file. Generate Stub and proxy. by default .aidl support primitive data type, array, map, list, string, CharSequence. For custom class, convert it into Parcellable.
```
//Create ISimp.aidl -

package app.mabel.com.mylib; 
interface ISimp {
    int add(int a,int b);
    int sub(int a,int b);
}
```
 
2. Implement the Stub(server) interface
```
package app.mabel.com.testservice;
 
import android.os.RemoteException;
import app.mabel.com.mylib.ISimp;
  
public class SimpServiceImp extends ISimp.Stub {
    @Override
    public int add(int a, int b) throws RemoteException {
        return a+b;
    }
 
    @Override
    public int sub(int a, int b) throws RemoteException {
        return a-b;
    }
}
```

3. Implement a Service  and override onBind() and return Stub class implementation
```
package app.mabel.com.testservice;
 
import android.app.Service;
import android.content.Intent;
import android.os.IBinder;
import android.support.annotation.Nullable;
 
public class MySimpService extends Service {
    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        return new SimpServiceImp();
    }
}
```

4. Bind service from client
```
protected void onStart() {
        super.onStart();
        bindService(new Intent("app.mabel.com.testservice.MySimpService").setPackage("app.mabel.com.testservice")
                ,this,BIND_AUTO_CREATE);
       
    }
```
5. Get proxy connection in client and call service API-
```	
private ISimp service;
    @Override
    public void onServiceConnected(ComponentName componentName, IBinder iBinder) {
        service = ISimp.Stub.asInterface(iBinder);
 
    }
```
* Custom parcellable type creation -
1. By default all primitive params are "in"
```
interface ISimp {
    int add(int a,int b);
    int sub(int a,int b);
    int addrr(in int[] arr);
    int fillArray(out int[] arr)
    int convertToGray(inout int[] rgb)
}
```

* To create custom type, implement "Parcelable" interface-

```
package app.mabel.com.mylib;
 
import android.os.Parcel;
import android.os.Parcelable;
  
public class CustomType implements Parcelable {
    int num1;
    String s1;
 
    public int getNum1() {  return num1; }
 
    public void setNum1(int num1) {this.num1 = num1;}
 
    public String getS1() { return s1;}
 
    public void setS1(String s1) { this.s1 = s1; }
 
    @Override
    public int describeContents() { return 0; }
 
    @Override
    public void writeToParcel(Parcel parcel, int i) {
        parcel.writeInt(num1);
        parcel.writeString(s1);
    }
 
    public static final Parcelable.Creator<CustomType> CREATOR = new Parcelable.Creator<CustomType>(){
 
        @Override
        public CustomType createFromParcel(Parcel parcel) {
            CustomType res=new CustomType();
            res.num1 = parcel.readInt();
            res.s1 = parcel.readString();
            return res;
        }
 
        @Override
        public CustomType[] newArray(int size) {
            return new CustomType[size];
        }
    };
}
```

2. Create an aidl file name "customType.aidl"

```
package app.mabel.com.mylib;
parcelable CustomType;
```

* Asynchronous services - 
1. Define aidl interface with "oneway" keyword
2. Add async listener in the method signature of aidl service interface
```
package app.mabel.com.mylib;
import app.mabel.com.mylib.IAsyncListener;

oneway interface IAsync {
    void calcSum(in int []arr, in IAsyncListener lis);
}
```
3. Add async listener interface in aidl file
```
package app.mabel.com.mylib;
  
oneway interface IAsyncListener {
    void OnResponse(int res);
}
```
4. Implement async interface's stub and use async listener for sending back the response
```
public class IAsyncImp extends IAsync.Stub {
 
    @Override
    public void calcSum(int[] arr, IAsyncListener lis) throws RemoteException {
        int res=0;
        for(int i=0;i<arr.length;i++)
            res+=arr[i];
        lis.OnResponse(res);
    }
}
```
5. Add the async listener stub implementation in client app. It will receive the response
```
try {
         asyncService.calcSum(new int[]{2, 3, 4, 5}, new IAsyncListener.Stub() {
         @Override
         public void OnResponse(int res) throws RemoteException {
                   Log.d("tag","resp:"+res);
              }
         });
         } catch (RemoteException e) {
              e.printStackTrace();
         }
      }
```

## Android Service life cycle
![](https://developer.android.com/images/service_lifecycle.png)

## Why service and not Thread
* If scope of operation is applicable until unless user is interacting with application - use thread else service. 
* Other options are RxJava, Coroutines, AsyncTask(It comes with its own problem)

# Memory leaks
* Use ApplicationContext instead of ActivityContext
* Avoid long lived references to activities i.e AsyncTask.
* Always cancel AsyncTask during activity destruction. Always pass reference to AsyncTask as WeakReference.
* Avoid non static inner classes in activities. Use static inner classes with weak references so they can be GC-ed when they are not used and if 
* register-unregister local broadcast receiver in activity.
* Instance of anonymous class do not hold reference to their outer class whewn they are "sttaic" 
* Use leak detection libraries like "LeakCanaray" to detect leaks.

# API access By Retrofit
* Add gradle dependency
```
implementation 'com.squareup.retrofit2:retrofit:(insert latest version)'

compile 'com.squareup.retrofit2:converter-gson:(insert latest version)'

compile 'com.squareup.retrofit2:converter-jaxb(insert latest version)''
```

* Expose HTTP API as interface
```
public interface GitHubService {
  @GET("users/{user}/repos")
  Call<List<Repo>> listRepos(@Path("user") String user);
}
```

* Create builder
```
Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("https://api.github.com/").addConverterFactory(GsonConverterFactory.create   ())
    .build();

GitHubService service = retrofit.create(GitHubService.class);
```

* Call API
```
Call<List<Repo>> repos = service.listRepos("octocat");
call.enqueue(new Callback<List<Repo>>() {
            @Override
            public void onResponse(Call<List<Repo>> call, Response<List<Repo>> response) {
                // process response.body();
            }

            @Override
            public void onFailure(Call<List<RetroPhoto>> call, Throwable t) {
               // Hnadle error
             }
```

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
* create *.aidl file in frameworks/base/core/java/android/os
![image](https://user-images.githubusercontent.com/60687723/182045826-d2c5cf90-1a50-4480-8116-ba54cce31c0c.png)
```
package android.os;

/**@{hide}*/
interface ITestService {
    int addTwoNumbers(int firstNumber, int secondNumber);
}
```

* register *.aidl in build system. add *.aidl entry in frameworks/base/Android.bp
```
filegroup {
    name: "libtestservice_aidl",
    srcs: [
        "core/java/android/os/ITestService.aidl",
    ],
    path: "core/java",
}
```
![image](https://user-images.githubusercontent.com/60687723/182046206-1bed2743-03e7-4b46-b075-f1daec416d27.png)

* create service
* register service in system server
* create manager 
* expose manager via service manager
* register service manager in ContextImpl
* Register name of service in Context

# Adding native daemon in Android OS

# JNI

# Native module compilation by NDK

# Android native code sample




# Important links
* https://www.programmersought.com/tag/Android/
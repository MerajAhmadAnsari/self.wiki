# Kotlin basics
* ? marks a type as nullable
* .. creates a range
* ?: takes the right-hand value if the left-hand value is null (the elvis operator)
* ?. performs a safe call (calls a method or accesses a property if the receiver is non-null)
* !! asserts that an expression is non-null. Throws NPE if receiver is null
```
!! asserts that an expression is non-null
```


# Fragments

## Configuration dependency
* Add following in projects build.gradle file
```
    dependencies {
        def fragment_version = "1.2.5"
        implementation "androidx.fragment:fragment-ktx:$fragment_version"
    }
```
## Sample Fragment
```
   class ExampleFragment : Fragment(R.layout.example_fragment)
```

## Adding fragment in Activity
* Via XML
```
    <androidx.fragment.app.FragmentContainerView
        xmlns:android="http://schemas.android.com/apk/res/android"
        android:id="@+id/fragment_container_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:name="com.example.ExampleFragment" />
```

* Programmatically
```
    Add container in activity xml-
    -------------------------------
   
   <androidx.fragment.app.FragmentContainerView
        xmlns:android="http://schemas.android.com/apk/res/android"
        android:id="@+id/fragment_container_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

   Add fragment in Activity-
   -------------------------

   class ExampleActivity : AppCompatActivity(R.layout.example_activity) {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (savedInstanceState == null) {
            supportFragmentManager.commit {
                setReorderingAllowed(true)
                add<ExampleFragment>(R.id.fragment_container_view)
            }
         }
       }
    }

```

# Adding Vector drawable support for ImageView
* Add "app" namespace in layout file
```
   Add "xmlns:app=http://schemas.android.com/apk/res-auto"
```

* Add vector drawable support in app/gradle.build file
```
   In "android->defaultConfig", add following
   vectorDrawables.useSupportLibrary = true
```

* Change "src" to "srcCompat"
```
  Change android.src=...
  to app.srcCompat=...
```

# Kotlin Co-routine
* Coroutines are light weight thread that can rin in parallel, wait for each other and communicate with each other
* Coroutine != thread

## Kotlin Coroutine basics
* Add following gradle dependency in gradle file
```
dependencies {
 implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:1.6.0"
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.9")
}
```

* Following are the properties
```
+-------------------------------+-------------------------+---------------------------+
 runblocking                           lunch                       async
+-------------------------------+-------------------------+---------------------------+
|create a blockingcoroutine that|create a locally scoped  |create a locally scoped non|
| execute in current thread     |non blocking coroutine   |non blocking coroutine     |
---------------------------------------------------------------------------------------
|Normally used to test suspended|Used to create coroutine |Used to create coroutine   |
|function in test cases         |                         |                           |
---------------------------------------------------------------------------------------
|                               |"fire and forget" style  |return value               |
|                               |coroutine creation and   |                           |
|                               | return no value         |                           |
---------------------------------------------------------------------------------------
|                               |return "Job"             |return defferend job and   |
---------------------------------------------------------------------------------------
|                               |cancellable, joinable    |cancellable, joinable      |
---------------------------------------------------------------------------------------
|                               |after cortn suspension   |after cortn suspension     |
|                               |remaining operation can  |remaining operation can    |
|                               |run in same thread or    |run in same thread or      |
|                               |another thread           |another thread             |
---------------------------------------------------------------------------------------
|                               |GlobalScope.launch will  |GlobalScope.async will     |
|                               |launch cortn in global   |launch cortn in global     |
|                               |thread  with application |thread  with application   |
|                               |scope validity           |scope validity             |
---------------------------------------------------------------------------------------
|                               |To cancel cortn, either   |To cancel cortn, either   |
|                               |use suspending function   |use suspending function   |
|                               |that belongs to kotlin.co-|that belongs to kotlin.co-|
|                               |routines package(yield,de-|routines package(yield,de-|
|                               |lay, withContext, withTim-|lay, withContext, withTim-|
|                               |eout)or use CoroutineScope|eout)or use CoroutineScope|
|                               |.isAlive flag             |.isAlive flag             |
+-------------------------------+-------------------------+---------------------------+
```

* use "withTimeout" to handle timeout in cortn
```
withTimeout(<timeout in millis>) {
  //do some work
}
```
* Dispatchers


## Co-routines from Android perspective

* When all of the co-routines on the main thread are suspended, the main thread is free to do other work.
![](https://miro.medium.com/max/573/1*U24_ZyMJKI_c2qMspCXxZw.gif)
* Image is referred from https://medium.com/androiddevelopers/coroutines-on-android-part-i-getting-the-background-3e0e54d20bb. In case of issue please let me know and i will remove it.

* Coroutines build upon regular functions by adding two new operations. In addition to invoke (or call) and return, coroutines add suspend and resume. The suspend and resume mechanism requires that you switch from normal functions to a coroutine.
```
    suspend — pause the execution of the current coroutine, saving all local variables
    resume — continue a suspended coroutine from the place it was paused
```
* When to use Co-routine
```
+-----------------------------------+
|         Dispatchers.Main          |
+-----------------------------------+
| Main thread on Android, interact  |
| with the UI and perform light     |
| work                              |
+-----------------------------------+
| - Calling suspend functions       |
| - Call UI functions               |
| - Updating LiveData               |
+-----------------------------------+

+-----------------------------------+
|          Dispatchers.IO           |
+-----------------------------------+
| Optimized for disk and network IO |
| off the main thread               |
+-----------------------------------+
| - Database*                       |
| - Reading/writing files           |
| - Networking**                    |
+-----------------------------------+

+-----------------------------------+
|        Dispatchers.Default        |
+-----------------------------------+
| Optimized for CPU intensive work  |
| off the main thread               |
+-----------------------------------+
| - Sorting a list                  |
| - Parsing JSON                    |
| - DiffUtils                       |
+-----------------------------------+
```
* In the example below, get will suspend the coroutine before it starts the network request. The function get will still be responsible for running the network request off the main thread. Then, when the network request completes, instead of calling a callback to notify the main thread, it can simply resume the coroutine it suspended.
```
// Dispatchers.Main
suspend fun fetchDocs() {
    // Dispatchers.Main
    val result = get("developer.android.com")
    // Dispatchers.Main
    show(result)
}// look at this in the next section
suspend fun get(url: String) = withContext(Dispatchers.IO){/*...*/}
```

* Coroutines must run in something called a CoroutineScope. A CoroutineScope keeps track of your coroutines, even coroutines that are suspended and it can cancel all of the coroutines started in it.

* There are two ways to start coroutines, and they have different uses:
    **launch** builder will start a new coroutine that is “fire and forget” — that means it won’t return the result to the caller.
    **async** builder will start a new coroutine, and it allows you to return a result with a suspend function called **await**.

* As a general pattern, start coroutines in the ViewModel.

* Generic example of Co-routine execution with exception handling support
```
class LoginRepository(...) {
    ...
    suspend fun makeLoginRequest(
        jsonBody: String
    ): Result<LoginResponse> {

        // Move the execution of the coroutine to the I/O dispatcher
        return withContext(Dispatchers.IO) {
            // Blocking network request code
        }
    }
}


class LoginViewModel(
    private val loginRepository: LoginRepository
): ViewModel() {

    fun makeLoginRequest(username: String, token: String) {
        viewModelScope.launch {
            val jsonBody = "{ username: \"$username\", token: \"$token\"}"
            val result = try {
                loginRepository.makeLoginRequest(jsonBody)
            } catch(e: Exception) {
                Result.Error(Exception("Network request failed"))
            }
            when (result) {
                is Result.Success<LoginResponse> -> // Happy path
                else -> // Show error in UI
            }
        }
    }
}

```

# Data Binding
## Enable data binding in app/build.gradle file
```
android {
    buildFeatures {
         dataBinding true
    }
}

```
## Wrap layout in < layout > tag
```
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">

<!------------ Existing layouts -------------->
</layout>
```
## Make sure xml layout components have "id"

## Add <data> tag as reference to your actual data class
```
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">

    <data>
        <variable
            name="msgCtrlData"
            type="com.example.Msgcontrollerapp.MsgCtrlData" />
    </data>
    <!------------ Existing layouts -------------->
</layout>
```

## Instantiate layout by using DataBindingUtil
```
 private ActivityMainBinding activityMainBinding = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //setContentView(R.layout.activity_main); /*Remove it*/
        activityMainBinding = DataBindingUtil.setContentView(this, R.layout.activity_main);
    }
```

## Set data class in activity binding
```
 @Override
    protected void onResume() {
        super.onResume();
        activityMainBinding.setMsgCtrlData(new com.example.Msgcontrollerapp.MsgCtrlData());
    }
```

## Directly update xml ui components by using data binding class
```
    private void updateMessage() {
       activityMainBinding.textView.setText("This is test");
    }
```

## Use data class's data to update ui component data
```
<!-- If data class contains string data then update directly-->
<TextView
            android:id="@+id/textView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@={msgCtrlData.message}"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent" />

<!-- If data class contains integer data then convert it and then update -->
 <TextView
            android:id="@+id/textView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@{String.valueOf(ledCtrlData.greenLedValue)}"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
```

# Timber
## Configuration dependency
* Add following in app/build.gradle file-
```
implementation 'com.jakewharton.timber:timber:4.7.1'
```

## Create application class/update AndroidManifest.xml
```
class SampleApplication : Application() {

   override fun onCreate() {
       super.onCreate()
       Timber.plant(Timber.DebugTree())
   }
}
```

## Use timber for logging
```
Timber.i("message here")
```

# Android lifecycle Library : ViewModel
* Contains data with life cycle awareness

## LiveData
* Observable data holder that is life cycle aware
* Wrap data in MutableLiveData<T>/LiveData<T> and use live data inside ViewModel

## Configuration dependency
* Add following in app/build.gradle file-
``` 
    // Lifecycle
    implementation 'androidx.lifecycle:lifecycle-extensions:2.2.0'

    // ViewModel and LiveData
    implementation "androidx.lifecycle:lifecycle-viewmodel-ktx:$version_lifecycle"
```

## Create view model class
* Derive class from androidx.lifecycle.ViewModel
```
class GameViewModel : ViewModel(){
    private val _word = MutableLiveData<String>()
    val word : LiveData<String>
        get() = _word

}
```

## Attach view model with fragments
### First Method 
```
class TestFragment : Fragment() {    
    private val gameViewModel: GameViewModel by lazy {
        ViewModelProvider(this).get(GameViewModel::class.java)
    }
```

### Second Method
```
class GameFragment : Fragment() {
    private lateinit var viewModel: GameViewModel
   
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?,
                              savedInstanceState: Bundle?): View? {

        // Inflate view and obtain an instance of the binding class
        binding = DataBindingUtil.inflate(inflater, R.layout.game_fragment, container, false)

        // Fetch ViewModel
        viewModel = ViewModelProviders.of(this).get(GameViewModel::class.java)

        // Observe live data changes
        viewModel.word.observe(viewLifecycleOwner, Observer {  newWord ->
            //Timber.d("Word callback called by ViewModel's live data")
            binding.wordText.text = newWord })
   }

}
```

## ViewModelFactory
* Modify ViewModel and accept data in c'tor
```
class ScoreViewModel(finalScore : Int) : ViewModel(){
    init{
    }
}
```
### Create ViewModelFactory for specfic  view model
```
class ScoreViewModelFactory(private val finalScore: Int) : ViewModelProvider.Factory {
    override fun <T : ViewModel?> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(ScoreViewModel::class.java)) {
            return ScoreViewModel(finalScore) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}
```
### Change the method to access viewmodel in fragment
* Create view model factory
```
viewModelFactory = ScoreViewModelFactory(<final score here>)
```
* fetch viewmodel from factory
```
class ScoreFragment : Fragment() {
    private lateinit var viewModelFactory: ScoreViewModelFactory
    private lateinit var viewModel: ScoreViewModel

   override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?,
                              savedInstanceState: Bundle?): View? {

        // Inflate view and obtain an instance of the binding class
        binding = DataBindingUtil.inflate(inflater, R.layout.score_fragment, container, false)

        // Create ViewModel factory
        viewModelFactory = ScoreViewModelFactory(10)

        // Create ViewModel from factory
        ViewModelProviders.of(this, viewModelFactory).get(ScoreViewModel::class.java)
   }
}
```

## ViewModel and UI(XML) binding

* set view model class in UI(XML) as <data><variable></variable></data>
* Refer View model data API in UI(XML) as-
```
        <Button
            android:id="@+id/correct_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginEnd="16dp"
            android:text="@string/got_it"
            android:onClick="@{ () -> gameViewModel.onCorrect()}"
            android:theme="@style/GoButton"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.5"
            app:layout_constraintStart_toEndOf="@+id/skip_button"
            app:layout_constraintTop_toTopOf="@+id/guideline" />
```

## LiveData and UI(XML) binding
* Benefit of live data and UI binding is to remove "viewModel.Observe(....)" call. Live data modification will directly update UI without observe call
* Set the life cycle owner to get this functionality
```
class ScoreFragment : Fragment() {
    private lateinit var viewModelFactory: ScoreViewModelFactory
    private lateinit var viewModel: ScoreViewModel

   override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?,
                              savedInstanceState: Bundle?): View? {
        ..................................
        ..................................
        ..................................
       viewModel = ViewModelProviders.of(this).get(GameViewModel::class.java)

       binding.gameViewModel = viewModel

       // set life cycle owner to avoid observe call
       viewModel.setLifeCycleOwner(this)
   }
}
```

1. No live data formatting case : Use live data(only for text data) change in UI(XML) automatically -
```
        <TextView
            android:id="@+id/word_text"
            ..................
            ..................
            android:text="@{gameViewModel.word}" />
```

2. Simple Live data formatting case :  Use live data(integer or any time of live data) change in UI(XML) automatically -
* Create a formatter resource string
```
    <string name="score_format">Current Score: %d</string>
```
* Set live data in UI(XML) by using resource string formatting
```
        <TextView
            android:id="@+id/word_text"
            ..................
            ..................
            android:text="@{@string/score_format(gameViewModel.score)}"/>
```
3. Complex live data formatting case :  Use live data "map" function
*  Convert one type of live data to another type and let UI use converted live data
```
                       ______________________
                      |   UI Controller      |
                      |______________________|
                            ^
                            |   
                       _____|________________
                      |  Live Data B         |
                      |______________________|
                             ^
                             |
                       ______|_______________
                      |  Map Function A-->B  |
                      |______________________|
                             ^
                             |
                       ______|_______________
                      |    Live Data A       |
                      |______________________|
                             ^
                             |
                     Live Data A changes
```
* Use "Transformations.map()" API in view model to convert live data of one type in another type of live data
```
    // Orignal live data
    val currentTime : LiveData<Long>
          get() = _currentTime

    // Converted live data
    val currentTimeString = Transformations.map(currentTime, { time -> DateUtils.formatElapsedTime(time)})
```

* Use converted live data in UI(XML)
```
<TextView
            android:id="@+id/timer_text"  
            ............................
            ............................
            android:text="@{gameViewModel.currentTimeString}"/>
```

# Persistence
## Architecture
file:///home/mansari/Pictures/Room_ViewModel_arch.png


```

            __________
           | UI Layer |
           |__________|
            ^       |
            |       |
            |       |
  __________|_______|_________________
 |  ________|__     |                 |
 | | Live Data |    .> ViewModel      |
 | |___________|                      |
 |____________________________________|
                     |                    
                     |
   _________________ |___________________
  |   Room Database  |                   |
  |                  |                   |
  |  ____________    |                   |
  | |    SQLite  |   |   ______________  |
  | |------------|   |.>|      DAO     | |
  | |  Entity_1  |<---->|______________| |
  | |  Entity_2  |                       |
  | |  ........  |                       |
  | |  Entity_n  |                       |
  | |____________|                       |
  |_______________________________________

```
## Configuration dependency
* Add following in projects build.gradle file
```
dependencies {
  def room_version = "2.2.6"
   
  // Room and Lifecycle dependencies
  implementation "androidx.room:room-runtime:$version_room"
  kapt "androidx.room:room-compiler:$room_version"

  
  // Kotlin Extensions and Coroutines support for Room
  implementation "androidx.room:room-ktx:$room_version"

  // optional - Test helpers
  testImplementation "androidx.room:room-testing:$room_version"
}

```
## Entity
* Define entity like below
```
@Entity(tableName = "daily_sleep_quality_table")
data class SleepNight(
        @PrimaryKey(autoGenerate = true)
        var nightId : Long = 0L,

        @ColumnInfo(name = "start_time_in_milli")
        var startTimeMilli : Long = System.currentTimeMillis(),

        @ColumnInfo(name = "end_time_in_milli")
        var endTimeMilli : Long = startTimeMilli,

        @ColumnInfo(name = "quality_ratings")
        var sleepQuality : Int = -1
)
```

## DAO
* DAO is a custom interface to access data from DB. It should be annotated with **@Dao**
```
@Dao
interface SleepDatabaseDao{
    @Insert
    fun insert(night : SleepNight)

    @Update
    fun update(night : SleepNight)

    @Query("SELECT * FROM daily_sleep_quality_table where nightId = :key")
    fun get(key : Long) : SleepNight?

    @Query("DELETE FROM daily_sleep_quality_table")
    fun clear()

    @Query("SELECT * FROM daily_sleep_quality_table ORDER BY nightId DESC")
    fun getAllNights(): LiveData<List<SleepNight>>

    @Query("SELECT * FROM daily_sleep_quality_table ORDER BY nightId DESC LIMIT 1")
    fun getTonight() : SleepNight?
}
```

* For common DB operations, DAO provide pre defined options
```
   @Insert
   @Update
   @Delete
```

* For custom DB operations, DAO provide @Query(<custom query>)
```
@Query("SELECT * from daily_sleep_quality_table WHERE nightId = :key")
fun get(key: Long): SleepNight?
```

* Room DB can return data wrapped in LiveData and also it will become observable.
```
 @Query("SELECT * FROM daily_sleep_quality_table ORDER BY nightId DESC")
    fun getAllNights(): LiveData<List<SleepNight>>
```

## Repository
* To create Room DB, follow below steps-
1. Create **abstract** class from **RoomDatabase** class. Annotate it with **@Database** annotation
2. Associate DAO
3. Create DB
4. Publish DB reference for external world
```
// Define custom database class
@Database(entities = [SleepNight::class], version = 1, exportSchema = false)
abstract class SleepDatabase : RoomDatabase(){

    // Associate DAO
    abstract val sleepDatabaseDao : SleepDatabaseDao
    
    // Create DB
    companion object {
        @Volatile
        private var INSTANCE : SleepDatabase? = null

        // publish reference to external world
        fun getInstance(context : Context) : SleepDatabase {
            synchronized(this){
                var instance  = INSTANCE

                if (instance == null){
                    instance = Room.databaseBuilder(
                            context.applicationContext,
                            SleepDatabase::class.java,
                            "sleep_history_database"
                    ).fallbackToDestructiveMigration().build()

                    INSTANCE = instance
                }

                return instance
            }
        }
    }
}
```

# RecyclerView
* Create RecyclerView in UI(XML)-
```
<androidx.recyclerview.widget.RecyclerView
            android:id="@+id/sleep_list"
            android:layout_width="0dp"
            android:layout_height="0dp"
            android:layout_marginStart="4dp"
            android:layout_marginEnd="4dp"
            app:layout_constraintBottom_toTopOf="@+id/clear_button"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/stop_button"
            app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager"/>
```
* Derive adapter from RecyclerView.Adapter<Custom RecyclerView ViewHolder>() 
```
class SleepNightAdapter : RecyclerView.Adapter<TextItemViewHolder>(){

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): TextItemViewHolder {
        TODO("Not yet implemented")
    }

    override fun onBindViewHolder(holder: TextItemViewHolder, position: Int) {
        TODO("Not yet implemented")
    }

    override fun getItemCount(): Int {
        TODO("Not yet implemented")
    }

}

class TextItemViewHolder(val textView: TextView): RecyclerView.ViewHolder(textView)
```

* Set data in adapter in fragments
```
        val sleepNightAdapter = SleepNightAdapter()
        binding.sleepList.adapter = sleepNightAdapter

        sleepTrackerViewModel.nights.observe(viewLifecycleOwner, Observer {

            it?.let{
                sleepNightAdapter.data = it;
            }
        })
```

* Its better to enhance ViewHolder and provide initialization and view creation logic and use it in "onCreateViewHolder()" and "onBindViewHolder()" API of recycler view
```
override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): SleepNightAdapter.ViewHolder {
        return ViewHolder.from(parent)
    }

    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        val item =  data[position]
        holder.bind(item)
    }

    class ViewHolder private constructor(val binding : ListItemSleepNightBinding) : RecyclerView.ViewHolder(binding.root) {

        fun bind(item : SleepNight) {
            val res = itemView.context.resources

            binding.sleepLength.text = convertDurationToFormatted(item.startTimeMilli, item.endTimeMilli, res)
            binding.qualityString.text = convertNumericQualityToString(item.sleepQuality, res)

            binding.qualityImage.setImageResource( when(item.sleepQuality) {
                0 -> R.drawable.ic_sleep_0
                1 -> R.drawable.ic_sleep_1
                2 -> R.drawable.ic_sleep_2
                3 -> R.drawable.ic_sleep_3
                4 -> R.drawable.ic_sleep_4
                5 -> R.drawable.ic_sleep_5
                else -> R.drawable.ic_sleep_active
            })
        }

        companion object {
            fun from(parent: ViewGroup): ViewHolder {
                val inflater = LayoutInflater.from(parent.context)
                val binding = ListItemSleepNightBinding.inflate(inflater, parent, false)
                return ViewHolder(binding)
            }
        }
    }
```

## DiffUtil : Rendering and Performance enhancement
* It can be used to calculate the update for a RecyclerView Adapter. It used Eugene W. Myers's difference algorithm 
* From the import - **import androidx.recyclerview.widget.DiffUtil**
* Can use **DiffUtil.ItemCallback<T>** to compute the difference between 2 list
* Instead of using **RecyclerView.Adapter<ViewHolder>()** use **ListAdapter<ListItemClass, ViewHolder>(DiffCallbackClass())** .
* Benefit of using **ListAdapter** is that there is no need to hold data and no need to compute data count(ie - getItemCount())
* **ListAdaptrer** provides a method to fetch item - ***getItem(position)**
* Set data in **ListAdapter** by using following API-
```
 sleepNightAdapter.submitList(it);
```


# Retrofit
## Configuration dependency
* Add following in app/build.gradle file-
```
    // Retrofit
    implementation "com.squareup.retrofit2:retrofit:2.9.0"
    implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
    implementation 'com.google.code.gson:gson:2.8.7'
    implementation 'com.squareup.okhttp3:logging-interceptor:5.0.0-alpha.1'
```

## Sample web service example
* Define interfcae
```
    import retrofit2.http.GET
    import retrofit2.http.Path

    interface WebService {
        @GET("/users/{users}")
        suspend fun getUser(@Path("user") userId : String) : User
    }
```

* Create Retrofit instance
```
    fun providesRetrofit() : Retrofit {
        val httpLoggingInterceptor = HttpLoggingInterceptor().setLevel(HttpLoggingInterceptor.Level.BODY)
        val okHttpClient = OkHttpClient.Builder()
                .addInterceptor(httpLoggingInterceptor)
                .build()

        val gsonBuilder = GsonBuilder().setLenient().create()

        return Retrofit.Builder()
            .baseUrl("http://1.2.3.4:9999")
                .addConverterFactory(GsonConverterFactory.create(gsonBuilder))
                .client(okHttpClient)
                .build()
    }
```

* Create retrofit service
```
object API{
    val retrofitService : ApiService by lazy {
        retrofit.create(ApiService::class.java) }
}
```

## Add http logging interceptor
* Add dependency
```
implementation 'com.squareup.okhttp3:logging-interceptor:4.2.1'
```

* Set http interceptor
```
private val interceptor = HttpLoggingInterceptor().apply { this.level = HttpLoggingInterceptor.Level.BODY }
private val client =  OkHttpClient.Builder().apply { this.addInterceptor(interceptor) }.build();

private val gson = GsonBuilder().setLenient().create()
private val retrofit = Retrofit.Builder()
    .addConverterFactory(ScalarsConverterFactory.create())
    .addConverterFactory(GsonConverterFactory.create(gson))
                .baseUrl(BASE_URL)
                .client(client)
                .build()
```

## Send DTO object to server
* You can not send **multiple dto objects** by using multiple @Body annotation
```
    @POST("otp")
    fun doOtpValidation(@Body otpData: MRPOtpData): Call<otpResp>
```

## Send multiple DTO object to server
* Use @Multipart and @Part annotation
```
    @Multipart
    @POST("handler/reader")
    fun submitData(@Part("idinfo") identificationInfo: IdentificationInfo, @Part("meterDataDto") meterData: MeterDataEntity): Call<String>
```

* Keep in mind that at Java side handle request as multipart_form_data and -
```
 handleRequest(@RequestPart IdentificationInfo idinfo, @RequestPart MeterReadingDto meterDataDto) 
```

## Send multiple DTO object with file to server
* Use @Multipart and @Part annotation
```
    @Multipart
    @POST("handler/reader")
    fun submitData(@Part("idinfo") identificationInfo: IdentificationInfo, @Part("meterDataDto") meterData: MeterDataEntity, @Part meterLoadFile : MultipartBody.Part): Call<String>
```


## Forcefully accept clear text for some host(http only communication)
* Create res/xml/network_security_config.xml with content
```
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">localhost</domain>
    </domain-config>
</network-security-config>
```
* Update "network_security_config.xml" in AndroidManifect.xml
```
<application
        android:networkSecurityConfig="@xml/network_security_config"
        android:label="@string/app_name"
        android:theme="@style/AppTheme">
        <activity android:name=" (...)
    </application>
```

## Enable https for self signed certificate
* convert pk12 certificate to pem file
```
openssl pkcs12 -in path.p12 -out newfile.crt.pem -clcerts -nokeys
openssl pkcs12 -in path.p12 -out newfile.key.pem -nocerts -nodes
```

* More information is available at -
```
https://developer.android.com/training/articles/security-ssl
https://developer.android.com/training/articles/security-config#ConfigCustom
```

# Permission handling 
* Add permissions in AndroidManifest.xml

* Create request launcher
```
private val requestPermissionLauncher =
        registerForActivityResult(ActivityResultContracts.RequestPermission()) { isPermissionGranted: Boolean ->
            // Do your work
        }
```

* Check permission and if not granted by user then ask for it
```
    private fun acquireReadPhonePermission()
    {
        when {
            ContextCompat.checkSelfPermission(requireContext(), Manifest.permission.READ_PHONE_NUMBERS) == PackageManager.PERMISSION_GRANTED -> {
                canReadMsisdn = true;
            }
            else ->{
                requestPermissionLauncher.launch(Manifest.permission.READ_PHONE_NUMBERS)
            }
        }//_when
    }
```

# Hilt

## Configuration dependency
* Add following in projects build.gradle file
```
    plugins {
                ...
              id 'com.google.dagger.hilt.android' version '2.44' apply false
    }
```

* Add following in apps app/build.gradle file
```
plugins {
  id 'kotlin-kapt'
  id 'com.google.dagger.hilt.android'
}



android {
  ...
  compileOptions {
    sourceCompatibility = JavaVersion.VERSION_1_8
    targetCompatibility = JavaVersion.VERSION_1_8
  }
}


    dependencies {
            implementation("com.google.dagger:hilt-android:2.44")
            kapt("com.google.dagger:hilt-android-compiler:2.44")
    }

    // Allow references to generated code
    kapt {
          correctErrorTypes = true
     }

```

* Hilt uses Java 8 features,  so make sure to enable following in apps build.gradle 
```
    android {
      ...
      compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
      }
    }

```

# Jetpack Compose
## Screen navigation
* use dependnency
```
// navigation compose
implementation 'androidx.navigation:navigation-compose:2.5.1'
```

* Create route by using sealed class
```
sealed class Screen (val route: String) {
 object Screen1: Screen(route="screen_1")
 object Screen2: Screen(route="screen_2")
}
```
* Create NavHostController in  launcher activity
```
lateinit var navHostController : NavHostController // declare it
navController = rememberNaveController() // initialize it
```

* Setup NavHost as composable function and use this graph from launcher activity. Nav host contains list of composable screens and start route
```
@Composable
fun SetUpNavHost(navController: NavHostController) {
    NavHost(navController = navController, startDestination = Screen.Screen1.route){
        composable(route = Screen.Screen1.route){
            Screen1()
        }
        composable(route = Screen.Screen2.route){
            Screen2()
        }
    }
}
```

* Use NavController to navigate from screens
```
navController.navigate(Screen.Screen1.route) 
// below code is to clean up backstack
{
popUpTo(Screen.Screen1.route) {
incluse = true
}
```


# Unit Testing

# Crash analytics


# Rx Java



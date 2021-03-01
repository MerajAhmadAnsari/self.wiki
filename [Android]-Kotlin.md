# Retrofit dependency

* Add following in app/build.gradle file-
```
    // retrofit dependency
    def retrofit_version = "2.9.0"
    implementation "com.squareup.retrofit2:retrofit:$retrofit_version"
    implementation "com.squareup.retrofit2:converter-gson:$retrofit_version"
```

* Sample web service 
```
    import retrofit2.http.GET
    import retrofit2.http.Path

    interface WebService {
        @GET("/users/{users}")
        suspend fun getUser(@Path("user") userId : String) : User
    }
```
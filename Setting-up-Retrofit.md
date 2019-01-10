build.gradle
  * add implementations
```
//gson
  implementation 'com.google.code.gson:gson:2.8.2'
//retrofit
  implementation "com.squareup.retrofit2:retrofit:$retrofit_version"
//gson converter
  implementation "com.squareup.retrofit2:converter-gson:$retrofit_version"
```

  * Retrofit build
```
object Injection {
  fun provideRepository(): Repository = RemoteRepository
//  fun provideRepository(): Repository = BasicRepository
//  fun provideRepository(): Repository = StubRepository

  fun provideRetrofit() : Retrofit{
    return Retrofit.Builder()
            .baseUrl("https://api.github.com")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
  }

  fun provideGitHubApi() : GitHubApi{
    return provideRetrofit().create(GitHubApi::class.java)
  }
}
```


```
//인터페이스 정의
interface GitHubApi {
    @GET("users/{user}/repos")
    fun getRepos(@Path("user") user: String): Call<List<Repo>>
}
```

* API 객체 가져오기

```
private val api = Injection.provideGitHubApi()

        api.getRepos(LOGIN).enqueue(object : retrofit2.Callback<List<Repo>> {
            override fun onResponse(call: Call<List<Repo>>, response: Response<List<Repo>>) {
              if(response != null){
                  liveData.value = response.body()
              }
            }

            override fun onFailure(call: Call<List<Repo>>, t: Throwable) {
                TODO("not implemented") //To change body of created functions use File | Settings | File Templates.
            }

        })
```

  * Logging interceptor 사용

build.gradle 추가 사항
```
  //logging interceptor 추가
  implementation "com.squareup.okhttp3.logging-interceptor:3.9.1"
```

  * Interceptor 를 정의하고, OkHttp Client를 생성해서 Interceptor 를 add 한다
``` fun provideLoggingInterceptor() : HttpLoggingInterceptor{
    var logging = HttpLoggingInterceptor()
    logging.level = if(BuildConfig.DEBUG){
      HttpLoggingInterceptor.Level.BODY
    }else{
      HttpLoggingInterceptor.Level.NONE
    }

    return logging
  }

  fun provideOkHttpClient() : OkHttpClient{
    val httpClient = OkHttpClient.Builder()

    httpClient.addInterceptor(provideLoggingInterceptor())

    return httpClient.build()
  }
```

  * retrofit build 시에 httpclient를 추가한다
```
 fun provideRetrofit() : Retrofit{
    return Retrofit.Builder()
            .baseUrl("https://api.github.com")
            .addConverterFactory(GsonConverterFactory.create())
            .client(provideOkHttpClient())
            .build()
  }
```
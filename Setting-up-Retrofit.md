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
                  liveData.value = emptyList()
              }
            }

            override fun onFailure(call: Call<List<Repo>>, t: Throwable) {
                TODO("not implemented") //To change body of created functions use File | Settings | File Templates.
            }

        })
```
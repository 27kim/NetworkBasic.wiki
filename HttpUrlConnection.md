Http Connection

open connection -> set mehtod & properties -> read data -> disconnect

  * 네트워크 연결 확인
```
 private fun checkConnectivity(){
    val cm = getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    val activeNetwork = cm.activeNetworkInfo
    val isConnected = activeNetwork != null && activeNetwork.isConnectedOrConnecting
    if(!isConnected){
      Toast.makeText(this, "Check network connection", Toast.LENGTH_SHORT).show()
    }
  }
```

## 代码示例
### OkHttpClient 的简单配置
## 一，Retrofit 的使用
```java
@Component
public class CallApi{

public <T> T createNetConnect(final Class<T> class){
  String baseUrl = "http://127.0.0.1:8888";

  OkHttpClient okHttpClient = new OkHttpClient.Builder().addInterceptor(new 
  HttpLoggingInterceptor().setLevel(HttpLoggingInterceptor.Level.BODY)).build();

    Retrofit retrofit = new Retrofit.Builder()
            .client(okHttpClient)
            .baseUrl(baseUrl)
            .addConverterFactory(GsonConverterFactory.create())
            .build();

   return retrofit.create(class);
}

}
```
### OkHttpClient 需要请求的地址的url接口，以及定义的反参类型
```java
//url 接口
public interface HttpApi{

   @GET(value = "/net/test")
    Call<Map<String, Object>> getUrlInformation();

   @POST(value = "/net/test/post")
    Call<Map<String, Object>> getUrlInformationPost();
}
```
### 初始化,以及调试测试
```java
public class test{
    @Autowired
    private CallApi call;

    private HttpApi httpApi;

    //初始化
   public HttpApi getHttpApi(){
        if(httpApi== null){
            httpApi= call.createNetConnect(HttpApi .class);
        }
        return httpApi;
    }

    //调用
    public void justTest(){
    Call<Map<String, Object>> call =getHttpApi().getUrlInformation();
     Map<String, Object> body=call.execute().body();
    }
}

``` 

## get请求的使用方法

### 1，get的同步请求
```java
public void getDatasync(){
    new Thread(new Runnable() {
        @Override
        public void run() {
            try {
                OkHttpClient client = new OkHttpClient();//创建OkHttpClient对象
                Request request = new Request.Builder()
                        .url("http://www.baidu.com")//请求接口。如果需要传参拼接到接口后面。
                        .build();//创建Request 对象
                Response response = null;
                response = client.newCall(request).execute();//得到Response 对象
                if (response.isSuccessful()) {
                Log.d("kwwl","response.code()=="+response.code());
                Log.d("kwwl","response.message()=="+response.message());
                Log.d("kwwl","res=="+response.body().string());
                //此时的代码执行在子线程，修改UI的操作请使用handler跳转到UI线程。
                }
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }).start();
}

```
### 2，get的异步请求
```java
private void getDataAsync() {
    OkHttpClient client = new OkHttpClient();
    Request request = new Request.Builder()
            .url("http://www.baidu.com")
            .build();
    client.newCall(request).enqueue(new Callback() {
        @Override
        public void onFailure(Call call, IOException e) {
        }
        @Override
        public void onResponse(Call call, Response response) throws IOException {
            if(response.isSuccessful()){//回调的方法执行在子线程。
                Log.d("kwwl","获取数据成功了");
                Log.d("kwwl","response.code()=="+response.code());
                Log.d("kwwl","response.body().string()=="+response.body().string());
            }
        }
    });
}

```
## 三，post请求的使用方法
```java
private void postDataWithParame() {
    OkHttpClient client = new OkHttpClient();//创建OkHttpClient对象。
    FormBody.Builder formBody = new FormBody.Builder();//创建表单请求体
    formBody.add("username","zhangsan");//传递键值对参数
    Request request = new Request.Builder()//创建Request 对象。
            .url("http://www.baidu.com")
            .post(formBody.build())//传递请求体
            .build();
    client.newCall(request).enqueue(new Callback() {。。。});//回调方法的使用与get异步请求相同，此时略。
}
```


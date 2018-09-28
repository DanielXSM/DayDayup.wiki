## 代码示例
### OkHttpClient 的简单配置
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
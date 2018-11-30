# https://www.cnblogs.com/xingxueliao/p/5911292.html
## OAUTH2认证服务器 
### 里采用认证服务器与资源服务器分离的方式。
### 一、授权服务配置： 
**配置一个授权服务，你需要考虑几种授权类型（Grant Type），不同的授权类型为客户端（Client）提供了不同的获取令牌（Token）方式，为了实现并确定这几种授权，需要配置使用 ClientDetailsService 和 TokenService 来开启或者禁用这几种授权机制。到这里就请注意了，不管你使用什么样的授权类型（Grant Type），每一个客户端（Client）都能够通过明确的配置以及权限来实现不同的授权访问机制。这也就是说，假如你提供了一个支持"client_credentials"的授权方式，并不意味着客户端就需要使用这种方式来获得授权。下面是几种授权类型的列表，具体授权机制的含义可以参见RFC6749(中文版本)：** 
* authorization_code：授权码类型。
* implicit：隐式授权类型。
* password：资源所有者（即用户）密码类型。
* client_credentials：客户端凭据（客户端ID以及Key）类型。
* refresh_token：通过以上授权获得的刷新令牌来获取新的令牌。

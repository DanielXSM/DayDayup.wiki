# spring 的核心类
## 前端控制器核心类：（入口类）
 * org.springframework.web.servlet.DispatcherServlet  － 配置web.xml
## 加载配置文件核心类：
 * org.springframework.web.context.ContextLoaderListener – spring的配置文件 
## 处理url影射核心类：
 * org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping－根据bean的名称请求一个bean. spring的配置文件/abc
## 处理视图资源核心类：
 * org.springframework.web.servlet.view.ResourceBundleViewResolver

## 方法动态调用核心类
 * org.springframework.web.servlet.mvc.multiaction.ParameterMethodNameResolver
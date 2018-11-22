## maven 指令
### 清理，编译，上传依赖： clean compile deploy 
### 清理，编译，打包到本地仓库： clean compile install 
### 打包所有的依赖包，放在target/lib 目录下面 ：mvn dependency:copy-dependencies -DoutputDirectory=target/lib 
### 打成jar包： mvn clean compile package -P au-product 线上 
### 打测试环境的jar包：mvn clean -Dspring.profiles.active=test -Dmaven.test.skip=true package  
### 强制拽取私服jar打jar包：mvn -U clean package install  -s /app/apache-maven-3.2.5/conf/settings.xml -Dmaven.test.skip=true
## 当 Surefire 插件到达 test 目标的时候，如果 maven.test.skip 设置为 true ，它就会跳过单元测试。 另一种配置 Maven 跳过单元测试的方法是给你项目的 pom.xml 添加这个配置。 你需要为你的 build 添加 plugin 元素。
``` java 
<project>
[...]
< build>
   < plugins>
     < plugin>
       < groupId>org.apache.maven.plugins</groupId>
       < artifactId>maven-surefire-plugin</artifactId>
       < configuration>
         < skip>true</skip>
       < /configuration>
     < /plugin>
   < /plugins>
< /build>
[...]
< /project> 
```
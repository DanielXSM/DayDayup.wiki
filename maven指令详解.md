## maven 指令
### 清理，编译，上传依赖： clean compile deploy 
### 清理，编译，打包到本地仓库： clean compile install 
### 打包所有的依赖包，放在target/lib 目录下面 ：mvn dependency:copy-dependencies -DoutputDirectory=target/lib 
### 打成jar包： mvn clean compile package -P au-product 线上 
### 打测试环境的jar包：mvn clean -Dspring.profiles.active=test -Dmaven.test.skip=true package  
### 强制拽取私服jar打jar包：mvn -U clean package install  -s /app/apache-maven-3.2.5/conf/settings.xml -Dmaven.test.skip=true
## <font color="#0099ff" size=7 face="黑体">一：find 命令<font>

#### 1:查找文件（根据文件格式进行查找）查找/home 下的以.txt结尾的文件：**find /home -name "*.txt"** 

#### 2:递归查找所有的文件（当前目录及子目录下查找所有以.txt和.pdf结尾的文件,-o 的意思为或者 ）: **find . -name "*.txt" -o -name "*.pdf"**  

#### 3: 查找 /home 下不是以 .txt结尾的文件：**find /home ! -name ".txt"** 

#### 4:根据文件类型进行查找： -type 为类型参数 
 * f 表示的是文件
 * d 表示的是目录
 * c 表示的是字符设备
 * b 表示的是块设备
 * s 表示的是套接字
 * i 表示的是链接 
#### 5: 查找/home 下的子目录：**find /home -type d** 
#### 6: 根据文件目录的层数进行查找：**find -maxdepth+层数 按照最大的层数来查找，-mindepth+层数 按最小的层数来查找** 
#### 7：查找/home 下目录最大层数为2层的文件: **find /home -maxdepth - -type f**
## 二： 查看一个程序是否运行
#### 1: 查看所有的tomcat的进程：**ps -ef|grep tomcat** 
#### 2:终止线程19979的进程 终止线程：**kill -9 19979** 
#### 3：批量终止java进程:**pkill -9 java**
## 三： 查看文件
#### 1:产看文件，包括隐藏文件：**ls -al** 
#### 2:查看目录：**pwd** 
#### 3:创建目录：**mkdir fold** 
#### 4:递归删除目录：**rm -rf fold** 
#### 5:移动文件：**mv /tmp /tofold**  
#### 6:重命名文件：**mv file1 file2** 

## 四： 复制文件 
#### 1:复制当前文件到目标地址 ：**cp source dest** 
#### 2:复制当前目录"test/"下的所有的文件到新的目录 newtest下 ：**cp –r test/ newtest** 
#### 3：远程拷贝（从远处复制目录到本地） ：**scp -r root@192.168.120.204:/opt/soft/mongodb /opt/soft/** 
#### 4：远程拷贝（从远处复制文件到本地目录） ：**scp root@192.168.120.204:/opt/soft/nginx-0.5.38.tar.gz /opt/soft/**  
#### 5：远程拷贝（从本地服务器复制到远程服务器：） ：**scp local_file remote_username@remote_ip:remote_folder** 
## 五: 权限
#### 切换用户：**su -username** 
#### 修改文件权限: **chmod 777 file.java** 
## 六：文件 
#### 1:压缩文件 **tar -czf test.tar.gz /test1 /test2** 
#### 2:压缩成zip 的文件 ：**zip -r test.zip /test** 
#### 3:列出压缩文件的列表 ：**tar tzf test.tar.gz** 
#### 4:解压gz文件 ：**tar -zxvf test.tar.gz** 
#### 5:解压zip文件 ：**unzip test.zip**
  
## 七：查看日志 
#### 查看头10行的：**head -n 10 example.txt** 
#### 查看后10行的：**tail -n 10 example.txt** 
#### 查看日志最新的10行: **tail -f example.log** 
#### 查看日志的后10000行,关键字是 Exception 的前后50行的日志：**tail -n 10000 aa.log|grep -C 50 'Exception'** 
#### 根据行号查找对应的数据1：**cat -n aa.log |grep 'aa'**  
#### 根据行号查找对应的数据2：**cat -n aa.log |tail -n +3586|head -n 100**  
#### less查看日志：**less a.log**



## find 命令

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



# Linux
创建指定版本的虚拟环境： `virtualenv --python=/usr/bin/python3.5 seqenv`

查看端口占用： `lsof -i:8000`

从远程下载文件： `scp -r username@192.168.0.1:/home/username/remotefile.txt .`

查看软件包的可选版本： `sudo apt-cache madison <soft_name>`

安装制定版本： `sudo apt-get install <soft_name>=<version_num>`

执行远程命令时不断开： `nohup cmd &` `setsid cmd`

linux执行sh脚本报错：$’\r’: 未找到命令： `vim a.sh` `:set fileformat=unix`

### 创建快捷方式

添加软件到桌面： 创建文件`~/桌面/<soft_name>.desktop`

文件内容：
```
[Desktop Entry]
Name = PyCharm
Type = Application
Exec = /home/ljc/pycharm/bin/pycharm.sh
Icon = /home/ljc/pycharm/bin/pycharm.png
Terminal = False
```
添加到快捷启动拦： `sudo cp pycharm.desktop /usr/share/applications/`


# Git
删除工作区的新增文件和文件夹：`git clean -fd`


# Python
### requests
发送文件并自定义命名： `requests.post(upload_url, files={'file': (file_name, file_data)})`
### datetime
去掉datetime输出的字符串中带0开头的数字: 
```
datetime(2019, 7, 22).strftime('%-m月%-d日')
>>>7月22日
```
### sys
获取参数 `sys.argv[0]`，注意：如果参数带有特殊符号，在命令行里面要加""
### 修改pip源
添加或修改文件： `~/.pip/pip,conf`

内容：
```
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
[install]
trusted-host = https://pypi.tuna.tsinghua.edu.cn
```
常用镜像：

* 阿里云 http://mirrors.aliyun.com/pypi/simple/
* 豆瓣http://pypi.douban.com/simple/
* 清华大学 https://pypi.tuna.tsinghua.edu.cn/simple/
* 中国科学技术大学 http://pypi.mirrors.ustc.edu.cn/simple/
* 华中科技大学 http://pypi.hustunique.com/

### Error
#### OSError: mysql_config not found
`sudo apt-get install libmysqlclient-dev`

#### Modules/errors.h:8:18: fatal error: lber.h: 没有那个文件或目录
```
sudo apt-get install libldap2-dev
sudo apt-get install libsasl2-dev
```


# AngularJs
### date过滤器
`{{ time | date : 'yyyy-MM-dd HH:mm:ss' }}`
HH是24小时制，hh是12小时制


# MySQL
**远程连接权限**

`GRANT ALL PRIVILEGES ON *.* TO 'root'@'%'IDENTIFIED BY '123456' WITH GRANT OPTION;`

`flush privileges;`

修改文件：`/etc/mysql/mysql.conf.d/mysqld.cnf`

`bind-address = 0.0.0.0`

重启：`service mysql restart`

**修改mysql字符集编码：**
`vim /etc/mysql/my.cnf`
```
[mysqld]
default-character-set = utf8
character_set_server = utf8

[mysql]
default-character-set = utf8

[client]
default-character-set = utf8
```
**错误 Access denied for user 'noe'@'localhost' (using password: NO)：**

1.获取用户名和密码 `sudo vim /etc/mysql/debian.cnf`

2.利用debian的用户名和密码登录 `mysql -udebian-sys-maint -p`

3.查看user表的数据 `select Host, User, Plugin, Password from mysql.user;`

4.mysql5.7后user表没有password字段 `select user, host, Plugin, authentication_string from mysql.user;`

5.修改密码类型和密码 `update mysql.user set authentication_string=password("123456"), Plugin='mysql_native_password' where user='root';`

6.如果修改密码失败，可能是安全等级过高， `SHOW VARIABLES LIKE 'validate_password%';` 查看密码策略。

7.降低权限 `set global validate_password_policy=LOW;`

8.设置密码长度 `set global validate_password_length=6;`

9.再修改密码 `ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';`

10.刷新系统权限相关表 `flush privileges;`

**导出导入**

`mysqldump -uroot -p123456 <database> <table> --where "id=123" --no-create-info --skip-add-locks > tmp.sql`

`mysql -uroot -p123456 <database> < tmp.sql`
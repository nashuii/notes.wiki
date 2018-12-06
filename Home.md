# Linux
创建指定版本的虚拟环境： `virtualenv --python=/usr/bin/python3.5 seqenv`

查看端口占用： `lsof -i:8000`

# Git
删除工作区的新增文件和文件夹：`git clean -fd`

# Python
### requests
发送文件并自定义命名： `requests.post(upload_url, files={'file': (file_name, file_data)})`

# MySQL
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
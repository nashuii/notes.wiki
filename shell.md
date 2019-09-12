### 遍历执行一个文件夹中的sql

```
#!/bin/bash

HOSTNAME="127.0.0.1"
PORT="3306"
USERNAME="root"
PASSWORD="123456"
DBNAME="vb_cn"

for file in `ls ./sql`;
    do
        file_path="./sql/$file"
        mysql -h${HOSTNAME} -P${PORT} -u${USERNAME} -p${PASSWORD} ${DBNAME} < $file_path
    done
echo  "Done."
```
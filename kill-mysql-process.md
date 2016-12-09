最后，附上一个快速 kill 掉 MySQL 会话的方法：

首先使用如下语句分析出有问题的 SQL：

/usr/local/mysql/bin/mysql -uroot -p'XXX' \
-e "SHOW FULL PROCESSLIST;" | more
然后将 SHOW FULL PROCESSLIST 的结果保存到一个文件：

/usr/local/mysql/bin/mysql -uroot -p'XXX' \
-e "SHOW FULL PROCESSLIST;" | \
grep "XXX" | awk '{print $1}' > mysql_slow.txt
最后使用如下简单的 Shell 脚本 kill 掉相关会话：

#!/bin/bash
# Author: Robin Wen
# Date: 2015-07-09 18:37:29
# Desc: Kill slow query session.

for i in `cat mysql_slow.txt`
do
  /usr/local/mysql/bin/mysql -uroot -p'XXX' -e "kill $i"
done
当然也可以使用如下 SQL 拼接 kill 语句：

SELECT concat('kill ',id,';')
FROM information_schema.processlist
WHERE info LIKE 'XXX';
Enjoy!

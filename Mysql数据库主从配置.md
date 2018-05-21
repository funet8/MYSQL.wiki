# Mysql数据库主从配置
## 一、主库数据不变，binlog不变
1.创建同步账户，并且赋予权限：
主库操作
```
# mysql -u root -p
MariaDB [(none)]> CREATE USER 'mysql_slave'@'192.168.20.%' IDENTIFIED BY '123456';
MariaDB [(none)]> GRANT REPLICATION SLAVE , REPLICATION CLIENT ON * . * TO 'mysql_slave'@'192.168.20.%' IDENTIFIED BY '123456' WITH MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0 ;
```
2.记录主数据库偏移量
```
MariaDB [(none)]> show master status \G;
        File: mysql-bin.000005
        Position: 326
```
3.在从库中配置主从：
```
# mysql -u root -p

MariaDB [(none)]> stop slave;
MariaDB [(none)]> reset slave;
MariaDB [(none)]> change master to master_host='192.168.20.188',master_user='mysql_slave',master_password='123456',master_port=61920,master_log_file='mysql-bin.000005',master_log_pos=326;
MariaDB [(none)]> start slave; 
MariaDB [(none)]> show slave status\G
...
查看Slave_IO_Running: Yes和Slave_SQL_Running: Yes
是否是yes，如果是，则说明主从配置成功。
```


## 二、数据库在生产环境中，数据不断写入（binlog不断改变）
1.创建同步账户，并且赋予权限：
略

2.记录主数据库偏移量
```
锁表备份整个数据库，并且记录数据库偏移量：
# mysqldump -hlocalhost -uroot -p'123456' --default-character-set=utf8  --all-databases --lock-all-tables --master-data=1 >  /root/master.sql 【3分钟】
# head -n 30 /root/master.sql
记录偏移量:
CHANGE MASTER TO MASTER_LOG_FILE='mysql-bin.000386', MASTER_LOG_POS=1056082051;
```
3.将备份的sql文件传到从数据库服务器
```
# scp -P 60920 root@192.168.20.188:/root/master.sql /root/master.sql 
# /usr/bin/rsync -e 'ssh -p 60920' -ahqzt root@192.168.20.188:/root/master.sql /root/master.sql
```

4.导入备份文件master.sql到从库

```
# mysql -u zhts_lmg -p < /root/master.sql
主从配置
# mysql -u zhts_lmg -p

MariaDB [(none)]> stop slave;
MariaDB [(none)]> reset slave;
MariaDB [(none)]> change master to master_host='192.168.20.188',master_user='mysql_slave',master_password='123456',master_port=61920,master_log_file='mysql-bin.000386',master_log_pos=1056082051;
MariaDB [(none)]> start slave; 
MariaDB [(none)]> show slave status\G
```








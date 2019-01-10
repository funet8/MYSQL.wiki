#  Warning: World-writable config file ‘/etc/my.cnf’ is ignored
重启mysql报警：
```
`Warning: World-writable config` `file` `'/etc/my.cnf'` `is ignored`
```

**查看my.cnf的权限**
```
# ls -l /etc/my.cnf
rwxrwxrwx 1 root root 4878 Jul 30 11:31 /etc/my.cnf
```
权限777，任何一个用户都可以改my.cnf，存在很大的安全隐患.
```
# chmod 644 /etc/my.cnf
```
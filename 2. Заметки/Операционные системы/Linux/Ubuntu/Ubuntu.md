# Ubuntu

```sh
# список запущенных процессов
ps aux > processes.txt
ps -eo user,pid,ppid,stat,%cpu,%mem,etime,cmd --sort=pid > processes.txt

less processes.txt
pstree -ap > processes-tree.txt
```

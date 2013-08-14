> sudo !!  
作用：以sudo来执行shell，也可以按Ctrl-p，按Ctrl-a，输入sudo，回车
 
> ^foo^bar^  
作用：把上一条命令当中的foo替换成bar，等于“!!:s/foo/bar/”
 
> history | awk '{a[$2]++}END{for(i in a){print a[i] " " i}}' | sort -rn | head  
作用: 输出最常用的10条命令
 
> du -s * | sort -n | cut -f 2- | while read a; do du -hs $a; done | nl  
作用：列出当前目录下文件的大小并按大小排序
 
> ‘ALT+.’ or ‘<ESC> .’  
作用：打印出上次执行的命令的参数
 
> man ascii  
作用：显示ascii码表
 
> tail -f /path/to/file.log | sed '/^Finished: SUCCESS$/ q'  
作用：当file.log里出现Finished: SUCCESS时候就退出tail，这个命令用于实时监控并过滤log是否出现了某条记录
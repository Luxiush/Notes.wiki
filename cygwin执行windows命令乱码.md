为了避免乱码, 一般文件的编码都设为utf8. 因此cygwin终端的编码也设为了utf8. 但是windows命令输出的结果却偏偏是gbk编码.
这样cygwin在执行像ping, ipconfig等windows自带的命令时输出自然就乱码了. 

翻阅了网上的一些教程无外乎是更改cygwin终端的编码格式, 这样显然不可取. 一定有什么办法可以进行编码转换, 果然在网上找到了`iconv`命令.

试了一下:
```
$ ping 192.168.201.1 | iconv -f "gbk" -t "utf8"
正在 Ping 192.168.201.1 具有 32 字节的数据:
来自 192.168.201.1 的回复: 字节=32 时间<1ms TTL=128
来自 192.168.201.1 的回复: 字节=32 时间<1ms TTL=128
来自 192.168.201.1 的回复: 字节=32 时间<1ms TTL=128
```

确实解决了, 但是, 每次都这么敲岂不很麻烦, 于是想到了用别名`alias`.
```
function g2u()
{
    cmd="$*"
    $cmd | iconv -f "gbk" -t "utf8"
}

alias ping='g2u ping'
alias ipconfig='g2u ipconfig'
```

嗯, 顺便也学了下shell函数怎么用. ^_^! 

有点遗憾的是, 不能一次解决所有的命令. 




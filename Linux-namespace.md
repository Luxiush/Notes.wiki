## [linux namespace]( http://man7.org/linux/man-pages/man7/namespaces.7.html )
- namespace用于实现资源隔离

### 1. PID namespace 
- 用于隔离进程, 对进程进行分组管理. 

#### PID namespace的嵌套关系
- 除了最开始的PID namespace外, 每个PID namespace都会有一个父亲, 就像进程之间的父子关系一样.
- 属于同一个PID namespace的进行相互可见.
- 父PID namespace中的进程可以看见子孙PID namespace中的的所有进程. 每个进程在其所有祖先PID namespace中也会有一个PID.

#### init进程
- 一个PID namespace中第一个创建的进程, pid为1, 称为该PID namespace中的init进程. 后续在该PID namespace中新创建的进程都是该init进程的子孙.
- 如果一个PID namespace中的init进程被杀掉, 那么整个namespace中的其他进程也会被跟着杀掉. 
- init进程不可以被同一个PID namespace中的其他进程杀掉. 但是可以在父PID namespace中将子PID namespace中的init进程杀掉.
- init进程还可以用来收养该PID namespace中的孤儿进程.

#### /proc文件系统
> A /proc filesystem shows (in the /proc/[pid] directories) only processes visible in the PID namespace of the process that performed the mount, even if the /proc filesystem is viewed from processes in other namespaces.

也就是说, 如果proc文件系统是被`a进程`挂载的, 那么proc文件系统中显示的就只有`a进程`所在的PID namespace中的进程, 同时`/proc/self`显示的也是当前进程在`a进程`所在的PID namespace中的pid.

- 通常, 新建一个PID namespace后需要重新挂载/proc文件系统:
```
$ mount -t proc proc /proc
```
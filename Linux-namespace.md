## [linux namespace]( http://man7.org/linux/man-pages/man7/namespaces.7.html )
- namespace, linux内核提供的一种资源隔离和虚拟化机制, 主要用于实现容器

---
### 1. User namespace
- 用于隔离用户权限相关的资源, 例如 user IDs, group IDs, keys, capability.
- User namespace可以嵌套, 除了系统默认的的user namespace外, 其他所有的user namespace都会有一个父user namespace, 每个user namespace都可以有多个子user namespace.
- 当一个进程通过`unshare`或者`clone`创建新的user namespace时, 当前进程所属的user namespace为父, 新的user namespace为子.
- 每个其他类型的namespace都会有一个user namespace与之关联, 所以对任何namespace的操作都会受到user namespace权限的控制.
- 当一个用户创建新的user namespace时, 这个用户就是该user namespace的所有者(owner), 该用户拥有该user namespace及其子孙user namespace的的所有capability.

#### User ID 和 Group ID的映射
`/proc/[pid]/uid_map`, `/proc/[pid]/gid_map`
格式: `ID-inside-ns ID-outside-ns length`, 
例: `0 1000 500` 表示父user namespace中`1000~1500`的userID(groupID)映射到子user namespace中`0~500`的userID(groupID).


---
### 2. PID namespace 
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

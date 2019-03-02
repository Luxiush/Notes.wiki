- windows 10重装的时候经常会碰到这么个问题, 于是百度了一下, 是因为分区表的格式不对导致. 磁盘现有的分区表是MBR格式, 而系统却只能装到GPT分区格式的磁盘.

### 解决方法如下：
1. 改变U盘的引导启动方式: `在EFI系统上, Windows只能安装到GPT磁盘` 说明U盘默认使用EFI引导启动. 可以将U盘的`efi文件夹`和`bootmgr.efi文件`删掉, 让U盘默认用MBR启动. 
2. 改变磁盘的分区格式: 用`diskgenius`来新建GPT分区, 或者用系统自带的分区工具将整块磁盘重新分区.

- 总之Legacy启动模式对应MBR分区格式, UEFI启动模式对应GPT分区格式. UEFI取代Legacy, GPT取代MBR.

### More
- [UEFI与 Legacy BIOS两种启动模式详解]( https://www.cnblogs.com/sddai/p/7739567.html )
- [UEFI和Legacy及UEFI+Legacy启动的区别]( http://www.cnblogs.com/net5x/p/6850801.html )
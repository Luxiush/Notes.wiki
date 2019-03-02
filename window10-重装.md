### Windows 无法安装到这个磁盘。选中的磁盘具有MBR分区表。在 EFI 系统上，Windows 只能安装到 GPT 磁盘。
#### 原因
- u盘启动时默认使用efi引导启动，而不是常见的mbr。
- 分区表不对，通常是之前的系统用的是MBR格式的分区，然后现在想把其中一个分区格式化掉重装系统，而U盘启动时用的是efi引导，。

#### 解决方法
1. 将整块硬盘的其他分区都删掉，然后重新分区即可
2. https://wenku.baidu.com/view/6b6dfb5ef7ec4afe04a1dfb9.html

#### [名词解释](https://blog.csdn.net/dawn_after_dark/article/details/73499609)
- 


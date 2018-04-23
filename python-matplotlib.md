### python 安装 matplotlib

- 直接pip安装即可:
```
$pip install matplotlib
```

- import的时候报错:
```
In [8]: import matplotlib.pyplot as plt                                                                       
(ipython:3104): Gdk-CRITICAL **: gdk_cursor_new_for_display: assertion 'GDK_IS_DISPLAY (display)' failed   
```
<http://nfeng.cc/2016/03/28/caffe-python-gtk-error/>:
在import pyplot之前加上: `matplotlib.use("Pdf")`
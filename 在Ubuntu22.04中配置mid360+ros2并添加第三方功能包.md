:::info
**<font style="color:#DF2A3F;background-color:#FBDE28;">注意：ros2中有工作空间的概念，所以下载的文件夹是有位置要求的，具体可以参考这个视频：(</font>**

# **<font style="color:#DF2A3F;background-color:#FBDE28;">【MRobot小课堂】视觉组：Hello Mid360 (使用非讲解)</font>**
**<font style="color:#DF2A3F;background-color:#FBDE28;">)</font>**

https://www.bilibili.com/video/BV1PeHCzvEeE/?spm_id_from=333.337.search-card.all.click



:::

1、选择Ubuntu的版本：ubuntu-22.04.5-desktop-amd64。如果是在虚拟机中安装建议分配的内存至少大于8g，cpu选择至少大于4*4核，分配的磁盘大小至少200g，虚拟磁盘就够了。

2、安装ros2：有fishros的一键安装脚本

```bash
wget http://fishros.com/install -O fishros && . fishros
```

如果Ubuntu的版本正确，应该会有humble的ros2版本可以选择，选择桌面版。

脚本中的vscode，clash，微信，QQ，不是很稳定，建议去官网下载。下载命令如下：

```bash
sudo apt install ...
或者
sudo dpkg install ...
```

3.代理工具下载：

```bash
https://devpn.github.io/docs/start/ubuntu/clash/
```

4、vscode下载：

```bash
https://code.visualstudio.com/Download
```

5、去mid360的官网下载对应的软件安装包：

```bash
https://www.livoxtech.com/cn/mid-360/downloads
```

6、连接mid360：

mid360的输入电压，物理连接方式等信息参考官网手册。

如果是虚拟机下的，先关闭win系统的wifi，然后选择：虚拟机->设置-> 网络配置。将网络配置由NAT	模式换成桥接模式，然后勾选复制物理网络链接方式。在虚拟机的Ubuntu系统中点击右上角的：电源->有线连接->有线设置->添加新配置->IPV4->选择手动模式->设配地址：192.168.1.5->子网掩码：255.255.255.0即可。

找到下载好的LivoxViewer.zip 并解压,在终端中打开解压后的文件

```bash
qyb@qyb-virtual-machine:~/下载$ ls
'LivoxViewer2 for Ubuntu v2.3.0'  'LivoxViewer2 for Ubuntu v2.3.0.zip'
qyb@qyb-virtual-machine:~/下载$ cd LivoxViewer2\ for\ Ubuntu\ v2.3.0/
qyb@qyb-virtual-machine:~/下载/LivoxViewer2 for Ubuntu v2.3.0$ ls
Engine  LivoxViewer2  LivoxViewer2.sh  Manifest_NonUFSFiles_Linux.txt
qyb@qyb-virtual-machine:~/下载/LivoxViewer2 for Ubuntu v2.3.0$ ./LivoxViewer2.sh
```

如果连接正常 就能显示点云图了。点开设置查看mid360的实际ip地址，如果是新的，那么最后一位对应的是1+序列号，如果是买的二手的，注意看实际地址是什么。

7、下载mid360的ros2SDK:下载教程如下

```bash
https://github.com/Livox-SDK/Livox-SDK2
```

8、下载mid360的ros2驱动：下载教程如下

```bash
https://github.com/Livox-SDK/livox_ros_driver2
```

9、下载fast_lio_ros2：下载教程如下

```bash
https://github.com/Ericsii/FAST_LIO_ROS2
```

然后打开这个路径：

```bash
/home/qyb/ws_livox/src/livox_ros_driver2/config/MID360_config.json
```

然后修改lidar_configs的ip和第六部的ip地址保持一致，保存。然后按照视频教程或者github的教程编译，运行。

10、添加第三方功能包：添加教程如下

```bash
https://github.com/Ericsii/FAST_LIO_ROS2
```




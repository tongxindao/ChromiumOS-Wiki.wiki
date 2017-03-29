> 以下记录Chromium OS 源码同步、编译、烧至U盘并使用的过程。

### 1. 基础知识
Chromium OS相关知识，看[这里](http://blog.csdn.net/Arthur_02_13/article/category/6671328)。
### 2. 准备阶段
#### 2.1 最低配置
| 类型 | 参数 |
| :----: | :------: |
| CPU  |  双核 2.0GHz |
| 内存  | 8G |
| 宽带 | 5Mbps |
| 空白硬盘分区 | 50G |
> [测试机型](http://detail.zol.com.cn/406/405139/param.shtml)

#### 2.2 双系统
[Win7下硬盘安装Ubuntu-16.04 LTS](https://bluesmilery.github.io/blogs/1509af3a/)

Q: 如何查看分区信息以确定"(hdx,x)"内参数？

A: 简单可选下载DiskGenius查看分区信息；极客可选[DOS下查看分区](https://jingyan.baidu.com/article/ce436649f26f4f3773afd324.html)。

Q: 安装Ubuntu提示无法卸载/isolinux之类信息？

A: [排错](http://blog.csdn.net/woxiaohahaa/article/details/53944407)。

#### 2.3 科学上网
##### 2.3.1 服务端
服务器选择Ubuntu 16.04，源码编译shadowsocks-libev，官方教程看[这里](https://github.com/shadowsocks/shadowsocks-libev)，中文看[这里](https://heiybb.com/ubuntu-ss.hf)。
##### 2.3.2 客户端
全局代理设置看[这里](https://github.com/naseeihity/LearnReact/issues/7)。

Q: Shadowsocks-Qt5开机自启如何设置？

A: 看[这里](http://www.afox.cc/archives/83)。
##### 2.3.3 创建Google API
[官方教程](http://www.chromium.org/developers/how-tos/api-keys)

Q: 无权限修改 `/etc/chrome_dev.conf` ?

A: `root # mount -o remount,rw /` ，此方法同样适用登录激活时替换hosts。
### 3. 源码编译Chromium OS
#### 3.1 获取Chromium OS源码
通过 ``` sudo apt-get install git-core gitk git-gui curl ``` 安装依赖，之后配置 ``` git ```。
``` 
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```
接着，下载并配置 ``` depot_tools ```。
```
proxychain4 git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
echo "export PATH=`pwd`/depot_tools:"$PATH"" >> ~/.bashrc
echo "umask 022" >> ~/.bashrc
echo "export BOARD=x86-generic" >> ~/.bashrc
source ~/.bashrc
```
可通过 ``` cros ```、 ``` repo ``` 验证。
```
proxychain4 repo init -u https://chromium.googlesource.com/chromiumos/manifest.git --repo-url https://chromium.googlesource.com/external/repo.git
proxychain4 repo sync
```
记得在需要使用代理时在命令前 ``` proxychain4 ```。
关于Git与Repo的基础知识可以看[这里](http://www.cnblogs.com/angeldevil/p/3238470.html)。
#### 3.2 创建[Chroot](https://www.ibm.com/developerworks/cn/linux/l-cn-chroot/)
##### 3.2.1 配置 ``` sudo ```
如果不想每次启动新终端都重新输入密码，在配置文件中禁止 ``` tty_tickets ``` 即可，但此举使得所有进程都使用同一个sudo任务，具体参看[跨终端sudo](https://wiki.archlinux.org/index.php/Sudo_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)#.E8.B7.A8.E7.BB.88.E7.AB.AFsudo)。
##### 3.2.2 使用 ``` cros_sdk ``` 创建 ``` chroot ```
Q: ``` ImportError: No module named pkg_resources ```

A: ``` sudo apt install python-pip ```

Q: ``` Failure: Server presented certificate that does not match host www.googleapis.com / ERROR:(Note bash sometimes misreports "command not found" as exit code 1 instead of 127) ```

A: hosts文件的问题，恢复原有hosts内容即可，具体参看[这里](https://bugs.chromium.org/p/chromium/issues/detail?id=465000)。

Note: 如果您需要删除Chroot，请使用 ``` cros_sdk --delete ``` 正确删除它。
#### 3.3 构建所有包
首先，在 ``` Chroot ``` 内键入 ``` export BOARD=x86-generic ```，使用 ``` ./build_packages --board=${BOARD} ``` 构建软件包，请耐心等待。
#### 3.4 构建测试镜像
若上述操作成功，使用以下命令构建测试类型镜像并关闭开机验证，这样即可自由修改root文件系统内容。如果构建的是 ``` test ``` 这种类型的镜像，当使用SSH登陆装载此镜像的虚拟机时，密码统一为"test0000"。
``` ./build_image --board=${BOARD} --noenable_rootfs_verification test ```
#### 3.5 将镜像转换为虚拟机镜像并运行
键入 ``` sudo apt-get install qemu-kvm ``` 在Ubuntu上安装虚拟机。然后在BIOS中启用本地虚拟化 ``` sudo kvm-ok ``` ，出现下面信息表示本地虚拟机已开启。
```
INFO: /dev/kvm exists
KVM acceleration can be used
```
虚拟机基础操作命名示例：

 - 启动虚拟机（带图形界面）
``` $ ./bin/cros_start_vm --image_path=../build/images/${BOARD}/latest/chromiumos_qemu_image.bin ```
 - 启动虚拟机（不带图形界面）
``` $ ./bin/cros_start_vm --no_graphics --image_path=../build/images/${BOARD}/latest/chromiumos_qemu_image.bin ```
 - 关闭虚拟机
``` $ ./bin/cros_stop_vm --kvm_pid /tmp/kvm.1234.pid ```
#### 3.6 设置SSH访问测试镜像
从宿主机到虚拟机，SSH默认情况如下，密码为"test0000"，但可以自定义设置访问端口，``` test ``` 类型镜像下虚拟机密码貌似不能改。
``` ssh root@localhost -p 9222 -o StrictHostKeyChecking=no ```
VNC登陆信息为 ``` 127.0.0.1:5900 ```
### 4. 自定义开机动画
Chromium OS 开机动画实际上是由18张png图构成，只需替换即可，我们在Chroot下创建一个分支并在此分支下创建更改。
#### 4.1 创建更改的新本地分支
```
repo start change-assets .
(cr) (change-assets) demo ~/trunk/src/scripts $
```
其中，repo start 参数如下：
```
repo start <BRANCH_NAME> [<PROJECT_LIST>]
<BRANCH_NAME> 参数应该提供一个更改的简短说明给你正在尝试建立的项目。如果你不知道，那就考虑使用默认名称。
<PROJECT_LIST> 指定将要参与这个主题分支的项目。
注意："." 是指当前工作目录下的项目的简写。
```
#### 4.2 使用cros_workon修改包并替换图像
##### 4.2.1 找出ebuild映射目录
``` cros_workon ``` 工具可以帮助我们了解ebuild映射关系。可使用以下命令查看ebuild和目录的完整列表，确定之前已在Chroot里设置 ``` BOARD ```：
```cros_workon info --board=${BOARD} --all ```
如果想了解哪些ebuild使用特定目录中的源代码，可以使用grep查找它们。例如：
```cros_workon info --board = $ {BOARD} --all | grep chromeos-base/chromiumos-assets ```
返回以下输出：
```chromeos-base/chromiumos-assets chromiumos/platform/chromiumos-assets src/platform/chromiumos-assets ```
这将告诉您以下信息：
```
ebuild的名称是： chromeos-base/chromiumos-assets
服务器上git仓库的路径为： chromiumos/platform/chromiumos-assets
您系统上源代码的路径是： src/platform/chromiumos-assets
```

```
关于ebuild的知识看[这里](http://www.voidcn.com/tag/ebuild)
关于Gentoo的知识看[这里](http://www.voidcn.com/blog/aceking10/cata/1751275/list-1.html)
```

##### 4.2.2 替换 ``` ${PACKAGE_NAME} ``` 下图片
在Chroot下键入 ``` cros_workon --board=${BOARD} start ${PACKAGE_NAME} ``` ，将 ``` ${PACKAGE_NAME} ``` 替换成需要变更的软件包名称，我们这里改为 ``` chromeos-base/chromiumos-assets ```	从chroot外部运行以下命令 ``` proxychain4 repo sync ``` 同步源码（这一步表示还不是很懂）
之后在Chroot内git clone与原开机动画尺寸、格式相同的图片并覆盖原有图片，重启虚拟机后即可发现改变。
#### 4.3 利用 ``` cros deploy ``` 将修改的包部署到运行的虚拟机
``` cros deploy 127.0.0.1:9222 chromeos-base/chromiumos-assets ```
> 注：
1. ``` cros deploy ``` 设置要生效首先虚拟机得开启
2. ``` cros deploy ``` 后需要重启虚拟机才能生效

### 5. 烧录
#### 5.1 将.bin烧至U盘
键入 ``` sudo fdisk -l ``` 查看插入U盘所在区域，然后使用 ``` cros flash usb:///dev/sdd ~/chromiumos/src/build/images/x86-generic/latest/chromiumos_test_image.bin ``` 烧录编译的系统到U盘
#### 5.2 修改分区
如果要使用自定义大小容量的分区构建镜像，请考虑在 ``` build_library/legacy_disk_layout.json ``` 中添加新的磁盘布局或使用 ``` adjust_part ```。请参阅下面的帮助，
```
adjust_part ='STATE：1G' ---- 将1GB添加到状态分区
adjust_part ='ROOT-A：-1G' ---- 从主rootfs分区中删除1GB
adjust_part ='STATE：= 1G' --- 设置状态分区为1GB
```

这里键入 ``` ./build_image --board=${BOARD} --noenable_rootfs_verification test --adjust_part='STATE:+10G' ```，这样我们的Chromium OS用户空间便增加10G，如果使用默认设置你会发现用户空间容量不足（约140MB）。
### 6. 后记
目前仍然存问题
>通过U盘引导进入系统后在Chromebook上使用时，触摸板不能用。但在其他测试机上无问题。

1. [Linux系统安装——Ubuntu16.04+Windows7双系统](https://bluesmilery.github.io/blogs/1509af3a/)
2. [shadowsocks-libev官方教程](https://github.com/shadowsocks/shadowsocks-libev)
3. [Ubuntu下实现全局翻墙的配置过程](https://github.com/naseeihity/LearnReact/issues/7)
4. [Chroumium OS developer guide](https://www.chromium.org/chromium-os/developer-guide)
5. [How to create Google API](http://www.chromium.org/developers/how-tos/api-keys)
6. [跨终端sudo](https://wiki.archlinux.org/index.php/Sudo_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)#.E8.B7.A8.E7.BB.88.E7.AB.AFsudo)
7. [How to use cros deploy](https://www.chromium.org/chromium-os/build/cros-deploy)
8. [Build Chromium for Chromium OS and Deploy to realdevice](https://github.com/ds-hwang/wiki/wiki/Build-Chromium-for-Chromium-OS-and-Deploy-to-real-device)
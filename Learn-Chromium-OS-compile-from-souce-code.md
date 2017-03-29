## Introduction
> Hardware & Broadband

| Type | Hardware |
| :----: | :------: |
| CPU  |  Quad-Core 2.5GHz |
| RAM  | 8G |
| Broadband | 50Mbps |
| Hard Driver Space | 120G |

## 0. Connectivity, tools & infrastructure readiness

### 0.1 Dual System
 - Create a logical partition of at least 20G
 - Download [ubuntu-16.04-desktop-amd64.iso](http://releases.ubuntu.com/16.04/ubuntu-16.04-desktop-amd64.iso)
 - Decompress ubuntu-16.04-desktop-amd64.iso and extract "ubuntu-16.04-desktop-amd64.iso\casper\vmlinuz.efi"、"ubuntu-16.04-desktop-amd64.iso\casper\initrd.lz"、"ubuntu-16.04-desktop-amd64.iso\.disk\" to "G:\"
 - Download EasyBCD,go to the "Add Entry",select "NeoGrub",and then select "Configuration" from the drop-dowm menu,after the script will open the "menu.lst" file.Copy the following code to save and exit."hd(1,6)" means the first piece of hard disk,the sixth partition,download DiskGenius show hard disk information.

	```
	title Install Ubuntu 16.04
	root (hd1,6)
	kernel (hd1,6)/vmlinuz.efi boot=casper iso-scan/filename=/ubuntu-16.04-desktop-amd64.iso ro quiet splash locale=zh_CN.UTF-8
	initrd (hd1,6)/initrd.lz
	```

 - Reboot.Into the ubuntu installation interface, remember to enter the terminal first, enter ``` sudo umount -l /isodevice ``` and follow the instructions to install the ubuntu step by step
 - Reboot and enter Windows.Open easybcd,
delete the previous configuration.Go to the “Add Entry,” select “Linux,” and then select “GRUB2” from the drop-down menu. Give it a descriptive name if you so desire and click the Add Entry button when you’re done.
 - All Done!

### 0.2 Ubuntu Server build shadowsocks-libev from source code
 - Depends on the installation

		$ sudo apt-get update
		$ sudo apt-get install --no-install-recommends gettext build-essential autoconf automake libtool gawk debhelper dh-systemd init-system-helpers pkg-config asciidoc xmlto libpcre3-dev libev-dev libudns-dev dh-autoreconf libmbedtls-dev libsodium-dev apg
		$ export LIBSODIUM_VER=1.0.11
		$ export MBEDTLS_VER=2.4.0
		$ wget https://github.com/jedisct1/libsodium/releases/download/1.0.11/libsodium-$LIBSODIUM_VER.tar.gz
		$ tar xvf libsodium-$LIBSODIUM_VER.tar.gz
		$ pushd libsodium-$LIBSODIUM_VER
		$ ./configure --prefix=/usr && make
		$ sudo make install
		$ popd
		$ wget https://tls.mbed.org/download/mbedtls-$MBEDTLS_VER-gpl.tgz
		$ tar xvf mbedtls-$MBEDTLS_VER-gpl.tgz
		$ pushd mbedtls-$MBEDTLS_VER
		$ make SHARED=1 CFLAGS=-fPIC
		$ sudo make DESTDIR=/usr install
		$ popd
		$ sudo ldconfig

 - Compiled from source code

		$ cd /usr/local/src
		$ rm *shadowsocks-libev*.{deb,changes}
		$ git clone https://github.com/shadowsocks/shadowsocks-libev.git --recursive
		$ cd shadowsocks-libev
		$ ./autogen.sh
		$ dpkg-buildpackage -b -us -uc -i -d
		$ cd ..
		$ dpkg -i *shadowsocks-libev*.deb

 - Edit the configuration file

		$ sudo vim /etc/shadowsocks-libev/config.json	
		
		{
		    "server": "0.0.0.0",
		    "server_port": 1234,
		    "local_address": "127.0.0.1",
		    "local_port": 1080,
		    "password": "your password",
		    "timeout": 300,
		    "method":"aes-256-cfb",
		    "fast_open": true
		}
		
 - Test、Set to boot、update

		$ s-server -c /etc/shadowsocks-libev/config.json
		$ systemctl start shadowsocks-libev
		$ systemctl enable shadowsocks-libev
		$ cd /usr/local/src
		$ rm *shadowsocks-libev*.{deb,changes}
		$ cd shadowsocks-libev
		$ git pull
		$ git submodule update --init --recursive || (git submodule deinit -f .; git submodule init; git submodule update --recursive)
		$ sudo apt-get update
		$ sudo apt-get install --no-install-recommends gettext build-essential autoconf automake libtool gawk debhelper dh-systemd init-system-helpers pkg-config asciidoc xmlto libpcre3-dev libev-dev libudns-dev dh-autoreconf libmbedtls-dev libsodium-dev apg
		$ ./autogen.sh
		$ dpkg-buildpackage -b -us -uc -i -d
		$ cd ..
		$ dpkg -i *shadowsocks-libev*.deb
		$ systemctl restart shadowsocks-libev

### 0.3 Configure shadowsocks client
 - Install Shadowsocks-Qt5

		$ sudo add-apt-repository ppa:hzwhuang/ss-qt5
		$ sudo apt-get update
		$ sudo apt-get install shadowsocks-qt5

 - Socks5 change http

	Shadowsocks use socks5 protocol, and the terminal a lot of tools currently only support http and https and other protocols, so we set the terminal Shadowsocks idea is to socks5 protocol into http protocol, and then set the terminal can be.

		$ sudo apt-get install polipo

	Open the configuration file, set ParentProxy for Shadowsocks, usually the local Shadowsocks address is as follows:

		$ sudo vim /etc/polipo/config

		# Uncomment this if you want to use a parent SOCKS
		proxy:socksParentProxy = "localhost:1080"
		socksProxyType = socks5

- Set the global proxy

		$ echo "export http_proxy=http://localhost:8123" >> ~/.bashrc

- Verify that the agent was successful

		$ curl ip.gs

- Proxychains

	Through Proxychains to achieve according to the circumstances to choose whether to hang the agent

		$ git clone https://github.com/rofl0r/proxychains-ng.git
		$ cd proxychains-ng
		$ ./configure
		$ make && make install
		$ cp ./src/proxychains.conf /etc/proxychains.conf
		$ cd .. && rm -rf proxychains-ng


	Edit the proxychains configuration file. 

		$ vim /etc/proxychains.conf

	Change socks4 127.0.0.1 9095 to sock5

		socks5 127.0.0.1 1080

	In the need to proxy the command before the proxychains4, such as:

		$ proxychains4 curl www.google.com
		

## 1. Get Chromium OS code and start building

### 1.1 Setup the development environment 

 - Get Chromium OS code and syncing repo

		$ sudo apt-get install git-core gitk git-gui 
		$ git config --global user.email demo@example.com
		$ git config --global user.name demo
		$ proxychain4 git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
		$ echo "export PATH=`pwd`/depot_tools:"$PATH"" >> ~/.bashrc && umask 022 && echo "export BOARD=x86-generic" >> ~/.bashrc && source ~/.bashrc
		$ proxychain4 repo init -u https://chromium.googlesource.com/chromiumos/manifest.git --repo-url https://chromium.googlesource.com/external/repo.git
		$ proxychain4 repo sync

 - Create Google API keys and creating chroot

	[Create Google API](http://www.chromium.org/developers/how-tos/api-keys). 

	Q: readonly file `/etc/chrome_dev.conf` ?

	A: ``` root # mount -o remount,rw / ``` ,You can also use this method to replace the hosts file when logging in.

 - create chroot

		$ proxychain4 cros_sdk

 - Adjust your sudoers configuration
        
		sudo visudo 
         
		Defaults !tty_tickets 
		Defaults timestamp_timeout=180
            
	Q: ImportError: No module named pkg_resources
	
	A: ``` sudo apt install python-pip ```
		
	Q: ``` Failure: Server presented certificate that does not match host www.googleapis.com / ERROR:(Note bash sometimes misreports "command not found" as exit code 1 instead of 127) ```

	A: [Restore the hosts file](https://bugs.chromium.org/p/chromium/issues/detail?id=465000)
		
	Q: How to modify the Google API in the configuration file？
		
	A: Enter the following command： 
	``` root # mount -o remount,rw / ```
	``` root # vi /etc/chrome_dev.conf ```

### 1.2 Set board=x86-generic and start building all packages

	(cr) ((0870b3c...)) demo ~/trunk/src/scripts $ export BOARD=x86-generic
	(cr) ((0870b3c...)) demo ~/trunk/src/scripts $ ./setup_board --board=${BOARD}
	(cr) ((0870b3c...)) demo ~/trunk/src/scripts $ ./build_packages --board=${BOARD}

### 1.3 Build a test image 

If building a test image, the password set using set_shared_user_password.sh will be ignored and "test0000" will be the password instead.

	(cr) ((0870b3c...)) demo ~/trunk/src/scripts $ ./build_image --board=${BOARD} --noenable_rootfs_verification test 
	
### 1.4 Convert the image to kvm virtual machine images and run it on local machine

Install the kvm virtual machine and verify it.

	$ sudo apt-get install qemu-kvm
	$ sudo kvm-ok

	INFO: /dev/kvm exists
	KVM acceleration can be used

### 1.5 Setup SSH access to test image (from host to vm)

	(cr) ((0870b3c...)) demo ~/trunk/src/scripts $ ./bin/cros_start_vm --image_path=../build/images/${BOARD}/latest/chromiumos_qemu_image.bin
	(cr) ((0870b3c...)) demo ~/trunk/src/scripts $ ssh root@localhost -p 9222 -o StrictHostKeyChecking=no 

## 2. Able to run "Flint OS" on kvm

### 2.1 Identify the relevant package that is responsible for the boot animation

	(cr) demo ~/trunk/src/scripts $ cros_workon info --board = ${BOARD} --all | grep chromeos-base/chromiumos-assets

This will return the following output:

	chromeos-base/chromiumos-assets chromiumos/platform/chromiumos-assets src/platform/chromiumos-assets

This tells you the following information:

 - The name of the ebuild is chromeos-base/chromiumos-assets

 - The path to the git repository on the server is chromiumos/platform/chromiumos-assets

 - The path to the source code on your system is src/platform/chromiumos-assets

### 2.2 Create a new local branch of your changes
	
"." is a convenient shorthand for the items in the current working directory.

	(cr) demo ~/trunk/src/scripts $ repo start change-assets .
	(cr) (change-assets) demo ~/trunk/src/scripts $


	(cr) (change-assets) demo ~/trunk/src/scripts $ cros_workon_make --board=${BOARD} ${PACKAGE_NAME}

This will build your package inside your source directory.  Change a single file, and it will rebuild only that file and re-link.install the changes you made by using :

	(cr) (change-assets) demo ~/trunk/src/scripts $ cros_workon_make --board=${BOARD} ${PACKAGE_NAME} --install

### 2.3 Utilise cros_workon to modify the package and replace the images

	(cr) (change-assets) demo ~/trunk/src/scripts $ cros_workon --board=${BOARD} start chromeos-base/chromiumos-assets
	(cr) (change-assets) demo ~/ $ git clone https://git.flintos.xyz/external/flintos_boot_splash.git
	(cr) (change-assets) demo ~/trunk/src/scripts $ cp -rf ~/flintos_boot_splash/chromiumos-assets/* ../src/platform/chromiumos-assets/

replace the images from flintos_boot_splash.

### 2.4 Utilise cros_deploy to deploy your modified package to the running vm

	(cr) (change-assets) demo ~/trunk/src/scripts $ cros deploy 127.0.0.1:9222 chromeos-base/chromiumos-assets ```
	
Note:
	
	1. After the virtual machine is turned on, cros_deploy can start working.
	
	2. Restart the virtual machine, the settings take effect. 
    
	Q: If the disk space is not enough, how to do？

	A: ./build_image --board=${BOARD} --noenable_rootfs_verification test --adjust_part='STATE：+10G'
    
## Reference
   
1. [How to build a dual system](https://bluesmilery.github.io/blogs/1509af3a/)
2. [Build shadowsocks-libev from source code](https://github.com/shadowsocks/shadowsocks-libev)
3. [Ubuntu under the realization of the global agent configuration process](https://github.com/naseeihity/LearnReact/issues/7)
4. [Chroumium OS developer guide](https://www.chromium.org/chromium-os/developer-guide)
5. [How to create Google API](http://www.chromium.org/developers/how-tos/api-keys)
6. [Cross-terminal sudo](https://wiki.archlinux.org/index.php/Sudo_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)#.E8.B7.A8.E7.BB.88.E7.AB.AFsudo)
7. [How to use cros deploy](https://www.chromium.org/chromium-os/build/cros-deploy)
8. [Build Chromium for Chromium OS and Deploy to realdevice](https://github.com/ds-hwang/wiki/wiki/Build-Chromium-for-Chromium-OS-and-Deploy-to-real-device)
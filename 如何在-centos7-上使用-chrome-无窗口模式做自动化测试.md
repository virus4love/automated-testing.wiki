本文以新安装的 centos7 为例。

## 在虚拟机（vmware 或者 virtualbox）上安装迷你 centos
点击 http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1611.iso
下载 centos 迷你镜像文件。

安装过程中记得创建新普通用户 demo 。

## 安装 chrome（root 用户）
1. 到 chrome 官网 https://www.google.com/chrome/browser/desktop/index.html 下载 **64 bit .rpm (For Fedora/openSUSE)**， 把下载的 **google-chrome-stable_current_x86_64.rpm** 拷贝到 centos **/tmp/** 目录下。
2. 更新 centos
```bash
yum update
```
3. 安装 chrome
```bash
yum install ./google-chrome-stable_current_x86_64.rpm
```

## 安装其他必要软件（root 用户）
```bash
yum install mesa-libOSMesa-devel gnu-free-sans-fonts wqy-zenhei-fonts
ln -s /usr/lib64/libOSMesa.so.8 /opt/google/chrome/libosmesa.so
```

## 测试 chrome 截图功能（普通用户）
```sh
google-chrome --headless --enable-logging --v=1 --disable-gpu --screenshot --window-size=1024,768 https://www.baidu.com/
```
运行完会产生截图文件 **screenshot.png**，现在便可使用 selenium 调用无窗口模式
chrome 做测试了。


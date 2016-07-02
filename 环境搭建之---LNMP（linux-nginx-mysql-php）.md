## 准备工作
　　由于大多数办公环境都是在windows操作系统之下，以window10为例，搭建LNMP环境。   
<p>　　首先，选择一个虚拟机，主要有VirtualBox、VMvware Workstation、Virtual PC等，本文以VirtualBox为例。然后选择一个Linux操作系统，主要有redHat、Fedora、centOS和Debian、ubuntu、Mint，前三个为rehat系，后三个为debian系。此外还有Slackware、Gentoo等，本文选择debian系的ubuntu为例。</p>
　　VirtualBox下载地址：[http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html "VirtualBox")  
　　ubuntu下载地址：[http://www.ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop "ubuntu")  
　　
## 安装VirtualBox
　　安装VirtualBox比较简单，完全图形界面安装。安装完成之后启动VirtualBOx。

## 安装ubuntu
　　在VirtualBox界面上点击新建，选择已经下载好的ubuntu镜像文件进行安装。安装过程中创建用户及密码，同时设置root密码。这里安装时间较长，耐心等待。
　　安装完成之后，尽力命令窗口（ctrl+alt+f2），更新ubuntu

    apt-get update
    apt-get upgrade

## 安装nginx
　　ubuntu非常友好，Ubuntu团队在默认库里提供了一个Nginx包。因此，可以直接使用下面命令安装：  

    sudo apt-get update  
    sodo apt-get nginx istall

　　nginx启动命令：

    sudo service nginx start

　　nginx关闭命令：

    sudo service nginx stop

　　nginx重启命令：

    sudo service nginx restart

## php和mysql安装


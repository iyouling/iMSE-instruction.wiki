## 1.物料
* 阿里云
* Linux
* Centos7.7
* PHP 7.4
* Nginx 1.16
* Redis-cli 5.0.7
* git 1.8.3.1
* composer
* node 6.17.1
* npm 3.10
* bower

## 2.步骤
1. 查看内核和系统
* 查看内核 `cat /proc/version`
* > Linux version 3.10.0-1062.9.1.el7.x86_64 (mockbuild@kbuilder.bsys.centos.org) (gcc version 4.8.5 20150623 (Red Hat 4.8.5-39) (GCC) ) #1 SMP Fri Dec 6 15:49:49 UTC 2019
* 查看系统 `cat /etc/issue`
* > Kernel
* 查看centos版本 `cat /etc/redhat-release`
* > CentOS Linux release 7.7.1908 (Core)

2. yum更新remi源安装php 7.4
* `yum install epel-release`
* > Installed: epel-release.noarch 0:7-12
* `yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm`
* > Installed: remi-release.noarch 0:7.7-2.el7.remi
* `yum install yum-utils`
* > Installed: yum-utils.noarch 0:1.1.31-52.el7
* 列出php相关的版本源 `yum repolist all | grep php`
* > remi-php74
* 配置yum `yum-config-manager --enable remi-php74`
* > mirrorlist = http://cdn.remirepo.net/enterprise/7/php74/mirror
* yum更新 `yum update`
* > Updated: ...
* yum安装编译软件 `yum install gcc automake autoconf libtool make`
* > Installed:
  autoconf.noarch 0:2.69-11.el7     automake.noarch 0:1.13.4-3.el7   gcc.x86_64 0:4.8.5-39.el7  
  libtool.x86_64 0:2.4.2-22.el7_3


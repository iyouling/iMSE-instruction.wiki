## 1.物料
* 阿里云
* Linux
* Centos7.7
* PHP 7.4
* Swoole 4.4.15
* Nginx 1.16
* Redis-cli 5.0.7
* Imagick 6.7.8
* git 1.8.3.1
* composer 1.9.3
* docker 19.03.6
* docker-compose 1.17.1
* node 12.14.1
* npm 6.13.4
* bower 1.8.8
* ab 2.3

## 2.步骤
### 1. 查看内核和系统
* 查看内核 `cat /proc/version`
  > Linux version 3.10.0-1062.9.1.el7.x86_64 (mockbuild@kbuilder.bsys.centos.org) (gcc version 4.8.5 20150623 (Red Hat 4.8.5-39) (GCC) ) #1 SMP Fri Dec 6 15:49:49 UTC 2019
* 查看系统 `cat /etc/issue`
  > Kernel
* 查看centos版本 `cat /etc/redhat-release`
  > CentOS Linux release 7.7.1908 (Core)

### 2. yum更新remi源安装php7.4及扩展
* `yum install epel-release`
  > Installed: epel-release.noarch 0:7-12
* `yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm`
  > Installed: remi-release.noarch 0:7.7-2.el7.remi
* `yum install yum-utils`
  > Installed: yum-utils.noarch 0:1.1.31-52.el7
* 列出php相关的版本源 `yum repolist all | grep php`
  > remi-php74
* 配置yum `yum-config-manager --enable remi-php74`
  > mirrorlist = http://cdn.remirepo.net/enterprise/7/php74/mirror
* yum更新 `yum update`
  > Updated: ...
* yum安装编译软件 `yum install gcc automake autoconf libtool make`
  > Installed: autoconf.noarch 0:2.69-11.el7  automake.noarch 0:1.13.4-3.el7  gcc.x86_64 0:4.8.5-39.el7  libtool.x86_64 0:2.4.2-22.el7_3
* yum安装php及相关软件和扩展 `yum install php  php-cli php-fpm php-mysqlnd php-zip php-devel php-gd php-mcrypt php-mbstring php-curl php-xml php-pear php-bcmath php-json php-opcache php-pdo php-pecl-crypto php-pecl-mcrypt php-pecl-geoip php-recode php-snmp php-soap php-zstd`
  > Installed size: 145 M
* 更新pecl通道 `pecl channel-update pecl.php.net`
  > Update of Channel "pecl.php.net" succeeded
* 查看php版本 `php -v`
  > PHP 7.4.3 (cli)
* 启动php-fpm `systemctl start php-fpm`
* 设为开机自启 `systemctl enable php-fpm`

### 3. 安装php其他扩展
3.1 安装lzf压缩算法扩展
* `pecl install lzf`
* 配置 `vi /etc/php.d/30-lzf.ini` 添加 `extension=lzf`

3.2 安装igbinary序列化扩展
* `pecl install igbinary`
* 配置 `vi /etc/php.d/30-igbinary.ini` 添加 `extension=igbinary`

3.3 安装Imagick图像处理扩展
* 安装Imagick `yum install ImageMagick ImageMagick-devel ImageMagick-perl`
  > Installed: ImageMagick.x86_64 0:6.7.8.9-18.el7  ImageMagick-devel.x86_64 0:6.7.8.9-18.el7  ImageMagick-perl.x86_64 0:6.7.8.9-18.el7
* 查看Imagick版本 `convert --version`
  > Version: ImageMagick 6.7.8-9 2019-08-08 Q16 http://www.imagemagick.org
* 安装Imagick扩展 `pecl install imagick`
  > You should add "extension=imagick.so" to php.ini
* 配置 `vi /etc/php.d/30-imagick.ini` 添加 `extension=imagick`

3.4 安装Redis扩展
* `yum --enablerepo=remi install redis`
* 修改redis.ini守护进程 `vim /etc/redis.conf` 修改136行 `daemonize yes`
* 查看redis版本号 `rpm -qa |grep redis`
  > redis-5.0.7-1.el7.remi.x86_64
* 启动redis `systemctl start redis`
* 设为开机自启 `systemctl enable redis`
* 设置密码 `redis-cli` `config set requirepass xxx`
* php官网下载redis扩展页面 http://pecl.php.net/package/redis
* 根据信息下载最新稳定版 `cd /home` `wget http://pecl.php.net/get/redis-5.1.1.tgz`
* 编译安装phpredis扩展库
```
tar -xzvf redis-5.1.1.tgz
cd redis-5.1.1
/usr/bin/phpize
./configure --with-php-config=/usr/bin/php-config
make && make install
```
* 配置 `vi /etc/php.d/30-redis.ini` 添加 `extension=redis`

3.5 安装Swoole扩展
* `pecl install swoole`
* 询问是否开启，全部选择y回车
* 配置 `vi /etc/php.d/30-swoole.ini` 添加 `extension=swoole`
* 查看版本 `php --ri swoole`
  > Version => 4.4.15

### 4. 安装Nginx
* `yum install nginx`
  > nginx version: nginx/1.16.1
* 启动nginx `systemctl start nginx`
* 设为开机自启 `systemctl enable nginx`

### 5. 安装composer
* 安装mcrypt扩展时需要系统先安装相关的库 `yum install libmcrypt libmcrypt-devel`
* `cd /home` `curl -sS https://getcomposer.org/installer | php`
* `mv composer.phar /usr/local/bin/composer`
  > Composer version 1.9.3 2020-02-04 12:58:49

### 6. 安装docker
* 安装需要的软件包 `yum install device-mapper-persistent-data lvm2`
* 设置yum源 `yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`
* 清空yum缓存 `yum makecache`
* 查看docker版本 `yum list docker-ce --showduplicates|sort -r`
* 选择最新稳定版，版本号介于:和-之间，如3:19.03.6-3.el7，版本号为19.03.6
* 安装docker `yum install docker-ce-19.03.6`
* 启动docker `systemctl start docker`
* 查看状态 `systemctl status docker`
* 设为开机自启 `systemctl enable docker`
* 配置国内镜像 `vi /etc/docker/daemon.json` 添加以下代码
```
{
"registry-mirrors": ["http://hub-mirror.c.163.com"]
}
```
* 重启服务 `systemctl restart docker`

### 7. 安装docker compose
* 根据系统版本下载
```
curl -L https://github.com/docker/compose/releases/download/1.17.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
```
* `chmod +x /usr/local/bin/docker-compose`
* 查看docker版本 `docker-compose version`

### 8. 安装git
* `yum install git`

### 9. 安装nodejs+npm+bower
* 安装nodejs+npm
```
cd /home
wget https://nodejs.org/dist/v12.14.1/node-v12.14.1-linux-x64.tar.xz
tar xf node-v12.14.1-linux-x64.tar.xz
ln -s /home/node-v12.14.1-linux-x64/bin/node /usr/local/bin
ln -s /home/node-v12.14.1-linux-x64/bin/npm /usr/local/bin
```
* 安装bower `npm install -g bower`
* 软连接 `ln -s /home/node-v12.14.1-linux-x64/bin/bower /usr/local/bin`
* 安装jquery插件 `bower install jquery --allow-root`
* 更新插件 `bower update jquery --allow-root`
* 卸载插件 `bower uninstall jquery --allow-root`

### 10. 安装ab压测工具
* 安装ab压力测试工具 `yum -y install httpd-tools Centos`
* 使用说明 `ab -n 请求数 -c 并发数 -k 保持连接`

### 11. 安装Fastadmin-tp6
11.1 命令行安装
* 新建文件夹 `mkdir /data && cd /data`
* 克隆FastAdmin-TP6(已更名为yfcmf-tp6)到你本地 `git clone https://gitee.com/nymondo/yfcmf-tp6`
* 目录改名 `mv yfcmf-tp6 myapp`
* 进入目录 `cd myapp`
* 下载前端插件依赖包 `bower install --allow-root`
* 下载PHP依赖包 `composer install`
* 如果composer install失败，请尝试在命令行进行切换配置到国内源，命令如下
`composer config -g repo.packagist composer https://packagist.laravel-china.org`

11.2 配置nginx
* 编辑nginx的默认配置文件 `vim /etc/nginx/nginx.conf`
* 将server部分注释，以支持conf.d内配置文件正常使用
```
...
include /etc/nginx/conf.d/*.conf;

    #server {
    #    listen       80 default_server;
    #    listen       [::]:80 default_server;
    #    server_name  _;
    #    root         /usr/share/nginx/html;

        # Load configuration files for the default server block.
     #   include /etc/nginx/default.d/*.conf;

     #   location / {
     #   }

      #  error_page 404 /404.html;
      #      location = /40x.html {
      #  }

      #  error_page 500 502 503 504 /50x.html;
      #      location = /50x.html {
      #  }
    #}
...
```

* 新建虚拟主机配置文件 `vim /etc/nginx/conf.d/myapp.conf`
* 添加虚拟主机并绑定到/data/myapp/public目录
```
server
{
         listen 80;
         server_name www.myapp.cn api.myapp.cn myapp.cn;
         root /data/myapp/public/;
         location / {
                index index.html index.htm index.php;
                if (!-e $request_filename) {
                    rewrite  ^(.*)$  /index.php?s=/$1  last;
                    break;
                }
         }

         location ~ [^/]\.php(/|$)
         {
            try_files $uri =404;
            fastcgi_pass 127.0.0.1:9000;
            fastcgi_split_path_info  ^((?U).+\.php)(/?.+)$;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            fastcgi_param  PATH_INFO  $fastcgi_path_info;
            fastcgi_param  PATH_TRANSLATED  $document_root$fastcgi_path_info;
            include        fastcgi_params;
         }
         location ~ .*\.(gif|jpg|jpeg|png|bmp|swf)$
         {
             expires   30d;
         }
         location ~ .*\.(js|css)?$
         {
             expires   12h;
         }
}
```
* 重启nginx `systemctl restart nginx`

11.3 调试网站
* 阿里云解析域名www.myapp.cn到服务器IP地址
* 设置目录可写权限
```
chmod 777 -R /data/myapp/runtime
chmod 777 -R /data/myapp/config
chmod 777 -R /data/myapp/public
chmod 777 -R /data/myapp/addons
chmod 777 -R /data/myapp/app
```
* 编辑配置文件 `mv .env.example .env` 修改APP_DEBUG=true
* 访问域名，一键创建数据库并导入数据

11.4 安装SSL域名证书
* 阿里云申请免费SSL证书，下载nginx证书
* 新建目录/etc/nginx/cert/myapp，上传证书到此目录
* 修改/etc/nginx/conf.d/myapp.conf
```
...
  listen 80;
  listen 443 ssl;
  server_name www.myapp.cn api.myapp.cn myapp.cn;
  ssl_certificate cert/myapp/www.myapp.cn.pem;
  ssl_certificate_key cert/myapp/www.myapp.cn.key;
  ssl_session_timeout 5m;
  ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
  ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:HIGH:!aNULL:!MD5:!RC4:!DHE;
  ssl_prefer_server_ciphers on;
  root /data/myapp/public/;
...
```
* 重启nginx `systemctl restart nginx`

### 12. 部分操作过程截图
![1-1](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-1.png)
![1-2](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-2.png)
![1-3](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-3.png)
![1-4](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-4.png)
![1-5](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-5.png)
![1-6](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-6.png)
![1-7](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-7.png)
![1-8](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-8.png)
![1-9](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-9.png)
![1-10](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-10.png)
![1-11](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-11.png)
![1-12](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-12.png)
![1-13](https://imse-1255691551.cos.ap-shanghai.myqcloud.com/iMSE-wiki/1-13.png)

# 3. linux系统的系统分区用途如下
* / 根目录，存放系统文件，并且挂载所有的文件系统
* /home用户主目录
* /usr软件以及依赖库文件夹
* /tmp临时文件
* /opt自定义软件安装文件夹
* /proc内存虚拟映射
* /boot启动文件文件夹

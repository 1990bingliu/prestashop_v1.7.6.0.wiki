## 搭建Prestashop

### 安装环境要求
```
Web server: Apache 2.x, Nginx
PHP 5.6+
MySQL 5.0+ installed with a database created

**Configuration**

In the PHP configuration (php.ini file), set memory_limit to "128M" 
and upload_max_filesize to "16M" (or more if available)

Must-have PHP extensions: Mcrypt, OpenSSL, Zip, Curl, GD, PDO
```

[官方要求](https://www.prestashop.com/en/system-requirements)

1) win下可用Wampserver [Download](http://www.wampserver.com/en/)

2) Linux下自行搭建


### 下载prestashop
1) 下载地址官网 prestashop_v1.7.6.0版本 [Download](https://www.prestashop.com/en/download)
2) 解压出来 `G:/prestashop_1.7.6.0_demo` 
```
prestashop_1.7.6.0_demo
   |--- index.php                # 这个是安装文件
   |--- Install_PrestaShop.html  # 这个说明书
   |--- prestashop.zip           # 这是安装包
```

### 设置prestashop站点

1) 编辑wmapserver `httpd-vhost.conf` 添加以下虚拟主机
```
<VirtualHost *:80>
	ServerName prestashop
	ServerAlias prestashop
	DocumentRoot G:/prestashop_1.7.6.0_demo
	<Directory  "G:/prestashop_1.7.6.0_demo/">
		Options +Indexes +Includes +FollowSymLinks +MultiViews
		AllowOverride All
		Require local
	</Directory>
</VirtualHost>
```
重启Wampserver

2) 编辑 `C:\Windows\System32\drivers\etc\hosts`
添加以下ip地址映射
```
127.0.0.1 prestashop
```

3) 流量器输入`http://prestashop` 

正常进入安装prestashop界面，则成功，等待片刻，将进入`Installation Assistant`，这时可观察到站点下的`prestashop.zip` 将被彻底解压出来。

### 进入`Installation Assistant`
1) step.1 Choose your language -> Chinese

2) License agreements  -> Next

3) System compatibility

这里会报错，提示需要php启用 openSsl，则通过wampserver启用。Refresh 后出现这样表可继续下步
```
PrestaShop compatibility with your system environment has been verified!

- Run the composer install command.
- To get the latest internationalization data upgrade the ICU system package and the intl PHP extension.
- Install and/or enable a PHP accelerator (highly recommended).
- Setting "realpath_cache_size" to e.g. "5242880" or "5M" in php.ini* may improve performance on Windows significantly in some cases.
```

4) Store information  -> 输入信息

5) System configuration -> 配置数据库信息

6) Store installation -> 开始安装导入数据库

又开始报错，说tw语言包下载不了，又重新安装了一次。还是失败了，最后改英文安装。

英文语言也不，也是反复报错，卡在`Create default shop and lagnuages` 这一步，后面试了很多次终于成了。

（网上也有说，邮箱不要写国内的，就可以。后来在公司用翻墙网，也安装过，发现还是不行）

摸索了一下， 貌似第一安装都不行，后然把站点内容删除一次，再把包解压后重新用浏览器进入站点的安装导向好像就可哦！

### 删除prestashop站点目录下的`install`目录

## 搭建Prestashop

### 安装环境要求
PHP 5.4+

MySQL 5.0+

Apache 2.x or Nginx

1) win下可用Wampserver [Download](http://www.wampserver.com/en/)

2) Linux下自行搭建


### 下载prestashop
1) 下载地址官网 prestashop_v1.7.6.0版本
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




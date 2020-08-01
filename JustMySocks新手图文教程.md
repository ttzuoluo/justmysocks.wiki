
本文主要是针对新手写的JustMySocks小白教程

## ### #Why [justmysocks](https://justmysocks3.net/members/aff.php?aff=8711)？

- 搬瓦工官方机场，大厂做底，和国人开的机场比起来几乎无跑路可能
- 三网CN2 GIA 2.5Gbps端口起，带宽充足
- 技术强大， IP被BAN后后台可自动检测并切换IP，通过固定域名解析到新IP上实现旧IP被墙后无需用户操作的方便特性，省心
- 鉴于CN2 GIA负载过高，中国电信北美CN2 GIA已经拿不到大带宽了，后续价格很可能上涨，现在买的话续费是原价续费，如果要入手建议尽快，后续不想用或许还可以溢价卖出小赚点。
- 博主自用，经历几次敏感期长城发威，未受影响。
- 晚高峰浏览Youtube/P站畅通无阻
- 支持支付宝
- 不满意可以退款哦，不妨一试，觉得好用以后就省得折腾了

## ### # JustMySocks图文教程
### # 注册
进入官网JustMySocks（请注意，百度出来的很多都是假冒的仿站）
点击右上角Register进入注册界面，填写邮箱等信息，勾选terms of service，点击Resigter注册，之后会收到一封确认邮箱的邮件，到邮箱里找到邮件完成确认，注意邮件里会有两个确认链接，国内用户点第二个，因为第一个域名已经被长城给封了，在国内打不开。
![](https://i.loli.net/2020/08/02/C6yIKxcFqTzija7.png)
### ## 选择套餐
共有三个套餐供选择，正常选5.88美金每月的就够用，年付价58.88美金，相当于免费两个月，如果合用人数很多，也可以选择后面两个套餐
这里放了三个套餐的直达地址，点击即可：
| 位置 | 端口 | 设备限制 | 流量 | 价格 | 优惠码 |
| :-----| ----: | :----: | :----: | :----: | :----: |
| LA | 2.5Gbps | 5台 | 500G | [$5.88/月](https://justmysocks3.net/members/aff.php?aff=8711&pid=2) | JMS9272283 |
| LA | 5Gbps | 无限 | 1TB | [$9.88/月](https://justmysocks3.net/members/aff.php?aff=8711&pid=3) | JMS9272283 |
| LA | 5Gbps | 无限 | 5TB | [$48.99/月](https://justmysocks3.net/members/aff.php?aff=8711&pid=4) | JMS9272283 |
### 付款
上一步点击购买后会显示如下界面
![](https://i.loli.net/2020/08/02/Hes281ikojabEPR.png)
点击右边的Continue显示如下界面
![1.png](https://i.loli.net/2020/08/02/Mm7ga8zWYwSHDTd.png)
在图示红框处输入优惠码，长期有效5.2% off优惠码 ：JMS9272283，点下面validate code，然后点右侧Checkout进入付款界面
![1.png](https://i.loli.net/2020/08/02/AvPgx2zVFsNRkCd.png)
选择Payal或者支付宝，点complete order，完成付款

### 下载安装客户端
a.Windows客户端：

首先下载Windows客户端，解压压缩文件

[shadowsocks-windows](https://justmysocks2.net/members/dist/windows-shadowsocks-4.1.6.zip)下载

![1.png](https://i.loli.net/2020/08/02/UueHOJhm97Gxjio.png)
可以看到如下两个文件：
![1.png](https://i.loli.net/2020/08/02/fxjXcVKy7PlQgGN.png)
### 配置客户端
到这里找到自己的套餐，如下图所示
![1.png](https://i.loli.net/2020/08/02/hfrKSFWbwGJYv8t.png)
点击图示中红色区域进入网页后往下拉，会看到长连接和二维码
![1.png](https://i.loli.net/2020/08/02/vckJBTZmAXrgop9.png)
复制好链接，到刚刚解压好的文件夹里找到小飞机图标，双击打开，屏幕最右下角会出现小飞机图标，找到 服务器>从剪切板导入URL…
![1.png](https://i.loli.net/2020/08/02/ZEpi8JHO9QL6ovs.png)

把几个链接都导入就可以上网了。

注*有1-2个是没有二维码和长链接的，需要手动输入配置

首先到[这里](https://justmysocks3.net/members/knowledgebase.php?action=displayarticle&id=5)下载obfs-local.zip压缩包
![1.png](https://i.loli.net/2020/08/02/uM6bwNfGzTF8Znh.png)
将下载下来的压缩包解压至Shadowsocks文件夹，注意解压出来的文件需要和小飞机图标在一个文件夹下，如下面两张图所示：
![1.png](https://i.loli.net/2020/08/02/LF3D6U4SjHqnrEe.png)

![1.png](https://i.loli.net/2020/08/02/glMB1ofVJiNEtpD.png)
然后到JustMySocks网站里长链接和二维码的上方找到如下信息

![1.png](https://i.loli.net/2020/08/02/huKxceS4PCINGaw.png)

把上图中的信息填入下图，插件程序填写：obfs-local，插件选项填写：obfs=tls

![1.png](https://i.loli.net/2020/08/02/AVcGXt9DasZevM4.png)

大功告成。

b.安卓

上面步骤里提到下插件的地方也有下载安卓客户端的，用手机点击Andriod下载地址，下载好后安装，如果下载不下来，就在这里下载：

https://justmysocks3.net/members/dist/com.github.shadowsocks-4.7.4.apk

安卓下载好客户端后，安装好打开客户端会看到右上角有个+号，点击加号，选择扫描二维码，对着电脑扫就行了，或者复制长链接通过从剪切板导入。

注*没有二维码的那些，同样需要手动配置

首先在安装了shadowsocks客户端后还需要安装安卓客户端的simple-obfs插件，到Github下载，直达地址： https://github.com/shadowsocks/simple-obfs-android/releases ，下载最新版本

打开shadowsosks客户端，点击右上角的+

![1.png](https://i.loli.net/2020/08/02/ra7tBm2syfIkoG6.png)

填写服务器地址、端口、密码、加密方式等信息后，往下拉，找到插件

没装simple-obfs前插件选项只有禁用一项，安装完后这里会显示simple obfuscation

![photo_2020-03-22_18-20-12-2.jpg](https://i.loli.net/2020/08/02/OIJByM194vGm6UQ.jpg)

选择simple obfuscation，然后点配置

![photo_2020-03-22_18-20-12-2.jpg](https://i.loli.net/2020/08/02/B4iLnx3EQtUcfsY.jpg)

Obsfucation wrapper里选择 tls，点击右上角的√，进入配置文件设置界面再次点√，点击小飞机即可上网。

*2020/06/21更新：目前JustMySocks已支持v2ray

具体教程：https://justmysocks3.net/members/index.php?rp=/knowledgebase/9/How-to-use-Just-My-Socks-on-a-Windows-PC-v2ray-plus-shadowsocks.html

c.苹果客户端

国区的APPLE STORE下载不了ShadowRocket还有Potatso Lite，需要美区账号，可以到淘宝上买一个已经购买好上面两个APP的共享账号，一般不会超过20块钱，下载好后记得立马退出，并且不要上iCloud，防止走漏隐私。JMS官方推荐的是Potatso Lite，因为该软件现在是免费的，只用Shadowsocks节点的话这个软件足够用了，所以对于还没下过小火箭的同学，相比其它机场，JustMySocks省了一笔小火箭的费用，只需购买一个美区账号，正常10元以内。

下载完打开客户端后直接扫描上面my services里的二维码点击连接就可以了。

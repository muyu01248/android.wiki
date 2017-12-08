红米组网
    无线网卡模式 usb共享网络 windows需安装驱动并虚拟出一张网卡
    wifi路由模式 wifi热点,数据连接/共享电脑网络(小米助手)，无法实现MIUI版本太低，不给转发。
usb_device驱动（无法安装）

android_usb驱动(容易安装)

360一键超级root

红米note电信双卡4G-2014910-2014916解激活设备一键刷机工具

360手机助手，演示功能

adb shell
>> su

红米note1s MTP 驱动

linux下必须知道的11个网络命令，http://www.jb51.net/LINUXjishu/141567.html

busybox route add default gw 192.168.42.35  本机地址192.168.42.129

192.168.0.1      (pc gameway)
192.168.0.5      (本地连接)
192.168.42.35    (新建连接6)
192.168.42.129   (hm note 1s rndis0)
192.168.43.1     (hm note 1s wlan0)
192.168.43.23    (hm note 4x)

echo 1 > /proc/sys/net/ipv4/ip_forward   #启动内核转发功能，详见linux内核源码目录下Documentation/networking/ip-sysctl.txt。
iptables -F
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -t nat -A POSTROUTING -s 192.168.43.0/24  -o rndis0 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 192.168.42.0/24  -o wlan0  -j MASQUERADE
iptables -t nat -A POSTROUTING -s 192.168.0.0/24  -o wlan0  -j MASQUERADE
Linux实现路由转发功能开发总结：http://blog.csdn.net/linczone/article/details/45916405
X-Router PC端路由转发软件

busybox route add 192.168.42.0 netmask 255.255.255.0 gw 192.168.42.35
busybox route add 192.168.43.0 netmask 255.255.255.0 gw 192.168.43.1

linux route命令详解:https://www.cnblogs.com/snake-hand/p/3143041.html
busbox route add/del -net/-host x.x.x.x netmask x.x.x.x dw/dev x.x.x.x/rdnis0
[root@linux ~]# route [-nee]
[root@linux ~]# route add [-net|-host] [网域或主机] netmask [mask] [gw|dev]
[root@linux ~]# route del [-net|-host] [网域或主机] netmask [mask] [gw|dev]

拷贝文件到/system目录
busybox chmod /data 777 -R

adb push install-recovery.sh /data

# mount -o rw,remount /system
Once you are done making changes, remount to ro (read-only):
# mount -o ro,remount /system

cat /data/install-recovery.sh > /system/etc/install-recovery.sh
输助工具
adb insecure
adbToggle
蓝灯

chrome 查看布局
stetho & chrome desktop
http://www.jianshu.com/p/64c10f79d8fe

远程控制
total control

1.USB连接类型:tether tether服务
2.client - adb(server) - adbd - services
3.{
    adb tcpip 5555

    adb kill-server
    task kill /f /im adb.exe

    stop adbd
    setprop service.adb.tcp.port 5555
    start adbd
}

iptables超全详细http://www.linuxidc.com/Linux/2016-09/134832.htm
# 1.目的

因项目需求，在服务器上搭建KVM虚拟机，网上查看到很多资料和步骤，然而要么部署的不可用，要么根本部署不下去。作者ropon给出Centos7一键搭建kvm环境的shell脚本，然而执行后无法访问网络了。采坑过后，决定将能够成功部署的经验记录下来。

# 2.简介

Kernel-based Virtual Machine的简称，是一个开源的系统虚拟化模块，自Linux 2.6.20之后集成在Linux的各个主要发行版本中。它使用Linux自身的调度器进行管理，所以相对于Xen，其核心源码很少。KVM目前已成为学术界的主流VMM之一。

# 3.开始-检测及安装软件
* 3.1 确认电脑可以连接网络，并关闭防火墙
```
ping www.baidu.com
systemctl stop firewalld.service
systemctl disable firewalld.service
setenforce 0
```
* 3.2 安装KVM及相关包
> * 1.安装软件
```
qemu-kvm        主要的KVM程序包
python-virtinst 创建虚拟机所需要的命令行工具和程序库
virt-manager    GUI虚拟机管理工具
virt-top        虚拟机统计命令
virt-viewer     GUI连接程序，连接到已配置好的虚拟机
libvirt         C语言工具包，提供libvirt服务
libvirt-client  虚拟客户机提供的C语言工具包
virt-install    基于libvirt服务的虚拟机创建命令
bridge-utils    创建和管理桥接设备的工具
```
```
yum -y install qemu-kvm python-virtinst virt-manager virt-top virt-viewer libvirt libvirt-client virt-install brifge-utils
grep vmx /proc/cpuinfo
lsmod | grep kvm
```
出现kvm_intel、kvm和irqbypass，则代表正确载入，否则输入以下命令：
```
modprobe kvm
modprobe kvm-intel
```
> * 2.配置网络

1、编辑修改网络设备脚本文件，增加网桥设备br0
```
vi /etc/sysconfig/network-scripts/ifcfg-br0
DEVICE="br0"
ONBOOT="yes"
TYPE="Bridge"
BOOTPROTO=dhcp
```
2、编辑修改网络设备脚本文件，修改网卡设备eth0
```
ONBOOT=yes
BRIDGE=br0
```
其他不用修改
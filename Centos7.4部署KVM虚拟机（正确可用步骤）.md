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
3、重启网络服务
```
systemctl restart network
```
4、校验桥接接口
```
#brctl show
bridge name     bridge id               STP enabled     interfaces
br0             8000.4437e64a62ad       no              eth0
```
可能kvm会自动生成一个虚拟网卡，叫virbr0，这里显示br0和virbr0，我们没用到这个。可以不管它。

5、测试一下是否能链网
```
ping www.baidu.com
```
6、安装libvirt及KVM
```
yum -y install libcanberra-gtk2 qemu-kvm.x84_64 qemu-kvm-tools.x86_64 libvirt.x86_64 libvirt-cim.x86_64 libvirt-client.x86_64 libvirt-java.noarch libvirt-python.x86_64 libiscsi-1.7.0-5.e16.x86_64 dbus-devel virt-clone tunctl virt-manager libvirt libvirt-python python-virtinst
```
7、启用libvirt并设置开机启动
```
systemctl enable libvirtd
systemctl start libvirtd
```
# 4.CentOS7有界面版配置
* 1.将iso放置在CentOS上（注意上传有些时候会丢内容，建议使用WinSCP等软件上传），或本机挂载也可以
* 2.在CentOS界面终端输入（注意要在root用户模式下）
```
virt-manager
```
* 3.创建虚拟机，与VMware类似
# 5.安装后磁盘大小不够用，如何给qcow扩容
```
qemu-img create -o preallocation=metadata -f qcow2 /sdb1/KVM/KVM_1_and.qcow2 10G
cat KVM_1_and.qcow2 >> KVM_1.qcow2
```
# 6.虚拟机管理
* 1.进入虚拟机
```
virsh console kvmname;
```
* 2.退出虚拟机
```
CTRL+]
```
* 3.查看正在运行的虚拟机
```
virsh list
```
* 4.查看所有的虚拟机
```
virsh list --all
```
* 5.启动虚拟机
```
virsh start name
```
* 6.关闭虚拟机
```
virsh shutdown name
```
* 7.强制关闭虚拟机
```
virsh destroy name
```
* 8.挂起虚拟机
```
virsh suspend name
```
* 9.删除虚拟机
```
virsh undefine name
```
* 10.恢复挂起的虚拟机
```
virsh resume name
```
* 11.恢复挂起的虚拟机
```
virsh edit name
```
* 12.拍摄快照
```
virsh snapshot-create-as 虚拟机名 快照名
```
* 13.列出快照
```
virsh snapshot-list 虚拟机名
```
* 14.如果快照格式为raw，需要转换格式
```
qemu-img convert -f raw -O qcow2
```
* 15.恢复快照
```
virsh snapshot-revert 虚拟机名 快照名
```
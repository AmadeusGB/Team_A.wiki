一个docker解决方案（ubuntu环境）：

* 第一步（安装docker环境）：
>sudo apt-get install apt-transport-https
>
>sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9
>
>sudo bash -c "echo deb https://get.docker.io/ubuntu docker main > /etc/apt/sources.list.d/docker.list"
>
>sudo apt-get update
>
>sudo apt-get install lxc-docker
>
* 第二步（确认docker版本）：
>docker --version
>
* 第三步（启动docker服务）：
>sudo service docker start
>
* 第四步（启动自动化脚本）：
>sudo bash manager.sh run
>
>sudo bash manager.sh attach
>
>（这一步，就可以学习了）
>
>sudo bash manager.sh stop
>
* 第五步（关闭docker服务）：
>sudo service docker stop

通常状态下，进入bash manager.sh attach，就可以进行正常的学习。



* 注（报错）：

* 报错信息：Cannot connect to the Docker daemon. Is the docker daemon running on this host?

* 从0.5.2开始docker的守护进程总是以root用户来运行。docker守护进程绑定的是Unix的socket而不是一个TCP端口。Unix的socket默认属于root用户，所以，使用docker时必须加上sudo。

* 从0.5.3开始，创建一个名为docker组，然后将用户加入这个组内。当docker守护进程启动时，它会把Unix的读写权限赋予docker组。这样，当你作为docker组内用户使用docker客户端时，你就无须使用sudo了。

* 解决方法一、
>
>每次运行docker，都加上sudo，就行了。
>
* 解决方法二、
>sudo su
>
>（这里可能需要输入root密码）
>
>service docker start
>
>docker images
>
>docker ps
>
* 解决方法三、
>sudo groupadd docker
>
>sudo gpasswd -a myusername docker
>
>sudo service docker restart
>
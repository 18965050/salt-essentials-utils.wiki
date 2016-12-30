## 介绍

### 什么是salt
salt和其他运维工具, 比如Chef, Puppet,Ansible和cfengine一样, 用于管理多台服务器. 
salt默认使用yaml文件进行配置, 但也可以选择其他. salt使用python语言编写, 运行在中央控制机器(master)和客户端服务器(minion)上. 

### 高层架构
master和minion均安装salt并在后台运行. master发出命令到ZeroMQ bus上, 供minion订阅并执行, 执行结果再通过另一个通道返回给master. 

![master-minion通信](attachment/img/1/comm-between-master-and-minion.png)

这两个port分别称之为publish-port(默认为4505)和return-port(4506)

master和minion之间的通信信道是AES加密安全的. 

grain data是minion自身的元数据信息, 需要上报给master, 而 pillar data是minion向master索取的数据信息. 
sls文件是salt state文件, 格式为yaml, 用于表示系统该如何配置.
syndication master 类似于中继master, 起到在大集群中充当代理master的作用. 
masterless minion则是完全不需要master的minion

## quick start

### salt安装
salt安装分为salt-master和salt-minion. 下面分别说明

#### salt-master
1. 配置环境设定, 比如进行如下设定
	```
	192.168.56.101  配置salt-master和salt-minion
	192.168.56.102  配置salt-minion
	```
	
2. 在56.101上安装yum epel包
	```shell
	yum install epel-release -y
	```

3. 在56.101上安装salt-master
	```shell
	yum install salt-master -y
	```

4. 修改/etc/salt/master配置文件, 修改如下
	```
	interface: 192.168.56.101	#给salt-minion绑定的IP地址
	auto_accept: True	#自动接收minion的public key
	```

5. 关闭防火墙和SELinux
	```shell
	systemctl disable firewalld.service
	systemctl stop firewalld.service
	setenforce 0  #要永久修改, 还需要修改/etc/selinux/config 文件
	```

6. 启动master
	```shell
	systemctl enable salt-master.service
	systemctl start salt-master.service
	systemctl status salt-master.service
	```

#### salt-minion
1. 	在两台机器上安装salt-minion
	```shell
	yum install epel-release -y
	yum install salt-minion -y
	```

2. 	修改/etc/salt/minion配置文件, 修改如下
	```
	master: 192.168.56.101	#配置master的地址
	```

3. 	启动minion
	```shell
	systemctl enable salt-minion.service
	systemctl start salt-minion.service
	systemctl status salt-minion.service
	```

4. minion启动后, 在/etc/salt/目录下会生成minion_id文件, 此文件的生成规则为:
	1. 	调用python函数socket.getfqdn()
	2. 	查看/etc/hostname
	3. 	查看/etc/hosts
	4. 	如果以上的返回结果没有localhost, 则依顺序使用. 否则使用ip地址作为minion_id, minion_id要求唯一

	注意, 如果要修改minon_id,步骤如下:

	1. 停止minion

	2. 删除 /etc/salt/minion_id文件

	3. 启动minion

	4. 在master上通过salt-key删除原先的minion_id,和添加新的minion_id
	
5. 在master上运行
	```shell
	salt-key -L

	#输出
	Accepted Keys:
	192.168.100.5
	lvchenggang01.focuschina.com
	Denied Keys:
	Unaccepted Keys:
	Rejected Keys:	
	```

### 基本命令
#### salt
salt是核心的命令, 其使用格式为`salt target command`, 比如可以用
```shell
salt "*" test.ping	#test是一个python模块, ping是test模块中的一个全局函数
``` 
来测试所有的minion是否可用

#### salt-key
salt-key用于master和minion之间的秘钥管理. 前面已经说了, master和minion是在安全的信道上通信的. 因此minion需要上传public key给master. 一个key有三个状态,分别是unaccepted, accepted和denied.默认情况下, key为unaccepted(除非master配置文件配置auto_accept为True). 可通过`salt-key`命令查看, 若要接收某个minion, 可使用`salt-key [--accept|-a] minion_id `来添加, 或使用`salt-key [--accept-all|-A]`来添加所有minion, 可通过`salt-key [--delete|-d] minion_id`来删除某个minion

#### salt-call
salt-call是一个在minion上执行的工具, 功能类似salt.由于只在某个确定的minion上执行, 因此其格式为`salt-call command`. 比如`salt-call test.ping`来查看本机是否连通. 需要注意的是, salt-call会将返回数据发送给master, 如果不想这样, 可以使用`salt-call --local command`

#### salt-run
salt-run是一个只在master中运行的命令,用于协调minion. 其和salt命令的区别在于salt将命令发送给minion,命令在minion上执行并返回结果给master, 而salt-run命令就是在master上执行 


### key管理
minion和master之间的连接通道为AES加密通道. 当建立连接时, minon先收到master的public key(文件为/etc/salt/pki/minion/minion_master.pub), 在将自己的public key传给master(位置为/etc/salt/pki/master/minions 目录下, 会存在多个). key可通过salt-key命令来管理
```shell
salt-key		#等同于salt-key --list
salt-key --list=acc		#只列出accepted的minion
salt-key --finger master.example		# 查看master.example的fingerprints
salt-key --finger-all	#查看所有minion的fingerprints
salt-key --delete-all	#删除所有的key
salt-key --accept=master\*	#只接受master开头的key, 也可以写成 salt-key --accept='master*'
salt-key --reject='minion1*'	#拒绝minion1开头的key
salt-key --accept-all	#接受所有的key. 注意的是接受unaccepted状态下的所有key, 要想全部接受key, 需要写成 salt-key --include-all --accept-all
```

#### key文件
minion上的key文件有:
![minion-key-files](attachment/img/1/minion-key-files.png)

master上的key文件有:
![master-key-files](attachment/img/1/master-key-files.png)

### minion target
在上述salt命令中, 我们需要指定minion target, 其使用方式有:
```shell
salt minion1.example test.ping	# 直接通过minion_id
salt -L master.example,minion1.example test.ping	#通过[--list|-L]指定多个
salt '*' test.ping	#glob方式
salt 'min*' test.ping	#glob方式
salt -E 'minion(1|2)\.example' test.ping	# 正则方式
salt -G 'os:CentOS' test.ping	#grain方式,grain为minion上报给master的元数据信息
salt -C 'master* or G@os:Ubuntu' test.ping	#compound方式:minion_id为master开头或尾ubuntu系统
```


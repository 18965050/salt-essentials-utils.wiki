## master配置
master端主要修改的参数有:
- max_open_files: 可以根据Master将Minion数量进行适当的调整
- timeout: 可以根据Master和Minion的网络状况适当调整
- auto_accept和autosign_file: 在大规模部署Minion的时候可以设置自动签证
- master_tops和所有以external开头的参数: 这些参数是SaltStack与外部系统进行整合的相关配置参数

![master主要配置](attachment/img/other/master-main-conf.png)

![master安全配置](attachment/img/other/master-security-conf.png)

![master ssh配置](attachment/img/other/master-ssh-conf.png)

![master系统配置](attachment/img/other/master-system-conf.png)

![master文件服务配置](attachment/img/other/master-fileserver-conf.png)

![master pillar配置](attachment/img/other/master-pillar-conf.png)

![master syndic配置](attachment/img/other/master-syndic-conf.png)

![master 日志配置](attachment/img/other/master-log-conf.png)

## minion配置
![minion主要配置-1](attachment/img/other/minion-main-conf-1.png)

![minion主要配置-2](attachment/img/other/minion-main-conf-2.png)

![minion模块配置](attachment/img/other/minion-module-conf.png)

![minion state配置](attachment/img/other/minion-state-conf.png)

![minion 文件配置](attachment/img/other/minion-file-conf.png)

![minion 安全配置](attachment/img/other/minion-security-conf.png)

![minion 日志配置](attachment/img/other/minion-log-conf.png)

![minion 长连接配置](attachment/img/other/minion-keepalive-conf.png)

## salt的target匹配
- 正则匹配
	```bash
	salt -E 'Min*' test.ping
	```

- 列表匹配
	```bash
	salt -L Minion,Minion1 test.ping
	```	

- grain匹配
	```bash
	salt -G 'os:MacOS' test.ping
	```	

- 组匹配: minion对应的组是在master配置文件(/etc/salt/master)中的nodegroups定义项
	```bash
	salt -N groups test.ping

	# /etc/salt/master中
	nodegroups:
		groups: 'L@Minon,Minion1
	```	

- 组合匹配: 支持and和or关联多个条件
	```bash
	salt -C 'G@os:MacOS or L@Minion1'
	```	

- pillar匹配:
	```bash
	salt -I 'key:value' test.ping
	```	

- CIDR网段匹配: 
	```bash
	salt -S '192.168.1.0/24' test.ping
	```	

![master target设置](attachment/img/other/master-target-param.png)

## grains
Grains是SaltStack组件中非常重要的组件之一，因为我们在做配置部署的过程中会经常使用它，Grains是SaltStack记录Minion的一些静态信息
的组件，我们可以简单地理解为Grains里面记录着每台Minion的一些常用属性，比如CPU、内存、磁盘、网络信息等，我们可以通过grains.items查看某台Minion的所有Grains信息，Minions的Grains信息是Minions启动的时候采集汇报给Master的，在实际应用环境中我们需要根据自己的业务需求去自定义一些Grains，关于自定义Grains的常用方法有以下几种：
- 通过Minion配置文件定义
- 通过Grains相关模块定义
- 通过Python脚本定义

查看某个minion的grain可以通过如下命令
```bash
salt -E '.*slave' sys.list_functions grains

# 输出
salt.slave.com:
    - grains.append
    - grains.delval
    - grains.filter_by
    - grains.get
    - grains.get_or_set_hash
    - grains.has_value
    - grains.item
    - grains.items
    - grains.ls
    - grains.remove
    - grains.setval
    - grains.setvals
```

### 通过Minion配置文件定义
步骤如下:

1. 修改minion的配置文件/etc/salt/minion, 去除grains的注释(也可以在/etc/salt/minion.d/目录下新建一个*.conf文件,将grain配置项拷贝过来并修改)
	```yaml
	grains:
	  roles:
	    - webserver
	    - memcache
	  deployment: datacenter4
	  cabinet: 13
	  cab_u: 14-15
	```

2. 重启minion
	```bash
	systemctl restart salt-minion
	```

3. 验证
	```bash
	salt -E '.*slave'  grains.item roles
	```

### 通过Grains模块定义Grains
```bash
salt -E '.*slave'  grains.setvals "{'salt':'book'}"

salt -E '.*slave'  grains.item salt --output=txt

#输出
salt.slave.com: {'salt': 'book'}
```
这种方式会在minion上生成一个grain文件

### 通过python脚本
这部分可以通过查看`salt学习笔记(三)`中的相关内容.关键在于:
- file base目录下创建`_grains`目录
- python方法必须是public方法, 且返回dict对象
- 通过`saltutil.sync_grains`将脚本从master同步到minion, 并重启minion

## pillar
Pillar也是SaltStack组件中非常重要的组件之一，是数据管理中心，我们经常配合states在大规模的配置管理工作中使用它，Pillar在SaltStack中主要的作用就是存储和定义配置管理中需要的一些数据，比如软件版本号、用户名密码等信息，它的定义存储格式跟Grains类似，都是YAML格式。

pillar的常用用法有两种:
- 配置文件设置`pillar_roots`
- 使用ext_pillar从外部读取Pillar数据

查看某个minion的pillar可以通过如下命令
```bash
salt -E '.*slave' sys.list_functions pillar

# 输出
salt.slave.com:
    - pillar.data
    - pillar.ext
    - pillar.get
    - pillar.item
    - pillar.items
    - pillar.raw
```

### 配置文件设置`pillar_roots`
步骤如下:

1. 修改master的配置文件/etc/salt/master, 去除pillar_roots的注释(也可以在/etc/salt/master.d/目录下新建一个*.conf文件,将pillar_roots配置项拷贝过来并修改)
	```yaml
	pillar_roots:
	  base:
	  - /srv/pillar
	```

2. 重启master
	```bash
	systemctl restart salt-master
	```

3. 在pillar_roots目录下创建top.sls,并引用两个sls文件
	```yaml
	base： #指定环境
	  '*': #Target
	  - packages #引用packages.sls或者packages/init.sls
	  - services #引用services.sls或者services/init.sls

	# /srv/pillar/packages.sls
	zabbix:
	  package-name: zabbix
	  version: 2.2.4

	# /srv/pillar/services.sls
	zabbix:
	  port: 10050
	  user: admin
	```

4. 验证
	```bash
	salt -E'.*slave' pillar.item zabbix
	```

### 外部pillar
可参考`salt学习笔记(三)`中的相关部分

## module
Module是我们日常使用SaltStack接触最多的一个组件，是用于管理对象操作的，这也是SaltStack通过Push的方式进行管理的入口，比如我们日常简单的执行命令、查看包安装情况、查看服务运行情况等工作都是通过SaltStack Module来实现的。默认安装好Master和Minion包之后，系统上会安装很多Module

可通过如下命令查看module:
```bash
salt '*' sys.list_modules	#查看minion上所有的模块
salt '*' sys.list_functions cmd	#查看cmd模块所有的函数
salt '*' sys.doc cmd[.run]	#查看cmd模块[cmd模块run方法]的定义
```

### 自定义module
这部分可以通过查看`salt学习笔记(三)`中的相关内容.关键点在于:
- file base目录下创建`_modules`目录
- python方法必须是public方法
- 通过`saltutil.sync_modules`将脚本从master同步到minion, 并重启minion

## state
States是SaltStack中的配置语言，在日常进行配置管理时需要编写大量的States文件。比如我们需要安装一个包，然后管理一个配置文件，最后保
证某个服务正常运行。这里就需要我们编写一些states sls文件（描述状态配置的文件）去描述和实现我们的功能。

可以通过如下命令查看state
```bash
salt '*' sys.list_state_modules	#查看minion上所有的state模块
salt '*' sys.list_state_functions acl	#查看acl state模块所有的函数
salt '*' sys.list_state_doc file.managed	#查看file state模块managed函数的定义
```

state默认是用yaml语言定义的(当然, 也支持其他的渲染方式).编写state分为两个部分:
- 编写top.sls(非必须): 通过`state.highstate`执行
- 编写state文件: 通过`state.sls`执行

### 自定义state
可参考`salt学习笔记(三)`中的相关部分

## returner
Return组件可以理解为SaltStack系统对执行Minion返回后的数据进行存储或者返回给其他程序，它支持多种存储方式，比如用MySQL、MongoDB、Redis、Memcache等，通过Return我们可以对SaltStack的每次操作进行记录，对以后日志审计提供了数据来源。目前官方已经支持30种Return数据存储与接口，我们可以很方便地配置与使用它。当然也支持自己定义的Return

可以通过如下命令查看return
```bash
salt '*' sys.list_returners
```

## job
在SaltStack里面执行任何一个操作都会在Master上产生一个jid号。Minion端会在cache目录下的proc目录创建一个以jid为名称的文件，这个文件里面的内容就是此次操作的记录，当操作处理完成后该文件会自动删除。而Master端会记录每次操作的详细信息，这个记录都是存到在Master端cache目录下jobs下

目前SaltStack提供salt-run跟module两种方式来管理job

### salt-run job管理
可以通过如下命令
```bash
salt-run -d |grep jobs

# 输出
'jobs.active:'
    Return a report on all actively running jobs from a job id centric
        salt-run jobs.active
'jobs.list_job:'
        salt-run jobs.list_job 20130916125524463507
'jobs.list_jobs:'
    List all detectable jobs and associated functions
        salt-run jobs.list_jobs
'jobs.lookup_jid:'
        salt-run jobs.lookup_jid 20130916125524463507
        salt-run jobs.lookup_jid 20130916125524463507 outputter=highstate
'jobs.print_job:'
        salt-run jobs.print_job 20130916125524463507
```
来查看salt-run对job管理的命令

从上面命令可以看到, 可以通过`salt-run jobs.lookup_jid`来查看任务的返回结果. (注意: 需要minion任务执行完成, 返回结果才能看到)

### module job管理
module对job的管理就是saltutil模块.
因为salt-run对job管理功能比较局限，上面我们也看到了目前salt-run还不支持kill某个job。现在我们就开始介绍使用SaltStack自带的Module来管理job.

可以通过如下命令
```bash
salt '*' sys.doc saltutil |grep job

# 输出
'saltutil.find_cached_job:'
    Return the data for a specific cached job id
        salt '*' saltutil.find_cached_job <job id>
'saltutil.find_job:'
    Return the data for a specific job id
        salt '*' saltutil.find_job <job id>
'saltutil.kill_job:'
    Sends a kill signal (SIGKILL 9) to the named salt job's process
        salt '*' saltutil.kill_job <job id>
        salt '*' saltutil.runner jobs.list_jobs
'saltutil.signal_job:'
    Sends a signal to the named salt job's process
        salt '*' saltutil.signal_job <job id> 15
'saltutil.term_job:'
    Sends a termination signal (SIGTERM 15) to the named salt job's process
        salt '*' saltutil.term_job <job id>
```
来查看module对job管理的命令

## event和reactor系统
Event是SaltStack里面的对每个事件的一个记录，它相比job更加底层，Event能记录更加详细的SaltStack事件，比如Minion服务启动后请求Master签发证书或者证书校验的过程，都能通过Event事件来查看整个过程。Event也为扩展SaltStack提供了更加友好的接口。目前官方已经列出一些Event事件，包括认证，Minion连接Master，key认证，job等


可以通过以下命令查看Event事件，然后再开一个终端执行任务
```bash
salt-run state.event pretty=True
```

Reactor是基于Event的每个事件来做相应的操作（states）。我们可以理解Reactor系统是一直监听着Event，然后触发一些States操作.

配置reactor可以参考`salt学习笔记(三)`中的说明

## renderer
默认SaltStack的Renderers是YAML+Jinja，可以通过查看Master配置文件得知当前的Renderer. 目前使用最广泛的三种renderer为yaml, jinja和python
我们可以在sls文件中通过`#!`来指定不同的解析格式. 比如下面的例子中我们使用python来定义sls
```python
#!py		#指定使用python解析
def run():	#函数名必须是run
	example={}
	example['/tmp/test'] = {
		'file.managed': [
		{'source':'salt://test'},
		{'mode': '644'},
		{'user': 'root'},
		{'template': 'jinja'},
		{'group': 'root'},
		{'context': {
		'a': __grains__['os'],
		'b': __pillar__['a'],
		},
		},
		],
	}
	return example	#返回为一个dict
```

关于在state里面调用Pillar Grains，在我们使用Python语言编写的时候可以直接使用`__grains__`和`__pillar__`这两个Python方法进行引用。而使用YAML编写的state里面引入Jinja来调取grains和pillar, 则需要写成`grains['key']`和`pillar['key']`

## 其他组件
### mine
Mine是SaltStack收集Minion数据存储到Master的一个组件，它的功能与Grains有些类似，Mine可以指定任何Minion模块去采集数据。但是Master只能存储Minion收集上来的最近一段的数据，Mine的主要应用场景是配合前端负载均衡动态获取Mine汇报信息，来动态生成配置文件。例如官网通过mine.get指定业务设备的网卡地址动态生成haprxoy.cfg文件。Mine还支持get docker容器的地址，可简单实现动态添加业务。

Mine配置目前支持两种方式，第一种是通过在Minion配置文件中定义，另一种是通过模块的方式去下发Mine采集任务。

下面简单举个例子
```bash
 salt-call sys.list_functions mine	# 列出mine模块所有方法
salt '*' mine.send network.ip_addrs	# 采集ip地址信息
salt '*' mine.get '*' network.ip_addrs	# 查看minion的ip地址
```

### peer
peer可实现minion通过master代理给其他minion发送命令. 可参考`salt学习笔记(四)`

## yaml
YAML是YAML Ain’t Markup Language的首字母缩写，和GNU一样，YAML是一个递归着说“不”的名字。不同的是，GNU对UNIX说不，YAML说不的对象是XML。YAML的语法很简单，结构通过空格来展示，项目使用“-”来代表，键值对使用“：”分割。

yaml编写三个规则为:
- 缩进: SaltStack需要每个缩进级别由两个空格组成。注意：不要使用tabs
- 冒号: 举例说明如下
	```yaml
	my_key: my_value

	#也可以写成	
	my_key: 
	  my_value	

	#等价于python中的
	{'my_key': 'my_value'}

	first_level_dict_key:
	  second_level_dict_key: value_in_second_level_dict

	#等价于python中的
	{
	'first_level_dict_key': {
	'second_level_dict_key': 'value_in_second_level_dict'
	}
	}
	```

- 短横杠: 想要表示列表项，使用一个短横杠加一个空格。多个项使用同样的缩进级别作为同一列表的一部分。
	```yaml
	my_dictionary:
	  - list_value_one
	  - list_value_two
	  - list_value_three

	#等价于python中的
	{'my_dictionary': ['list_value_one', 'list_value_two', 'list_value_three']}
	```

## Python API
Python API即可用不通过salt命令, 直接在python脚本中进行调用

### salt.client.LocalClient
master上的salt命令使用的就是这个接口. 该接口默认只能在master上使用. 常用方法有: cmd(同步执行), cmd_async(异步执行), cmd_batch(批次执行),cmd_iter(迭代执行),cmd_iter_no_block(异步迭代执行),.cmd_subset(随机执行),run_job等

### salt.client.Caller
minion上的salt-call命令使用的就是这个接口

### salt.runner.RunnerClient
master上的salt-run命令使用的就是这个接口


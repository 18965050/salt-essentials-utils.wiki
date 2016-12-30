## 执行模块

### sys
sys用于查看模块的信息和文档
```shell
salt-call sys.doc test.ping	#查看test模块中ping方法文档
salt-call sys.doc test	#列出test模块所有方法的文档
salt-call sys.list_modules	# 查看所有模块
salt-call sys.list_functions sys	#查看sys模块所有的方法
salt-call sys.argspec test.ping	#查看摸个方法的参数
```

### cmd
cmd用于通过shell来执行脚本或命令
```shell
salt-call cmd.run 'grep root /etc/passwd' 	# 执行grep root /etc/passwd命令
salt-call cmd.run cwd=/usr 'pwd'	#接收python KW参数
salt-call cmd.run env='{foo: bar}' 'echo $foo'	#设置环境变量并使用
```

### pkg
pkg用于包的管理, 其屏蔽了底层不同操作系统对于包管理的差别
```shell
salt-call pkg.list_pkgs	#列出所有已经安装的包. CentOS系统使用的是yum, Ubuntu系统使用的是apt
salt-call pkg.available_version nginx	#查看nginx包的可用版本
salt-call pkg.install nginx	#包安装
```

### user
user用于成员管理
```shell
salt-call user.add willma	#添加用户
salt-call user.list_users	#列表用户
salt-call user.info root	#查看某个用户信息
```

### saltutil
saltutil是用于salt自身管理的工具
```shell
salt-call sys.list_functions saltutil	#查看saltutil模块的方法
salt-call saltutil.running	#查看salt正在运行的任务
salt-call saltutil.kill_job 20150127040542908007	#杀掉某个任务
```

## 配置管理
salt state文件(sls文件)类似于docker中的Dockerfile, 供新加入的minion执行. 其格式默认为yaml格式,支持数字(Numbers), 字符串(Strings),列表(Lists)和哈希(Directories). 一个例子如下:

```yaml
user_wilma:		#stateId
	user.present:	#state模块和方法
		- name: wilma
		- fullname: Wilma Flintstone
		- uid: 2001
		- home: /home/wilma

# 也可以写成
wilma:			#省略name, 用id替代
	user.present:
		- fullname: Wilma Flintstone
		- uid: 2001
		- home: /home/wilma
```

我们可以通过
```shell
salt-call sys.state_doc user.present
```
来查看某个state模块方法的定义. 类似的, 我们还可以使用
```shell
sys.list_state_modules		#列表state模块
sys.list_state_functions	#列表某个state模块的方法
```

那么, state文件如何被找到并执行呢. 步骤如下:
1. 在master配置文件(/etc/salt/master)中, 默认有如下配置:
	```
	default_include: master.d/*.conf
	```

	我们可以在etc/salt/目录下新建master.d目录, 并添加如下file-root.conf文件
	```yaml
	file_roots:
	  base:
	  - /srv/salt/file/base
	```
	
	为了使配置生效, 重启master
	```shell
	systemctl restart salt-master
	```

2. 新建/srv/salt/file/base目录, 并创建sls文件
	```yaml
	user_wilma:
	  user.present:
	  - name: wilma
	  - fullname: Wilma Flintstone
	  - uid: 2001
	  - home: /home/wilma
	```

3. 通过state.show_sls验证sls文件是否有效
	```shell
	salt 'master' state.show_sls user-wilma
	```

4. 指定minion执行sls文件
	```shell
	salt 'salt.slave.com' stat.sls user-wilma

	#输出
	salt.slave.com:
	----------
	          ID: user_wilma
	    Function: user.present
	        Name: wilma
	      Result: True
	     Comment: New user wilma created
	     Started: 09:57:46.391704
	    Duration: 117.267 ms
	     Changes:   
	              ----------
	              fullname:
	                  Wilma Flintstone
	              gid:
	                  2001
	              groups:
	                  - wilma
	              home:
	                  /home/wilma
	              homephone:
	              name:
	                  wilma
	              passwd:
	                  x
	              roomnumber:
	              shell:
	                  /bin/bash
	              uid:
	                  2001
	              workphone:
	
	Summary
	------------
	Succeeded: 1 (changed=1)
	Failed:    0
	------------
	Total states run:     1

	# 可以再次执行此命令, 执行后change应该没有内容了, 因为在minion上已经创建了用户
	```

state文件的执行其实是分为多个层次来执行的.最底层和前面所说的执行模块很类似, 如果我们执行如下命令
```shell
salt minion2.example state.single user.present name=wilma fullname='Wilma Flintstone' uid=2001 home=/home/wilma
```

其输出和上面的输出是一样的; 倒数第二层为low chunk层, 如果我们执行如下命令
```shell
salt minion2.example state.low '{state: user, fun: present, name: wilma}'
```

其功能也和前面一样

### Top File和Highstate
Top File是在sls基本目录中的一个文件, 文件名为top.sls. 其可用于组合多个sls文件一块执行(类似于docker中的docker-compose). 一个top.sls例子如下:
```yaml
  'os:CentOS':
    - match: grain
    - default.vim-enhanced

  'os:Ubuntu':
    - match: grain
    - default.vim

  'lvchenggang01.focuschina.com':
    - users.dba

  'salt.slave.com':
    - user-wilma
    - users.qa
[root@lvchenggang01 base]# cat top.sls
base:
  'os:CentOS':		# grain匹配
    - match: grain
    - default.vim-enhanced	#执行default/vim-enhanced.sls文件

  'os:Ubuntu':
    - match: grain
    - default.vim

  'lvchenggang01.focuschina.com':
    - users.dba

  'salt.slave.com':
    - user-wilma
    - users.qa
``

top.sls文件可通过state.highstate命令来执行
```shell
salt '*' state.highstate
```

也可通过state.show_top命令来查看
```shell
salt '*' state.show_top
```

### state顺序

#### require
require指令说明在执行当前state前,被要求的state一定存在或已执行. 

另外, 如果一个目录下有init.sls文件, 当引用目录名时, 此文件会自动执行(类似于python中的`__init__.py`)

一个简单的例子如下:
```yaml
# packages.sls
roles_webserver_packages:
  pkg.installed:
  - name: nginx

# start.sls
roles_webserver_start:
  service.running:
  - name: nginx
  - require:		# 要求nginx包被安装
    - pkg: nginx

# init.sls		# 这样可以直接引用目录
include:
- users.www
- .packages
- .start
```

#### watch
watch被用来监控被监控者是否发生变化, 发生则重启服务.
一个例子如下:
```yaml
sites_first:
  file.managed:
  - name: /usr/share/nginx/html/first.html
  - source: salt://sites/src/first.html
  - user: www
  - mode: 0644
  service.running:
  - name: nginx
  - watch:
    - file: /usr/share/nginx/html/first.html	#当此文件发生变化, nginx重启
```

watch内部使用了mod_watch函数. 注意并不是所有state都有此方法定义, 在没有的情况下, watch含义和require相同. 

#### 其他
order 用来标示执行顺序. 比如
```yaml
run_first:
  cmd.run:
	- name: 'echo "I am run first."'
	- order: 1		#order: last指排在最后
```

如果一个state执行失败, salt会继续执行其他的state. 如果想要当state执行失败时立刻停止, 可设置failhard=True 

## minion/master 数据

### grains
grains是minion启动后, 上传给master的元数据信息. 可通过如下命令查看
```shell
salt 'salt.slave.com' grains.ls # 列出所有的key
salt 'salt.slave.com' grains.items	#列出所有的item
salt 'salt.slave.com' grains.item os --out=txt	#以json text方式显示os item
```

grains也可以通过`grains:setval`来自定义
```shell
salt 'master' grains.setval myenv prod	#设置单个值
salt 'master' grains.setval roles '[webserver,appserver]'	#设置集合

salt 'master' grains.item myenv	#查看
```

自定义的grains以yaml的格式被保存在/etc/salt/grains文件中. 但不通过`grains.setval`命令, 而只对此文件做修改是不会生效的. 

### pillar
pillar是存储在master上的数据, 其可以用来给master区分不同的minion. pillar和grains区别在于: grains相对静态, 而pillar是动态配置的, 不同minion上相同的pillar key对于的值可以不同. 

可以通过
```shell
salt 'master' pillar.items
```
来查看某个minion上的pillar值. (如果配置文件中`pillar_opts`设置为False,且没有配置pillar, 则结果显示没有值)

配置pillar步骤如下:
1. /etc/salt/master.d/目录下创建文件pillar.conf(依据/etc/salt/master配置文件中的`default_include`配置)
	```yaml
	pillar_roots:		#注意: 一定是pillar_root
	  base:
	  - /srv/salt/pillar/base
	```

2. 在目录/srv/salt/pillar/base创建top.sls
	```yaml
	base:
	  '*':
	    - default
	
	  'G@myenv:prod and G@roles:webserver':
	    - match: compound
	    - users.dba
	
	  'myenv:dev':
	    - match: grain
	    - users.stage
	```

	其他关于用户的配置省略了
3. 通过如下命令查看
	```shell
	salt '*' pillar.item users --out=txt

	#输出
	lvchenggang01.focuschina.com: {'users': {'wilma': 2001}}
	salt.slave.com: {'users': {'wilma': 2001, 'barney': 2003, 'betty': 2004}}	
	```

### renderer
salt默认使用和解析yaml文件格式, 这是在配置文件(/etc/salt/master或/etc/salt/minion)中配置的
```
#renderer: yaml_jinja
```

目前为止,salt支持的格式有:
![support-data-format](attachment/img/2/support-data-format.png)

我们可以通过在sls文件中使用`#!`方式来指定不同的解析格式, 比如
```
#!json		# 指定使用json格式
{
  "json_test": {
    "cmd.run": [
      {
        "name": "echo \"Json test\""
      }
    ]
  }
}

# 查看并执行
salt '*' state.show_sls json
salt '*' state.sls json
```
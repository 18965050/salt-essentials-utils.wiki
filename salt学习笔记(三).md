## jinja

### 基本介绍
jinja出名于flask(python中的一个web框架),类似于java中的jsp或velocity, 是一个渲染模板. 其基本用法如下:
- 使用`{% %}`来表示指令
- 使用`{{ }}`来进行变量引用
- 使用`{# #}`来表示注释
- 使用`-`表示去除换行

#### 基本使用
```jinja
{# 变量定义 #}
{% set simple_var = 'a simple variable' %}
jinja_var:
  cmd.run:
  - name: echo "Simple var is {{ simple_var }}"

{# list #}
{% set list1 = ['one', 'two', 'three'] %}
jinja_list:
  cmd.run:
  - name: echo "List is {{ list1 }}"

{# dict #}
jinja_dict_first:
  cmd.run:
  - name: echo "First item is {{ my_dict['first'] }}"
```

#### if
```jinja
jinja_if:
  cmd.run:
  {% if my_bool %}
  - name: 'echo "It is true."'
  {% else %}
  - name: 'echo "Is it not true."'
  {% endif %}
```

#### for
```jinja
{% set my_list = ['a', 'b', 'c'] %}
{% for current in my_list %}
jinja_for_{{ current }}:
  cmd.run:
  - name: "echo 'Current value is {{ current }}'"
{% endfor %}
```

#### macro
```jinja
{% macro exclaim(string) -%}
{{ string + '!!!' -}}
{%- endmacro %}
jinja_macro:
  cmd.run:
  - name: "echo {{ exclaim('Yay') }}"
```

#### include
```jinja
{# from.sls #}
{% include 'jinja/some_vars.jinja'  with context %}

{# some_vars.jinja #}
{% set var = 'the string' %}
some_var_include:
  cmd.run:
  - name: "echo 'From include, var is {{ var }}'"
```

#### from
```jinja
{# from.sls #}
{% from "jinja/vars.jinja" import my_var as the_var with context %}
jinja_from:
  cmd.run:
  - name: "echo 'The var is {{ the_var }}'"

{# vars.jinja  #}
{% set my_var = 'more strings' %}
```

### 和grains配合
salt对jinja模板提供了一些和grains配合的方式
```jinja
{% set name = grains['id'] %}
jinja_grains:
  cmd.run:
  - name: "echo 'My name is {{ name }}'"
```

salt还支持在jina中执行命令
```jinja
{% set who = salt['cmd.run']('whoami') %}
jinja_cmd:
  cmd.run:
  - name: "echo 'Whoami gives {{ who }}'"
```

以及使用grains.filter_by方法
```jinja
{% set all_users = {
    'lvchenggang01.focuschina.com': ['wilma'],
    'salt.slave.com': ['wilma', 'barney', 'betty'],
} %}
{% set cur_users = salt['grains.filter_by'](all_users, grain='id') %}

show_users:
  cmd.run:
  - name: "echo 'User list is {{ cur_users }}'"
```

### 自定义执行模块(module)
步骤如下:

1. 在 salt 的file base目录下创建`_modules`目录

2. 编写python脚本
	```python
	import logging
	logger = logging.getLogger(__name__)
	
	def world():
	    return 'Hello, world.'
	
	def id():
	    id = __grains__['id']
	    logger.debug('Found grain id: {0}'.format(id))
	    return 'Hello, {0}.'.format(id)	
	```

3. 进行模块同步到minion
	```shell
	salt '*' saltutil.sync_modules
	```

	模块会被同步到minion配置文件(/etc/salt/minion)的cachedir配置的目录下

4. 运行执行模块
	```shell
	salt '*' hello.world
	```

### 自定义state
步骤如下:

1. 在 salt 的file base目录下创建`_states`目录

2. 编写python脚本
	```python
    comments = ""
    if file_ok:
        comments += 'File exists ({0})\n'.format(tmp_file)
    else:
        comments += 'File created ({0})\n'.format(tmp_file)
    if content_ok:
        comments += 'Contents correct ({0})\n'.format(file_contents)
    else:
        comments += 'Contents updated ({0})\n'.format(contents)
    return_dict['comment'] = comments

    # Check if this is a test run, if so do not change anything.
    if __opts__['test'] == True:
        return_dict['result'] = None
        return_dict['changes'] = {}
        if not content_ok:
            return_dict['changes'] = {
                'contents': {
                    'old': file_contents,
                    'new': contents
                }
            }
        return return_dict

    if not content_ok:
        with open(tmp_file, 'w') as fp:
            contents += "\n"
            fp.write(contents)
        return_dict['result'] = True
        return_dict['changes'] = {
            'contents': {
                'old': file_contents,
                'new': contents
            }
        }
    else:
        return_dict['changes'] = {}
        return_dict['result'] = True

    return return_dict
	```

3. 定义一个state, 使用自定义的state命令
	```yaml
	custom_state:
	  custom.enforce_tmp:
	  - name: foo
	  - contents: bar
	```

4. 进行state同步到minion
	```shell
	salt '*' saltutil.sync_states
	```
	
5. 运行state
	```shell
	salt '*' salt.sls custom
	```

### 自定义grain
步骤如下:

1. 在 salt 的file base目录下创建`_grains`目录

2. 编写python脚本
	```python
	"""
	Custom grains for the example hosts.
	"""
	
	
	import platform
	import logging
	logger = logging.getLogger(__name__)
	
	
	def _get_hostname():
	    hostname = platform.node()
	    logger.debug('Using hostname: {0}'.format(hostname))
	    return hostname
	
	def set_myenv():
	    """
	    Set the 'myenv' grain based on the host name.
	    """
	    grains = {}
	    hostname = _get_hostname()
	    
	    if hostname.startswith('lvchenggang01'):
	        grains['myenv'] = 'prod'
	    elif hostname.startswith('salt.slave'):
	        grains['myenv'] = 'dev'
	    return grains
	
	def set_roles():
	    """
	    Set the 'roles" grain based on the host name.
	    """
	    grains = {}
	    hostname = _get_hostname()
	    
	    if hostname.startswith('lvchenggang01'):
	        grains['roles'] = ['webserver', 'appserver']
	    elif hostname.startswith('salt.slave'):
	        grains['roles'] = ['webserver', 'appserver', 'database']
	    return grains
	```

3. 为了测试, 先删除minion上现有的grains
	```shell
	salt \* cmd.run 'rm /etc/salt/grains'
	```

4. 重启minion
	```shell
	salt \* service.restart salt-minion
	```

5. 同步grains到各个minion
	```shell
	salt \* saltutil.sync_grains
	```

6. 验证
	```shell
	salt \* grains.item myenv roles
	```

grain的执行顺序为:

1. 核心grains

2. 自定义的grain 模块

3. 在/etc/salt/grains中自定义的grains

4. 在minion配置中自定义的grains

### 外部pillar
使用步骤如下:

1. 在`/etc/salt/master.d/`目录下创建一个外部模块配置文件ext-modules.conf
	```
	extension_modules: /srv/salt/modules
	```

2. 在外部模块目录下(上面的/srv/salt/modules)使用python脚本创建外部模块
	```python
	def __virtual__():
	    return True
	
	__all_users = {
	    'wilma': {'uid': 2001, 'full': 'Wilma Flintstone'},
	    'fred': {'uid': 2002, 'full': 'Fred Flintstone'},
	    'barney': {'uid': 2003, 'full': 'Barney Rubble'},
	    'betty': {'uid': 2004, 'full': 'Betty Rubble'},
	    'app': {'uid': 9001, 'full': 'App User'},
	}
	
	def ext_pillar(minion_id, pillar, *args, **kwargs):
	    """
	    Return the list of users for the given minion.
	    """
	    users = {}
	    users['app'] = __all_users['app']
	    if minion_id == 'lvchenggang01.focuschina.com':
	        users['wilma'] = __all_users['wilma']
	    elif minion_id == 'salt.slave.com':
	        users['wilma'] = __all_users['wilma']
	        users['barney'] = __all_users['barney']
	        users['betty'] = __all_users['betty']
	
	    return {'my_users': users}
	```

3. 修改pillar.conf(`/etc/salt/master.d/pillar.conf`),加入对外部模块的引用
	```yaml
	pillar_roots:
	  base:
	  - /srv/salt/pillar/base
	
	ext_pillar:
	  - my_users: []	
	```

4. 重启master
	```shell
	systemctl restart salt-master
	```

5. 验证
	```shell
	salt '*' pillar.item my_users
	```

## master上的秘密

### salt-run
runner就像前面说到的执行模块. 区别在于: 执行模块是在minion上执行命令, 并将结果发送给master; 而runner是在master上执行,不依赖于任何minion. 举个例子来说: 
```
salt '*' test.ping	# master将执行模块test.ping发送给各个minion, 每个minion执行ping命令,并将结果发回给master
salt-run test.ping	# master上执行执行ping命令, 看是否能ping通各个minion
```

#### 管理minion
salt-run提供了manage模块用于对minion的管理
```shell
salt-run manage.up		#查看所有连通的minion
salt-run manage.down		#查看所有断开的minion
salt-run manage.status	#查看所有minion状态
```

#### 管理job
salt-run提供了job模块用于查看任务执行的情况
```shell
salt '*' test.sleep 10		#模拟一个耗时任务. 如果在任务执行时按Ctrl+C, 任务不会结束, 但会显示jobid
salt-run jobs.lookup_jid 20150226175035298308	# 查看某个任务的状态. 注意, 只有在任务结束后才有返回结果.
salt-run jobs.list_jobs		#查看所有任务
```

### runner编排
runner任务也可以进行编排. 举例说明如下:

1. 编写sls文件
	```yaml
	# /srv/salt/file/base/orch/web.sls

	{% set myenv = 'stage' %}
	data_update:
	  salt.state:
	  - tgt: 'G@roles:database and G@myenv:{{ myenv }}'
	  - tgt_type: compound
	  - sls: database.update
	
	web_update:
	  salt.state:
	  - tgt: 'G@roles:webserver and G@myenv:{{ myenv }}'
	  - tgt_type: compound
	  - sls: roles.webserver
	  - require:
	    - salt: data_update
	    
	# /srv/salt/file/base/database/update.sls
	database_update:
	  file.managed:
	  - name: /tmp/data.txt
	  - contents: 'more data and just some random data'
	```

2. 执行命令`state.orchestrate`
	```shell
	salt-run state.orchestrate orch.web
	```

### 事件系统
如前所述, salt底层使用zeroMQ来作为事件的发布-订阅系统.每个事件(消息)都有个以`salt/`开头的标签, 事件的持久化使用msgpack方式. 比如
```
salt/job/20141201051607849201/ret/minion1.example
```

我们可以在minion上使用`event.send`向master发送事件
```shell
salt-call event.send example/test '{my_key: some_value}'
```
, 如果master的日志级别设置为debug(/etc/salt/master配置项log_level), 则可以在master的日志文件看到收到的事件

#### reactor
reactor模型可以让master在收到事件后执行相应的动作. 其步骤如下:
1. /etc/salt/master.d/目录下配置reactor配置文件:
	```yaml
	# vim: set filetype=yaml:
	reactor:
	- 'example/*':
	  - /srv/salt/reactor/track_example.sls
	```
	并重启master

2. 配置收到事件执行的sls
	```yaml
	track_example_tag:
	  local.file.append:
	  - tgt: master.example
	  - arg:
	    - /tmp/reactor_example.txt
	    - {{ data }}
	```

3. 根据上面的sls, 需要创建出临时文件/tmp/reactor_example.txt
	```shell
	touch /tmp/reactor_example.txt
	```

4. minion上执行salt-call,进行事件发送
	```shell
	salt-call event.send example/test '{my_key: some_value}'
	```

5. 查看/tmp/reactor_example.txt是否收到消息
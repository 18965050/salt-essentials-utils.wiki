## API
salt提供了两种API: 
- LocalClient: master使用(类似执行salt)
	```python
	#!/usr/bin/env python
	
	import getpass
	import logging
	import sys
	import salt.client
	import salt.log
	
	salt.log.setup_console_logger()
	logger = logging.getLogger(__name__)
	logger.setLevel(logging.WARN)
	
	try:
	    master_client = salt.client.LocalClient()
	    all_users = master_client.cmd('*', 'user.list_users')
	except salt.exceptions.EauthAuthenticationError:
	    logger.fatal('Could not authenitcate with master.')
	    cur_user = getpass.getuser()
	    if cur_user != 'root':
	        logger.fatal('Trying running as root (sudo).')
	    sys.exit(1)
	
	for min in all_users:
	    print min
	    for user in all_users[min]:
	        if user.startswith('a'):
	            print "  ", user
	```

- Caller: minion使用(类似执行salt-call)
	```python
	#!/usr/bin/env python
	
	import logging
	import salt.client
	import salt.log
	
	salt.log.setup_console_logger()
	logger = logging.getLogger(__name__)
	logger.setLevel(logging.WARN)
	
	salt_client = salt.client.Caller()
	grains = salt_client.function('grains.items')
	
	for grain in grains:
	    if grain.startswith('os'):
	        print 'Key {0} = {1}'.format(grain, grains.get(grain))
	```

对于salt配置文件的访问也分为:
- client_config: 解析master的配置文件
	```python
	#!/usr/bin/env python
	import salt.config
	_MASTER_CONFIG_FILE = '/etc/salt/master'
	master_config = salt.config.client_config(_MASTER_CONFIG_FILE)
	print 'Return port: {0}'.format(master_config.get('ret_port'))
	print 'Publish port: {0}'.format(master_config.get('publish_port'))
	```

- minion_config: 解析minion配置文件
	```python
	#!/usr/bin/env python
	
	import salt.config
	
	_MINION_CONFIG_FILE = '/etc/salt/minion'
	
	minion_config = salt.config.minion_config(_MINION_CONFIG_FILE)
	
	print 'Master: {0}'.format(minion_config.get('master'))
	```

### 自定义runner
步骤如下:

1. `/etc/salt/master.d`目录下配置runner配置文件:
	```yaml
	# vim: set filetype=yaml:
	runner_dirs:
	- /srv/salt/runner
	```

2. 编写python脚本
	```python
	#!/usr/bin/env python
	
	import salt.client
	
	def procs(num_procs_raw):
	    '''
	    Show any minions that are above a certain number of processes.
	    '''
	    master_client = salt.client.LocalClient()
	    num_procs = int(num_procs_raw)
	    all_procs = master_client.cmd('*', 'cmd.run', ['ps -e | wc -l'])
	    for minion in all_procs.keys():
	        cur_procs = int(all_procs[minion])
	        if cur_procs > num_procs:
	            print 'Minion {0}: {1} > {2}'.format(minion, cur_procs, num_procs)
	```

3. master上salt-run运行
	```python
	salt-run monitor.procs 80
	```

上述方式是使用salt-run来运行自定义runner的, 我们也可以使用python API方式来运行.
```python
#!/usr/bin/env python

import salt.runner
import salt.config

master_opts = salt.config.client_config('/etc/salt/master')
run_client = salt.runner.RunnerClient(master_opts)

jobs = run_client.cmd('jobs.list_jobs', [])

for job_id in jobs:
    job_data = jobs[job_id]
    print '{0} started at: {1}'.format(job_id, job_data['StartTime'])
```

直接执行此python脚本即可

## 拓扑和配置选项

### master配置项
master配置中有这么几个目录需要注意:
![master目录](attachment/img/4/master-directories.png)

日志配置相关的选项有:
- log_file: 日志文件. 不一定在磁盘空间中, 也可以是网络
- log_level/log_level_logfile: console/日志文件的日志级别 
- log_fmt_console/log_fmt_logfile: console/日志文件的日志格式
- log_granular_levels: 细粒度的日志级别控制. 比如什么用户对于执行什么命令module, 其日志级别为什么


ACL控制: ACL控制包括两方面, 一是用户需要具有目录或文件访问权限(chmod), 另一个是在配置文件中的client_acl配置项

### 拓扑

#### masterless minion
minion上执行`salt call`还是需要和master进行通信的, 这是因为需要从master上更新pillar和其他数据, 我们可以使用`--local`选项来屏蔽和master的通信, 这样就变成了masterless minion
```shell
# 停掉salt-master
systemctl stop salt-master

# minion上执行
salt-call --local test.ping
```

这种方式比较麻烦, 我们可以修改minion配置文件, 使其启动时就添加了local选项
```yaml
# /etc/salt/minion.d/masterless.conf
file_client: local

salt-call test.ping		#自动添加了local选项
```

因为此时minion不和master进行通信, 因此minion需要知道从哪寻找数据文件, 我们可以修改上述的masterless.conf
```yaml
file_client: local

file_roots:
  base:
  - /srv/salt/local/file/base
```

这样, 我们就可以像之前那样, 使用sls文件了
```yaml
# /srv/salt/local/file/base/top.sls
base:
  '*':
  - mytest

#/srv/salt/local/file/base/mytest.sls
mytest:
  test.succeed_with_changes:
  - name: foo

# 执行
salt-call --log-level=warning state.show_top
salt-call --log-level=warning state.highstate
```

#### 对等系统
peer指的是master运行一些minion通过master给所有的minion发送命令.举例说明下:

1. /etc/salt/master.d/ 目录下天津peer.conf
	```yaml
	peer:
	  salt.slave.com:
	  - test.*
	```

	重启master

2.  确保minion没有运行在上述`local`模式下,minion上执行
	```shell
	salt-call publish.publish '*' test.ping
	```

	这样,minion上的salt-call会转而代理给master的salt执行了

我们还可以让minion通过`publish.runner`执行原本只能在master上执行的salt-run(这里不赘述了)

#### syndication master
syndication master用在大集群管理中. 在这种环境中, 由于存在多数据中心等情况, 往往不能只有master和minion这种两层的结构, 而是需要一个树状的结果. syndication master节点就是这个树状结构的中继节点, 其下管理着一些minion, 其上连接到另一个父master.

#### multiple master
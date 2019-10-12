Welcome to the ssh-copy-id wiki!

# 1)目标机器ssh配置
ps : 需要在~/.ssh/config添加下面配置,如果没有config文件则创建

Host host_dev  #目标机器在本机的别名
  HostName 192.168.1.222 #目标机器IP
  Port 10086 #指定连接ip的端口

Host *
  User                        public   #登录目标机所使用的账户名
  IdentityFile                ~/.ssh/id_rsa #登录目标机所使用的私钥,
  GSSAPIAuthentication        no
  TCPKeepAlive                yes
  ServerAliveInterval         60

# 2)ssh-copy-id 将公钥传入目标机器本地 (没有的话用ssh-keygen生成)
Ssh-copy-id  ~/.ssh/pubkey  name@targetip 
ssh-copy-id 将key写到远程机器的 ~/ .ssh/authorized_key.文件中
每次执行都会累加一条授权记录


# 3)Docker 开放2375端口，提供给外部访问
ExecStart=/usr/bin/dockerd -H tcp://0.0.0.0:2375 -H unix://var/run/docker.sock \
这样配置之后docker的daemon.json就不需要配置两个参数


# 4)当在daemon.json配置
"hosts":[
    "unix:///var/run/docker.sock",
    "tcp://0.0.0.0:2375"
  ]
之后需要把docker-service文件中的 -H fd://删除

systemctl daemon-reload 注意重新加载后台配置文件的变更
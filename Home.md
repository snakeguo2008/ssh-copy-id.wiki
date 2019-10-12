Welcome to the ssh-copy-id wiki!

1)目标机器ssh配置（需要在~/.ssh/config添加下面配置,如果没有config文件则创建）
Host host_dev  #目标机器在本机的别名
  HostName 192.168.1.222 #目标机器IP
  Port 10086 #指定连接ip的端口

Host *
  User                        public   #登录目标机所使用的账户名
  IdentityFile                ~/.ssh/id_rsa #登录目标机所使用的私钥,
  GSSAPIAuthentication        no
  TCPKeepAlive                yes
  ServerAliveInterval         60

2)ssh-copy-id 将公钥传入目标机器本地 (没有的话用ssh-keygen生成)
Ssh-copy-id  ~/.ssh/pubkey  name@targetip 
ssh-copy-id 将key写到远程机器的 ~/ .ssh/authorized_key.文件中
每次执行都会累加一条授权记录

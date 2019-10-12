Welcome to the ssh-copy-id wiki!

1)ssh-copy-id 将公钥传入目标机器本地 (没有的话用ssh-keygen生成)
Ssh-copy-id  ~/.ssh/pubkey  name@targetip 
ssh-copy-id 将key写到远程机器的 ~/ .ssh/authorized_key.文件中
每次执行都会累加一条授权记录

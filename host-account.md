## 创建账号和目录

```
adduser dian
```

## 生成公钥
```
ssh-keygen -t rsa  
```

## 在目标服务上设置信任key
```
copy local:id_rsa.pub to remote:~/.ssh/authorized_keys
```

```
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## 配置sudo

```
# edit /etc/sudoers
user   ALL=(ALL)       NOPASSWD: ALL
```
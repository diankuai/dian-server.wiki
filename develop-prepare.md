
### 准备Python环境 (建议使用 [virtualenvwrapper](https://github.com/diankuai/dian-server/wiki/virtualenvwrapper) )
```
pip install -r requirements.txt
```

### 初始化数据表(过程中不要创建superuser)
```
python manage.py syncdb
```

### 创建superuser
```
python manage.py createsuperuser
```

### 创建本地配置文件
```
cp dian/local/local_settings_sample.py dian/local/local_settings.py
```


### Install rabbitmq on mac os

开发环境(mac)

```
brew install rabbitmq
ln -sfv /usr/local/opt/rabbitmq/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.rabbitmq.plist
```
add PATH=$PATH:/usr/local/sbin to your .bash_profile or .profile or .zshrc

The server can then be started with rabbitmq-server. All scripts run under your own user account. Sudo is not required.
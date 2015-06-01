#### 安装配置rabbitmq

```
brew install rabbitmq
```

配置.bash_profile

```
export PATH=/usr/local/sbin:$PATH
```

启动服务并配置用户名密码

```
rabbitmq-server
rabbitmqctl add_user dian dian
rabbitmqctl add_vhost dianvhost
rabbitmqctl set_permissions -p dianvhost dian ".*" ".*" ".*"
```

#### 安装配置celery
```
pip install celery
pip install django-celery

# in django settings.py
import djcelery
djcelery.setup_loader()
BROKER_URL = 'amqp://dian:dian@localhost:5672/dianvhost'

# start celery
python manage.py celery worker --loglevel=info
```


#### Install rabbitmq on mac os

开发环境(mac)

```
brew install rabbitmq
ln -sfv /usr/local/opt/rabbitmq/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.rabbitmq.plist
```
add PATH=$PATH:/usr/local/sbin to your .bash_profile or .profile or .zshrc

The server can then be started with rabbitmq-server. All scripts run under your own user account. Sudo is not required.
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
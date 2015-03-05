# 系统要求

CentOS 7

更新系统及安装常用软件

```
yum -y update
yum install vim git tmux
```

# dian-server 安装


## install nginx

(如果不建立 .repo 文件而直接执行 yum 进行安装的话，会安装一个很低的版本。)

To add nginx yum repository, create a file named /etc/yum.repos.d/nginx.repo and paste one of the configurations below:

```
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

```
yum install nginx
systemctl start nginx.service
```






关闭防火墙
```
// 以下内容不适用于centos7
service iptables stop
chkconfig iptables off
chkconfig iptables —list|grep iptables
[cmd]      iptables            0:off     1:off     2:off     3:off     4:off     5:off     6:off
```


## install pip

http://pip.readthedocs.org/en/latest/installing.html

## install uwsgi

ref: http://uwsgi-docs.readthedocs.org/en/latest/tutorials/Django_and_nginx.html

```
yum install libevent-devel python-devel
pip install uwsgi
```


## install supervisor

```
pip install supervisor
```


## install mysql


To install MySQL, we do install mariadb like this:

```
yum -y install mariadb-server mariadb
```

```
sudo yum install mariadb-devel.x86_64
```

Then we create the system startup links for MySQL (so that MySQL starts automatically whenever the system boots) and start the MySQL server:

```
systemctl start mariadb.service
systemctl enable mariadb.service
```

Set passwords for the MySQL root account:

```
mysql_secure_installation
```

edit /etc/my.cnf 
Add under mysqld the following code snippet

```
init_connect='SET collation_connection = utf8_unicode_ci'
init_connect='SET NAMES utf8'
character-set-server=utf8
collation-server=utf8_unicode_ci
skip-character-set-client-handshake
```


## 创建账号

[账号准备](host-account)

## 获取代码(with user dian)
```
cd ~
git clone ...
```

```
cd [dian-server]
# sudo pip install virtualenv
virtualenv -p /usr/bin/python2.7 .venv
source .venv/bin/activate
pip install -r requirements.txt
```

准备django静态文件

```
cd [dian-server]
source .venv/bin/activate
cd dian
python manage.py collectstatic
```

## 准备本地配置文件

```
cd [dian-server]/dian
cp local/local_settings_samples.py local/local_settings.py
```
then edit local_settings.py


## 准备数据库

```
mysql> create database dian;
mysql> create user dian;
mysql> grant all privileges on dian.* to dian@localhost identified by '123456';
mysql> flush privileges;
```

```
cd [dian-server]
source .venv/bin/activate
cd [dian-server]/dian
python manage.py syncdb
(do not create super user in syncdb)
python manage.py migrate
python manage.py createsuperuser
```


## 配置 nginx


link [dian-server]/dian_nginx.conf to nginx

```
sudo ln -s /home/dian/dian-server/run/dian_nginx.conf /etc/nginx/conf.d/
```

edit /etc/nginx/nginx.conf

set 

```
user = dian
```


## 配置 supervisor

```
sudo mkdir /var/run/dian
sudo chown dian:dian /var/run/dian
sudo mkdir /var/log/dian
sudo chown dian:dian /var/log/dian
```

配置文件样例

```
echo_supervisord_conf > /etc/supervisord.conf
```

开启API服务

```
supervisord -c [dian-server]/supervisord.conf
```

重启服务

```
supervisorctl -c [dian-server]/supervisord.conf restart all
```

关闭全部服务

```
ps -ef|grep uwsgi|awk '{print $2}'|xargs kill -9
```

## 配置 rabbitmq

How can I install the packages from the EPEL software repository?

```
rpm -Uvh http://download.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
```

安装rabbitmq-server

```
yum install erlang
rpm --import http://www.rabbitmq.com/rabbitmq-signing-key-public.asc
yum install rabbitmq-server
```

配置自启动 及 启动rabbitmq
```
sudo systemctl enable rabbitmq-server.service
sudo systemctl start rabbitmq-server.service
```
配置rabbitmq
```
rabbitmqctl add_user dian 123456
rabbitmqctl add_vhost /dian
rabbitmqctl set_permissions -p /dian dian ".*" ".*" ".*"
```

配置django
[dian_project]/dian/local/local_settings.py 中，配置以下关于djcelery的内容：

BROKER_HOST = "127.0.0.1"
BROKER_PORT = 5672
BROKER_VHOST = "/kratos"
BROKER_USER = "kratos"
BROKER_PASSWORD = "xxxxxx"

使用异步框架

启动celery-worker
在dian的python环境下，执行：

cd [dian_project]
./run/run_celery_worker.sh

目前的配置，日志文件临时记录在：

/tmp/rabbitmq.log


## 配置dian服务

```
sudo cp /home/dian/dian-server/run/dian.service /usr/lib/systemd/system/
sudo ln -s /home/dian/dian-server/run/dian-run.conf /usr/lib/tmpfiles.d/
```

```
#设置开机启动服务
systemctl enable dian.service
```

```
# 启动服务
systemctl start dian.service
# 重启服务
systemctl reload dian.service
# 停止服务
systemctl stop dian.service
```






# dian-ui 安装




## install node

Run as root on RHEL, CentOS or Fedora:

```
curl -sL https://rpm.nodesource.com/setup | bash -
```

Then install, as root:

```
yum install -y nodejs
```

## install yeoman
```
npm install -g yo bower grunt-cli gulp
```

## install ruby  & compass
```
yum install ruby
yum install rubygems
yum install ruby-devel
```

```
gem install compass
```

maybe need: 

```
sudo gem sources -a http://ruby.taobao.org/
sudo gem sources -r https://rubygems.org/
```


## 获取代码
```
cd ~
git clone ...
```

## 编译ui
```
cd [dian-ui]
npm install
bower install
cp app/scripts/config_sample.js app/scripts/config.js
grunt build
```
# docker及docker-compose安装

参见 [docker官方文档](https://docs.docker.com)

# 初始化开发环境

## 准备docker容器

```
cd [dian-server]
docker-compose up
```

**All right!**

## 数据库初始化

```
docker-compose run server python dian/manage.py syncdb
# 不要在过程中创建superuser

docker-compose run server python dian/manage.py createsuperuser
```

## 配置hosts

按照点快标准，通常添加以下：

```
# diankuai
127.0.0.1   redis
127.0.0.1   mysql
127.0.0.1   rabbitmq
192.168.99.100  dev.api.diankuai.cn
# 192.168.99.100为docker-machine的IP
127.0.0.1   dev.c.diankuai.cn
127.0.0.1   dev.wp.diankuai.cn
```

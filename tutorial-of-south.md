### 部署服务器上model更新时的操作


#### 在项目中不使用south

如果觉得south难搞定，可以按以下办法放弃使用：

1. 删除数据库

2. 移除south的相关文件

```
cd [dian-server]/dian
find . -type d|grep migrations|xargs rm -rf
```

以后每次model变化后，执行以下命令初始化数据库：

```
python manage.py syncdb
python manage.py migrate
```

#### 快捷操作

```
workon dian
cd [dian-server]
./tools/batch_shemamigration.sh
python dian/manage.py migrate
```


#### 对于已正常应用了south的app（django中的app）

```
# 需在dian的python环境下
cd [dian-server]/dian
python manage.py schemamigration [app_name] --auto
python manage.py migrate [app_name]
```

其中：

* dian-server: dian根目录
* app_name: 项目中django的app名称，比如：account，restaurant

---

#### 对于未正常应用south的模块

首先执行初始化

```
python manage.py schemamigration [app_name] --initial
```

##### 如果model创建，但是还没通过syncdb创建数据表

```
python manage.py migrate [app_name]
```

##### 如果已存在和model对应的数据表

```
python manage.py migrate [app_name] --fake
```

修改model，然后

```python
python manage.py schemamigration [app_name] --auto
python manage.py migrate [app_name]
```

---

参考： http://south.readthedocs.org/en/latest/tutorial/part1.html
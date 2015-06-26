# 用处

在model有变更后，能够保持数据库中数据不丢的情况下，对数据库的表结构进行改变。
不然在开发中，每次model改变，都要删掉对应的表然后重新执行syncdb。

# 用法

## 常规情况

### 第一次建表

全新的工程（各模块下没有migrations文件），配置好数据库连接后

首先执行syncdb，会正常建立各model的数据表

```
python manage.py syncdb
```

有的第三方包（比如djcelery）内部也会使用south，并内部已包含migrations文件，就会提示：

```
Not synced (use migrations):
 - djcelery
 - rest_framework.authtoken
(use ./manage.py migrate to migrate these)
```

按照以上操作，执行一遍 ```python manage.py migrate```，所有的表就会正常建好。

### 初始化south的migrations文件

不做此步，则工程目录就跟没有使用south一样，每次改变model，都重复上面的方法重新建表就行。


针对每一个有model的模块，分别执行初始化：

```
python manage.py schemamigration [app_name] --initial
```

或者，使用快捷脚本，直接对工程所有模块批量修改:

```
cd [dian-server]
./tools/batch_init_shemamigration.sh
```

### 更新数据表

当某个model的定义改变之后（本地改代码或者pull了最新代码），数据库中的表结构显然和model定义不一样了。

执行以下命令，对相应的模块进行表结构的同步：

```
cd [dian-server]/dian
python manage.py schemamigration [app_name] --auto
python manage.py migrate [app_name]
```

或者，使用快捷脚本，对工程中全部模块批量操作：

```
cd [dian-server]
./tools/batch_shemamigration.sh
python dian/manage.py migrate
```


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
### 部署服务器上model更新时的操作

#### 对于已使用过south的app（django中的app）

```python
# 需在dian的python环境下
cd [dian-server]/dian
python manage.py schemamigration [app_name] --auto
python manage.py migrate [app_name]
```

其中：

* dian-server: dian根目录
* app_name: 项目中django的app名称，比如：account，restaurant

---

#### 对于未使用过south的模块

##### 如果model创建，但是还没通过syncdb创建数据表

```python
python manage.py schemamigration [app_name] --initial
python manage.py migrate [app_name]
```

##### 如果已存在和model对应的数据表

```python
python manage.py migrate [app_name] --fake
```
修改model，然后

```python
python manage.py schemamigration [app_name] --auto
python manage.py migrate [app_name]
```
---

参考： http://south.readthedocs.org/en/latest/tutorial/part1.html
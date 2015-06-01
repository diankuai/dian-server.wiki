
### 准备Python环境 (建议使用 [virtualenvwrapper](https://github.com/diankuai/dian-server/wiki/virtualenvwrapper) )

```python
# workon xxxx (to entry python virtual env)
cd [dian-server]
pip install -r requirements.txt
```

### 创建本地配置文件
```
cd [dian-server]
cp dian/local/local_settings_sample.py dian/local/local_settings.py
```

其中，关键配置项：

```
DATABASES - 数据库配置，注释掉默认使用 sqlite （会在 [dian-server]/dian 下建立 db.sqlite3 文件）
CORS_ORIGIN_WHITELIST - 允许访问 api 服务的域名
```

### 初始化数据表(过程中不要创建superuser)
```
cd [dian-server]/dian
python manage.py syncdb
```

### 创建superuser
```
python manage.py createsuperuser
```

### 运行服务
```
python manage.py runserver 
```


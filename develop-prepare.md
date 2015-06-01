
### 准备Python环境 (建议使用 [virtualenvwrapper](https://github.com/diankuai/dian-server/wiki/virtualenvwrapper) )

```python
cd [dian-server]
# workon xxxx (to entry python virtual env)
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


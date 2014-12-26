## virtualenvwrapper

The best way to explain the features virtualenvwrapper gives you is to show it in use.

---

### 安装

```
sudo  pip install virtualenvwrapper
# ...
export WORKON_HOME=~/Envs
mkdir -p $WORKON_HOME
source /usr/local/bin/virtualenvwrapper.sh
```

为方便使用，可以把以下内容加入到 .bashrc一类文件中

```
export WORKON_HOME=~/Envs
source /usr/local/bin/virtualenvwrapper.sh
```

---

### 常用命令

```
# 创建新的python运行环境()
mkvirtualenv [name]

# 切换至其他python环境
workon [another name]

# 退出当前python运行环境
deactivate

# 删除指定的python运行环境
rmvirtualenv [name]

# 列出全部
lsvirtualenv

```
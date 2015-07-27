# dian日志工具

## 使用

文件中加载logger：

```python
import logging
logger = logging.getLogger('dian')
```

使用logger:

```python
logger.debug('debug level: 本地调试时的信息')
logger.info('info level: 业务需要跟踪的信息，或者需要临时线上调试时使用')
```

生成环境下的统一配置：
```DEBUG = True```时，logger.debug才有效

## 查看

#### 本地开发（使用工程默认的配置文件）

可在以下位置看到日志内容：

* console
* [dian-server]/dian/log_dian_server.log

#### 生产环境

可在以下位置看到日志内容：

* /var/log/dian/dian_server_stdout.log
* /var/log/dian/log_dian_server.log

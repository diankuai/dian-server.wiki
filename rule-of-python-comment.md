# 编码风格

### 引用需分行列出

正确：

```python
from rest_framework.serializers import ModelSerializer
from rest_framework.serializers import IntegerField
from rest_framework.serializers import SerializerMethodField
from rest_framework.serializers import TimeField
```
错误

```python
from rest_framework.serializers import ModelSerializer, IntegerField, SerializerMethodField, TimeField
```

### 不能使用相对引用

正确

```python 
from registration.serializers import RegistrationSerializer
```


错误

```python
from .serializers import RegistrationSerializer
```

# Python代码注释规范
## 函数注释
```python
def get_order(user_id, order_id):
    """
    :param user_id: id of user
    :type user_id: str
    :param order_id: id of order
    :type order_id: int

    :return: Order
    """
```
#### 类注释
```python
class Order(object):
    """
    Description of Order Class
    """
```
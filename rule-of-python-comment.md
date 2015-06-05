# 编码风格

### 引用需分行列出

正确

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

Example: 
    
```python

    @api_view(["POST"])
    def foo_view(request):
        """
        Your docs
        ---
        # YAML (must be separated by `---`)

        type:
          name:
            required: true
            type: string
          url:
            required: false
            type: url
          created_at:
            required: true
            type: string
            format: date-time

        # serializer: .serializers.FooSerializer
        # omit_serializer: false

        parameters_strategy: merge
        omit_parameters:
            - path
        parameters:
            - name: name
              description: Foobar long description goes here
              required: true
              type: string
              paramType: form
            - name: other_foo
              paramType: query
            - name: other_bar
              paramType: query
            - name: avatar
              type: file

        responseMessages:
            - code: 401
              message: Not authenticated
        """
```

详细参考：http://django-rest-swagger.readthedocs.org/en/latest/yaml.html

#### 类注释
```python
class Order(object):
    """
    Description of Order Class
    """
```
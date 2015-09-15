对 Django REST framework 只使用以下功能，其他功能均 **不能使用**

* 使用 Response 封装返回的对象
* 使用 serializer.data 序列化 model
* 使用 serializer.is_valid() 校验请求的数据
* 使用 status 下的状态码
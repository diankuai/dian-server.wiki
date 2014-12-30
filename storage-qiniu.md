
## 获取uptoken

```python
@api_view(["GET"])
def get_bang_logo_uptoken(request, bang_id):
    policy = qiniu.rs.PutPolicy(QINIU_UPLOAD_PUBLIC)
    uptoken = policy.token()
    rt = {
        "uptoken": uptoken
    }
    return Response(rt)
```

* 参考: https://github.com/bangx2/bang-server/blob/master/bangx2/bang/views.py

## 前端直接上传文件至七牛

* 参考: http://developer.qiniu.com/docs/v6/api/overview/up/form-upload.html
* 深入熟悉：http://developer.qiniu.com/docs/v6/api/overview/up/upload-models.html

## Why七牛

* http://developer.qiniu.com/docs/v6/api/overview/fop/
* http://developer.qiniu.com/docs/v6/api/overview/concepts.html
### 获取token

```
curl -X POST http://127.0.0.1:8000/api-token-auth/ -d username=david@dk26.com -d password=123456
```

```
{"token": "7a8c763aa45ff79acdd3f657ea8eda2b44b863ba"}
```

### 使用token调用接口

```
curl -X GET http://127.0.0.1:8000/account/my-account/ -H 'Authorization: Token 7a8c763aa45ff79acdd3f657ea8eda2b44b863ba'
```

```
{"username": "david@dk26.com", "email": "david@dk26.com", "alias": null}
```

# 餐厅管理页面相关

### 根据页面需求调用相应API ###

**_生成Table Type (POST)_** 
```
curl -X POST http://127.0.0.1:8000/restaurant/table-type/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d name=mid\ table -d min_seats=2 -d max_seats=5
```

```
{"id": 1, "name": "mid table", "min_seats": 2, "max_seats": 5}
```

**_获取Table Type列表 (GET)_**
```
curl -X GET http://127.0.0.1:8000/restaurant/table-type/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
[{"id": 1, "name": "mid table", "min_seats": 2, "max_seats": 5}, {"id": 2, "name": "mid table", "min_seats": 2, "max_seats": 5}]
```

**_获取Table Type单条信息 (GET)_**
```
curl -X GET http://127.0.0.1:8000/restaurant/table-type/2/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
{"id": 2, "name": "mid table", "min_seats": 2, "max_seats": 5}
```

**_修改Table Type信息 (PUT)_**
```
curl -X PUT http://127.0.0.1:8000/restaurant/table-type/2/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d min_seats=3
```

```
{"id": 2, "name": "mid table", "min_seats": 3, "max_seats": 5}
```

**_生成Table (POST)_**
```
curl -X POST http://127.0.0.1:8000/restaurant/table/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d table_number=22 -d table_type=2
```

```
{
    "id": 1,
    "table_number": "22",
    "table_type": 2,
    "status": "idle",
    "registration": null
}
```

**_获取Table 列表 (GET)_**
```
curl -X GET http://127.0.0.1:8000/restaurant/table/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
[{"id": 1, "table_number": "22", "table_type": 2, "status": "idle", "registration": null}]
```

**_获取单条Table信息(GET)_**
```
curl -X GET http://127.0.0.1:8000/restaurant/table/1/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
{"id": 1, "table_number": "minTable2", "table_type": 2, "status": "idle", "registration": null}
```

**_叫号过程，更新桌面状态(PUT)_**

通过table的状态转化，完成号码发放，包含以下几种情况
* table初始化状态idle到waiting的状态
* table从等待状态waiting，由于过号，再次叫号后切换到waiting状态
* table从就餐状态dining，由于结账，叫新号切换到waiting状态

所以无论处于哪种状态，只要是对table的status执行waiting状态的put更新，都是叫新号的过程，后台会启动叫号逻辑
```
curl -X PUT http://127.0.0.1:8000/restaurant/table/1/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d status=waiting
```

```
{"id": 1, "table_number": "minTable3", "table_type": 2, "status": "waiting", "registration": {"id": 1, "phone": "18600367128", "table_type": 2, "queue_number": 0, "table": 1}}
```

NOTE: 当没有新号时，返回的registration置为空，status为idle

**_其他table的更新操作，(PUT)_**

**餐厅信息的管理（名称，图片）**

# 顾客取号页面相关

* 获取餐厅信息（餐厅名称，欢迎背景图)

**获取用户默认餐厅（当前每个用户就只有一个餐厅，且一个餐厅只属于一个用户）**
```
curl -X GET http://127.0.0.1:8000/restaurant/default-restaurant/  -H 'Authorization: Token fe2ef88b9cc1a9ff4dd6b6766abe44c285552e32’
```

**创建餐厅（不在界面有这个功能，只是为测试和管理）**
```
curl -X POST http://127.0.0.1:8000/restaurant/create-restaurant/  -H 'Authorization: Token fe2ef88b9cc1a9ff4dd6b6766abe44c285552e32' -d name=ok
```
 
**_提交取号请求_**
```
curl -X POST http://127.0.0.1:8000/registration/registration/ -H 'Authorization: Token 36f8531a8d25b9bcd1a0a7e00e4282910a2ef5c3' -d phone=12 -d table_type=2
```

```
{"id": 5, "phone": "12", "table_type": 2, "queue_number": 5, "table": null, "expire": false}
```

**_ 获取当前叫号状态（每个类型的桌子当前各叫到多少号了，该号被分配在哪个桌子了)  _**

```
curl -X GET http://127.0.0.1:8000/restaurant/table-type-registration/ -H 'Authorization: Token e319369b049d36a74eea44c08e83152e19c5b7f2'
```

```
[{"table_number": "min1", "registration": {"id": 2, "phone": "132", "table_type": 1, "queue_number": 2, "table": 1, "expire": false}, "id": 1, "name": "min table"}, {"table_number": "mid1", "registration": {"id": 4, "phone": "141", "table_type": 2, "queue_number": 1, "table": 2, "expire": false}, "id": 2, "name": "mid table"}, {"table_number": null, "registration": null, "id": 3, "name": "large table"}]
```

    print 'string a is ok'

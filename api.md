### 获取登陆token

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

### 使用Table Type的api ###

#### POST ####

```
curl -X POST http://127.0.0.1:8000/table/table-type/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d name=mid\ table -d min_seats=2 -d max_seats=5
```

```
{"id": 1, "name": "mid table", "min_seats": 2, "max_seats": 5}
```

### 使用Table Type的List GET接口

```
curl -X GET http://127.0.0.1:8000/table/table-type/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
[{"id": 1, "name": "mid table", "min_seats": 2, "max_seats": 5}, {"id": 2, "name": "mid table", "min_seats": 2, "max_seats": 5}]
```

### 使用Table Type的delete接口

```
curl -X DELETE http://127.0.0.1:8000/table/table-type/1/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
NONE
```

### 使用Table Type的GET接口

```
curl -X GET http://127.0.0.1:8000/table/table-type/2/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
{"id": 2, "name": "mid table", "min_seats": 2, "max_seats": 5}
```
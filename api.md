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

**_POST_**
```
curl -X POST http://127.0.0.1:8000/restaurant/table-type/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d name=mid\ table -d min_seats=2 -d max_seats=5
```

```
{"id": 1, "name": "mid table", "min_seats": 2, "max_seats": 5}
```

**_List Get_**

```
curl -X GET http://127.0.0.1:8000/restaurant/table-type/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
[{"id": 1, "name": "mid table", "min_seats": 2, "max_seats": 5}, {"id": 2, "name": "mid table", "min_seats": 2, "max_seats": 5}]
```

**_Delete_**
```
curl -X DELETE http://127.0.0.1:8000/restaurant/table-type/1/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
NONE
```

**_GET_**
```
curl -X GET http://127.0.0.1:8000/restaurant/table-type/2/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
{"id": 2, "name": "mid table", "min_seats": 2, "max_seats": 5}
```

**_PUT_**
```
curl -X PUT http://127.0.0.1:8000/restaurant/table-type/2/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d min_seats=3
```

```
{"id": 2, "name": "mid table", "min_seats": 3, "max_seats": 5}
```

### 使用Table的API ###

**_POST_**
```
curl -X POST http://127.0.0.1:8000/restaurant/table/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d table_number=22 -d table_type=2
```

```
{
    "id": 1,
    "table_number": "22",
    "table_type": 2,
    "status": "idle",
    "regstration": null
}
```

**_List Get_**
```
curl -X GET http://127.0.0.1:8000/restaurant/table/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
[{"id": 1, "table_number": "22", "table_type": 2, "status": "idle", "regstration": null}]
```

**_GET_**
```
curl -X GET http://127.0.0.1:8000/restaurant/table/1/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
{"id": 1, "table_number": "minTable2", "table_type": 2, "status": "idle", "regstration": null}
```

**_PUT_**
```
curl -X PUT http://127.0.0.1:8000/restaurant/table/1/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d' -d table_number=minTable3
```

```
{"id": 1, "table_number": "minTable3", "table_type": 2, "status": "idle", "regstration": null}
```

**_DELETE_**
```
curl -X DELETE http://127.0.0.1:8000/restaurant/table/1/ -H 'Authorization: Token d8f6c22880ad4b8f38fed8db4fcc50e350849c1d'
```

```
None
```
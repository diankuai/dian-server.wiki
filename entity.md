# 2015.7.3日更新

[奖励模块实体](reward-module)

[游戏模块实体](game-module)

# 较早版本，未进行同步

### 顾客

```python
class Member(models.Model):
    """
    会员实体
    - 通过短信或者微信取号的会员
    """

    id = models.AutoField(primary_key=True)
    phone = models.CharField(max_length=20, null=True, blank=True)

    # openid	微信的openid，用户的唯一标识
    wp_openid = models.CharField(max_length=255, null=True, blank=True)
    # nickname	用户昵称
    wp_nickname = models.CharField(max_length=255, null=True, blank=True)
    # sex	用户的性别，值为1时是男性，值为2时是女性，值为0时是未知
    wp_sex = models.IntegerField(default=0)
    # province	用户个人资料填写的省份
    wp_province = models.CharField(max_length=255, null=True, blank=True)
    # city	普通用户个人资料填写的城市
    wp_city = models.CharField(max_length=255, null=True, blank=True)
    # country	国家，如中国为CN
    wp_country = models.CharField(max_length=255, null=True, blank=True)
    # headimgurl	用户头像，最后一个数值代表正方形头像大小（有0、46、64、96、132数值可选，0代表640*640正方形头像），用户没有头像时该项为空。若用户更换头像，原有头像URL将失效。
    wp_headimgurl = models.CharField(max_length=255, null=True, blank=True)
    # privilege	用户特权信息，json 数组，如微信沃卡用户为（chinaunicom）
    wp_privilege = models.CharField(max_length=255, null=True, blank=True)
```


### 餐厅

```python
class Restaurant(models.Model):
    """
    餐厅实体

    name: 餐厅名称
    file_key: 上传七牛的文件key
    """
    id = models.AutoField(primary_key=True)
    name = models.CharField(max_length=255, blank=False, null=False)
    file_key = models.CharField(max_length=255, blank=True, null=True)
    create_time = models.DateTimeField(auto_now_add=True)
    owner = models.ForeignKey(User, related_name="own_restaurants")
    openid = models.CharField(max_length=255, blank=True, null=True)
```


### 餐桌类型

```python
class TableType(models.Model):
    id = models.AutoField(primary_key=True)
    name = models.CharField(max_length=255, blank=False, null=False)
    min_seats = models.IntegerField("min seats", default=1)
    max_seats = models.IntegerField("max seats", default=1)
    restaurant = models.ForeignKey(Restaurant, related_name="table_types", null=True)
    next_queue_number = models.IntegerField(default=1, blank=False, null=False)
```


### 超时奖励策略类型

```python
class Strategy(models.Model):
    """
    超时策略，目前支持礼物和折扣两种模式
    """
    REWARD_TYPE = (
        ('gift', 'Gift'),
        ('discount', 'Discount'),
    )

    id = models.AutoField(primary_key=True)
    restaurant = models.ForeignKey(Restaurant, related_name="strategies", null=True)

    time_wait = models.IntegerField("waiting time in minutes", null=False, blank=False)
    reward_type = models.CharField(max_length=16, choices=REWARD_TYPE, default=REWARD_TYPE[0][0])
    reward_info = models.CharField(max_length=512, blank=False, null=False)
```


### 排号实体

```python
class Registration(models.Model):
    STATUS = (
        ('waiting', 'Waiting'),
        ('turn', 'Turn'),
        ('expired', 'Expired'),
        ('passed', 'Passed'),
    )

    id = models.AutoField(primary_key=True)
    phone = models.CharField(max_length=64, null=True, blank=True)
    queue_name = models.CharField(max_length=255, blank=True, null=True)
    queue_number = models.IntegerField("queue number", default=0)
    create_time = models.DateTimeField(default=datetime.datetime.now())
    end_time = models.DateTimeField(null=True)
    status = models.CharField(max_length=16, choices=STATUS, default=STATUS[0][0])

    # 此 table_type 只是临时存储，不可以被直接引用（最好去除此属性）
    table_type = models.ForeignKey('restaurant.TableType', related_name="registrations")
    
    # 记录冗余信息用于后续统计
    table_min_seats = models.IntegerField("min seats", default=1)
    table_max_seats = models.IntegerField("max seats", default=1)

    restaurant = models.ForeignKey('restaurant.Restaurant', related_name="registrations", null=True)

    # 顾客成员(通过短信或微信取号的)
    member = models.ForeignKey('account.Member', related_name="members",\
            null=True, on_delete=models.SET_NULL)

    # 取号方式 0: 手机取号  1: 微信取号
    reg_method = models.IntegerField("register method", default=0)
```

### 奖励记录（及相应奖励策略结合排号实体的副本）

```python
class StrategyDup(models.Model):
    """
    超时策略副本，目前支持礼物和折扣两种模式
    用于关联registration，registration被应用Strategy后，使用该表复制信息和关联
    规避用户删除Strategy后的信息丢失
    """
    REWARD_TYPE = (
        ('gift', 'Gift'),
        ('discount', 'Discount'),
    )

    id = models.AutoField(primary_key=True)
    strategy_id = models.BigIntegerField(null=False, blank=False)
    time_wait = models.IntegerField("waiting time in minutes", null=False, blank=False)
    reward_type = models.CharField(max_length=16, choices=REWARD_TYPE, default=REWARD_TYPE[0][0])
    reward_info = models.CharField(max_length=512, blank=False, null=False)
    registration = models.ForeignKey(Registration, null=False, related_name="strategies")
```

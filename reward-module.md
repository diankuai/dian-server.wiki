# 奖励模块

### Reward（奖品）

* restaurant(fk)
* type - 奖品类型 0：折扣 1：礼物
* content  - 折扣类型：百分比 or 礼物类型：礼物名称


### Strategy（奖励策略）

* restaurant(fk)
* reward(fk)
* type - 策略用处 0：排队超时，1：游戏，2：图片分享
* operator 条件运算符，目前默认均为 0：大于
* count - 条件数量

### Coupon（优惠券）

* member(fk)
* restaurant(fk)
* reward_type -  奖励类型 0：折扣 1：礼物
* reward_content - 奖励内容：8折 or 礼物名称
* strategy_condition - 获奖条件文本：游戏>85分
* create_time - 创建时间
* invalid_time - 过期时间
* code - 优惠码
* is_used - 是否兑换
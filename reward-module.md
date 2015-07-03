# 奖励模块

### Coupon

* member(fk)
* restaurant(fk)
* reward_type -  奖励类型 0：折扣 1：礼物
* reward_content - 奖励内容 8折 or 礼物名称
* strategy_condition - 获奖条件文本：游戏>85分
* create_time - 创建时间
* invalid_time - 过期时间
* code - 优惠码
* is_used - 是否兑换
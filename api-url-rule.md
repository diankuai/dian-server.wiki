# 原则一：返回结果类型

目前接口返回的全部json数据，最外层就两种形式：一个对象 or 一个列表


### 一个对象的，接口为 get-xxx

比如：

```
{
  status: 'ok'
}
```

### 一个列表的，接口为 list-xxx

**xxx 永远为实体的单数形式，不用为复数形式（因为动作已明显表示出了返回的数据含义）**

比如，返回为：

```
[
  {
    id:1
    ...
  },
  {
    id:2
    ...
  }
]
```

不建议的接口定义：

```
get-xxx[s] //复数形式不易区分，不如 list-xxx清晰
```

# 原则二：动作置前，实体名置后

正确：

```
get-xxx
get-detail-xxx
list-xxx
list-detail-xxx
```

错误:

```
get-xxx-detail
list-xxx-detail
```

* list-detail 为一个动词，列出详细
* xxx还是永远为实体单数，因为动作已清楚表示了含义


# 原则三：列出关键条件（也作为接口区分）

* 对于接口的关键参数，重点列出
* 也是为了区分接口

比如：

```
list-xxx-by-aaa
```

* 主要以 by-aaa 的形式体现
* 还有比如，order-by-bbb

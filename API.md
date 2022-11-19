
            'PB': '市净率',
            "JLV":"净利润",
            'MarketValue': '总市值',
            'FlowCapitalValue': '流通市值',
            'ChangePercent60Day': '60日涨跌幅',
            'ChangePercent360Day': '年初至今涨跌幅',
            'Speed': '涨速',
            'FiveMinuteChangePercent': '5分钟涨跌',
            'VolumeRate': '量比'




### 
简要描述：
- 查询城市编码

### 请求URL:
- /applet/memberInfo/common/sendCode

### 请求方式：

- POST

### 请求参数:

|参数名|是否必须|类型|说明|
|:---- |:---|:----- |----- |
|phone |是 |string | 手机号码 |
|name|是|string|用户名|

 

### 调用示例:
### 返回示例:
**正确时返回:**

```
{
"message": "操作成功",
"code": 0,
"data": null
}
```

**错误时返回:**
```
{

}
```

#### 返回参数说明:

|参数名|类型|说明|
|:----- |:-----|----- |


#### 备注:
- 更多返回错误代码请看首页的错误代码描述


***
## Fund list
### 简要描述：
- 获取基金列表

### 请求URL:
- /applet/memberInfo/common/sendCode
### 请求方式：
- POST
### 请求参数:

|参数名|是否必须|类型|说明|
|:---- |:---|:----- |----- |
|phone |是 |string | 手机号码 |
|name|是|string|用户名|

 

### 调用示例:
### 返回示例:
**正确时返回:**

```
{
"message": "操作成功",
"code": 0,
"data": null
}
```

**错误时返回:**
```
{

}
```

#### 返回参数说明:

|参数名|类型|说明|
|:----- |:-----|----- |


#### 备注:
- 更多返回错误代码请看首页的错误代码描述
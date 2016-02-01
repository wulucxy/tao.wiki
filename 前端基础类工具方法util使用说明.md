## 使用说明
对外提供util类工具方法。

## 调用方式
通过webpack require引入
```b
$ var util = require("util");
```

## api列表

> 插件提供对外接口列表

## 方法说明 (options)

### formatBankCard  `Function`

作用: 银行卡号格式化（以4位分割展现）

参数：银行卡号（‘string’）

```
util.formatBankCard("1111222233334444") == "1111 2222 3333 4444";
```

### formatDate  `Function`

作用: 日期格式化,第一个参数为日期类型，第二个参数为yyyy,yy,MM,dd,hh,mm,ss的组合

参数：data：`Function`，type：`String`

```
util.formatDate(new Date(),'yyyy-MM-dd hh:mm:ss') = "2015-11-07 10:00:00";
```

### formatPersonCard  `Function`

作用: 身份证号格式化，传入参数为18位数字，按照6 8 4分隔开

参数：personCard：`String`


```
util.formatDate("330000197001011234") == "330000 19700101 1234";
```

### formatTel  `Function`

作用: 手机号格式化，传入参数为11位数字，按照3 4 4分隔开

参数：telNum：`String`


```
util.formatTel("13888888888") == "138 8888 8888";
```

### getQuery  `Function`

作用: 获取url search参数key值对应的value

参数：`String`


```
util.getQuery("foo") == "bar";
```

### leadingZero  `Function`

作用: 字符格式化，当数字<10时，给当前数字前面加0

参数：`Number`


```
util.leadingZero(1) == "01";
```

### post  `Function`

作用: 自定义表单post提交

参数：url, fields,isBlank

1. url : 表单提交地址 类型：'String'

2. fields： {"foo" : "bar","a":"b"} 类型：'Object'

3. isBlank ： 是否新窗口提交 类型：'Boolean'

```
util.post("/a.action",{
	"foo" : "bar"
},true);
```

### randomRange  `Function`

作用: 获取任意区间内的随机数

参数：low, high

1. low : 最小值 类型：'Number'

2. high : 最大值 类型：'Number'

```
util.randomRange(10,20)
```

### removeURLParameter  `Function`

作用: 对当前url search进行操作，删除某一特定键值对

参数：url, parameter

1. url : url 类型：'String'

2. parameter : url中key值 类型：'String'

```
util.removeURLParameter('www.baidu.com?a=1&foo=bar',"a") == 'www.baidu.com?foo=bar';
```

### serialize  `Function`

作用: 对象序列化操作

参数：‘Object’

```
util.serialize({"foo":"bar","a":1} == "foo=bar&a=1";
```

### str2Date  `Function`

作用: 字符转时间

参数：‘String’

```
util.str2Date("2015-11-08") == Sun Nov 08 2015 00:00:00 GMT+0800 (CST)  
```

### updateQueryString  `Function`

作用: 对当前url进行修改

参数：uri, key, value

1. url : url 类型：'String'

2. key : 类型：'String'

3. value : 类型：'String'

```
util.updateQueryString('//www.baidu.com?foo=bar&id=2','foo',"notBar") == www.baidu.com?foo=notBar&id=2
```

### thousand  `Function`

作用: 千分符，对数据按千分符进行分割，默认分隔符为,

参数：num, splitter

1. num : url 类型：`String`或`number`

2. splitter : 类型：`String`

```
util.thousand('8000012134.00') == 8,000,012,134.00
```

### setupLabel  `Function`

作用: 自定义radio和checkbox ui展示

使用: 注意配合css使用

```
util.setupLabel();
```
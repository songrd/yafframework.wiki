#### **日志**
> 日志操作说明

#### **一、配置文件**
1.配置文件位置 conf/redis/cluster.ini

2.配置文件说明
```
; 连接的集群
[platform]
; 链接重试次数
retry_times = 2
; 0或不存在为使用 connect 链接，其他使用 pconnect 链接
persistent  = 0
; 连接的时长，浮点型, 单位是秒,默认为0即连接没有时间限制
timeout     = 1
; 链接host方式，随机
strategy    = rand
; 默认数据库
database    = 0
; redis密码，没有注释此项
password    = 123456

; 链接ip及端口 数组形式
host.0.ip   = 127.0.0.1
host.0.port = 6379
```

#### **二、程序位置**
```
// 入口文件
    application/library/comm/Redis.php
```

#### **三、使用说明**
```
    // 创建一个redis对象
    $redisObj     = new Comm_Redis('platform');
    // 获取aaa数据
    $ret     = $redisObj->get('aaa');
    // 设置一个值，并过期时间为120秒
    $ret     = $redisObj->set('key1', 'value1', 120); 
```
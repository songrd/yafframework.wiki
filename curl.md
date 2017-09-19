#### **说明**
> 对curl及curl_multi进行深度封装，支持单个请求及并发请求


#### **1.配置文件**
1.配置文件地址: conf/service/

2.配置文件说明
```
b.配置文件详细说明
    ; 名称,与明见面相同
    name  =  baidumap
    ; 重试次数
    default_retry = 2
    ; 请求的host
    host_name = api.map.baidu.com
    ; http or https
    protocol = http
    ; 端口
    port = 80
    ; CURL允许执行的最长毫秒数
    default_timeout_ms = 500
    ; 尝试连接等待的时间，以毫秒为单位。如果设置为0，则无限等待
    default_connect_timeout_ms  =  2000
    
    ; 公用header头信息 类型下面这种形式 test和test2 header
    ;header.0 = test:aaa
    ;header.1 = test2:bbb
```

#### **2.文件位置**
```
    // 入口文件
    application/library/comm/service/Client.php
```

#### **3.请求示例**
1.curl请求

```
    $getParams = array(
        'address' => '﻿北京市丰台区晓月四里',
        'output'  => 'json',
        'ak'      => 'xxxxxx',
    );
    $opt = array(
        'cookie'  => 'zzzxxxccc',
        'referer' => 'http://blog.songrd.com',
        'method'  => 'GET',
    );
    $header = array(
        'token:xxxaaa',
    );
    // 创建一个新的service客户端
    $client = new Comm_Service_Client();
    // 设置请求参数
    $client->call('baidumap', 'geocoder/v2/', $getParams, 'info', $opt, $header);
    // 发生请求
    $client->callData();
    // 请求结果
    $client->info['content']
```
2.curl_multi 请求
```
    $address = "﻿北京市丰台区晓月四里";
    $getParams = array(
        'address' => $address,
        'output'  => 'json',
        'ak'      => 'XgGxAXTie6ZxsfYvG9Cle1hcrdGAGT2i',
    );
    $opt = array(
        'cookie'  => 'zzzxxx',
        'referer' => 'http://blog.songrd.com',
        'method'  => 'GET',
    );
    $header = array(
        'token:xxxaaa',
    );
    
    // 创建一个新的service客户端
    $client = new Comm_Service_Client();
    // 设置公用的timeout参数，当前对象每个请求都使用该参数
    $client->setopt(array('timeout_ms'=>1200));
    
    // 第一个请求
    $client->call('baidumap', 'geocoder/v2/', $getParams, 'info', $opt, $header);
    
    // 第二个请求
    $getParams['address'] = '北京市海地区上地十街';
    $client->call('baidumap', 'geocoder/v2/', $getParams, 'info2', $opt, $header);
    // 执行请求
    $client->callData();
    
    // 第一个请求结果
    $client->info['content']
    // 第二个请求结果
    $client->info2['content']
```
3.请求参数及结果说明
```
// 请求参数
    /**
     * @param string $service 服务标识，配置文件 conf/serveice/$service
     * @param string $apiName 接口名
     * @param array  $params 接口需要的参数    
     * @param string $callback 返回数据的标识  例如最后回去结果 $client->info
     * @param array $opt array('method' => 'GET','timeout' => 1) 可选配置， 比如method、timeout等
     * @param array $header 头信息 array("LogId:4132822614", "xxx:xxx");
     */
    $client->call('baidumap', 'geocoder/v2/', $getParams, 'info', $opt, $header);
    
// 请求结果
    $req = $client->info;
    $req['http_code'] // http请求状态码 
    $req['curl_info'] // curl请求详细信息 curl_getinfo()
    $req['content']   // 返回结果
```
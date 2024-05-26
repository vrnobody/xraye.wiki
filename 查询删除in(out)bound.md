xray-core本来就支持通过命令添加in(out)bounds，所以跳过`adi`, `ado`命令。  

#### 查询所有outbounds
```bash
./xray api geto --server=127.0.0.1:10085
```

因为xray启动的时候会把配置转换成protobuf格式，所以输出结果和config.json格式不同：  
```json
[
  {
    "Comment": "",
    "Expire": 0,
    "ProxySettings": {
      "Receiver": [
        {
          "Address": {
            "Address": {
              "Domain": "serveraddr.com"
            }
          },
          "Port": 16823,
          "User": [
            {
              "Account": {
                "Id": "29167a1e-b0c6-4719-924c-fd2ac38b4d8e",
                "SecuritySettings": {
                  "Type": 2
                },
                "TestsEnabled": "",
                "_TypedMessage_": "xray.proxy.vmess.Account"
              },
              "Email": "",
              "Level": 0
            }
          ]
        }
      ],
      "_TypedMessage_": "xray.proxy.vmess.outbound.Config"
    },
    "SenderSettings": {
      "_TypedMessage_": "xray.app.proxyman.SenderConfig"
    },
    "Tag": "",
    "_TypedMessage_": "xray.core.OutboundHandlerConfig"
  }
]
```

#### 删除所有outbound
```bash
./xray api rmo --server=127.0.0.1:10085 "*"
```

#### 删除tag为空的outbound
注意上面查询outbound的输出信息中tag=""，原版xray-core的`rmo`命令只可以删除tag不为空的outbound。这个fork的`rmo`命令可以用`#+index`的形式来删除tag为空的outbound。其中index是从0开始数的tag为空的outbound序号。  
```bash
./xray api rmo --server=127.0.0.1:10085 "#0"
```
然后再执行`geto`查询一次：  
```json
[]
```
`#+index`详细规则如下：  
```bash
./xray api rmo ""       报错，和现在行为一致
./xray api rmo "123"    删除 tag="123" 的outbound，和现在行为一致

./xray api rmo "#"      报错
./xray api rmo "#0"     删除第0个 tag="" 的outbound

./xray api rmo "##"     删除 tag="#" 的outbound
./xray api rmo "##123"  删除 tag="#123" 的outbound
./xray api rmo "#-123"  删除 tag="-123" 的outbound
```
  
#### 查询删除inbound
`geti`查询所有inbounds以及`rmi`删除inbound命令用法和`geto`, `rmo`类似。  
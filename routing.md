这个功能需要服务端开启"RoutingService"。  

#### 查询当前routing配置
```bash
./xray api getr --server=127.0.0.1:10085
```
getr详细输出内容：  
```json
{
    "_TypedMessage_": "xray.app.router.Config",
    "rule": [
        {
            "TargetTag": {
                "Tag": "api"
            },
            "inboundTag": [
                "api-in"
            ]
        }
    ]
}
```

#### 切换routing配置
```bash
./xray api setr --server=127.0.0.1:10085 routing.json
```

routing.json详细内容：  
```json
{
  "routing": {
    "domainStrategy": "IPOnDemand",
    "rules": [
      {
        "inboundTag": [
          "api-in"
        ],
        "outboundTag": "api",
        "type": "field"
      },
      {
        "domain": [
          "baidu.com"
        ],
        "type": "field",
        "outboundTag": "adblock"
      },
      {
        "domain": [
          "youku.com"
        ],
        "type": "field",
        "outboundTag": "direct"
      }
    ]
  }
}
```
注意routing里面要保留`api-in` -> `api` 规则，不然执行完命令之后api功能就失效了。  
  
再次使用getr查询routing配置：  
```json
{
    "_TypedMessage_": "xray.app.router.Config",
    "domainStrategy": "IpOnDemand",
    "rule": [
        {
            "TargetTag": {
                "Tag": "api"
            },
            "inboundTag": [
                "api-in"
            ]
        },
        {
            "TargetTag": {
                "Tag": "adblock"
            },
            "domain": [
                {
                    "value": "baidu.com"
                }
            ]
        },
        {
            "TargetTag": {
                "Tag": "direct"
            },
            "domain": [
                {
                    "value": "youku.com"
                }
            ]
        }
    ]
}
```
这个fork在xray-core的基础上添加了以下api子命令：  
```bash
geti          获取全部inbounds配置，以json格式输出
geto          获取全部outbounds配置以json格式输出
rmi           增加删除tag为空的inbound功能
rmo           增加删除tag为空的outbound功能
getr          获取routing配置，以json格式输出
setr          替换routing配置
getu          获取inbound的用户信息，只支持vmess, vless, trojan三种协议
adu           向inbounds添加用户
rmu           从inbounds删除用户
```
每个命令的详细使用说明请点开右侧相应的wiki项查看。编写wiki时使用的服务端配置如下：  
```json
{
    "log": {
        "loglevel": "debug"
    },
    "inbounds": [
        {
            "tag": "vmess-in",
            "protocol": "vmess",
            "port": 12345,
            "listen": "127.0.0.1",
            "settings": {
                "clients": [
                    {
                        "id": "27848739-7e62-4138-9fd3-098a63964b6b",
                        "email": "love@v2ray.com"
                    }
                ]
            }
        },
        {
            "listen": "127.0.0.1",
            "port": 10085,
            "protocol": "dokodemo-door",
            "settings": {
                "address": "127.0.0.1"
            },
            "tag": "api-in"
        }
    ],
    "api": {
        "tag": "api",
        "services": [
            "HandlerService",
            "RoutingService"
        ]
    },
    "outbounds": [
        {
            "protocol": "vmess",
            "settings": {
                "vnext": [
                    {
                        "address": "serveraddr.com",
                        "port": 16823,
                        "users": [
                            {
                                "id": "29167a1e-b0c6-4719-924c-fd2ac38b4d8e",
                                "alterId": 64
                            }
                        ]
                    }
                ]
            }
        }
    ],
    "routing": {
        "rules": [
            {
                "inboundTag": [
                    "api-in"
                ],
                "outboundTag": "api",
                "type": "field"
            }
        ],
        "domainStrategy": "AsIs"
    }
}
```

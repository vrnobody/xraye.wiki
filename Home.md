这个 fork 在 xray-core 的基础上添加以下子命令：  
```bash
service   prober      高并发批量测速
service   latency     测速单个配置文件

api       rmi         增加删除 tag 为空的 inbound 功能
api       rmo         增加删除 tag 为空的 outbound 功能
api       getr        获取 routing 配置，以 json 格式输出
api       setr        替换 routing 配置
```
每个命令的详细使用说明请点开右侧相应的 wiki 项查看。

api 子命令的服务端配置如下：  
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

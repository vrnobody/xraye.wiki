##### latency 子命令
这个命令比较简单，根据帮助信息添命令行参数就行。需要注意的是，测速时会把 inbounds 配置删除，如果 config.json 里面有 routing 配置用到 inbound 就会失败。所以 config.json 最好简单点，比如只有一个 outbound 配置。
```bash
./xray help service latency
```

##### prober 子命令
to-do


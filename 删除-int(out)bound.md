2025-06-06 移除 `geti` `geto` 查询 in(out)bounds 功能，因为 xray-core 已添加相关功能。  

#### 删除所有 outbound
```bash
./xray api rmo --server=127.0.0.1:10085 "*"
```

#### 删除 tag 为空的 outbound
原版 xray-core 的 `rmo` 命令只可以删除 tag 不为空的 outbound。这个fork的 `rmo` 命令可以用 `#+index` 的形式来删除 tag 为空的 outbound。  
其中 index 是从 0 开始数的 tag 为空的 outbound 序号。  
```bash
./xray api rmo --server=127.0.0.1:10085 "#0"
```

`#+index` 详细规则：  
```bash
./xray api rmo ""       报错，和现在行为一致
./xray api rmo "123"    删除 tag="123" 的outbound，和现在行为一致

./xray api rmo "#"      报错
./xray api rmo "#0"     删除第0个 tag="" 的outbound

./xray api rmo "##"     删除 tag="#" 的outbound
./xray api rmo "##123"  删除 tag="#123" 的outbound
./xray api rmo "#-123"  删除 tag="-123" 的outbound
```
  
#### 删除 inbound
`rmi` 删除 inbound 命令用法和 `rmo` 类似。  
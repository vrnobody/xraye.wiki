xray-core本来就支持通过命令添加in(out)bounds，所以跳过`adi`, `ado`命令。 

#### 查询所有outbounds
2025-06-06 xray-core添加了查询in(out)bounds功能，这个fork的相关功能已删除。  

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
  
#### 删除inbound
`rmi`删除inbound命令用法和`rmo`类似。  
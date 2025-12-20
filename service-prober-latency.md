### latency 子命令
这个命令比较简单，根据帮助信息填参数就行。需要注意的是，测速时会把 inbounds 配置删除，如果 config.json 里面有 routing 配置用到 inbound 就会失败。所以 config.json 最好简单点，比如只有单个 outbound 配置。
```bash
./xray help service latency
```

### prober 子命令

#### 起因
通常想对服务器测速，需要生成一份带 http inbound 的配置，然后用这份配置启动 core。接着通过 http 端口下载网页，计算时间差。

这个方法有两个问题：  
 1. http inbound 会占用系统端口，高并发时容易出现端口冲突。
 2. 测一次就要启动、关闭 core 一次，浪费大量 CPU 和内存。

prober 服务只需要启动一次，减少资源浪费。他不需要 inbound，测速时删除 inbound 配置，避免端口冲突。因此 prober 可以用少量资源实现高并发测速。

#### 详细过程
 1. prober 向上游服务器 upstream 发送一个 post 请求，获取 config.json 配置。
 2. prober 启动线程对 config.json 进行测速。
 3. 测速完成后把结果 post 回 upstream。
 4. upstream 记录结果，然后复用步骤 3 的 post 请求下发新配置。

别担心，现在的主流语言写 HTTP 服务器都很简单，用很少的代码就能实现一个 upstream 服务器。

#### 数据交换格式
向 upstream 服务器请求数据格式：
```json
{
    "auth": "123456",      // 密码（非必要）
    "uid": "",             // 唯一任务 ID
    "ok": true,            // 成功、失败
    "msg": "",             // 想要传递的附加信息
    "latency": [123, 456], // 多个测速结果（毫秒）
    "avg" : 567,           // 测速结果平均值（毫秒）
}
```
 * prober 启动时发送一个 uid 为空的请求，upstream 收到后下发配置
 * 测速完成 prober 把唯一任务 ID 和结果填充到对应项，发给 upstream

upstream 下发测速配置数据格式：
```json
{
    "uid": "76c5c086",             // 唯一任务 ID
    "ok": true,                    // 成功、失败
    "msg": "",                     // 想要传递的附加信息
    "shutdown": false,             // 提示 prober 测速结束，可以退出
    "config": "",                  // config.json
    "cycle": 3,                    // 要进行多少次测速
    "userAgent": "",               // 设置 User-Agent 请求头
    "timeout": 10000,              // 设置超时时间（毫秒）
    "url": "https://google.com",   // 设置测速网址
    "expLen": 10240,               // 下载到多少 byte 数据就算测速成功
}
```

#### 具体代码实现
下面使用 V2RayGCon 的 NeoLuna 插件实现一个 upstream 服务器。
```lua
local SERVER_URL = "http://localhost:4001/"
local SERVER_PASSWORD = "123456"

-- 测速参数
local options = {
    ["cycle"] = 2,
    ["timeout"] = 10000,
    ["url"] = "https://www.google.com/",
}

local httpServ = require('3rd/neolua/mods/httpServ').new()
local json = require('3rd/neolua/libs/json')
local utils = require('3rd/neolua/libs/utils')
local logger = require('3rd/neolua/mods/logger')
local log = logger.new(nil, false, logger.logLevels.Debug)

-- 按顺序逐个遍历服务
local servs = std.Server:GetAllServers()
local lastIdx = servs:Count() - 1
local curIdx = 0
local function pickOneServ()
    if curIdx > lastIdx then
        return nil
    end
    local coreServ = servs[curIdx]
    local wserv = coreServ:Wrap()
    curIdx = curIdx + 1
    return wserv
end

-- 回复 prober
local payloadTpl = json.encode(options)
local function resp(ok, msg, uid, cfg, shutdown)
    local p = json.decode(payloadTpl)
    p["ok"] = ok
    p["msg"] = msg or ""
    p["uid"] = uid or ""
    p["config"] = cfg or ""
    p["shutdown"] = shutdown or false
    return json.encode(p)
end

-- 保存 prober 返回的测速结果
local function setResult(r)
    local uid = r["uid"]
    local wserv = std.Server:GetWrappedServerByUid(uid)
    if wserv == nil then
        log:Warn("uid", uid, "not exist")
        return
    end
    local title = wserv:GetTitle()
    local d = utils.Timeout
    local msg = string.format("result: timeout, title: %s", title)
    if r["avg"] > 0 then
        d = r["avg"]
        msg = string.format("result: %dms, title: %s", d, title)
    end
    wserv:SetSpeedTestResult(d)
    log:Info(msg)
end

-- 处理 prober 的 post 请求
local function handleReq(body)
    local ok, req = pcall(json.decode, body)
    local msg = "parse request error"
    
    if not ok then
        log:Info(msg)
        return resp(false, msg)
    end
    
    if not string.isempty(SERVER_PASSWORD)
        and SERVER_PASSWORD ~= req["auth"]
    then
        msg = "invalide password!"
        log:Warn(msg)
        return resp(false, msg)
    end
    
    local uid = req["uid"]
    if not string.isempty(uid) then
        setResult(req)
    end
    
    local wserv = pickOneServ()
	-- 通知 prober 可以 shutdown 了
    if wserv == nil then
        msg = "no server available"
        log:Debug(msg)
        return resp(false, msg, "", "", true)
    end
	
	-- 下发配置
    local title = wserv:GetTitle()
    log:Info("pick server:", title)
    local uid = wserv:GetUid()
    local cfg = wserv:GetConfig()
    return resp(true, "success", uid, cfg)
end

local function main()
    httpServ:Create(SERVER_URL, "prober upstream server", handleReq, false)
    log:Info("listening on:", SERVER_URL)
    httpServ:Run()
end

main()
```

从命令行启动 prober：
```bash
./xray.exe service prober -w 1 -u "http://localhost:4001/" --auth="123456"
```

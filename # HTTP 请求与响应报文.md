# HTTP 请求与响应报文

## 一句话结论

HTTP 是明文文本协议，请求和响应都由「起始行 + 头部 + 空行 + 正文」四部分组成。

## 请求报文结构

```http
GET / HTTP/1.1              ← 请求行：方法 + 路径 + 协议版本
Host: www.baidu.com         ← 请求头
User-Agent: curl/8.x
Accept: */*
                            ← 空行（分隔头部和正文）
（请求正文，GET 通常为空）
```

## 响应报文结构

```http
HTTP/1.1 200 OK             ← 状态行：版本 + 状态码 + 原因短语
Cache-Control: private      ← 响应头
Content-Length: 0
Content-Type: text/html
Server: bfe
Date: Tue, 08 Dec 2026 12:37:10 GMT
                            ← 空行
（响应正文）
```

## 实验一：读取响应头

```bash
curl -I https://www.baidu.com
```

实际输出：

```http
HTTP/1.1 200 OK
Cache-Control: private, no-cache, no-store, proxy-revalidate, no-transform
Content-Length: 0
Content-Type: text/html
Pragma: no-cache
Server: bfe
Date: Tue, 08 Dec 2026 12:37:10 GMT
```

逐行解读：

| 字段 | 值 | 含义 |
|---|---|---|
| 状态行 | `HTTP/1.1 200 OK` | 协议 1.1，请求成功 |
| Cache-Control | `private, no-cache...` | 禁止中间代理缓存 |
| Content-Length | `0` | 因为 `-I` 发的是 HEAD 请求，不返回正文 |
| Content-Type | `text/html` | 正文是 HTML |
| Server | `bfe` | 百度自研接入层，隐藏真实后端 |
| Date | `GMT` 时间 | 服务器时间，用于缓存校验 |

## 实验二：观察完整访问链路

```bash
curl -v https://www.baidu.com 2>&1 | head -40
```

关键阶段（按出现顺序）：

| 阶段 | 输出特征 | 说明 |
|---|---|---|
| DNS 解析 | `Host ... was resolved` | 域名 → IP |
| 双栈记录 | `IPv6: 2409:...` / `IPv4: 183.240.99.224` | 同时拿到 AAAA 和 A 记录 |
| IPv6 尝试 | `网络不可达` | NAT 环境无 IPv6 出口，正常 |
| IPv4 连接 | `Trying 183.240.99.224:443` | TCP 三次握手 |
| ALPN 协商 | `curl offers h2,http/1.1` | TLS 扩展，协商 HTTP 版本 |
| TLS 握手 | `TLSv1.3 Client hello` → `Server hello` | 实际协商到 TLSv1.2 |
| 加密套件 | `ECDHE-RSA-AES128-GCM-SHA256` | 前向保密 + AES128 |
| 证书校验 | `subject: CN=baidu.com` / `issuer: GlobalSign` | 验证服务器身份 |
| HTTP 传输 | `ALPN: server accepted http/1.1` | 开始收发报文 |

**完整顺序**：

```
DNS → TCP 三次握手 → TLS 握手 → HTTP 请求 → HTTP 响应 → 四次挥手
```

## 常见状态码

| 状态码 | 含义 | 常见场景 |
|---|---|---|
| 200 | 成功 | 正常访问 |
| 301 | 永久重定向 | HTTP 跳 HTTPS |
| 302 | 临时重定向 | 登录后跳首页 |
| 400 | 请求语法错误 | 参数格式不对 |
| 401 | 未认证 | 未登录 |
| 403 | 已认证但无权限 | 越权访问 |
| 404 | 资源不存在 | 路径错误 |
| 500 | 服务器内部错误 | 代码异常 |
| 502 | 网关错误 | 后端服务挂了 |
| 503 | 服务不可用 | 过载或维护 |

## 面试怎么答（30 秒版）

> HTTP 请求和响应都是文本协议，由起始行、头部、空行、正文组成。请求行包含方法、路径和版本，响应行包含版本、状态码和原因短语。HTTPS 在 TCP 和 HTTP 之间加了一层 TLS，顺序是 DNS 解析、TCP 三次握手、TLS 握手、再传 HTTP 报文。`curl -I` 发的是 HEAD 请求，所以 Content-Length 为 0。

## 参考

- RFC 7230（HTTP/1.1 报文语法）
- MDN HTTP 文档
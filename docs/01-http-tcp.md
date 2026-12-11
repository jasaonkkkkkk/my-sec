# 01 · HTTP/TCP 全链路分析（DVWA 实测）

> 第 1 周任务：用 Burp 抓一次 DVWA 请求，对照请求行/头/体与 TCP 三次握手，画全过程图。
> 本文件是**项目一渗透报告的证据章节底稿**，后续直接引用。

## 一、实验环境

| 组件 | 说明 |
|---|---|
| 客户端 | Burp 内置 Chromium（Chrome 146） |
| 代理 | Burp Suite Community v2026.3.3，监听 `127.0.0.1:8080` |
| 靶场 | DVWA，`Host: dvwa`，安全级别 **low** |
| 数据库 | MySQL **5.7.26** |
| 抓包 | Wireshark，回环网卡（源/目的均为 `::1`） |

**重要说明**：浏览器、Burp 代理、DVWA、MySQL 全部部署在同一主机，故 Wireshark 中源/目的地址显示为 IPv6 回环 `::1`。这不是公网扫描流量。

## 二、真实拓扑（4 跳，含代理）

```
浏览器 ──TCP:8080──▶ Burp 代理 ──TCP:80──▶ DVWA (Apache/PHP) ──TCP:3306──▶ MySQL 5.7.26
        ▲ 已抓到这一段                ▲ 未单独抓取
```

**这是本次实验最容易写错的地方**：Burp 是中间人，客户端先与**代理**完成三次握手，再由代理与真实服务器建立另一条连接。报告中不能写成"客户端与 Web 服务器完成握手"。

## 三、HTTP 请求报文拆解

![Burp 拦截到的 SQL 注入请求](../images/sqli-intercept.png)

```http
GET /vulnerabilities/sqli/?id=1&Submit=Submit HTTP/1.1
Host: dvwa
Accept-Language: zh-CN,zh;q=0.9
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Referer: http://dvwa/vulnerabilities/sqli/
Accept-Encoding: gzip, deflate, br
Cookie: PHPSESSID=<32位会话ID>; security=low
Connection: keep-alive
```

| 部分 | 内容 | 安全解读 |
|---|---|---|
| 请求行 | `GET` + `/vulnerabilities/sqli/?id=1&Submit=Submit` + `HTTP/1.1` | 注入点 `id` 位于 URL 查询串，可被任意篡改，且会留存在浏览器历史、代理日志、服务器 access.log 中 |
| 请求头 | `Host: dvwa` | 单 Host 暴露内网靶场命名，真实环境中 Host 头还可用于 Host 头注入探测 |
| 请求头 | `Cookie: ...; security=low` | 安全级别由**客户端 Cookie** 决定，说明该靶场的安全策略可被客户端控制（真实系统若沿用此设计即为严重缺陷） |
| 请求头 | `Referer` | 暴露来源页面路径，泄露功能模块信息 |
| 请求体 | 无 | GET 方法无正文，参数全部在 URL 中 |

## 四、HTTP 响应报文

```http
HTTP/1.1 200 OK
Server: Apache/2.4.x
Content-Type: text/html; charset=utf-8
Content-Length: <字节数>
```

> 待补：Burp 中切换到 Response 标签页截图（见第六节）。

## 五、TCP 三次握手（Wireshark 实测）

![Wireshark 抓到的三次握手与 HTTP 请求](../images/tcp-handshake.png)

| 包号 | 时间(s) | 源 → 目的 | Flags | Seq / Ack | 说明 |
|---|---|---|---|---|---|
| 163 | 59.214975 | `63536 → 8080` | `SYN` | Seq=0 | 客户端请求建连，携带 MSS=65475、窗口缩放 256、SACK_PERM |
| 164 | 59.214993 | `8080 → 63536` | `SYN, ACK` | Seq=0, Ack=1 | 代理同意建连 |
| 165 | 59.262984 | `63536 → 8080` | `ACK` | Seq=1, Ack=1 | 握手完成，连接进入 ESTABLISHED |
| 168 | 59.264339 | `::1 → ::1` | `PSH, ACK` | Len=469 | `GET /dvwa/vulnerabilities/sqli/?id=1&Submit=Submit HTTP/1.1` |
| 173 | 59.285350 | `::1 → ::1` | `PSH, ACK` | Len=671 | `HTTP/1.1 200 OK (text/html)` |
| 185 | 59.285738 | `::1 → ::1` | — | Len=122 | `MySQL Server Greeting proto version=5.7.26` |
| 186 | 59.285845 | `::1 → ::1` | — | Len=151 | `Login Request user=dvwa` |

**时间线**：握手起始 → 49.4 ms 后发出 GET → 21.0 ms 后收到 200 OK → 0.4 ms 后 PHP 与 MySQL 建立会话。

**SYN 报文中的三个关键选项**（面试常问）：

- `MSS=65475`：最大分段大小，协商单段可承载的数据量
- `WS=256`：窗口缩放因子，把 16 位窗口字段扩展为更大接收窗口，适配高带宽时延积链路
- `SACK_PERM`：允许选择性确认，丢包时只重传缺失段而非整段重传

## 六、待补证据

| 产物 | 获取方式 |
|---|---|
| Burp Response 视图截图 | 选中请求 → 下方切到 **Response** 标签 → 截全窗口 |
| Wireshark 单条 TCP 流图 | 右键第 168 包 → **Follow → TCP Stream**，过滤器变为 `tcp.stream eq N` 后截图，保证一条流内 SYN→SYN,ACK→ACK→GET→200 OK 连续 |
| 手画全链路图 | 纸笔，按"DNS/主机名解析 → TCP 三次握手 → HTTP 请求 → 服务器处理（Apache→PHP→MySQL）→ HTTP 响应 → 浏览器渲染"六步绘制，**图上必须画出 Burp 代理这一跳** |

## 七、结论

1. HTTP 是明文文本协议，请求/响应均由起始行、头部、空行、正文组成，可直接在代理中读取和篡改——这正是 Burp 能工作的前提。
2. HTTP 运行于 TCP 之上，必须先完成 SYN → SYN,ACK → ACK 三次握手才能传输报文；抓包实测握手与请求间隔约 49 ms。
3. Burp 以中间人身份串联两条 TCP 连接，因此"客户端看到的服务器"实际是代理。
4. 请求参数 `id` 位于 URL 且无任何过滤，`security=low` 由客户端 Cookie 控制，两者共同构成 SQL 注入可利用的前提。

## 八、面试话术（30 秒）

> 我用 Burp 抓了 DVWA 的 SQL 注入请求，请求行是 GET，参数 id 在 URL 查询串里、没有请求体，Cookie 里的 security=low 说明安全级别由客户端控制。同时在 Wireshark 里抓到了对应的 TCP 三次握手，SYN、SYN+ACK、ACK 之后约 49 毫秒发出 HTTP 请求，还抓到了后端 PHP 连 MySQL 5.7.26 的握手包。需要注意 Burp 是中间人，浏览器先和代理的 8080 端口握手，代理再和服务器建另一条连接，所以报告里不能写成"客户端直接和服务器握手"。

## 参考

- RFC 7230（HTTP/1.1 报文语法）
- RFC 9293（TCP）
- DVWA SQL Injection Low 级别源码

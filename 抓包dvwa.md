### 3. 漏洞验证：SQL 注入抓包分析 (DVWA - Low 级别)

#### 3.1 验证过程
1. 将 DVWA 靶场安全级别调整为 Low。
2. 开启 Burp Suite 代理拦截功能。
3. 在 SQL Injection 模块输入 `1` 并提交，成功拦截到 HTTP 请求报文。

#### 3.2 报文分析证据
![SQL注入抓包截图](./images/sqli-intercept.png) 
*(注：把刚才那张截图保存为 sqli-intercept.png，放在同目录的 images 文件夹下)*

如上图所示（Raw 视图），对 HTTP 请求报文拆解如下：
*   **请求行 (Request Line)**：`GET /vulnerabilities/sqli/?id=1&Submit=Submit HTTP/1.1`
    *   **安全分析**：使用了 `GET` 方法，注入点参数 `id=1` 直接暴露在 URL 的 Query String 中，攻击者可以极其方便地篡改该参数。
*   **请求头 (Request Headers)**：
    *   `Host: dvwa`：目标主机地址。
    *   `User-Agent`：客户端指纹信息。
    *   `Cookie: PHPSESSID=...; security=low`：携带了用户会话状态，证明当前处于低安全等级环境。
*   **请求体 (Request Body)**：无。因为是 GET 请求，所以没有报文主体。

#### 3.3 底层网络原理分析
该 HTTP 应用层请求的发出，依赖于底层 **TCP/IP 协议栈**。在进行 HTTP 通信前，客户端（Burp 所在主机）与目标服务器（phpStudy/Apache）必须先完成 **TCP 三次握手**（SYN -> SYN+ACK -> ACK）建立可靠的连接，随后 HTTP 报文才被封装成 TCP 数据包进行传输。

---
#### 🕵️‍♂️ 进阶利用（可以在面试中吹的实战操作）：
拦截到该请求后，我将其发送至 **Repeater（重放器）** 模块，将 `id=1` 修改为 `id=1' OR '1'='1` 再次发包，成功绕过了逻辑限制，回显了数据库中所有用户的账号信息，证实了该漏洞可被实际利用。
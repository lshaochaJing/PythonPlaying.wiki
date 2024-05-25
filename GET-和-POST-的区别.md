端口号: 上面的 URL 中端口号被省略了. 当端口号省略的时候, 浏览器会根据协议类型自动决定使用 哪个端口. 例如 http 协议默认使用 80 端口, https 协议默认使用 443 端口

* 语义不同: GET 一般用于获取数据, POST 一般用于提交数据.
* GET 的 body 一般为空, 需要传递的数据通过 query string 传递, POST 的 query string 一般 为空, 需要传递的数据通过body 传递 GET 请求一般是幂等的, POST 请求一般是不幂等的. (如果多次请求得到的结果一样, 就视为请 求是幂等的)
* GET 可以被缓存, POST 不能被缓存. (这一点也是承接幂等性)


*     PUT 与 POST 相似，只是具有幂等特性，一般用于更新
*     DELETE 删除服务器指定资源
*     OPTIONS 返回服务器所支持的请求方法
*     HEAD 类似于GET，只不过响应体不返回，只返回响应头
*     TRACE 回显服务器端收到的请求，测试的时候会用到这个
*     CONNECT 预留，暂无使用


## 认识请求 "报头" (header)

header 的整体的格式也是 "键值对" 结构. 每个键值对占一行. 键和值之间使用分号分割

常用请求头：

*     Host 表示服务器主机的地址和端口.
*     Content-Length 表示 body 中的数据长度.
*     Content-Type 表示请求的 body 中的数据格式
*     User-Agent (简称 UA) 表示浏览器/操作系统的属性
*     Referer 表示这个页面是从哪个页面跳转过来的
*     Cookie Cookie 中存储了一个字符串，通过这个字段实现 "身份标识" 的功能

非对称加密（Asymmetric Encryption）：

在非对称加密中，使用一对相关的密钥：公钥和私钥。公钥用于加密数据，而私钥用于解密数据。公钥可以公开共享，而私钥则保密保存。


对称加密（Symmetric Encryption）：

在对称加密中，相同的密钥同时用于加密和解密数据。这意味着发送方和接收方必须共享同一个密钥，并且该密钥必须在通信之前交换或共享。[对称加密算法](https://so.csdn.net/so/search?q=%E5%AF%B9%E7%A7%B0%E5%8A%A0%E5%AF%86%E7%AE%97%E6%B3%95&spm=1001.2101.3001.7020)简单且速度较快，因此在许多应用中**被广泛使用**。


![38c44d66931849d985267cdb4fba51d0](https://github.com/lshaochaJing/PythonPlaying/assets/143183407/5cad3a72-c74d-4b29-90ce-2d17b0bda0e3)

传输层安全性（Transport Layer Security，TLS）是一种广泛采用的安全性[协议](https://www.cloudflare-cn.com/learning/network-layer/what-is-a-protocol/)，旨在促进互联网通信的私密性和数据安全性。TLS 的主要用例是对 web 应用程序和服务器之间的通信（例如，web 浏览器加载网站）进行加密。TLS 还可以用于加密其他通信，如电子邮件、消息传递和 [IP 语音 (VoIP) ](https://www.cloudflare-cn.com/learning/video/what-is-voip/)等。






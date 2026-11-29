# 基于 epoll + Reactor 的高性能 HTTP 服务器

一个 C++11/14 实现的多线程 HTTP 服务器：Main-Reactor 负责 accept，N 个 Sub-Reactor 各自持有一个 epoll
与事件循环；全链路 ET 模式 + 非阻塞 IO + 状态机解析，静态大文件走 `sendfile` 零拷贝。
在此之上实现了一套登录鉴权业务（MySQL + Argon2id + Session），用来验证"网络框架 + 真实业务"的衔接，
以及阻塞调用对事件循环的影响。

> 定位：学习 / 能力证明项目。用于理解 epoll 边沿触发、Reactor 拆分、HTTP 增量解析与零拷贝的代价，

## 1. 特性

| 模块 | 实现 |
| --- | --- |
| 并发模型 | Main-Reactor（accept）+ N × Sub-Reactor（每线程独立 epoll），Round-Robin 分发 |
| 线程唤醒 | `eventfd` 加入 epoll，主线程投递 fd 后唤醒工作线程，无需轮询 |
| IO 模式 | 全非阻塞 + `EPOLLET`，`accept` / `read` 均循环到 `EAGAIN` |
| HTTP 解析 | 三态状态机（请求行 / 头部 / 正文）增量解析，支持半包、粘包与 keep-alive 流水线 |
| 响应发送 | 头 + body 复用缓冲，`wpos` 记录进度；EAGAIN 时注册 `EPOLLOUT`，可写后续传 |
| 大文件 | `sendfile` 零拷贝 + `file_off` 断点续传 |
| 静态服务 | MIME 表、目录列表（`scandir` + HTML）、404/405/413/415 等错误页 |
| 业务 | 登录 / 会话校验（30 分钟滑动过期）/ 登出 / 受保护的个人页 |
| 安全 | MySQL 预处理语句、libsodium Argon2id、等时假校验、HttpOnly + SameSite Cookie、防会话固定 |
| 超时 | `(last_active, fd)` 有序集合 + `epoll_wait` 超时驱动，30s 空闲连接回收 |
| 工程 | `make` 提供生产 / profile（火焰图）/ TSan / ASan 四种构建 |

## 2. 架构

```
                              client
                                 |
                                 v
         +-----------------------+----------------------+
         | Main Reactor (main thread)                   |
         | epoll_wait -> accept4 until EAGAIN           |
         +-----------------------+----------------------+
                                 |
                                 |  round-robin: fd queue + eventfd
           +---------------------+---------------------+
           |                     |                     |
           v                     v                     v
  +----------------+    +----------------+    +----------------+
  | Worker 0       |    | Worker 1       |    | Worker N       |
  | epoll + Conn[] |    | epoll + Conn[] |    | epoll + Conn[] |
  +----------------+    +----------------+    +----------------+

  (所有 Worker 共享同一份业务状态)
  +--------------------+    +----------------------+
  | SessionStore       |    | MySQL (users)        |
  | mutex + map        |    | prepared statements  |
  +--------------------+    +----------------------+
```

单个连接的处理链路：

```
EPOLLIN  -> read until EAGAIN -> state machine (REQ_LINE -> HEAD -> BODY -> DONE)
        -> dispatch() -> 静态文件 / 登录 / 会话校验
        -> 写响应头到 wbuf -> sendfile body -> 发完 MOD 回 EPOLLIN -> 等待下一个请求
```

## 3. 目录结构

```
.
├── epollhttp.cpp     # main：切换工作目录、启动 HttpServer
├── wrap.h            # 声明 + 内联实现：封装函数、Conn、Worker、HttpServer、SessionStore、LandManager
├── wrap.cpp          # 实现：epoll 循环、HTTP 状态机、路由、MySQL、Argon2、Session、定时器
├── makefile          # 生产 / profile / tsan / asan 四种构建
├── index.html        # 站点首页（需登录）
├── login.html        # 登录页
├── dash_tpl.html     # 登录后的个人页模板
├── 404.html
├── favicon.ico
└── test_100m.bin     # 100MB 大文件传输压测用
```

## 4. 运行

```bash
./epollhttp ./          # 参数是静态资源根目录（会 chdir 过去）
# 监听 0.0.0.0:9876
```

路由：

| 方法 | 路径 | 鉴权 | 说明 |
| --- | --- | --- | --- |
| GET | `/login`、`/login.html` | 否 | 登录页 |
| POST | `/login` | 否 | 表单登录（`application/x-www-form-urlencoded`），成功 302 到 `/` |
| GET | `/logout` | 否 | 销毁会话并清 Cookie |
| GET | `/dashboard` | 是 | 渲染 `dash_tpl.html` |
| GET | `/` 及其它路径 | 是 | 静态文件 / 目录列表 |
| GET | `/test_100m.bin` | 否 | 大文件传输压测入口 |
| 其它 | * | - | 405 / 404 |

## 5. 安全设计

- **口令哈希**：libsodium `crypto_pwhash_str`（Argon2id，`OPSLIMIT_INTERACTIVE` = 2 次迭代，
  `MEMLIMIT_INTERACTIVE` = 64MB），单次校验在几十毫秒量级，因此**不能放在事件循环线程里**。
- **时序侧信道**：用户不存在时也执行一次等参数的假校验，避免"用户是否存在"通过响应时间泄露；
  假 hash 必须是合法格式，否则会走快速失败分支，反而放大时间差。
- **SQL 注入**：全部走 `mysql_stmt_prepare` + `MYSQL_BIND` 参数绑定，不拼接 SQL。
- **会话**：32 字节 `randombytes_buf` 生成的随机 SessionID（64 位 hex），
  Cookie 带 `HttpOnly` + `SameSite=Lax` + `Path=/`；服务端 30 分钟滑动过期 + 惰性/定时 GC；
  登录时先销毁旧会话再下发新 ID，防会话固定。
- **表单**：限制字段数、拒绝重复字段、URL 解码失败即 400、`Content-Type` 白名单。

## 6. 压测

```bash
# 静态小文件（keep-alive）
wrk -t8 -c500 -d30s http://127.0.0.1:9876/index.html

# 100MB 大文件吞吐
wrk -t2 -c8 -d30s http://127.0.0.1:9876/test_100m.bin

# 登录链路（这才是真实瓶颈：Argon2 单次几十 ms）
wrk -t4 -c50 -d30s -s login.lua http://127.0.0.1:9876
```

本机（loopback、keep-alive、page cache 热）实测：

| 场景 | 结果 |
| --- | --- |
| 静态小文件 | QPS ≈ 32 万 |
| 100MB 文件 | 吞吐 ≈ 6.7 GB/s |

> 这两个数字说明的是内核路径效率：loopback 没有网卡带宽限制，100MB 文件反复读必然命中 page cache。
> 真实部署受网卡（万兆 ≈ 1.25 GB/s）与磁盘限制。测试机核数 8/ 内存6GB / 。

## 7. 已知限制

1. **阻塞调用在事件循环里**：Argon2（64MB / 几十 ms）与同步 MySQL 查询会卡住整个 Sub-Reactor，
   同一线程上的其它连接全部排队。改造方案：业务线程池 + 连接挂起 + `eventfd` 回投完成事件。
2. **不支持 `Transfer-Encoding: chunked`**，且 `Content-Length` 与 `Transfer-Encoding` 同时出现时没有拒绝
   （存在请求走私风险）。
3. **响应固定 `Connection: keep-alive`**，未处理客户端的 `Connection: close` 与 HTTP/1.0 语义。
4. **路径穿越校验偏弱**：仅 `strstr(path, "..")`，且 URI 未经 URL 解码；符号链接、编码变形仍可绕过。应改为"解码 → realpath → 前缀校验"。
6. **8KB 读缓冲上限**：请求超限直接断连，应返回 413/431 或改为流式读 body。
7. **无单元测试**：HTTP 状态机是可纯函数化的，应该抽出来单测 + libFuzzer 模糊测试。
8. **无日志与指标**：只有 `std::cerr`，缺访问日志、QPS/延迟/连接数监控。
9. **Session 只存在内存**：单机、重启丢失，无法水平扩展。
10. **端口 / 根目录 / DB 凭据硬编码**，未做配置化。

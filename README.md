# 系统设计

嘿，欢迎来到本课程。希望这门课程能为你带来出色的学习体验。

_本课程也可以在我的[网站](https://karanpratapsingh.com/courses/system-design)上找到，同时也在 [leanpub](https://leanpub.com/systemdesign) 上提供电子书版本。如果你觉得有帮助，请留下一个 ⭐ 作为鼓励！_

# 目录

- **入门篇**

  - [什么是系统设计？](#what-is-system-design)

- **第一章**

  - [IP](#ip)
  - [OSI 模型](#osi-model)
  - [TCP 和 UDP](#tcp-and-udp)
  - [域名系统（DNS）](#domain-name-system-dns)
  - [负载均衡](#load-balancing)
  - [集群](#clustering)
  - [缓存](#caching)
  - [内容分发网络（CDN）](#content-delivery-network-cdn)
  - [代理](#proxy)
  - [可用性](#availability)
  - [可扩展性](#scalability)
  - [存储](#storage)

- **第二章**

  - [数据库和数据库管理系统](#databases-and-dbms)
  - [SQL 数据库](#sql-databases)
  - [NoSQL 数据库](#nosql-databases)
  - [SQL 与 NoSQL 数据库对比](#sql-vs-nosql-databases)
  - [数据库复制](#database-replication)
  - [索引](#indexes)
  - [规范化与反规范化](#normalization-and-denormalization)
  - [ACID 和 BASE 一致性模型](#acid-and-base-consistency-models)
  - [CAP 定理](#cap-theorem)
  - [PACELC 定理](#pacelc-theorem)
  - [事务](#transactions)
  - [分布式事务](#distributed-transactions)
  - [分片](#sharding)
  - [一致性哈希](#consistent-hashing)
  - [数据库联邦](#database-federation)

- **第三章**

  - [N 层架构](#n-tier-architecture)
  - [消息代理](#message-brokers)
  - [消息队列](#message-queues)
  - [发布-订阅模式](#publish-subscribe)
  - [企业服务总线（ESB）](#enterprise-service-bus-esb)
  - [单体架构与微服务](#monoliths-and-microservices)
  - [事件驱动架构（EDA）](#event-driven-architecture-eda)
  - [事件溯源](#event-sourcing)
  - [命令与查询职责分离（CQRS）](#command-and-query-responsibility-segregation-cqrs)
  - [API 网关](#api-gateway)
  - [REST、GraphQL、gRPC](#rest-graphql-grpc)
  - [长轮询、WebSocket、服务器推送事件（SSE）](#long-polling-websockets-server-sent-events-sse)

- **第四章**

  - [Geohash 与四叉树](#geohashing-and-quadtrees)
  - [断路器](#circuit-breaker)
  - [限流](#rate-limiting)
  - [服务发现](#service-discovery)
  - [SLA、SLO、SLI](#sla-slo-sli)
  - [灾难恢复](#disaster-recovery)
  - [虚拟机（VM）与容器](#virtual-machines-vms-and-containers)
  - [OAuth 2.0 和 OpenID Connect（OIDC）](#oauth-20-and-openid-connect-oidc)
  - [单点登录（SSO）](#single-sign-on-sso)
  - [SSL、TLS、mTLS](#ssl-tls-mtls)

- **第五章**

  - [系统设计面试](#system-design-interviews)
  - [短链接服务](#url-shortener)
  - [WhatsApp](#whatsapp)
  - [Twitter](#twitter)
  - [Netflix](#netflix)
  - [Uber](#uber)

- **附录**

  - [下一步](#next-steps)
  - [参考资料](#references)

# 什么是系统设计？

在我们开始这门课程之前，让我们先了解一下什么是系统设计。

System Design（系统设计）是为满足特定需求而定义系统的架构、接口和数据的过程。系统设计通过构建连贯且高效的系统来满足业务或组织的需求。它需要一种系统化的方法来构建和工程化系统。良好的系统设计要求我们考虑方方面面，从基础设施一直到数据及其存储方式。

## 为什么系统设计如此重要？

系统设计帮助我们定义满足业务需求的解决方案。它是我们在构建系统时能够做出的最早期决策之一。通常，从高层次进行思考至关重要，因为这些决策在后期很难纠正。它还使得在系统演进过程中更容易推理和管理架构变更。

# IP

IP Address（IP 地址）是在互联网或本地网络中标识设备的唯一地址。IP 代表 _"Internet Protocol（互联网协议）"_，即管控通过互联网或本地网络发送数据格式的规则集合。

从本质上讲，IP 地址是允许在网络上的设备之间发送信息的标识符。它们包含位置信息，使设备可以被访问以进行通信。互联网需要一种方法来区分不同的计算机、路由器和网站。IP 地址提供了这种方式，并构成互联网工作方式的重要组成部分。

## 版本

现在，让我们了解 IP 地址的不同版本：

### IPv4

最初的互联网协议是 IPv4，它使用 32 位的点分十进制表示法，只允许大约 40 亿个 IP 地址。最初这已经绰绑有余，但随着互联网的普及，我们需要更好的方案。

_示例：`102.22.192.181`_

### IPv6

IPv6 是 1998 年推出的新协议。部署始于 2000 年代中期，由于互联网用户呈指数级增长，目前仍在进行中。

这个新协议使用 128 位的字母数字十六进制表示法。这意味着 IPv6 可以提供约 ~340e+36 个 IP 地址。这足以满足未来多年不断增长的需求。

_示例：`2001:0db8:85a3:0000:0000:8a2e:0370:7334`_

## 类型

让我们讨论 IP 地址的类型：

### 公网地址

Public IP Address（公网 IP 地址）是一个主地址与你的整个网络关联的地址。在这种类型的 IP 地址中，每个连接的设备都具有相同的 IP 地址。

_示例：ISP 分配给你路由器的 IP 地址。_

### 私网地址

Private IP Address（私网 IP 地址）是分配给连接到你互联网网络的每个设备的唯一 IP 号码，包括计算机、平板电脑和智能手机等在家庭中使用的设备。

_示例：你的家用路由器为你的设备生成的 IP 地址。_

### 静态地址

Static IP Address（静态 IP 地址）不会改变，是手动创建的，而非自动分配的。这些地址通常更贵，但更可靠。

_示例：它们通常用于重要场景，如可靠的地理位置服务、远程访问、服务器托管等。_

### 动态地址

Dynamic IP Address（动态 IP 地址）会不时变化，并非始终相同。它由 [DHCP（动态主机配置协议）](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) 服务器分配。动态 IP 地址是最常见的互联网协议地址类型。它们部署成本更低，并允许我们按需在网络中重用 IP 地址。

_示例：它们更常用于消费级设备和个人用途。_

# OSI 模型

OSI Model（OSI 模型）是一个逻辑和概念模型，定义了用于系统间互连和通信的网络通信方式。Open System Interconnection（开放系统互连）模型还定义了一个逻辑网络，并通过使用各层协议有效地描述了计算机数据包的传输。

OSI 模型可以被视为计算机网络的通用语言。它基于将通信系统拆分为七个抽象层的概念，每一层都建立在前一层之上。

## 为什么 OSI 模型很重要？

OSI 模型定义了网络讨论和文档中使用的通用术语。这使我们能够将非常复杂的通信过程分解开来，并评估其各个组成部分。

虽然该模型并未直接实现在当今最常见的 TCP/IP 网络中，但它仍然能帮助我们做更多事情，例如：

- 使故障排除更容易，并帮助识别整个协议栈中的威胁。
- 鼓励硬件制造商创建能够在网络中相互通信的网络产品。
- 对建立安全优先的思维方式至关重要。
- 将复杂功能分解为更简单的组件。

## 各层介绍

OSI 模型的七个抽象层可以从上到下定义如下：

![osi-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/osi-model/osi-model.png)

### 应用层（Application）

这是唯一直接与用户数据交互的层。Web 浏览器和电子邮件客户端等软件应用依赖应用层来发起通信。但需要明确的是，客户端软件应用本身并不是应用层的一部分，应用层负责的是软件赖以向用户呈现有意义数据的协议和数据操作。应用层协议包括 HTTP 以及 SMTP。

### 表示层（Presentation）

表示层也称为翻译层。在此层中，来自应用层的数据被提取并按照所需格式进行处理，以便通过网络传输。表示层的功能包括翻译、加密/解密和压缩。

### 会话层（Session）

这一层负责在两台设备之间打开和关闭通信。通信打开到关闭之间的时间被称为会话。会话层确保会话保持足够长的时间以传输所有正在交换的数据，然后及时关闭会话以避免浪费资源。会话层还通过检查点来同步数据传输。

### 传输层（Transport）

传输层（也称为第 4 层）负责两台设备之间的端到端通信。这包括从会话层获取数据并将其分解为称为 Segment（段）的块，然后发送到网络层（第 3 层）。它还负责在接收设备上将段重新组装为会话层可以使用的数据。

### 网络层（Network）

网络层负责促进两个不同网络之间的数据传输。网络层将来自传输层的段分解为更小的单元，称为 Packet（数据包），在发送方设备上进行分解，并在接收设备上重新组装这些数据包。网络层还为数据到达目的地找到最佳物理路径，这被称为 Routing（路由）。如果通信的两台设备在同一网络上，则不需要网络层。

### 数据链路层（Data Link）

数据链路层与网络层非常相似，不同之处在于数据链路层促进的是同一网络内两台设备之间的数据传输。数据链路层从网络层获取数据包，并将它们分解为更小的片段，称为 Frame（帧）。

### 物理层（Physical）

这一层包括数据传输中涉及的物理设备，如电缆和交换机。这也是数据被转换为比特流（由 1 和 0 组成的字符串）的层。两台设备的物理层还必须就信号约定达成一致，以便两台设备上的 1 和 0 能够被区分。

# TCP 和 UDP

## TCP

TCP（Transmission Control Protocol，传输控制协议）是面向连接的，这意味着一旦建立连接，数据就可以双向传输。TCP 具有内置的错误检查系统，并保证数据将按发送顺序交付，这使其成为传输静态图像、数据文件和网页等信息的完美协议。

![tcp](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/tcp-and-udp/tcp.png)

但虽然 TCP 本身是可靠的，其反馈机制也导致了更大的开销，转化为对网络可用带宽的更多占用。

## UDP

UDP（User Datagram Protocol，用户数据报协议）是一种更简单的、无连接的互联网协议，不需要错误检查和恢复服务。使用 UDP 时，打开连接、维护连接或终止连接都没有开销。数据持续发送给接收方，无论他们是否收到。

![udp](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/tcp-and-udp/udp.png)

UDP 主要适用于实时通信，如广播或组播网络传输。当我们需要最低延迟且数据延迟比数据丢失更严重时，应选择 UDP 而非 TCP。

## TCP 与 UDP 对比

TCP 是面向连接的协议，而 UDP 是无连接协议。TCP 和 UDP 之间的一个关键区别是速度，TCP 相比 UDP 较慢。总体而言，UDP 是一个更快速、更简单、更高效的协议，但是丢失数据包的重传只有 TCP 才能做到。

TCP 提供从用户到服务器（以及反向）的有序数据传输，而 UDP 不致力于端到端通信，也不检查接收方的就绪状态。

| Feature | TCP | UDP |
| ------------------- | ------------------------------------------- | ---------------------------------- |
| 连接方式 | 需要建立连接 | 无连接协议 |
| 交付保证 | 可以保证数据交付 | 不能保证数据交付 |
| 重传机制 | 可以重传丢失的数据包 | 不重传丢失的数据包 |
| 速度 | 比 UDP 慢 | 比 TCP 快 |
| 广播 | 不支持广播 | 支持广播 |
| 使用场景 | HTTPS、HTTP、SMTP、POP、FTP 等 | 视频流、DNS、VoIP 等 |

# 域名系统（DNS）

前面我们了解了 IP 地址如何使每台机器与其他机器连接。但我们知道，人类对名称比对数字更容易记忆。记住 `google.com` 这样的名称比记住 `122.250.192.232` 这样的数字要容易得多。

这就引出了 DNS（Domain Name System，域名系统），它是一个层次化的、去中心化的命名系统，用于将人类可读的域名转换为 IP 地址。

## DNS 工作原理

![how-dns-works](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/domain-name-system/how-dns-works.png)

DNS 查询涉及以下八个步骤：

1. 客户端在 Web 浏览器中输入 [example.com](http://example.com)，查询通过互联网传输并被 DNS Resolver（DNS 解析器）接收。
2. 解析器然后递归查询 DNS Root Nameserver（DNS 根域名服务器）。
3. 根服务器向解析器响应 TLD（Top-Level Domain，顶级域名）的地址。
4. 解析器然后向 `.com` 顶级域名服务器发出请求。
5. 顶级域名服务器响应域名的域名服务器 IP 地址，即 [example.com](http://example.com)。
6. 最后，递归解析器向域名的域名服务器发送查询。
7. [example.com](http://example.com) 的 IP 地址从域名服务器返回给解析器。
8. DNS 解析器然后将最初请求的域名的 IP 地址响应给 Web 浏览器。

一旦 IP 地址被解析，客户端就可以向解析后的 IP 地址请求内容。例如，解析后的 IP 可能返回一个要在浏览器中渲染的网页。

## 服务器类型

现在，让我们看看构成 DNS 基础设施的四个关键服务器组。

### DNS 解析器

DNS 解析器（也称为 DNS 递归解析器）是 DNS 查询的第一站。递归解析器充当客户端和 DNS 域名服务器之间的中间人。在收到来自 Web 客户端的 DNS 查询后，递归解析器要么用缓存数据响应，要么向根域名服务器发送请求，随后向 TLD 域名服务器发送另一个请求，最后向 Authoritative Nameserver（权威域名服务器）发送请求。在收到包含所请求 IP 地址的权威域名服务器响应后，递归解析器将响应发送给客户端。

### DNS 根服务器

根服务器接受递归解析器的查询（包含域名），根域名服务器通过将递归解析器引导到 TLD 域名服务器来响应，具体取决于该域名的扩展名（`.com`、`.net`、`.org` 等）。根域名服务器由一个名为 [ICANN（互联网名称与数字地址分配机构）](https://www.icann.org) 的非营利组织监管。

有 13 个 DNS 根域名服务器为每个递归解析器所知。需要注意的是，虽然有 13 个根域名服务器，但这并不意味着根域名服务器系统中只有 13 台机器。有 13 种类型的根域名服务器，但每种在全球都有多个副本，使用 [Anycast（任播）路由](https://en.wikipedia.org/wiki/Anycast) 来提供快速响应。

### TLD 域名服务器

TLD 域名服务器维护所有共享公共域名扩展名的域名信息，如 `.com`、`.net` 或 URL 中最后一个点之后的任何内容。

TLD 域名服务器的管理由 [IANA（互联网号码分配局）](https://www.iana.org) 负责，它是 [ICANN](https://www.icann.org) 的一个分支。IANA 将 TLD 服务器分为两大类：

- **通用顶级域名**：这些是 `.com`、`.org`、`.net`、`.edu` 和 `.gov` 等域名。
- **国家代码顶级域名**：这些包括特定于国家或地区的域名。例如 `.uk`、`.us`、`.ru` 和 `.jp`。

### 权威 DNS 服务器

权威域名服务器通常是解析器获取 IP 地址旅程中的最后一站。权威域名服务器包含其服务的特定域名的信息（如 [google.com](http://google.com)），它可以向递归解析器提供在 DNS A 记录中找到的该服务器的 IP 地址，或者如果域名有 CNAME 记录（别名），它将向递归解析器提供一个别名域名，此时递归解析器必须执行一次全新的 DNS 查询，从权威域名服务器获取记录（通常是包含 IP 地址的 A 记录）。如果找不到该域名，则返回 NXDOMAIN 消息。

## 查询类型

DNS 系统中有三种查询类型：

### 递归查询

在递归查询中，DNS 客户端要求 DNS 服务器（通常是 DNS 递归解析器）向客户端响应请求的资源记录或错误消息（如果解析器找不到该记录）。

### 迭代查询

在迭代查询中，DNS 客户端提供主机名，DNS 解析器返回它能提供的最佳答案。如果 DNS 解析器在其缓存中有相关的 DNS 记录，则返回它们。如果没有，它会将 DNS 客户端引荐到最接近所需 DNS 区域的根服务器或其他权威域名服务器。然后 DNS 客户端必须直接向被引荐的 DNS 服务器重复查询。

### 非递归查询

非递归查询是 DNS 解析器已经知道答案的查询。它要么立即返回 DNS 记录（因为已经存储在本地缓存中），要么查询对该记录具有权威性的 DNS 域名服务器，这意味着它肯定持有该主机名的正确 IP。在这两种情况下，都不需要额外的查询轮次（如递归或迭代查询中那样）。相反，响应会立即返回给客户端。

## 记录类型

DNS 记录（又称区域文件）是存放在权威 DNS 服务器中的指令，提供有关域名的信息，包括与该域名关联的 IP 地址以及如何处理对该域名的请求。

这些记录由一系列以 _DNS 语法_ 编写的文本文件组成。DNS 语法只是一串字符，用作告诉 DNS 服务器该做什么的命令。所有 DNS 记录还有一个 _"TTL"_，即 Time-To-Live（生存时间），表示 DNS 服务器刷新该记录的频率。

记录类型还有更多，但现在让我们看看一些最常用的类型：

- **A（地址记录）**：这是保存域名 IP 地址的记录。
- **AAAA（IPv6 地址记录）**：包含域名 IPv6 地址的记录（与存储 IPv4 地址的 A 记录相对）。
- **CNAME（规范名称记录）**：将一个域名或子域名转发到另一个域名，不提供 IP 地址。
- **MX（邮件交换记录）**：将邮件定向到电子邮件服务器。
- **TXT（文本记录）**：此记录允许管理员在记录中存储文本注释。这些记录通常用于电子邮件安全。
- **NS（域名服务器记录）**：存储 DNS 条目的域名服务器。
- **SOA（起始授权记录）**：存储域名的管理信息。
- **SRV（服务位置记录）**：为特定服务指定端口。
- **PTR（反向查找指针记录）**：在反向查找中提供域名。
- **CERT（证书记录）**：存储公钥证书。

## 子域名

Subdomain（子域名）是主域名的附加部分。它通常用于将网站按逻辑分成不同部分。我们可以在主域名上创建多个子域名或子域。

例如，`blog.example.com` 中 `blog` 是子域名，`example` 是主域名，`.com` 是顶级域名（TLD）。类似的例子还有 `support.example.com` 或 `careers.example.com`。

## DNS 区域

DNS Zone（DNS 区域）是域名命名空间的一个独立部分，被委托给一个法律实体（如个人、组织或公司），该实体负责维护该 DNS 区域。DNS 区域也是一种管理功能，允许对 DNS 组件（如权威域名服务器）进行精细控制。

## DNS 缓存

DNS Cache（DNS 缓存），有时称为 DNS 解析器缓存，是由计算机操作系统维护的临时数据库，包含所有最近访问和尝试访问的网站及其他互联网域名的记录。换句话说，DNS 缓存只是最近 DNS 查找的内存，当计算机试图确定如何加载网站时，可以快速参考。

域名系统在每条 DNS 记录上实现了 TTL（生存时间）。TTL 指定记录可以被 DNS 客户端或服务器缓存的秒数。当记录存储在缓存中时，随之而来的 TTL 值也被存储。服务器继续更新缓存中存储的记录的 TTL，每秒递减。当 TTL 归零时，记录从缓存中被删除或清除。此时，如果收到对该记录的查询，DNS 服务器必须重新启动解析过程。

## 反向 DNS

Reverse DNS（反向 DNS）查找是针对给定 IP 地址查询关联域名的 DNS 查询。这与更常用的正向 DNS 查找（查询 DNS 系统以返回 IP 地址）相反。反向解析 IP 地址的过程使用 PTR 记录。如果服务器没有 PTR 记录，则无法进行反向查找。

反向查找通常被电子邮件服务器使用。电子邮件服务器会检查邮件是否来自有效的服务器，然后才将其引入自己的网络。许多电子邮件服务器会拒绝来自不支持反向查找的服务器或极不可能是合法服务器的消息。

_注意：反向 DNS 查找并非被普遍采用，因为它们对互联网的正常功能并非关键。_

## 示例

以下是一些广泛使用的托管 DNS 解决方案：

- [Route53](https://aws.amazon.com/route53)
- [Cloudflare DNS](https://www.cloudflare.com/dns)
- [Google Cloud DNS](https://cloud.google.com/dns)
- [Azure DNS](https://azure.microsoft.com/en-in/services/dns)
- [NS1](https://ns1.com/products/managed-dns)

# Load Balancing（负载均衡）

负载均衡允许我们将传入的网络流量分发到多个资源上，通过仅将请求发送到在线的资源来确保高可用性和可靠性。这提供了根据需求灵活地添加或减少资源的能力。

![load-balancing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/load-balancer.png)

为了获得额外的可扩展性和冗余性，我们可以尝试在系统的每一层进行负载均衡：

![load-balancing-layers](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/load-balancer-layers.png)

## 为什么需要负载均衡？

现代高流量网站必须服务数十万甚至数百万的并发用户请求。为了经济高效地扩展以满足这些大流量需求，现代计算最佳实践通常需要添加更多的服务器。

负载均衡器可以放置在服务器前面，以一种最大化速度和容量利用率的方式将客户端请求路由到所有能够处理这些请求的服务器。这确保没有任何单台服务器过载，否则会降低性能。如果一台服务器宕机，负载均衡器会将流量重定向到剩余的在线服务器。当新服务器添加到服务器组时，负载均衡器会自动开始向其发送请求。

## 负载分发

这是负载均衡器提供的核心功能，有几种常见的变体：

- **基于主机名**：根据请求的主机名分发请求。
- **基于路径**：使用完整的 URL 来分发请求，而不仅仅是主机名。
- **基于内容**：检查请求的消息内容。这允许基于内容（如参数值）进行分发。

## 层级

一般来说，负载均衡器在以下两个层级之一运行：

### 网络层

这是在网络传输层工作的负载均衡器，也称为第 4 层。它基于 IP 地址等网络信息执行路由，无法执行基于内容的路由。这些通常是能够高速运行的专用硬件设备。

### 应用层

这是在应用层运行的负载均衡器，也称为第 7 层。负载均衡器可以完整读取请求并执行基于内容的路由。这允许基于对流量的充分理解来管理负载。

## 类型

让我们看看不同类型的负载均衡器：

### 软件负载均衡器

软件负载均衡器通常比硬件版本更容易部署。它们也更具成本效益和灵活性，并且与软件开发环境结合使用。软件方案给予我们根据环境特定需求配置负载均衡器的灵活性。灵活性的提升可能以需要做更多设置工作为代价。与硬件版本提供的更封闭的方案相比，软件负载均衡器给予我们更多进行更改和升级的自由。

软件负载均衡器被广泛使用，既有需要配置和管理的可安装解决方案，也有托管云服务。

### 硬件负载均衡器

顾名思义，硬件负载均衡器依赖于物理的、本地部署的硬件来分发应用和网络流量。这些设备可以处理大量流量，但通常价格昂贵，且在灵活性方面相当有限。

硬件负载均衡器包含专有固件，需要随着新版本和安全补丁的发布进行维护和更新。

### DNS 负载均衡

DNS 负载均衡是在 DNS 中配置域名的实践，使客户端对该域名的请求被分发到一组服务器机器上。

不幸的是，DNS 负载均衡存在固有问题，限制了其可靠性和效率。最显著的是，DNS 不检查服务器和网络故障或错误。它始终为域名返回相同的 IP 地址集合，即使服务器已经宕机或无法访问。

## 路由算法

现在，让我们讨论常用的路由算法：

- **Round-robin（轮询）**：请求按轮转方式分发到应用服务器。
- **Weighted Round-robin（加权轮询）**：在简单轮询技术的基础上，通过管理员可以通过 DNS 记录分配的权重来考虑不同服务器的特性（如计算和流量处理能力）。
- **Least Connections（最少连接）**：新请求被发送到当前与客户端连接最少的服务器。每台服务器的相对计算能力被纳入确定哪台服务器连接最少的考量中。
- **Least Response Time（最短响应时间）**：将请求发送到由最快响应时间和最少活动连接组合公式选出的服务器。
- **Least Bandwidth（最少带宽）**：此方法以每秒兆比特（Mbps）为单位测量流量，将客户端请求发送到流量最少的服务器。
- **Hashing（哈希）**：基于我们定义的键（如客户端 IP 地址或请求 URL）分发请求。

## 优势

负载均衡在防止停机方面也起着关键作用，负载均衡的其他优势包括：

- 可扩展性
- 冗余性
- 灵活性
- 高效性

## 冗余负载均衡器

你一定已经猜到了，负载均衡器本身可能成为单点故障。为了克服这个问题，可以在集群模式下使用第二个或 `N` 个负载均衡器。

而且，如果存在故障检测机制，当 _主动_ 负载均衡器故障时，另一个 _被动_ 负载均衡器可以接管，这将使我们的系统更具容错能力。

![redundant-load-balancing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/redundant-load-balancer.png)

## 特性

以下是负载均衡器的一些常见期望特性：

- **Autoscaling（自动扩缩）**：根据需求条件启动和关闭资源。
- **Sticky sessions（粘性会话）**：将同一用户或设备分配到同一资源的能力，以在资源上维护会话状态。
- **Healthchecks（健康检查）**：确定资源是否宕机或性能不佳的能力，以便从负载均衡池中移除该资源。
- **Persistence connections（持久连接）**：允许服务器与客户端建立持久连接，如 WebSocket。
- **Encryption（加密）**：处理 TLS 和 SSL 等加密连接。
- **Certificates（证书）**：向客户端提供证书以及客户端证书认证。
- **Compression（压缩）**：压缩响应。
- **Caching（缓存）**：应用层负载均衡器可以提供缓存响应的能力。
- **Logging（日志记录）**：记录请求和响应元数据，可以作为重要的审计追踪或分析数据来源。
- **Request tracing（请求追踪）**：为每个请求分配唯一 ID，用于日志记录、监控和故障排除。
- **Redirects（重定向）**：基于请求路径等因素重定向传入请求的能力。
- **Fixed response（固定响应）**：为请求返回静态响应，如错误消息。

## 示例

以下是行业中常用的一些负载均衡解决方案：

- [Amazon Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing)
- [Azure Load Balancing](https://azure.microsoft.com/en-in/services/load-balancer)
- [GCP Load Balancing](https://cloud.google.com/load-balancing)
- [DigitalOcean Load Balancer](https://www.digitalocean.com/products/load-balancer)
- [Nginx](https://www.nginx.com)
- [HAProxy](http://www.haproxy.org)

# Clustering（集群）

从高层次来看，计算机集群是一组两台或更多计算机（或节点），它们并行运行以实现共同目标。这允许由大量可并行化的任务组成的工作负载被分发到集群中的各个节点上。因此，这些任务可以利用每台计算机的组合内存和处理能力来提高整体性能。

要构建计算机集群，各个节点应连接到网络以实现节点间通信。然后可以使用软件将节点连接在一起形成集群。集群可能有一个共享存储设备和/或每个节点上的本地存储。

![cluster](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/cluster.png)

通常，至少一个节点被指定为 Leader Node（领导节点），充当集群的入口点。领导节点可能负责将传入的工作委托给其他节点，并在必要时汇总结果并向用户返回响应。

理想情况下，集群的功能就如同它是一个单一系统。访问集群的用户不需要知道系统是集群还是单台机器。此外，集群应被设计为最大限度地减少延迟并防止节点间通信中的瓶颈。

## 类型

计算机集群通常可以分为三种类型：

- 高可用或故障转移集群
- 负载均衡集群
- 高性能计算集群

## 配置方式

两种最常用的高可用（HA）集群配置是 Active-Active（主主模式）和 Active-Passive（主备模式）。

### 主主模式（Active-Active）

![active-active](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/active-active.png)

主主集群通常由至少两个节点组成，两者同时主动运行相同类型的服务。主主集群的主要目的是实现负载均衡。负载均衡器将工作负载分发到所有节点，以防止任何单个节点过载。因为有更多节点可用于服务，吞吐量和响应时间也会得到改善。

### 主备模式（Active-Passive）

![active-passive](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/active-passive.png)

与主主集群配置类似，主备集群也由至少两个节点组成。但是，顾名思义，并非所有节点都处于活动状态。例如，在两个节点的情况下，如果第一个节点已经处于活动状态，则第二个节点必须处于被动或待命状态。

## 优势

集群计算的四个关键优势如下：

- 高可用性
- 可扩展性
- 高性能
- 经济高效

## 负载均衡与集群的对比

负载均衡与集群有一些共同特征，但它们是不同的过程。集群提供冗余并提升容量和可用性。集群中的服务器彼此感知，并为共同目标协同工作。但在负载均衡中，服务器并不感知彼此。相反，它们对从负载均衡器接收到的请求做出响应。

我们可以将负载均衡与集群结合使用，但它也适用于涉及共享共同目的（如运行网站、业务应用、Web 服务或其他 IT 资源）的独立服务器的情况。

## 挑战

集群最明显的挑战是安装和维护的复杂性增加。操作系统、应用程序及其依赖项必须在每个节点上安装和更新。

如果集群中的节点不是同构的，这会变得更加复杂。每个节点的资源利用率也必须被密切监控，并且应该聚合日志以确保软件正常运行。

此外，存储变得更难管理，共享存储设备必须防止节点相互覆盖，分布式数据存储必须保持同步。

## 示例

集群在行业中被广泛使用，许多技术通常提供某种形式的集群模式。例如：

- 容器（如 [Kubernetes](https://kubernetes.io)、[Amazon ECS](https://aws.amazon.com/ecs)）
- 数据库（如 [Cassandra](https://cassandra.apache.org/_/index.html)、[MongoDB](https://www.mongodb.com)）
- 缓存（如 [Redis](https://redis.io/docs/manual/scaling)）

# Caching（缓存）

_"计算机科学中只有两件难事：缓存失效和命名。" - Phil Karlton_

![caching](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/caching.png)

缓存的主要目的是通过减少访问底层较慢存储层的需求来提高数据检索性能。以容量换速度，缓存通常临时存储数据的一个子集，而数据库中的数据通常是完整且持久的。

缓存利用了引用局部性原理——_"最近请求的数据很可能再次被请求"_。

## 缓存与内存

与计算机内存类似，缓存是一种紧凑的、高性能的内存，以层级结构存储数据，从第一级开始，依次递进。它们被标记为 L1、L2、L3 等。当有更新需要将新内容保存到缓存中以替换旧内容时，缓存也会被写入。

无论缓存是被读取还是写入，都是以块为单位进行的。每个块还有一个标签，包含数据在缓存中的存储位置。当从缓存请求数据时，会在标签中进行搜索，以在内存的第一级（L1）中找到所需的特定内容。如果未找到正确的数据，则在 L2 中进行更多搜索。

如果在那里也未找到数据，搜索会继续到 L3、L4 等，直到找到为止，然后读取并加载。如果数据在缓存中完全找不到，则将其写入缓存以便下次快速检索。

## Cache Hit（缓存命中）和 Cache Miss（缓存未命中）

### 缓存命中

缓存命中描述的是内容成功从缓存中提供的情况。在内存中快速搜索标签，当数据被找到并读取时，就被认为是缓存命中。

**冷缓存、温缓存和热缓存**

缓存命中也可以被描述为冷、温或热。在每种情况下，描述的是数据被读取的速度。

Hot Cache（热缓存）是指以 _最快_ 可能速率从内存中读取数据的情况。这发生在数据从 L1 检索时。

Cold Cache（冷缓存）是数据读取的 _最慢_ 可能速率，不过仍然是成功的，所以仍被视为缓存命中。只是数据在内存层次结构的较低位置被找到，如 L3 或更低。

Warm Cache（温缓存）用于描述在 L2 或 L3 中找到的数据。它不如热缓存快，但仍然比冷缓存快。通常，称缓存为温缓存是为了表达它较慢，更接近冷缓存而非热缓存。

### 缓存未命中

缓存未命中是指搜索内存但未找到数据的情况。当这种情况发生时，内容会被传输并写入缓存。

## Cache Invalidation（缓存失效）

缓存失效是计算机系统将缓存条目声明为无效并删除或替换它们的过程。如果数据被修改，它应该在缓存中被失效，否则可能导致不一致的应用行为。有三种缓存系统：

### Write-through Cache（直写缓存）

![write-through-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-through-cache.png)

数据同时写入缓存和相应的数据库。

**优点**：检索速度快，缓存与存储之间数据完全一致。

**缺点**：写操作延迟较高。

### Write-around Cache（绕写缓存）

![write-around-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-around-cache.png)

写入直接进入数据库或永久存储，绕过缓存。

**优点**：可以降低写入延迟。

**缺点**：会增加缓存未命中，因为在缓存未命中的情况下，缓存系统必须从数据库读取信息。因此，对于写入后立即重新读取信息的应用，这可能导致较高的读取延迟。读取来自较慢的后端存储，延迟更高。

### Write-back Cache（回写缓存）

![write-back-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-back-cache.png)

写入仅在缓存层完成，写入到缓存完成后即确认写入成功。然后缓存异步地将此写入同步到数据库。

**优点**：对于写入密集型应用，这将降低延迟并提高吞吐量。

**缺点**：如果缓存层崩溃，存在数据丢失的风险。我们可以通过让多个副本确认缓存中的写入来改善这一点。

## Eviction Policies（淘汰策略）

以下是一些最常见的缓存淘汰策略：

- **FIFO（先进先出）**：缓存淘汰最先访问的块，不考虑之前被访问的频率或次数。
- **LIFO（后进先出）**：缓存淘汰最近访问的块，不考虑之前被访问的频率或次数。
- **LRU（最近最少使用）**：首先丢弃最近最少使用的项目。
- **MRU（最近最多使用）**：与 LRU 相反，首先丢弃最近最多使用的项目。
- **LFU（最不经常使用）**：计算每个项目被需要的频率。使用最少的项目首先被丢弃。
- **RR（随机替换）**：随机选择一个候选项目，在必要时将其丢弃以腾出空间。

## Distributed Cache（分布式缓存）

![distributed-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/distributed-cache.png)

分布式缓存是一个将多台联网计算机的 RAM（随机存取存储器）汇集到单一的内存数据存储中作为数据缓存以提供快速数据访问的系统。虽然大多数缓存传统上位于单台物理服务器或硬件组件中，但分布式缓存可以通过将多台计算机连接在一起来突破单台计算机的内存限制。

## Global Cache（全局缓存）

![global-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/global-cache.png)

顾名思义，我们将拥有一个所有应用节点共用的单一共享缓存。当在全局缓存中找不到请求的数据时，由缓存负责从底层数据存储中找出缺失的数据。

## 使用场景

缓存可以有许多实际使用场景，例如：

- 数据库缓存
- CDN（内容分发网络）
- DNS 缓存
- API 缓存

**何时不应使用缓存？**

让我们也看看一些不应使用缓存的场景：

- 当访问缓存与访问主数据存储花费的时间一样长时，缓存没有帮助。
- 当请求的重复率低（随机性高）时，缓存效果不佳，因为缓存性能来自于重复的内存访问模式。
- 当数据频繁变化时，缓存没有帮助，因为缓存版本会与实际数据不同步，每次都必须访问主数据存储。

_需要注意的是，缓存不应作为永久数据存储使用。它们几乎总是在易失性内存中实现（因为速度更快），因此应被视为临时性的。_

## 优势

以下是缓存的一些优势：

- 提高性能
- 降低延迟
- 减轻数据库负载
- 降低网络成本
- 提高读取吞吐量

## 示例

以下是一些常用的缓存技术：

- [Redis](https://redis.io)
- [Memcached](https://memcached.org)
- [Amazon Elasticache](https://aws.amazon.com/elasticache)
- [Aerospike](https://aerospike.com)

# CDN（Content Delivery Network，内容分发网络）

内容分发网络（CDN）是一组地理分布的服务器，协同工作以提供互联网内容的快速交付。通常，HTML/CSS/JS、照片和视频等静态文件从 CDN 提供服务。

![cdn-map](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/content-delivery-network/cdn-map.png)

## 为什么使用 CDN？

CDN 在降低带宽成本和提高安全性的同时，增加了内容的可用性和冗余性。从 CDN 提供内容可以显著提高性能，因为用户从离他们近的数据中心接收内容，而我们的服务器不必处理 CDN 已经满足的请求。

## CDN 如何工作？

![cdn](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/content-delivery-network/cdn.png)

在 CDN 中，Origin Server（源服务器）包含内容的原始版本，而 Edge Server（边缘服务器）数量众多，分布在全球各个位置。

为了最小化访问者与网站服务器之间的距离，CDN 在多个地理位置（称为 Edge Location，边缘节点）存储其内容的缓存版本。每个边缘节点包含多个缓存服务器，负责将内容交付给其附近的访问者。

一旦静态资源被缓存在特定位置的所有 CDN 服务器上，该位置的所有后续网站访问者对静态资源的请求都将从这些边缘服务器交付，而不是从源服务器，从而减轻源服务器负载并提高可扩展性。

例如，当英国的某人请求我们可能托管在美国的网站时，他们将从最近的边缘节点（如伦敦边缘节点）获得服务。这比让访问者向源服务器发出完整请求要快得多，后者会增加延迟。

## 类型

CDN 通常分为两种类型：

### Push CDN（推送式 CDN）

推送式 CDN 在服务器上发生更改时接收新内容。我们完全负责提供内容，直接上传到 CDN，并重写 URL 以指向 CDN。我们可以配置内容何时过期以及何时更新。内容仅在新增或更改时上传，最大限度地减少流量，但最大化存储使用。

流量较小的网站或内容不经常更新的网站适合使用推送式 CDN。内容只需放置到 CDN 一次，而不是定期重新拉取。

### Pull CDN（拉取式 CDN）

在拉取式 CDN 中，缓存根据请求进行更新。当客户端发送需要从 CDN 获取静态资源的请求时，如果 CDN 没有该资源，它将从源服务器获取新更新的资源，用此新资源填充其缓存，然后将此新缓存的资源发送给用户。

与推送式 CDN 相反，这需要更少的维护，因为 CDN 节点上的缓存更新是基于客户端对源服务器的请求执行的。高流量网站适合使用拉取式 CDN，因为流量分布更均匀，只有最近请求的内容保留在 CDN 上。

## 缺点

众所周知好东西总是伴随额外成本，让我们讨论 CDN 的一些缺点：

- **额外费用**：使用 CDN 可能很昂贵，尤其是对于高流量服务。
- **限制**：一些组织和国家已经封锁了流行 CDN 的域名或 IP 地址。
- **位置**：如果我们的大部分受众位于 CDN 没有服务器的国家，我们网站上的数据可能需要比不使用任何 CDN 时传输更远。

## 示例

以下是一些广泛使用的 CDN：

- [Amazon CloudFront](https://aws.amazon.com/cloudfront)
- [Google Cloud CDN](https://cloud.google.com/cdn)
- [Cloudflare CDN](https://www.cloudflare.com/cdn)
- [Fastly](https://www.fastly.com/products/cdn)

# Proxy（代理）

Proxy Server（代理服务器）是位于客户端和后端服务器之间的中间硬件/软件。它接收来自客户端的请求并将其中继到源服务器。通常，代理用于过滤请求、记录请求日志，或有时转换请求（通过添加/删除头部、加密/解密或压缩）。

## 类型

代理有两种类型：

### Forward Proxy（正向代理）

正向代理（通常称为代理、代理服务器或 Web 代理）是位于一组客户端机器前面的服务器。当这些计算机向互联网上的站点和服务发出请求时，代理服务器拦截这些请求，然后代表这些客户端与 Web 服务器通信，就像一个中间人。

![forward-proxy](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/proxy/forward-proxy.png)

**优势**

以下是正向代理的一些优势：

- 阻止访问某些内容
- 允许访问[地理受限](https://en.wikipedia.org/wiki/Geo-blocking)的内容
- 提供匿名性
- 绕过其他浏览限制

虽然代理提供匿名性的好处，但它们仍然可以追踪我们的个人信息。代理服务器的设置和维护可能成本很高，并且需要配置。

### Reverse Proxy（反向代理）

反向代理是位于一个或多个 Web 服务器前面的服务器，拦截来自客户端的请求。当客户端向网站的源服务器发送请求时，这些请求会被反向代理服务器拦截。

正向代理和反向代理之间的区别很微妙但很重要。简单概括就是：正向代理位于客户端前面，确保没有源服务器直接与该特定客户端通信。另一方面，反向代理位于源服务器前面，确保没有客户端直接与该源服务器通信。

![reverse-proxy](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/proxy/reverse-proxy.png)

引入反向代理会导致复杂性增加。单个反向代理是单点故障，配置多个反向代理（即故障转移）会进一步增加复杂性。

**优势**

以下是使用反向代理的一些优势：

- 提高安全性
- 缓存
- SSL 加密
- 负载均衡
- 可扩展性和灵活性

## 负载均衡器与反向代理的对比

等等，反向代理不是和负载均衡器类似吗？其实不是——负载均衡器在我们有多台服务器时才有用。通常，负载均衡器将流量路由到一组执行相同功能的服务器，而反向代理即使只有一台 Web 服务器或应用服务器也很有用。反向代理可以充当负载均衡器，但反过来则不行。

## 示例

以下是一些常用的代理技术：

- [Nginx](https://www.nginx.com)
- [HAProxy](http://www.haproxy.org)
- [Traefik](https://doc.traefik.io/traefik)
- [Envoy](https://www.envoyproxy.io)

# Availability（可用性）

可用性是系统在特定时期内保持运行以执行其所需功能的时间。它是系统、服务或机器在正常条件下保持运行的时间百分比的简单度量。

## 可用性的"几个 9"

可用性通常以正常运行时间（或停机时间）的百分比来量化。它通常以 9 的个数来衡量。

$$
Availability = \frac{Uptime}{(Uptime + Downtime)}
$$

如果可用性为 99.00%，则称为"2 个 9"的可用性；如果为 99.9%，则称为"3 个 9"，以此类推。

| Availability (Percent) | Downtime (Year) | Downtime (Month) | Downtime (Week) |
| ------------------------ | ------------------ | ----------------- | ------------------ |
| 90%（1 个 9） | 36.53 天 | 72 小时 | 16.8 小时 |
| 99%（2 个 9） | 3.65 天 | 7.20 小时 | 1.68 小时 |
| 99.9%（3 个 9） | 8.77 小时 | 43.8 分钟 | 10.1 分钟 |
| 99.99%（4 个 9） | 52.6 分钟 | 4.32 分钟 | 1.01 分钟 |
| 99.999%（5 个 9） | 5.25 分钟 | 25.9 秒 | 6.05 秒 |
| 99.9999%（6 个 9） | 31.56 秒 | 2.59 秒 | 604.8 毫秒 |
| 99.99999%（7 个 9） | 3.15 秒 | 263 毫秒 | 60.5 毫秒 |
| 99.999999%（8 个 9） | 315.6 毫秒 | 26.3 毫秒 | 6 毫秒 |
| 99.9999999%（9 个 9） | 31.6 毫秒 | 2.6 毫秒 | 0.6 毫秒 |

## 串联与并联的可用性

如果一个服务由多个可能故障的组件组成，服务的整体可用性取决于这些组件是串联还是并联。

### 串联

当两个组件串联时，整体可用性会降低。

$$
Availability \space (Total) = Availability \space (Foo) * Availability \space (Bar)
$$

例如，如果 `Foo` 和 `Bar` 各有 99.9% 的可用性，它们串联的总可用性为 99.8%。

### 并联

当两个组件并联时，整体可用性会增加。

$$
Availability \space (Total) = 1 - (1 - Availability \space (Foo)) * (1 - Availability \space (Bar))
$$

例如，如果 `Foo` 和 `Bar` 各有 99.9% 的可用性，它们并联的总可用性为 99.9999%。

## 可用性与可靠性

如果一个系统是可靠的，那么它就是可用的。然而，如果它是可用的，不一定是可靠的。换句话说，高可靠性有助于实现高可用性，但即使系统不可靠，也有可能实现高可用性。

## 高可用性与容错

高可用性和容错都适用于提供高正常运行时间水平的方法。然而，它们以不同的方式实现目标。

容错系统没有服务中断，但成本显著更高；而高可用系统具有最小的服务中断。容错需要完全的硬件冗余——如果主系统故障，在不丢失正常运行时间的情况下，另一个系统应接管。

# Scalability（可扩展性）

可扩展性是衡量系统通过添加或移除资源来满足需求的响应能力。

![scalability](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/scalability/scalability.png)

让我们讨论不同类型的扩展：

## Vertical Scaling（垂直扩展）

垂直扩展（也称为向上扩展）通过为现有机器增加更多能力来扩展系统的可扩展性。换句话说，垂直扩展是指通过增加硬件容量来提高应用程序的能力。

### 优势

- 实现简单
- 管理更容易
- 数据一致

### 劣势

- 停机时间风险高
- 升级更困难
- 可能成为单点故障

## Horizontal Scaling（水平扩展）

水平扩展（也称为向外扩展）通过添加更多机器来扩展系统的规模。它通过向现有服务器池中添加更多实例来提高服务器性能，允许负载更均匀地分布。

### 优势

- 增加冗余性
- 更好的容错能力
- 灵活高效
- 更容易升级

### 劣势

- 复杂性增加
- 数据不一致
- 增加下游服务的负载

# Storage（存储）

存储是使系统能够临时或永久保留数据的机制。这个话题在系统设计的背景下通常被忽略，然而，了解一些常见的存储技术对于我们优化存储组件非常重要。让我们讨论一些重要的存储概念：

## RAID

RAID（Redundant Array of Independent Disks，独立磁盘冗余阵列）是一种在多个硬盘或固态硬盘（SSD）上存储相同数据的方式，以在驱动器故障时保护数据。

RAID 有不同的级别，但并非所有级别都以提供冗余为目标。让我们讨论一些常用的 RAID 级别：

- **RAID 0**：也称为条带化，数据均匀分布在阵列中的所有驱动器上。
- **RAID 1**：也称为镜像，至少两个驱动器包含一组数据的完全副本。如果一个驱动器故障，其他驱动器仍然可以工作。
- **RAID 5**：带奇偶校验的条带化。需要至少使用 3 个驱动器，像 RAID 0 一样将数据条带化到多个驱动器上，但还在驱动器之间分布奇偶校验数据。
- **RAID 6**：带双重奇偶校验的条带化。RAID 6 类似于 RAID 5，但奇偶校验数据写入两个驱动器。
- **RAID 10**：结合了 RAID 0 的条带化和 RAID 1 的镜像。它通过在辅助驱动器上镜像所有数据来提供安全性，同时通过在每组驱动器上使用条带化来加速数据传输。

### 对比

让我们比较不同 RAID 级别的所有特性：

| Features | RAID 0 | RAID 1 | RAID 5 | RAID 6 | RAID 10 |
| -------------------- | -------- | -------------------- | -------------------- | --------------------------- | ---------------------------------------- |
| Description | 条带化 | 镜像 | 带奇偶校验的条带化 | 带双重奇偶校验的条带化 | 条带化和镜像 |
| Minimum Disks | 2 | 2 | 3 | 4 | 4 |
| Read Performance | 高 | 高 | 高 | 高 | 高 |
| Write Performance | 高 | 中 | 高 | 高 | 中 |
| Cost | 低 | 高 | 低 | 低 | 高 |
| Fault Tolerance | 无 | 单驱动器故障 | 单驱动器故障 | 双驱动器故障 | 每个子阵列最多一个磁盘故障 |
| Capacity Utilization | 100% | 50% | 67%-94% | 50%-80% | 50% |

## Volumes（卷）

Volume（卷）是磁盘或磁带上的固定存储量。"卷"一词通常用作存储本身的同义词，但一个磁盘可以包含多个卷，或一个卷可以跨越多个磁盘。

## File Storage（文件存储）

文件存储是一种以文件形式存储数据并以层次化目录结构呈现给最终用户的解决方案。其主要优势是提供用户友好的文件存储和检索方案。要在文件存储中定位文件，需要文件的完整路径。它经济实惠且结构清晰，通常存在于硬盘上，这意味着对用户和硬盘来说看起来完全一样。

示例：[Amazon EFS](https://aws.amazon.com/efs)、[Azure files](https://azure.microsoft.com/en-in/services/storage/files)、[Google Cloud Filestore](https://cloud.google.com/filestore) 等。

## Block Storage（块存储）

块存储将数据分成块（chunk）并将它们作为独立的片段存储。每个数据块被赋予一个唯一标识符，允许存储系统将较小的数据片段放置在最方便的位置。

块存储还将数据与用户环境解耦，允许数据分布在多个环境中。这创建了多条通往数据的路径，允许用户快速检索数据。当用户或应用程序从块存储系统请求数据时，底层存储系统会重新组装数据块并将数据呈现给用户或应用程序。

示例：[Amazon EBS](https://aws.amazon.com/ebs)。

## Object Storage（对象存储）

对象存储（也称为基于对象的存储）将数据文件分解为称为 Object（对象）的片段。然后将这些对象存储在一个可以分布在多个联网系统上的单一存储库中。

示例：[Amazon S3](https://aws.amazon.com/s3)、[Azure Blob Storage](https://azure.microsoft.com/en-in/services/storage/blobs)、[Google Cloud Storage](https://cloud.google.com/storage) 等。

## NAS

NAS（Network Attached Storage，网络附加存储）是连接到网络的存储设备，允许授权的网络用户从中心位置存储和检索数据。NAS 设备是灵活的，这意味着当我们需要额外存储时，可以在现有基础上进行扩展。它更快速、更经济，并在本地提供公有云的所有好处，使我们能够完全控制。

## HDFS

HDFS（Hadoop Distributed File System，Hadoop 分布式文件系统）是一个设计运行在商用硬件上的分布式文件系统。HDFS 具有高容错性，设计用于在低成本硬件上部署。HDFS 提供对应用数据的高吞吐量访问，适合拥有大数据集的应用。它与现有的分布式文件系统有许多相似之处。

HDFS 被设计为在大型集群中跨机器可靠地存储超大文件。它将每个文件存储为一系列块，除了最后一个块外，文件中的所有块大小相同。文件的块会被复制以实现容错。
# 数据库与数据库管理系统

## 什么是数据库？

Database（数据库）是一个有组织的结构化信息或数据的集合，通常以电子形式存储在计算机系统中。数据库通常由 Database Management System（数据库管理系统，简称 DBMS）控制。数据、DBMS 以及与之关联的应用程序一起，被统称为数据库系统，通常简称为数据库。

## 什么是 DBMS？

数据库通常需要一个全面的数据库软件程序，即数据库管理系统（DBMS）。DBMS 充当数据库与最终用户或程序之间的接口，允许用户检索、更新和管理信息的组织与优化方式。DBMS 还支持对数据库的监督和控制，提供多种管理操作，如性能监控、调优以及备份和恢复。

## 组件

以下是不同数据库中常见的一些组件：

### Schema（模式）

模式的作用是定义数据结构的形态，并指定哪些类型的数据可以存放在何处。模式可以在整个数据库中严格执行，也可以在数据库的部分范围内宽松执行，甚至可以完全不存在。

### Table（表）

每个表包含多个列，就像电子表格一样。根据表中存储的信息类型，一个表可以少至两列，多至一百列甚至更多。

### Column（列）

列包含特定类型的一组数据值，数据库中的每一行对应一个值。列可以包含文本值、数字、枚举类型、时间戳等。

### Row（行）

表中的数据以行的形式记录。一个表可以有数千甚至数百万行，包含任何特定信息。

## 类型

![database-types](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/databases-and-dbms/database-types.png)

以下是不同类型的数据库：

- **[SQL](https://karanpratapsingh.com/courses/system-design/sql-databases)**
- **[NoSQL](https://karanpratapsingh.com/courses/system-design/nosql-databases)**
  - Document（文档型）
  - Key-value（键值型）
  - Graph（图数据库）
  - Timeseries（时序型）
  - Wide column（宽列型）
  - Multi-model（多模型）

SQL 和 NoSQL 数据库是广泛的话题，将在 [SQL 数据库](https://karanpratapsingh.com/courses/system-design/sql-databases)和 [NoSQL 数据库](https://karanpratapsingh.com/courses/system-design/nosql-databases)中分别讨论。在 [SQL 与 NoSQL 数据库对比](https://karanpratapsingh.com/courses/system-design/sql-vs-nosql-databases)中可以了解两者的比较。

## 挑战

在大规模运行数据库时面临的一些常见挑战：

- **应对数据量的显著增长**：来自传感器、联网设备和其他众多来源的数据呈爆炸式增长。
- **确保数据安全**：如今数据泄露事件频发，确保数据安全的同时又能让用户轻松访问比以往任何时候都更加重要。
- **满足实时需求**：企业需要实时访问数据以支持及时决策并把握新机遇。
- **管理和维护数据库及基础设施**：随着数据库变得越来越复杂、数据量不断增长，企业面临着雇佣更多人才来管理数据库的成本压力。
- **消除可扩展性限制**：企业要生存就必须成长，其数据管理也必须随之成长。但预测企业所需的容量非常困难，尤其是对于本地部署的数据库。
- **满足数据驻留、数据主权或延迟要求**：某些组织的用例更适合在本地运行。在这些情况下，预配置和预优化的工程系统是运行数据库的理想选择。

# SQL 数据库

SQL（或关系型）数据库是具有预定义关系的数据项集合。这些数据项以包含列和行的表的形式组织。表用于保存数据库中待表示对象的信息。表中的每一列保存特定类型的数据，而字段存储属性的实际值。表中的行代表一个对象或实体的相关值的集合。

表中的每一行可以用一个称为 Primary Key（主键）的唯一标识符标记，多个表之间的行可以通过 Foreign Key（外键）建立关联。这些数据可以通过多种方式访问，而无需重新组织数据库表本身。SQL 数据库通常遵循 [ACID 一致性模型](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models#acid)。

## 物化视图

Materialized View（物化视图）是根据查询规范预先计算并存储以供后续使用的数据集。由于数据是预先计算的，查询物化视图比对视图的基础表执行查询要快。当查询频繁运行或足够复杂时，这种性能差异可能非常显著。

物化视图还支持数据子集化，并能提升在大型数据集上运行复杂查询的性能，从而减少网络负载。物化视图还有其他用途，但主要用于性能优化和数据复制。

## N+1 查询问题

N+1 查询问题发生在数据访问层执行 N 条额外的 SQL 语句来获取本可以在执行主 SQL 查询时一并检索到的数据。N 的值越大，执行的查询越多，对性能的影响也越大。

这在 GraphQL 和 ORM（Object-Relational Mapping，对象关系映射）工具中很常见，可以通过优化 SQL 查询或使用 DataLoader（数据加载器）来解决，后者会将连续请求进行批处理，在底层只发出一次数据请求。

## 优势

以下是使用关系型数据库的一些优势：

- 简单且准确
- 易于访问
- 数据一致性
- 灵活性

## 劣势

以下是关系型数据库的劣势：

- 维护成本高
- 模式演进困难
- 性能问题（连接操作、反规范化等）
- 由于水平扩展能力差，难以扩展

## 示例

以下是一些常用的关系型数据库：

- [PostgreSQL](https://www.postgresql.org)
- [MySQL](https://www.mysql.com)
- [MariaDB](https://mariadb.org)
- [Amazon Aurora](https://aws.amazon.com/rds/aurora)

# NoSQL 数据库

NoSQL 是一个广泛的类别，包括任何不以 SQL 作为主要数据访问语言的数据库。这些类型的数据库有时也被称为非关系型数据库。与关系型数据库不同，NoSQL 数据库中的数据不必符合预定义的模式。NoSQL 数据库遵循 [BASE 一致性模型](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models#base)。

以下是不同类型的 NoSQL 数据库：

### 文档型数据库

Document Database（文档型数据库，也称为面向文档的数据库或文档存储）是一种以文档形式存储信息的数据库。它们是通用型数据库，可服务于事务性和分析性应用的多种用例。

**优势**

- 直观且灵活
- 易于水平扩展
- 无模式约束

**劣势**

- 无模式约束
- 非关系型

**示例**

- [MongoDB](https://www.mongodb.com)
- [Amazon DocumentDB](https://aws.amazon.com/documentdb)
- [CouchDB](https://couchdb.apache.org)

### 键值数据库

Key-value Database（键值数据库）是最简单的 NoSQL 数据库类型之一，以键值对的形式保存数据，每对由两个数据项组成。它们有时也被称为键值存储。

**优势**

- 简单且高性能
- 在高流量场景下具有高度可扩展性
- 会话管理
- 优化的查找操作

**劣势**

- 仅支持基本的 CRUD 操作
- 无法按值过滤
- 缺乏索引和扫描能力
- 不适合复杂查询

**示例**

- [Redis](https://redis.io)
- [Memcached](https://memcached.org)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb)
- [Aerospike](https://aerospike.com)

### 图数据库

Graph Database（图数据库）是一种使用图结构进行语义查询的 NoSQL 数据库，通过节点、边和属性来表示和存储数据，而非使用表或文档。

图将数据存储中的数据项关联为节点和边的集合，边表示节点之间的关系。这些关系使得存储中的数据可以直接链接在一起，在很多情况下只需一次操作即可检索。

**优势**

- 查询速度快
- 敏捷且灵活
- 数据表示清晰明确

**劣势**

- 复杂性高
- 没有标准化的查询语言

**用例**

- 欺诈检测
- 推荐引擎
- 社交网络
- 网络拓扑映射

**示例**

- [Neo4j](https://neo4j.com)
- [ArangoDB](https://www.arangodb.com)
- [Amazon Neptune](https://aws.amazon.com/neptune)
- [JanusGraph](https://janusgraph.org)

### 时序数据库

Time-series Database（时序数据库）是针对带有时间戳的数据（即时间序列数据）进行优化的数据库。

**优势**

- 快速的插入和检索
- 高效的数据存储

**用例**

- IoT 数据
- 指标分析
- 应用监控
- 金融趋势分析

**示例**

- [InfluxDB](https://www.influxdata.com)
- [Apache Druid](https://druid.apache.org)

### 宽列数据库

Wide Column Database（宽列数据库，也称为宽列存储）是与模式无关的。数据以列族的形式存储，而非以行和列的形式。

**优势**

- 高度可扩展，可处理 PB 级数据
- 非常适合实时大数据应用

**劣势**

- 成本高
- 写入时间增加

**用例**

- 商业分析
- 基于属性的数据存储

**示例**

- [BigTable](https://cloud.google.com/bigtable)
- [Apache Cassandra](https://cassandra.apache.org)
- [ScyllaDB](https://www.scylladb.com)

### 多模型数据库

Multi-model Database（多模型数据库）将不同的数据库模型（如关系型、图、键值、文档等）整合到单一的后端系统中。这意味着它们可以容纳多种数据类型、索引和查询方式，并以多种模型存储数据。

**优势**

- 灵活性强
- 适合复杂项目
- 数据一致性好

**劣势**

- 复杂性高
- 成熟度较低

**示例**

- [ArangoDB](https://www.arangodb.com)
- [Azure Cosmos DB](https://azure.microsoft.com/en-in/services/cosmos-db)
- [Couchbase](https://www.couchbase.com)

# SQL 与 NoSQL 数据库对比

在数据库领域，主要有两种类型的解决方案：SQL（关系型）和 NoSQL（非关系型）数据库。两者在构建方式、存储的信息类型以及存储方式上都有所不同。关系型数据库是结构化的，拥有预定义的模式；而非关系型数据库是非结构化的、分布式的，并且具有动态模式。

## 高层差异

以下是 SQL 和 NoSQL 之间的一些高层差异：

### 存储

SQL 将数据存储在表中，每一行代表一个实体，每一列代表该实体的一个数据点。

NoSQL 数据库有不同的数据存储模型，如键值、图、文档等。

### 模式

在 SQL 中，每条记录都遵循固定的模式，这意味着在数据录入之前必须决定和选择列，且每行必须包含每一列的数据。模式可以在后续修改，但这需要通过 Migration（数据库迁移）来修改数据库。

而在 NoSQL 中，模式是动态的。字段可以随时添加，每条记录（或等价物）不必包含每个字段的数据。

### 查询

SQL 数据库使用 SQL（结构化查询语言）来定义和操作数据，功能非常强大。

在 NoSQL 数据库中，查询针对的是文档集合。不同的数据库有不同的查询语法。

### 可扩展性

在大多数常见场景中，SQL 数据库是垂直扩展的，成本可能非常高昂。虽然可以将关系型数据库扩展到多台服务器，但这是一个具有挑战性且耗时的过程。

另一方面，NoSQL 数据库是水平扩展的，这意味着我们可以轻松地向 NoSQL 数据库基础设施添加更多服务器来处理大流量。任何廉价的通用硬件或云实例都可以托管 NoSQL 数据库，因此比垂直扩展更具成本效益。许多 NoSQL 技术还能自动在服务器之间分配数据。

### 可靠性

绝大多数关系型数据库都符合 ACID 标准。因此，在数据可靠性和事务执行的安全保障方面，SQL 数据库仍然是更好的选择。

大多数 NoSQL 解决方案为了性能和可扩展性而牺牲了 ACID 合规性。

## 选择理由

一如既往，我们应该选择更符合需求的技术。以下是选择 SQL 或 NoSQL 数据库的一些理由：

**选择 SQL 的理由**

- 具有严格模式的结构化数据
- 关系型数据
- 需要复杂的连接操作
- 事务支持
- 通过索引查找非常快速

**选择 NoSQL 的理由**

- 动态或灵活的模式
- 非关系型数据
- 不需要复杂的连接操作
- 数据密集型工作负载
- 极高的 IOPS 吞吐量

# 数据库复制

Replication（复制）是一个涉及信息共享的过程，旨在确保冗余资源（如多个数据库）之间的一致性，以提高可靠性、容错性或可访问性。

## 主从复制

Master（主节点）负责处理读写操作，并将写操作复制到一个或多个 Slave（从节点），从节点仅提供读服务。从节点还可以以树状方式复制到其他从节点。如果主节点离线，系统可以在只读模式下继续运行，直到某个从节点被提升为主节点或配置一个新的主节点。

![master-slave-replication](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-replication/master-slave-replication.png)

### 优势

- 对整个数据库的备份对主节点几乎没有影响。
- 应用程序可以从从节点读取数据而不影响主节点。
- 从节点可以离线，然后重新同步到主节点，无需停机。

### 劣势

- 复制增加了更多硬件和额外的复杂性。
- 主节点故障时可能导致停机和数据丢失。
- 在主从架构中，所有写操作都必须发送到主节点。
- 读从节点越多，需要复制的数据越多，这会增加复制延迟。

## 主主复制

两个主节点都提供读写服务，并相互协调。如果任一主节点宕机，系统可以继续提供读写服务。

![master-master-replication](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-replication/master-master-replication.png)

### 优势

- 应用程序可以从两个主节点读取数据。
- 将写负载分布到两个主节点上。
- 简单、自动且快速的故障切换。

### 劣势

- 配置和部署不如主从复制简单。
- 要么是松散一致的，要么因同步而导致写延迟增加。
- 随着写节点增加和延迟增大，冲突解决变得更加复杂。

## 同步复制与异步复制

同步复制和异步复制之间的主要区别在于数据写入副本的方式。在同步复制中，数据同时写入主存储和副本。因此，主副本和副本应始终保持同步。

相比之下，异步复制在数据已经写入主存储之后才将数据复制到副本。虽然复制过程可能以近实时的方式进行，但更常见的是按计划进行复制，且更具成本效益。

# 索引

Index（索引）在数据库领域广为人知，用于提高数据存储上的数据检索操作速度。索引通过增加存储开销和降低写入速度（因为我们不仅要写入数据，还要更新索引）来换取更快的读取速度。索引用于快速定位数据，而无需扫描数据库表中的每一行。索引可以使用数据库表的一个或多个列来创建，为快速随机查找和有序记录的高效访问提供基础。

![indexes](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/indexes.png)

索引是一种数据结构，可以将其理解为指向实际数据存储位置的目录。因此，当我们在表的某一列上创建索引时，我们会将该列及指向整行的指针存储在索引中。索引还用于创建同一数据的不同视图。对于大型数据集，这是一种指定不同过滤器或排序方案的极佳方式，而无需创建数据的多个额外副本。

数据库索引可以具有的一个特性是 **Dense（稠密）** 或 **Sparse（稀疏）**。每种索引类型都有其自身的权衡。让我们看看每种索引类型是如何工作的：

## 稠密索引

在稠密索引中，为表中的每一行创建一个索引记录。由于索引的每条记录都保存了搜索键值和指向实际记录的指针，因此可以直接定位记录。

![dense-index](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/dense-index.png)

稠密索引在写入时比稀疏索引需要更多的维护。由于每一行都必须有一个条目，数据库必须在插入、更新和删除时维护索引。为每一行都建立条目也意味着稠密索引需要更多内存。稠密索引的好处是可以通过二分查找快速找到值。稠密索引也不对数据施加任何排序要求。

## 稀疏索引

在稀疏索引中，仅为部分记录创建索引记录。

![sparse-index](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/sparse-index.png)

稀疏索引在写入时比稠密索引需要更少的维护，因为它们只包含值的子集。这种较轻的维护负担意味着插入、更新和删除操作将更快。较少的条目也意味着索引将使用更少的内存。查找数据较慢，因为通常在二分查找之后还需要进行页面扫描。稀疏索引在处理有序数据时也是可选的。

# 规范化与反规范化

## 术语

在深入讨论之前，让我们先了解规范化和反规范化中一些常用的术语。

### 键

**Primary Key（主键）**：可以用来唯一标识表中每一行的列或列组合。

**Composite Key（复合键）**：由多个列组成的主键。

**Super Key（超键）**：能够唯一标识表中所有行的所有键的集合。

**Candidate Key（候选键）**：能够唯一标识表中行的属性。

**Foreign Key（外键）**：对另一个表的主键的引用。

**Alternate Key（替代键）**：不是主键的键称为替代键。

**Surrogate Key（代理键）**：当没有其他列能够具备主键属性时，由系统生成的用于唯一标识表中每个条目的值。

### 依赖关系

**Partial Dependency（部分依赖）**：当主键决定了其他某些属性时发生。

**Functional Dependency（函数依赖）**：存在于两个属性之间的关系，通常是表中主键和非键属性之间的关系。

**Transitive Functional Dependency（传递函数依赖）**：当某些非键属性决定了其他属性时发生。

### 异常

数据库异常发生在数据库因规划不当或将所有数据存储在扁平数据库中而产生缺陷时。这通常通过规范化过程来解决。

数据库异常有三种类型：

**Insertion Anomaly（插入异常）**：当我们在缺少其他属性的情况下无法将某些属性插入数据库时发生。

**Update Anomaly（更新异常）**：由于数据冗余和部分更新而发生。换句话说，正确更新数据库需要其他操作，如添加、删除或两者兼有。

**Deletion Anomaly（删除异常）**：删除某些数据需要同时删除其他数据时发生。

**示例**

让我们考虑以下未规范化的表：

| ID  | Name   | Role              | Team |
| --- | ------ | ----------------- | ---- |
| 1   | Peter  | Software Engineer | A    |
| 2   | Brian  | DevOps Engineer   | B    |
| 3   | Hailey | Product Manager   | C    |
| 4   | Hailey | Product Manager   | C    |
| 5   | Steve  | Frontend Engineer | D    |

假设我们新雇佣了一个人"John"，但他可能不会立即被分配到某个团队。这将导致*插入异常*，因为团队属性尚不存在。

接下来，假设 C 团队的 Hailey 获得了晋升，要在数据库中反映这一变更，我们需要更新 2 行以维持一致性，这可能导致*更新异常*。

最后，我们想要移除 B 团队，但要做到这一点，我们还需要删除额外的信息，如姓名和角色，这就是*删除异常*的一个例子。

## 规范化

Normalization（规范化）是在数据库中组织数据的过程。这包括创建表并根据既定规则在这些表之间建立关系，这些规则旨在保护数据并通过消除冗余和不一致的依赖关系使数据库更加灵活。

### 为什么需要规范化？

规范化的目标是消除冗余数据并确保数据一致性。一个完全规范化的数据库允许扩展其结构以容纳新类型的数据，而无需过多更改现有结构。因此，与数据库交互的应用程序受到的影响最小。

### 范式

范式是确保数据库规范化的一系列准则。让我们讨论一些基本范式：

**第一范式（1NF）**

要使表满足第一范式（1NF），应遵循以下规则：

- 不允许存在重复组。
- 用主键标识每组相关数据。
- 相关数据集应有单独的表。
- 不允许在同一列中混合数据类型。

**第二范式（2NF）**

要使表满足第二范式（2NF），应遵循以下规则：

- 满足第一范式（1NF）。
- 不应存在任何部分依赖。

**第三范式（3NF）**

要使表满足第三范式（3NF），应遵循以下规则：

- 满足第二范式（2NF）。
- 不允许存在传递函数依赖。

**BCNF**

Boyce-Codd 范式（或 BCNF）是第三范式（3NF）的一个略微增强的版本，用于解决原始 3NF 定义未能处理的某些类型的异常。有时它也被称为 3.5 范式（3.5NF）。

要使表满足 Boyce-Codd 范式（BCNF），应遵循以下规则：

- 满足第三范式（3NF）。
- 对于每个函数依赖 X → Y，X 应该是超键。

_还有更高的范式如 4NF、5NF 和 6NF，但我们在此不做讨论。可以查看这个[精彩视频](https://www.youtube.com/watch?v=GFQaEYEc8_8)了解详细内容。_

在关系型数据库中，如果一个关系满足第三范式，通常就被描述为*"已规范化"*。大多数 3NF 关系不存在插入、更新和删除异常。

与许多正式规则和规范一样，现实场景并不总是允许完美遵守。如果你决定违反前三条规范化规则中的任何一条，请确保你的应用程序能够预见可能出现的问题，如冗余数据和不一致的依赖关系。

### 优势

以下是规范化的一些优势：

- 减少数据冗余。
- 更好的数据设计。
- 提高数据一致性。
- 强制引用完整性。

### 劣势

以下是规范化的一些劣势：

- 数据设计复杂。
- 性能较慢。
- 维护开销大。
- 需要更多的连接操作。

## 反规范化

Denormalization（反规范化）是一种数据库优化技术，我们在其中向一个或多个表添加冗余数据。这可以帮助我们避免关系型数据库中代价高昂的连接操作。它试图以牺牲一些写入性能来提高读取性能。数据的冗余副本被写入多个表中以避免昂贵的连接操作。

一旦数据通过联邦和分片等技术变得分布式，管理跨网络的连接操作将进一步增加复杂性。反规范化可以避免这种复杂连接的需求。

_注意：反规范化并不意味着逆转规范化。_

### 优势

以下是反规范化的一些优势：

- 数据检索更快。
- 编写查询更简单。
- 减少表的数量。
- 更便于管理。

### 劣势

以下是反规范化的一些劣势：

- 插入和更新成本高。
- 增加数据库设计的复杂性。
- 增加数据冗余。
- 数据不一致的可能性更大。

# ACID 和 BASE 一致性模型

让我们讨论 ACID 和 BASE 一致性模型。

## ACID

ACID 代表 Atomicity（原子性）、Consistency（一致性）、Isolation（隔离性）和 Durability（持久性）。ACID 属性用于在事务处理期间维护数据完整性。

为了在事务前后维持一致性，关系型数据库遵循 ACID 属性。让我们理解这些术语：

### 原子性

事务中的所有操作要么全部成功，要么每个操作都被回滚。

### 一致性

事务完成后，数据库在结构上是完整的。

### 隔离性

事务之间互不干扰。对数据的竞争访问由数据库调节，使事务看起来像是按顺序运行的。

### 持久性

一旦事务完成，写入和更新已经写入磁盘，即使系统发生故障，数据也将保留在系统中。

## BASE

随着数据量的不断增加和高可用性要求的提高，数据库设计的方法也发生了巨大变化。为了提高扩展能力并同时保持高可用性，我们将逻辑从数据库转移到独立的服务器上。这样，数据库变得更加独立，专注于实际的数据存储过程。

在 NoSQL 数据库领域，ACID 事务不太常见，因为一些数据库为了获得扩展性和弹性等其他优势，放宽了对即时一致性、数据新鲜度和准确性的要求。

BASE 属性比 ACID 保证要宽松得多，但两种一致性模型之间并没有直接的一一对应关系。让我们理解这些术语：

### 基本可用性

数据库在大多数时间内看起来是可用的。

### 软状态

存储不必保证写一致性，不同副本也不必始终相互一致。

### 最终一致性

数据可能不会立即一致，但最终会达到一致。系统中的读操作仍然可以进行，尽管由于不一致性，它们可能不会给出正确的响应。

## ACID 与 BASE 的权衡

对于应用程序需要 ACID 还是 BASE 一致性模型，没有唯一正确的答案。两种模型都是为了满足不同的需求而设计的。在选择数据库时，我们需要同时考虑两种模型的属性和应用程序的需求。

鉴于 BASE 的松散一致性，如果开发者为其应用程序选择 BASE 存储，就需要对一致性数据有更深入的了解和更严格的要求。熟悉所选数据库的 BASE 行为并在这些约束条件下工作是至关重要的。

另一方面，围绕 BASE 限制进行规划有时可能是一个重大劣势，尤其是与 ACID 事务的简单性相比。完全符合 ACID 的数据库是数据可靠性和一致性至关重要的用例的完美选择。

# CAP 定理

CAP 定理指出，分布式系统只能同时提供一致性（Consistency）、可用性（Availability）和分区容错性（Partition Tolerance）三个理想特性中的两个。

![cap-theorem](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/cap-theorem/cap-theorem.png)

让我们详细了解 CAP 定理所涉及的三个分布式系统特性。

### 一致性

一致性意味着所有客户端在同一时间看到相同的数据，无论它们连接到哪个节点。为了实现这一点，每当数据写入一个节点时，必须立即转发或复制到系统中的所有节点，然后该写入才被视为"成功"。

### 可用性

可用性意味着任何发出数据请求的客户端都能得到响应，即使一个或多个节点已经宕机。

### 分区容错性

分区容错性意味着系统在消息丢失或部分故障的情况下仍能继续工作。具有分区容错性的系统可以承受任何不会导致整个网络故障的网络故障。数据在节点和网络的组合中被充分复制，以确保系统在间歇性中断期间保持运行。

## 一致性-可用性权衡

我们生活在物理世界中，无法保证网络的稳定性，因此分布式数据库必须选择分区容错性（P）。这意味着需要在一致性（C）和可用性（A）之间进行权衡。

### CA 数据库

CA 数据库在所有节点间提供一致性和可用性。如果系统中任意两个节点之间出现分区，它就无法做到这一点，因此无法提供容错性。

**示例**：[PostgreSQL](https://www.postgresql.org)、[MariaDB](https://mariadb.org)。

### CP 数据库

CP 数据库以牺牲可用性为代价提供一致性和分区容错性。当任意两个节点之间出现分区时，系统必须关闭不一致的节点，直到分区问题解决。

**示例**：[MongoDB](https://www.mongodb.com)、[Apache HBase](https://hbase.apache.org)。

### AP 数据库

AP 数据库以牺牲一致性为代价提供可用性和分区容错性。当分区发生时，所有节点保持可用，但位于分区错误一端的节点可能会返回比其他节点更旧版本的数据。当分区解决后，AP 数据库通常会重新同步节点以修复系统中的所有不一致性。

**示例**：[Apache Cassandra](https://cassandra.apache.org)、[CouchDB](https://couchdb.apache.org)。

# PACELC 定理

PACELC 定理是 CAP 定理的扩展。CAP 定理指出，在分布式系统中发生网络分区（P）时，必须在可用性（A）和一致性（C）之间做出选择。

PACELC 通过引入 Latency（延迟，L）作为分布式系统的额外属性来扩展 CAP 定理。该定理指出，否则（Else，E），即使在没有分区的正常运行情况下，也必须在延迟（L）和一致性（C）之间做出选择。

_PACELC 定理最早由 [Daniel J. Abadi](https://scholar.google.com/citations?user=zxeEF2gAAAAJ) 提出。_

![pacelc-theorem](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/pacelc-theorem/pacelc-theorem.png)

PACELC 定理的提出是为了解决 CAP 定理的一个关键局限性——它没有考虑性能或延迟。

例如，根据 CAP 定理，如果一个查询在 30 天后返回响应，该数据库仍可被视为可用。显然，这样的延迟对于任何实际应用来说都是不可接受的。

# 事务

Transaction（事务）是一系列被视为*"单个工作单元"*的数据库操作。事务中的操作要么全部成功，要么全部失败。通过这种方式，事务的概念在系统部分故障时支持数据完整性。并非所有数据库都选择支持 ACID 事务，通常是因为它们优先考虑其他难以或在理论上不可能同时实现的优化。

_通常，关系型数据库支持 ACID 事务，而非关系型数据库不支持（也有例外）。_

## 状态

数据库中的事务可以处于以下状态之一：

![transaction-states](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/transactions/transaction-states.png)

### Active（活跃）

在此状态下，事务正在执行。这是每个事务的初始状态。

### Partially Committed（部分提交）

当事务执行完最后一个操作时，它处于部分提交状态。

### Committed（已提交）

如果事务成功执行了所有操作，则称为已提交。其所有效果现在永久建立在数据库系统中。

### Failed（失败）

如果数据库恢复系统执行的任何检查失败，则事务处于失败状态。失败的事务无法继续进行。

### Aborted（中止）

如果任何检查失败且事务已达到失败状态，则恢复管理器会回滚其对数据库的所有写操作，将数据库恢复到事务执行之前的原始状态。处于此状态的事务被中止。

数据库恢复模块可以在事务中止后选择以下两种操作之一：

- 重启事务
- 终止事务

### Terminated（已终止）

如果没有回滚操作或事务来自*已提交状态*，则系统是一致的，准备好进行新事务，旧事务被终止。

# 分布式事务

Distributed Transaction（分布式事务）是在两个或多个数据库上执行的一组数据操作。它通常跨越通过网络连接的不同节点进行协调，但也可以跨越单个服务器上的多个数据库。

## 为什么需要分布式事务？

与单个数据库上的 ACID 事务不同，分布式事务涉及修改多个数据库上的数据。因此，分布式事务处理更加复杂，因为数据库必须将事务中的变更作为一个独立单元进行提交或回滚的协调。

换句话说，所有节点必须提交，或者所有节点必须中止并回滚整个事务。这就是我们需要分布式事务的原因。

现在，让我们看看一些流行的分布式事务解决方案：

## 两阶段提交

![two-phase-commit](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/two-phase-commit.png)

Two-Phase Commit（两阶段提交，简称 2PC）协议是一种分布式算法，协调参与分布式事务的所有进程决定是提交还是中止（回滚）事务。

该协议即使在许多临时系统故障的情况下也能实现其目标，因此被广泛使用。然而，它并非对所有可能的故障配置都具有弹性，在极少数情况下需要人工干预来修正结果。

该协议需要一个 Coordinator（协调者）节点，它基本上负责协调和监督不同节点间的事务。协调者试图在两个阶段中建立一组进程的共识，因此得名。

### 阶段

两阶段提交包含以下阶段：

**准备阶段**

准备阶段涉及协调者从每个参与者节点收集共识。除非每个节点都回复它们已*准备就绪*，否则事务将被中止。

**提交阶段**

如果所有参与者向协调者回复它们已*准备就绪*，则协调者要求所有节点提交事务。如果发生故障，事务将被回滚。

### 问题

两阶段提交协议可能出现以下问题：

- 如果某个节点崩溃了怎么办？
- 如果协调者本身崩溃了怎么办？
- 它是一个阻塞协议。

## 三阶段提交

![three-phase-commit](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/three-phase-commit.png)

Three-Phase Commit（三阶段提交，简称 3PC）是两阶段提交的扩展，将提交阶段拆分为两个阶段。这有助于解决两阶段提交协议中出现的阻塞问题。

### 阶段

三阶段提交包含以下阶段：

**准备阶段**

此阶段与两阶段提交相同。

**预提交阶段**

协调者发出预提交消息，所有参与节点必须确认。如果某个参与者未能及时收到此消息，则事务被中止。

**提交阶段**

此步骤也与两阶段提交协议类似。

### 为什么预提交阶段有帮助？

预提交阶段实现了以下目标：

- 如果参与者节点处于此阶段，说明*每个*参与者都已完成第一阶段。准备阶段的完成得到了保证。
- 现在每个阶段都可以设置超时，避免无限期等待。

## Sagas

![sagas](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/sagas.png)

Saga 是一系列本地事务的序列。每个本地事务更新数据库并发布消息或事件来触发 Saga 中的下一个本地事务。如果某个本地事务因违反业务规则而失败，则 Saga 会执行一系列补偿事务来撤销前面本地事务所做的更改。

### 协调方式

有两种常见的实现方式：

- **Choreography（编排）**：每个本地事务发布领域事件来触发其他服务中的本地事务。
- **Orchestration（编制）**：由一个编制器告诉参与者执行哪些本地事务。

### 问题

- Saga 模式特别难以调试。
- Saga 参与者之间存在循环依赖的风险。
- 缺乏参与者数据隔离带来了持久性挑战。
- 测试困难，因为所有服务必须同时运行才能模拟事务。

# Sharding（分片）

在讨论分片之前，让我们先谈谈数据分区：

## 数据分区

Data Partitioning（数据分区）是将数据库拆分成许多较小部分的技术。它是将数据库或表拆分到多台机器上的过程，以提高数据库的可管理性、性能和可用性。

### 方法

有许多不同的方法可以决定如何将应用程序数据库拆分为多个较小的数据库。以下是各种大规模应用中最常用的两种方法：

**水平分区（即分片）**

在此策略中，我们根据*分区键*定义的值范围水平拆分表数据。它也被称为**_数据库分片_**。

**垂直分区**

在垂直分区中，我们根据列对数据进行垂直分区。我们将表分成包含较少元素的相对较小的表，每个部分存在于单独的分区中。

在本教程中，我们将专门关注分片。

## 什么是分片？

分片是一种与*水平分区*相关的数据库架构模式，即将一个表的行分隔成多个不同的表（称为*分区*或*分片*）的做法。每个分区具有相同的模式和列，但只包含共享数据的一个子集。同样，每个分区中持有的数据是唯一的，独立于其他分区中的数据。

![sharding](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/sharding/sharding.png)

数据分片的理由是，超过某个临界点后，通过添加更多机器进行水平扩展比通过添加更强大的服务器进行垂直扩展更经济、更可行。分片可以在应用层或数据库层实现。

## 分区标准

有大量可用于数据分区的标准。以下是一些最常用的标准：

### 基于哈希

此策略根据哈希算法将行划分到不同的分区中，而不是基于连续索引对数据库行进行分组。

此方法的缺点是动态添加/删除数据库服务器的成本很高。

### 基于列表

在基于列表的分区中，每个分区是根据列上的值列表来定义和选择的，而不是一组连续的值范围。

### 基于范围

范围分区根据分区键的值范围将数据映射到各个分区。换句话说，我们对表进行分区，使每个分区包含在分区键定义的给定范围内的行。

范围应该是连续但不重叠的，其中每个范围为分区指定一个非包含的上下界。等于或高于范围上界的任何分区键值都将被添加到下一个分区。

### 组合

顾名思义，组合分区基于两种或更多种分区技术对数据进行分区。这里我们首先使用一种技术对数据进行分区，然后使用相同或不同的方法将每个分区进一步细分为子分区。

## 优势

但为什么我们需要分片？以下是一些优势：

- **可用性**：为分区数据库提供逻辑独立性，确保应用程序的高可用性。这里各个分区可以独立管理。
- **可扩展性**：通过将数据分布到多个分区来提高可扩展性。
- **安全性**：通过将敏感数据和非敏感数据存储在不同分区中来帮助提高系统安全性。这可以为敏感数据提供更好的可管理性和安全性。
- **查询性能**：提高系统性能。系统现在只需查询较小的分区，而不是查询整个数据库。
- **数据可管理性**：将表和索引划分为更小、更易管理的单元。

## 劣势

- **复杂性**：分片总体上增加了系统的复杂性。
- **跨分片连接**：一旦数据库被分区并分布在多台机器上，通常不可行执行跨多个数据库分片的连接操作。这样的连接性能不高，因为数据必须从多个服务器检索。
- **重新平衡**：如果数据分布不均匀或单个分片上的负载过大，在这种情况下，我们必须重新平衡分片，使请求尽可能均匀地分布在各个分片之间。

## 何时使用分片？

以下是分片可能是正确选择的一些原因：

- 利用现有硬件而非高端机器。
- 在不同的地理区域维护数据。
- 通过添加更多分片快速扩展。
- 由于每台机器负载更轻，性能更好。
- 当需要更多并发连接时。

# Consistent Hashing（一致性哈希）

让我们首先理解我们试图解决的问题。

## 为什么需要一致性哈希？

在传统的基于哈希的分布方法中，我们使用哈希函数对分区键（如请求 ID 或 IP）进行哈希运算。然后对节点总数（服务器或数据库）取模。这将给出我们要将请求路由到的节点。

![simple-hashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/simple-hashing.png)

$$
\begin{align*}
& Hash(key_1) \to H_1 \bmod N = Node_0 \\
& Hash(key_2) \to H_2 \bmod N = Node_1 \\
& Hash(key_3) \to H_3 \bmod N = Node_2 \\
& ... \\
& Hash(key_n) \to H_n \bmod N = Node_{n-1}
\end{align*}
$$

其中，

`key`：请求 ID 或 IP。

`H`：哈希函数结果。

`N`：节点总数。

`Node`：请求将被路由到的节点。

问题在于，如果我们添加或删除一个节点，N 将发生变化，这意味着我们的映射策略将被打破，因为相同的请求现在将映射到不同的服务器。结果是，大多数请求需要重新分配，这非常低效。

我们希望将请求均匀分布到不同节点上，同时能够以最小的代价添加或删除节点。因此，我们需要一种不直接依赖节点（或服务器）数量的分布方案，这样在添加或删除节点时，需要重新定位的键数量可以最小化。

一致性哈希通过确保每次我们扩展或缩减时不必重新排列所有键或触及所有服务器来解决这个水平扩展问题。

现在我们理解了问题，让我们详细讨论一致性哈希。

## 工作原理

一致性哈希是一种分布式哈希方案，它独立于分布式哈希表中的节点数量运行，通过在抽象的圆环（即 Hash Ring，哈希环）上为它们分配位置。这允许服务器和对象在不影响整体系统的情况下进行扩展。

![consistent-hashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/consistent-hashing.png)

使用一致性哈希，只需重新分配 `K/N` 的数据。

$$
R = K/N
$$

其中，

`R`：需要重新分配的数据。

`K`：分区键的数量。

`N`：节点数量。

哈希函数的输出是一个范围，假设为 `0...m-1`，我们可以在哈希环上表示它。我们对请求进行哈希运算，并根据输出将它们分布到环上。同样，我们也对节点进行哈希运算，并将它们分布到同一个环上。

$$
\begin{align*}
& Hash(key_1) = P_1 \\
& Hash(key_2) = P_2 \\
& Hash(key_3) = P_3 \\
& ... \\
& Hash(key_n) = P_{m-1}
\end{align*}
$$

其中，

`key`：请求/节点 ID 或 IP。

`P`：在哈希环上的位置。

`m`：哈希环的总范围。

现在，当请求到来时，我们可以简单地以顺时针方向（也可以是逆时针）将其路由到最近的节点。这意味着如果添加或删除了新节点，我们可以使用最近的节点，只需重新路由*一小部分*请求。

理论上，一致性哈希应该均匀分布负载，但在实践中并非如此。通常负载分布是不均匀的，一台服务器可能最终处理大部分请求，成为 Hotspot（热点），本质上是系统的瓶颈。我们可以通过添加额外节点来修复这个问题，但这可能很昂贵。

让我们看看如何解决这些问题。

## Virtual Nodes（虚拟节点）

为了确保更均匀的负载分布，我们可以引入虚拟节点的概念，有时也称为 VNode。

与为节点分配单一位置不同，哈希范围被划分为多个较小的范围，每个物理节点被分配若干个这些较小的范围。每个子范围被视为一个虚拟节点。因此，虚拟节点本质上是现有物理节点在哈希环上的多次映射，以最小化节点分配范围的变化。

![virtual-nodes](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/virtual-nodes.png)

为此，我们可以使用 `k` 个哈希函数。

$$
\begin{align*}
& Hash_1(key_1) = P_1 \\
& Hash_2(key_2) = P_2 \\
& Hash_3(key_3) = P_3 \\
& . . . \\
& Hash_k(key_n) = P_{m-1}
\end{align*}
$$

其中，

`key`：请求/节点 ID 或 IP。

`k`：哈希函数的数量。

`P`：在哈希环上的位置。

`m`：哈希环的总范围。

由于虚拟节点通过将哈希范围划分为更小的子范围来帮助更均匀地分布集群中物理节点的负载，这加速了添加或删除节点后的重新平衡过程。这也有助于降低热点出现的概率。

## 数据复制

为确保高可用性和持久性，一致性哈希将每个数据项复制到系统中的多个 `N` 节点上，其中 `N` 的值等于 Replication Factor（复制因子）。

复制因子是将接收相同数据副本的节点数量。在最终一致性系统中，这是异步完成的。

## 优势

以下是一致性哈希的一些优势：

- 使快速扩缩容更加可预测。
- 促进跨节点的分区和复制。
- 实现可扩展性和可用性。
- 减少热点。

## 劣势

以下是一致性哈希的一些劣势：

- 增加复杂性。
- 级联故障。
- 负载分布仍可能不均匀。
- 当节点暂时性故障时，键管理成本较高。

## 示例

以下是一些使用一致性哈希的例子：

- [Apache Cassandra](https://cassandra.apache.org) 中的数据分区。
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb) 中跨多个存储主机的负载分配。

# Database Federation（数据库联邦）

Federation（联邦，也称功能分区）按功能拆分数据库。联邦架构使几个不同的物理数据库对最终用户而言呈现为一个逻辑数据库。

联邦中的所有组件通过一个或多个 Federal Schema（联邦模式）连接在一起，这些模式表达了整个联邦中数据的共性。这些联邦模式用于指定联邦组件可以共享的信息，并为它们之间的通信提供公共基础。

![database-federation](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-federation/database-federation.png)

联邦还提供了来自多个来源的数据的统一视图。联邦系统的数据源可以包括数据库以及各种其他形式的结构化和非结构化数据。

## 特性

以下是联邦数据库的一些关键特性：

- **透明性**：联邦数据库掩盖了底层数据源的用户差异和实现细节。因此，用户无需了解数据存储的位置。
- **异构性**：数据源可以在许多方面有所不同。联邦数据库系统可以处理不同的硬件、网络协议、数据模型等。
- **可扩展性**：可能需要新的数据源来满足不断变化的业务需求。良好的联邦数据库系统需要使添加新数据源变得容易。
- **自治性**：联邦数据库不改变现有数据源，接口应保持不变。
- **数据集成**：联邦数据库可以集成来自不同协议、数据库管理系统等的数据。

## 优势

以下是联邦数据库的一些优势：

- 灵活的数据共享。
- 数据库组件之间的自治性。
- 以统一方式访问异构数据。
- 应用程序与遗留数据库之间不存在紧耦合。

## 劣势

以下是联邦数据库的一些劣势：

- 增加更多硬件和额外的复杂性。
- 从两个数据库连接数据很复杂。
- 依赖于自治的数据源。
- 查询性能和可扩展性。
# N-Tier Architecture（N 层架构）

N-Tier Architecture（N 层架构）将应用程序划分为逻辑层（Layer）和物理层（Tier）。逻辑层是分离职责和管理依赖关系的一种方式，每个逻辑层都有特定的职责。上层可以使用下层的服务，但反过来则不行。

![n-tier-architecture](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/n-tier-architecture/n-tier-architecture.png)

物理层是物理上分离的，运行在不同的机器上。一个物理层可以直接调用另一个物理层，也可以使用异步消息传递。虽然每个逻辑层可以托管在自己的物理层上，但这并非必须。多个逻辑层可以托管在同一个物理层上。将物理层分离可以提高可扩展性和弹性，但也会因额外的网络通信而增加延迟。

N 层架构可以分为两种类型：

- 在**封闭层架构**中，某一层只能调用紧邻其下方的层。
- 在**开放层架构**中，某一层可以调用其下方的任意层。

封闭层架构限制了层与层之间的依赖关系。但如果某一层只是简单地将请求转发到下一层，则可能会产生不必要的网络流量。

## N 层架构的类型

让我们看一些 N 层架构的示例：

### 三层架构

三层架构应用广泛，由以下不同的层组成：

- **表示层（Presentation Layer）**：处理用户与应用程序的交互。
- **业务逻辑层（Business Logic Layer）**：从应用层接收数据，根据业务逻辑进行验证，然后将其传递给数据层。
- **数据访问层（Data Access Layer）**：从业务层接收数据，并对数据库执行必要的操作。

### 两层架构

在这种架构中，表示层运行在客户端，并与数据存储进行通信。客户端和服务器之间没有业务逻辑层或中间层。

### 单层架构

这是最简单的架构，相当于在个人电脑上运行应用程序。应用程序运行所需的所有组件都在单个应用或服务器上。

## 优势

以下是使用 N 层架构的一些优势：

- 可以提高可用性。
- 更好的安全性，因为各层可以像防火墙一样发挥作用。
- 分离的物理层使我们可以根据需要进行扩展。
- 不同的人可以管理不同的层，从而改善维护性。

## 劣势

以下是 N 层架构的一些劣势：

- 增加了系统整体的复杂性。
- 随着层数增加，网络延迟也会增加。
- 成本较高，因为每一层都有自己的硬件成本。
- 网络安全管理困难。

# Message Broker（消息代理）

Message Broker（消息代理）是一种软件，使应用程序、系统和服务之间能够相互通信和交换信息。消息代理通过在正式的消息传递协议之间进行转换来实现这一点。这使得相互依赖的服务可以直接_"对话"_，即使它们是用不同的语言编写或在不同的平台上实现的。

![message-broker](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/message-brokers/message-broker.png)

消息代理可以验证、存储、路由消息并将其传递到适当的目的地。它们充当其他应用程序之间的中介，允许发送者发送消息而不需要知道接收者在哪里、接收者是否处于活跃状态，或者有多少接收者。这有助于实现系统内进程和服务的解耦。

## 模型

消息代理提供两种基本的消息分发模式或消息传递方式：

- **[点对点消息传递](https://karanpratapsingh.com/courses/system-design/message-queues)**：这是消息队列中使用的分发模式，消息的发送者和接收者之间是一对一的关系。
- **[发布-订阅消息传递](https://karanpratapsingh.com/courses/system-design/publish-subscribe)**：在这种消息分发模式中，通常称为 _"pub/sub"_，每条消息的生产者将其发布到一个主题（Topic），多个消息消费者订阅他们想要接收消息的主题。

_我们将在后续教程中详细讨论这些消息传递模式。_

## 消息代理 vs Event Streaming（事件流）

消息代理可以支持两种或更多消息传递模式，包括消息队列和发布/订阅，而 Event Streaming（事件流）平台仅提供发布/订阅式的分发模式。事件流平台专为处理大量消息而设计，易于扩展。它们能够将记录流按类别排序为称为 _Topic（主题）_ 的分类，并将其存储预定时间。然而，与消息代理不同，事件流平台无法保证消息交付或跟踪哪些消费者已接收到消息。

事件流平台比消息代理提供更高的可扩展性，但在确保容错方面的功能较少（如消息重发），且消息路由和队列功能也更为有限。

## 消息代理 vs Enterprise Service Bus (ESB)

[Enterprise Service Bus (ESB)](https://karanpratapsingh.com/courses/system-design/enterprise-service-bus) 基础设施复杂，集成困难且维护成本高。在生产环境中出现问题时很难排查，不容易扩展，更新也很繁琐。

而消息代理是 ESB 的_"轻量级"_替代方案，以更低的成本提供类似的功能——即服务间通信机制。它们非常适合用于[微服务架构](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices)，随着 ESB 逐渐失宠，微服务架构已变得越来越普遍。

## 示例

以下是一些常用的消息代理：

- [NATS](https://nats.io)
- [Apache Kafka](https://kafka.apache.org)
- [RabbitMQ](https://www.rabbitmq.com)
- [ActiveMQ](https://activemq.apache.org)

# Message Queue（消息队列）

消息队列是一种服务间通信形式，用于促进异步通信。它异步地从生产者接收消息并将其发送给消费者。

队列用于在大规模分布式系统中有效管理请求。在处理负载较小且数据库较小的小型系统中，写操作可以预测性地快速完成。然而，在更复杂的大型系统中，写操作可能需要几乎不确定的时间。

![message-queue](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/message-queues/message-queue.png)

## 工作原理

消息存储在队列中，直到被处理和删除。每条消息仅由单个消费者处理一次。其工作方式如下：

- 生产者将任务发布到队列中，然后通知用户任务状态。
- 消费者从队列中获取任务，处理它，然后发出任务完成的信号。

## 优势

让我们讨论使用消息队列的一些优势：

- **可扩展性**：消息队列使我们能够精确地在需要的地方进行扩展。当工作负载达到峰值时，我们应用程序的多个实例可以将所有请求添加到队列中，而不会产生冲突风险。
- **解耦**：消息队列消除了组件之间的依赖关系，大大简化了解耦应用程序的实现。
- **性能**：消息队列支持异步通信，这意味着生产和消费消息的端点与队列交互，而非彼此交互。生产者可以将请求添加到队列中，而无需等待它们被处理。
- **可靠性**：队列使我们的数据持久化，并减少系统不同部分离线时发生的错误。

## 特性

现在，让我们讨论消息队列的一些期望特性：

### 推送或拉取交付

大多数消息队列提供推送和拉取两种消息检索选项。拉取意味着持续查询队列以获取新消息。推送意味着消费者在有消息可用时收到通知。我们还可以使用 Long Polling（长轮询）来允许拉取操作等待指定的时间以等待新消息到达。

### FIFO（先进先出）队列

在这种队列中，最旧的（或第一个）条目（有时称为队列的_"头部"_）会被优先处理。

### 定时或延迟交付

许多消息队列支持为消息设置特定的交付时间。如果我们需要对所有消息设置统一的延迟，可以设置延迟队列。

### At-Least-Once Delivery（至少一次交付）

消息队列可能会存储消息的多个副本以实现冗余和高可用性，并在通信故障或错误时重新发送消息，以确保它们至少被交付一次。

### Exactly-Once Delivery（恰好一次交付）

当不能容忍重复时，FIFO 消息队列将通过自动过滤重复消息来确保每条消息恰好被交付一次（且仅一次）。

### Dead-letter Queue（死信队列）

死信队列是一种队列，其他队列可以将无法成功处理的消息发送到该队列。这使得可以轻松地将这些消息搁置以供进一步检查，而不会阻塞队列处理或将 CPU 周期浪费在可能永远无法成功消费的消息上。

### 排序

大多数消息队列提供尽力排序，确保消息通常按照发送顺序进行交付，并且消息至少被交付一次。

### Poison-pill Message（毒丸消息）

毒丸消息是一种可以被接收但无法被处理的特殊消息。它们是一种用于通知消费者结束其工作的机制，使消费者不再等待新的输入，类似于在客户端/服务器模型中关闭套接字。

### 安全性

消息队列会对尝试访问队列的应用程序进行身份验证，这使我们可以对网络上以及队列本身中的消息进行加密。

### Task Queue（任务队列）

任务队列接收任务及其相关数据，运行它们，然后交付结果。它们可以支持调度，并可用于在后台运行计算密集型任务。

## Backpressure（背压）

如果队列开始显著增长，队列大小可能会超过内存容量，导致缓存未命中、磁盘读取甚至更慢的性能。背压可以通过限制队列大小来帮助解决这个问题，从而为队列中已有的任务保持高吞吐率和良好的响应时间。一旦队列满了，客户端会收到服务器忙碌或 HTTP 503 状态码，提示稍后重试。客户端可以在稍后重试请求，可能采用 [Exponential Backoff（指数退避）](https://en.wikipedia.org/wiki/Exponential_backoff)策略。

## 示例

以下是一些广泛使用的消息队列：

- [Amazon SQS](https://aws.amazon.com/sqs)
- [RabbitMQ](https://www.rabbitmq.com)
- [ActiveMQ](https://activemq.apache.org)
- [ZeroMQ](https://zeromq.org)

# Publish-Subscribe（发布-订阅）

与消息队列类似，发布-订阅也是一种服务间通信形式，用于促进异步通信。在发布/订阅模型中，发布到主题的任何消息都会立即推送给该主题的所有订阅者。

![publish-subscribe](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/publish-subscribe/publish-subscribe.png)

消息主题的订阅者通常执行不同的功能，每个订阅者可以并行地对消息做不同的处理。发布者不需要知道谁在使用它广播的信息，订阅者也不需要知道消息的来源。这种消息传递方式与消息队列有所不同，在消息队列中，发送消息的组件通常知道消息发送的目的地。

## 工作原理

与消息队列批量处理消息直到被检索不同，消息主题几乎不进行排队就传输消息，并立即将它们推送给所有订阅者。其工作方式如下：

- 消息主题提供了一种轻量级机制来广播异步事件通知，以及允许软件组件连接到主题以发送和接收这些消息的端点。
- 要广播消息，称为_发布者_的组件只需将消息推送到主题。
- 所有订阅了该主题的组件（称为_订阅者_）都会收到所有被广播的消息。

## 优势

让我们讨论使用发布-订阅的一些优势：

- **消除轮询**：消息主题允许即时的、基于推送的交付，消除了消息消费者定期检查或_"轮询"_新信息和更新的需求。这促进了更快的响应时间并降低了交付延迟，这在不能容忍延迟的系统中尤其重要。
- **动态目标定位**：发布/订阅使服务发现更容易、更自然、更不容易出错。发布者无需维护一份可以发送消息的对等节点列表，只需将消息发布到主题。然后，任何感兴趣的方都会将其端点订阅到该主题，并开始接收这些消息。订阅者可以更改、升级、增多或消失，系统会动态调整。
- **解耦与独立扩展**：发布者和订阅者是解耦的，彼此独立工作，这使我们可以独立地开发和扩展它们。
- **简化通信**：发布-订阅模型通过用单一的消息主题连接替换所有点对点连接来降低复杂性，该主题将管理订阅并决定哪些消息应交付给哪些端点。

## 特性

现在，让我们讨论发布-订阅的一些期望特性：

### 推送交付

发布/订阅消息在消息发布到消息主题时立即推送异步事件通知。当有消息可用时，订阅者会收到通知。

### 多种交付协议

在发布-订阅模型中，主题通常可以连接到多种类型的端点，如消息队列、无服务器函数、HTTP 服务器等。

### Fanout（扇出）

当消息发送到主题后被复制并推送到多个端点时，就会发生这种情况。扇出提供异步事件通知，从而允许并行处理。

### 过滤

此特性使订阅者能够创建消息过滤策略，以便只接收其感兴趣的通知，而不是接收发布到主题的每一条消息。

### 持久性

发布/订阅消息服务通常提供非常高的持久性和至少一次交付保证，方法是在多台服务器上存储同一消息的副本。

### 安全性

消息主题对尝试发布内容的应用程序进行身份验证，这使我们可以使用加密端点并在网络传输中加密消息。

## 示例

以下是一些常用的发布-订阅技术：

- [Amazon SNS](https://aws.amazon.com/sns)
- [Google Pub/Sub](https://cloud.google.com/pubsub)

# Enterprise Service Bus (ESB)

Enterprise Service Bus (ESB) 是一种架构模式，通过一个集中式软件组件在应用程序之间执行集成。它执行数据模型转换、处理连接、进行消息路由、转换通信协议，并可能管理多个请求的组合。ESB 可以将这些集成和转换作为服务接口提供，以便新应用程序重用。

![enterprise-service-bus](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/enterprise-service-bus/enterprise-service-bus.png)

## 优势

理论上，集中式 ESB 有望标准化并极大简化企业内部服务之间的通信、消息传递和集成。以下是使用 ESB 的一些优势：

- **提高开发者生产力**：使开发者能够将新技术融入应用程序的某一部分，而无需改动其余部分。
- **更简单、更经济的可扩展性**：组件可以独立于其他组件进行扩展。
- **更强的弹性**：一个组件的故障不会影响其他组件，每个微服务可以遵循自己的可用性要求，而不会影响系统中其他组件的可用性。

## 劣势

虽然 ESB 在许多组织中部署成功，但在其他许多组织中，ESB 被视为瓶颈。以下是使用 ESB 的一些劣势：

- 对一个集成的修改或增强可能会影响使用同一集成的其他系统的稳定性。
- 单点故障可能导致所有通信中断。
- ESB 的更新通常会影响现有集成，因此执行任何更新都需要大量测试。
- ESB 是集中管理的，这使得跨团队协作具有挑战性。
- 配置和维护复杂性高。

## 示例

以下是一些广泛使用的 ESB 技术：

- [Azure Service Bus](https://azure.microsoft.com/en-in/services/service-bus)
- [IBM App Connect](https://www.ibm.com/in-en/cloud/app-connect)
- [Apache Camel](https://camel.apache.org)
- [Fuse ESB](https://www.redhat.com/en/technologies/jboss-middleware/fuse)

# Monolith（单体架构）与 Microservices（微服务）

## 单体架构

Monolith（单体架构）是一种自包含且独立的应用程序。它作为单一单元构建，不仅负责某一特定任务，还能执行满足业务需求所需的每一个步骤。

![monolith](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/monolith.png)

### 优势

以下是单体架构的一些优势：

- 开发和调试简单。
- 通信快速且可靠。
- 监控和测试容易。
- 支持 ACID 事务。

### 劣势

单体架构的一些常见劣势：

- 随着代码库增长，维护变得困难。
- 应用程序紧密耦合，难以扩展。
- 需要对特定技术栈做出承诺。
- 每次更新都需要重新部署整个应用程序。
- 可靠性降低，因为单个 Bug 可能导致整个系统崩溃。
- 难以扩展或采用新技术。

## Modular Monolith（模块化单体）

模块化单体是一种方法，我们构建和部署单个应用程序（这是_单体_的部分），但我们以将代码分解为独立模块的方式来构建它，每个模块对应应用程序所需的各个功能。

这种方法减少了模块的依赖性，使我们可以在不影响其他模块的情况下增强或修改一个模块。如果做得好，从长远来看这会非常有益，因为随着系统增长，它减少了维护单体架构带来的复杂性。

## 微服务

微服务架构由一组小型、自治的服务组成，每个服务都是自包含的，并应在一个限界上下文（Bounded Context）内实现单一的业务能力。限界上下文是业务逻辑的自然划分，为领域模型提供了一个明确的边界。

![microservices](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/microservices.png)

每个服务都有独立的代码库，可以由一个小型开发团队管理。服务可以独立部署，团队可以更新现有服务而无需重建和重新部署整个应用程序。

服务负责持久化自己的数据或外部状态（每个服务一个数据库）。这与传统模型不同，在传统模型中，一个独立的数据层负责数据持久化。

### 特征

微服务架构风格具有以下特征：

- **松耦合**：服务应该是松耦合的，以便可以独立部署和扩展。这将导致开发团队的去中心化，从而使他们能够以最小的约束和运营依赖更快地开发和部署。
- **小而专注**：关键在于范围和职责而非大小，服务应该专注于特定问题。基本上，_"它做一件事并且做好它"_。理想情况下，它们可以独立于底层架构。
- **以业务为导向**：微服务架构通常围绕业务能力和优先级来组织。
- **弹性与容错**：服务应以在发生故障或错误时仍能正常运行的方式设计。在可独立部署服务的环境中，容错性至关重要。
- **高可维护性**：服务应易于维护和测试，因为无法维护的服务将被重写。

### 优势

以下是微服务架构的一些优势：

- 服务松耦合。
- 服务可以独立部署。
- 多个开发团队的高敏捷性。
- 改善容错性和数据隔离。
- 更好的可扩展性，因为每个服务可以独立扩展。
- 消除对特定技术栈的长期承诺。

### 劣势

微服务架构也带来了自身的一系列挑战：

- 分布式系统的复杂性。
- 测试更加困难。
- 维护成本高（独立的服务器、数据库等）。
- 服务间通信有其自身的挑战。
- 数据完整性和一致性。
- 网络拥塞和延迟。

### 最佳实践

让我们讨论一些微服务的最佳实践：

- 围绕业务领域建模服务。
- 服务应具有松耦合和高功能内聚。
- 隔离故障并使用弹性策略防止服务内的故障级联。
- 服务只应通过设计良好的 API 进行通信。避免泄露实现细节。
- 数据存储应该是拥有数据的服务的私有存储。
- 避免服务之间的耦合。耦合的原因包括共享数据库模式和僵化的通信协议。
- 去中心化一切。各个团队负责设计和构建服务。避免共享代码或数据模式。
- 使用 [Circuit Breaker（断路器）](https://karanpratapsingh.com/courses/system-design/circuit-breaker)实现快速失败以达到容错目的。
- 确保 API 变更向后兼容。

### 常见陷阱

以下是微服务架构的一些常见陷阱：

- 服务边界不是基于业务领域划分的。
- 低估了构建分布式系统的难度。
- 服务之间共享数据库或公共依赖。
- 缺乏业务对齐。
- 缺乏明确的所有权。
- 缺乏幂等性。
- 试图将所有事情都做成 [ACID 而非 BASE](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models)。
- 缺乏容错设计可能导致级联故障。

## 警惕分布式单体

Distributed Monolith（分布式单体）是一种表面上类似微服务架构但内部紧密耦合如单体应用的系统。采用微服务架构有很多优势。但在构建过程中，我们很有可能最终得到一个分布式单体。

如果以下任何情况适用于你的微服务，那么它们只是一个分布式单体：

- 需要低延迟通信。
- 服务不易扩展。
- 服务之间存在依赖。
- 共享相同的资源，如数据库。
- 紧密耦合的系统。

构建微服务架构应用程序的主要原因之一是实现可扩展性。因此，微服务应该具有松耦合的服务，使每个服务都能独立运行。分布式单体架构消除了这一点，导致大多数组件相互依赖，增加了设计复杂性。

## 微服务 vs Service-oriented Architecture (SOA)

你可能在网上看到过 _Service-oriented Architecture (SOA，面向服务的架构)_ 被提及，有时甚至与微服务互换使用，但它们彼此不同，两种方法之间的主要区别在于_范围_。

SOA 定义了一种通过服务接口使软件组件可重用的方式。这些接口利用通用通信标准，重点是最大化应用服务的可重用性，而微服务是作为各种最小独立服务单元的集合构建的，重点是团队自治和解耦。

## 为什么你不一定需要微服务

![architecture-range](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/architecture-range.png)

那么，你可能会想，单体架构一开始似乎就是个坏主意，为什么还会有人使用它？

这要视情况而定。虽然每种方法都有其优势和劣势，但建议在构建新系统时从单体架构开始。重要的是要理解，微服务不是银弹，相反，它们解决的是组织问题。微服务架构关乎你的组织优先级和团队，就像它关乎技术一样。

在决定迁移到微服务架构之前，你需要问自己以下问题：

- _"团队是否太大，无法在共享代码库上高效工作？"_
- _"团队是否被其他团队阻塞？"_
- _"微服务是否为我们带来了明确的业务价值？"_
- _"我的业务是否足够成熟以使用微服务？"_
- _"我们目前的架构是否因通信开销而限制了我们？"_

如果你的应用程序不需要分解为微服务，那就不需要这样做。并非所有应用程序都必须分解为微服务。

我们经常从 Netflix 等公司及其对微服务的使用中汲取灵感，但我们忽略了一个事实——我们不是 Netflix。在拥有市场就绪的解决方案之前，他们经历了大量的迭代和模型，当他们识别并解决了他们试图解决的问题时，这种架构才变得对他们来说是可接受的。

这就是为什么深入理解你的业务是否_真的_需要微服务至关重要。我想说的是，微服务是复杂问题的解决方案，如果你的业务没有复杂的问题，你就不需要它们。

# Event-Driven Architecture（事件驱动架构）

Event-Driven Architecture (EDA，事件驱动架构) 是关于使用事件作为系统内通信方式的架构。通常利用消息代理来异步发布和消费事件。发布者不知道谁在消费事件，消费者彼此也不知道。事件驱动架构只是实现系统内服务间松耦合的一种方式。

## 什么是事件？

事件是表示系统中状态变化的数据点。它不指定应该发生什么以及变化应如何修改系统，它只是通知系统某个特定的状态变化。当用户执行操作时，他们就触发了一个事件。

## 组件

事件驱动架构有三个关键组件：

- **Event Producer（事件生产者）**：将事件发布到路由器。
- **Event Router（事件路由器）**：过滤事件并将其推送给消费者。
- **Event Consumer（事件消费者）**：使用事件来反映系统中的变化。

![event-driven-architecture](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/event-driven-architecture/event-driven-architecture.png)

_注意：图中的点代表系统中的不同事件。_

## 模式

有几种方法可以实现事件驱动架构，使用哪种方法取决于用例，以下是一些常见的示例：

- [Sagas](https://karanpratapsingh.com/courses/system-design/distributed-transactions#sagas)
- [Publish-Subscribe（发布-订阅）](https://karanpratapsingh.com/courses/system-design/publish-subscribe)
- [Event Sourcing（事件溯源）](https://karanpratapsingh.com/courses/system-design/event-sourcing)
- [Command and Query Responsibility Segregation (CQRS)](https://karanpratapsingh.com/courses/system-design/command-and-query-responsibility-segregation)

_注意：这些方法各自在单独的章节中讨论。_

## 优势

让我们讨论一些优势：

- 生产者和消费者解耦。
- 高度可扩展和分布式。
- 易于添加新的消费者。
- 提高敏捷性。

## 挑战

以下是事件驱动架构的一些挑战：

- 消息交付保证。
- 错误处理困难。
- 事件驱动系统总体上较为复杂。
- 事件的恰好一次、有序处理。

## 用例

以下是事件驱动架构有益的一些常见用例：

- 元数据和指标。
- 服务器和安全日志。
- 异构系统集成。
- 扇出和并行处理。

## 示例

以下是一些广泛使用的事件驱动架构实现技术：

- [NATS](https://nats.io)
- [Apache Kafka](https://kafka.apache.org)
- [Amazon EventBridge](https://aws.amazon.com/eventbridge)
- [Amazon SNS](https://aws.amazon.com/sns)
- [Google PubSub](https://cloud.google.com/pubsub)

# Event Sourcing（事件溯源）

与仅存储领域中数据的当前状态不同，事件溯源使用仅追加存储来记录对该数据执行的完整操作序列。该存储充当系统的记录来源，可用于具象化领域对象。

![event-sourcing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/event-sourcing/event-sourcing.png)

这可以简化复杂领域中的任务，避免了同步数据模型和业务领域的需要，同时提高了性能、可扩展性和响应性。它还可以为事务数据提供一致性，并维护完整的审计跟踪和历史记录，从而支持补偿操作。

## 事件溯源 vs 事件驱动架构

事件溯源似乎经常被与[事件驱动架构 (EDA)](https://karanpratapsingh.com/courses/system-design/event-driven-architecture) 混淆。事件驱动架构是关于使用事件在服务边界之间进行通信的。通常利用消息代理在其他边界内异步发布和消费事件。

而事件溯源是关于使用事件作为状态，这是一种不同的数据存储方法。我们不存储当前状态，而是存储事件。此外，事件溯源是实现事件驱动架构的几种模式之一。

## 优势

让我们讨论使用事件溯源的一些优势：

- 非常适合实时数据报告。
- 出色的故障安全性，可以从事件存储中重建数据。
- 极其灵活，可以存储任何类型的消息。
- 对于高合规性系统而言，是实现审计日志功能的首选方式。

## 劣势

以下是事件溯源的劣势：

- 需要极其高效的网络基础设施。
- 需要可靠的方式来控制消息格式，例如 Schema Registry（模式注册表）。
- 不同的事件将包含不同的负载。

# Command and Query Responsibility Segregation (CQRS)

CQRS 是一种架构模式，将系统的操作分为 Command（命令）和 Query（查询）。它最初由 [Greg Young](https://twitter.com/gregyoung) 描述。

在 CQRS 中，_命令_是一条指令，一个执行特定任务的指示。它是更改某些内容的意图，不返回值，仅返回成功或失败的指示。而_查询_是一个信息请求，不会改变系统的状态或产生任何副作用。

![command-and-query-responsibility-segregation](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/command-and-query-responsibility-segregation/command-and-query-responsibility-segregation.png)

CQRS 的核心原则是命令和查询的分离。它们在系统中执行根本不同的角色，分离它们意味着每个都可以根据需要进行优化，分布式系统可以从中真正受益。

## CQRS 与事件溯源

CQRS 模式通常与事件溯源模式一起使用。基于 CQRS 的系统使用独立的读和写数据模型，每个模型针对相关任务进行定制，通常位于物理上分离的存储中。

当与事件溯源模式一起使用时，事件存储是写模型，也是信息的官方来源。基于 CQRS 系统的读模型提供数据的物化视图，通常是高度非规范化的视图。

## 优势

让我们讨论 CQRS 的一些优势：

- 允许读和写工作负载独立扩展。
- 更容易扩展、优化和进行架构变更。
- 更贴近业务逻辑，松耦合。
- 应用程序可以在查询时避免复杂的联表操作。
- 系统行为之间有清晰的边界。

## 劣势

以下是 CQRS 的一些劣势：

- 应用程序设计更复杂。
- 可能出现消息失败或重复消息。
- 处理最终一致性是一个挑战。
- 系统维护工作量增加。

## 用例

以下是 CQRS 有用的一些场景：

- 数据读取的性能需要与数据写入的性能分开调优。
- 系统预计会随时间演进，可能包含多个版本的模型，或者业务规则经常变化。
- 与其他系统集成，特别是结合事件溯源时，一个子系统的临时故障不应影响其他子系统的可用性。
- 更好的安全性，确保只有正确的领域实体才能对数据进行写操作。

# API Gateway（API 网关）

API Gateway（API 网关）是一种 API 管理工具，位于客户端和一组后端服务之间。它是系统的单一入口点，封装了内部系统架构并为每个客户端提供定制的 API。它还承担其他职责，如身份验证、监控、负载均衡、缓存、限流、日志记录等。

![api-gateway](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/api-gateway/api-gateway.png)

## 为什么需要 API 网关？

微服务提供的 API 粒度通常与客户端的需求不同。微服务通常提供细粒度的 API，这意味着客户端需要与多个服务交互。因此，API 网关可以为所有客户端提供单一入口点，并附带一些额外的功能和更好的管理。

## 特性

以下是 API 网关的一些期望特性：

- 身份验证与授权
- [服务发现](https://karanpratapsingh.com/courses/system-design/service-discovery)
- [反向代理](https://karanpratapsingh.com/courses/system-design/proxy#reverse-proxy)
- [缓存](https://karanpratapsingh.com/courses/system-design/caching)
- 安全性
- 重试与[断路器](https://karanpratapsingh.com/courses/system-design/circuit-breaker)
- [负载均衡](https://karanpratapsingh.com/courses/system-design/load-balancing)
- 日志记录、链路追踪
- API 组合
- [限流](https://karanpratapsingh.com/courses/system-design/rate-limiting)与节流
- 版本管理
- 路由
- IP 白名单或黑名单

## 优势

让我们看看使用 API 网关的一些优势：

- 封装了 API 的内部结构。
- 提供 API 的集中视图。
- 简化客户端代码。
- 监控、分析、链路追踪等功能。

## 劣势

以下是 API 网关的一些可能的劣势：

- 可能成为单点故障。
- 可能影响性能。
- 如果扩展不当可能成为瓶颈。
- 配置可能具有挑战性。

## Backend For Frontend (BFF) 模式

在 Backend For Frontend (BFF) 模式中，我们为特定的前端应用程序或接口创建独立的后端服务。当我们想要避免为多个接口定制单一后端时，这种模式非常有用。此模式最初由 [Sam Newman](https://samnewman.io) 描述。

此外，有时微服务返回给前端的数据输出并不完全符合前端所需的格式或过滤条件。为了解决这个问题，前端应该有一些逻辑来重新格式化数据，因此我们可以使用 BFF 将部分逻辑转移到中间层。

![backend-for-frontend](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/api-gateway/backend-for-frontend.png)

BFF 模式的主要功能是从适当的服务获取所需数据，格式化数据，并将其发送到前端。

_[GraphQL](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#graphql) 作为 Backend For Frontend (BFF) 表现非常出色。_

### 何时使用此模式？

在以下情况下应考虑使用 BFF 模式：

- 需要维护一个共享或通用的后端服务，且开发开销较大。
- 我们希望针对特定客户端的需求优化后端。
- 需要对通用后端进行定制以适应多个接口。

## 示例

以下是一些广泛使用的网关技术：

- [Amazon API Gateway](https://aws.amazon.com/api-gateway)
- [Apigee API Gateway](https://cloud.google.com/apigee)
- [Azure API Gateway](https://azure.microsoft.com/en-in/services/api-management)
- [Kong API Gateway](https://konghq.com/kong)

# REST, GraphQL, gRPC

良好的 API 设计始终是任何系统的关键部分。但选择正确的 API 技术同样重要。因此，在本教程中，我们将简要讨论不同的 API 技术，如 REST、GraphQL 和 gRPC。

## 什么是 API？

在我们深入了解 API 技术之前，让我们首先理解什么是 API。

API 代表 Application Programming Interface（应用程序编程接口）。它是一组用于构建和集成应用软件的定义和协议。它有时被称为信息提供者和信息使用者之间的契约，规定了生产者需要提供的内容和消费者需要的内容。

换句话说，如果你想与计算机或系统交互以检索信息或执行功能，API 帮助你向该系统传达你的需求，以便它能够理解并完成请求。

## REST

[REST API](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)（也称为 RESTful API）是一种符合 REST 架构风格约束的应用程序编程接口，允许与 RESTful Web 服务进行交互。REST 代表 Representational State Transfer（表述性状态转移），由 [Roy Fielding](https://roy.gbiv.com) 于 2000 年首次提出。

_在 REST API 中，基本单元是资源（Resource）。_

### 概念

让我们讨论 RESTful API 的一些概念。

**约束**

要被视为 _RESTful_，API 必须符合以下架构约束：

- **统一接口**：应该有统一的方式与给定服务器交互。
- **客户端-服务器**：通过 HTTP 管理的客户端-服务器架构。
- **无状态**：服务器不应在请求之间存储客户端上下文。
- **可缓存**：每个响应都应包含响应是否可缓存以及可在客户端缓存多长时间的信息。
- **分层系统**：应用程序架构需要由多层组成。
- **按需代码**：返回可执行代码以支持应用程序的部分功能。_（可选）_

**HTTP 动词**

HTTP 定义了一组请求方法，用于指示对给定资源执行的期望操作。尽管它们也可以是名词，但这些请求方法有时被称为 _HTTP 动词_。它们各自实现不同的语义，但有一些共同特征被一组方法所共享。

以下是一些常用的 HTTP 动词：

- **GET**：请求指定资源的表示。
- **HEAD**：响应与 `GET` 请求相同，但没有响应体。
- **POST**：向指定资源提交实体，通常会导致服务器上的状态变化或副作用。
- **PUT**：用请求负载替换目标资源的所有当前表示。
- **DELETE**：删除指定资源。
- **PATCH**：对资源进行部分修改。

**HTTP 响应码**

[HTTP 响应状态码](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)指示特定的 HTTP 请求是否已成功完成。

标准定义了五个类别：

- 1xx - 信息性响应。
- 2xx - 成功响应。
- 3xx - 重定向响应。
- 4xx - 客户端错误响应。
- 5xx - 服务器错误响应。

例如，HTTP 200 表示请求成功。

### 优势

让我们讨论 REST API 的一些优势：

- 简单易懂。
- 灵活且可移植。
- 良好的缓存支持。
- 客户端和服务器解耦。

### 劣势

让我们讨论 REST API 的一些劣势：

- 过度获取数据。
- 有时需要多次往返服务器。

### 用例

REST API 几乎被普遍使用，是设计 API 的默认标准。总体而言，REST API 非常灵活，几乎可以适应所有场景。

### 示例

以下是一个对 **users** 资源进行操作的 REST API 使用示例。

| URI           | HTTP verb | 描述         |
| ------------- | --------- | ------------------- |
| /users        | GET       | 获取所有用户       |
| /users/\{id\} | GET       | 根据 ID 获取用户    |
| /users        | POST      | 添加新用户      |
| /users/\{id\} | PATCH     | 根据 ID 更新用户 |
| /users/\{id\} | DELETE    | 根据 ID 删除用户 |

_关于 REST API 还有更多内容值得学习，我强烈推荐研究 [Hypermedia as the Engine of Application State (HATEOAS)](https://en.wikipedia.org/wiki/HATEOAS)。_

## GraphQL

[GraphQL](https://graphql.org) 是一种查询语言和服务器端运行时，用于 API，优先为客户端提供其所请求的精确数据，不多不少。它由 [Facebook](https://engineering.fb.com) 开发，后于 2015 年开源。

GraphQL 旨在使 API 快速、灵活且对开发者友好。此外，GraphQL 为 API 维护者提供了灵活性，可以添加或弃用字段而不影响现有查询。开发者可以使用他们喜欢的任何方法构建 API，GraphQL 规范将确保它们以可预测的方式为客户端提供服务。

_在 GraphQL 中，基本单元是查询（Query）。_

### 概念

让我们简要讨论 GraphQL 中的一些关键概念：

**Schema（模式）**

GraphQL Schema 描述了客户端连接到 GraphQL 服务器后可以使用的功能。

**Queries（查询）**

查询是客户端发出的请求。它可以包含查询的字段和参数。查询的操作类型也可以是 [Mutation（变更）](https://graphql.org/learn/queries/#mutations)，它提供了修改服务器端数据的方式。

**Resolvers（解析器）**

解析器是为 GraphQL 查询生成响应的函数集合。简单来说，解析器充当 GraphQL 查询处理器。

### 优势

让我们讨论 GraphQL 的一些优势：

- 消除数据的过度获取。
- 强定义的模式。
- 代码生成支持。
- 负载优化。

### 劣势

让我们讨论 GraphQL 的一些劣势：

- 将复杂性转移到服务器端。
- 缓存变得困难。
- 版本管理模糊。
- N+1 问题。

### 用例

GraphQL 在以下场景中被证明是必不可少的：

- 减少应用程序的带宽使用，因为我们可以在单个查询中查询多个资源。
- 复杂系统的快速原型开发。
- 当我们处理类似图的数据模型时。

### 示例

以下是一个定义了 `User` 类型和 `Query` 类型的 GraphQL 模式。

```graphql
type Query {
  getUser: User
}

type User {
  id: ID
  name: String
  city: String
  state: String
}
```

使用上述模式，客户端可以轻松请求所需的字段，而无需获取整个资源或猜测 API 可能返回什么。

```graphql
{
  getUser {
    id
    name
    city
  }
}
```

这将为客户端提供以下响应。

```json
{
  "getUser": {
    "id": 123,
    "name": "Karan",
    "city": "San Francisco"
  }
}
```

_在 [graphql.org](https://graphql.org) 了解更多关于 GraphQL 的内容。_

## gRPC

[gRPC](https://grpc.io) 是一个现代的开源高性能 [Remote Procedure Call (RPC，远程过程调用)](https://en.wikipedia.org/wiki/Remote_procedure_call) 框架，可以在任何环境中运行。它可以高效地连接数据中心内部和跨数据中心的服务，并提供可插拔的负载均衡、链路追踪、健康检查、身份验证等支持。

### 概念

让我们讨论 gRPC 的一些关键概念。

**Protocol Buffers（协议缓冲区）**

Protocol Buffers 提供了一种语言和平台无关的可扩展机制，用于以向前和向后兼容的方式序列化结构化数据。它类似于 JSON，但更小更快，并且可以生成原生语言绑定。

**Service Definition（服务定义）**

与许多 RPC 系统一样，gRPC 基于定义服务的思想，指定可以远程调用的方法及其参数和返回类型。gRPC 使用 Protocol Buffers 作为 [Interface Definition Language (IDL，接口定义语言)](https://en.wikipedia.org/wiki/Interface_description_language) 来描述服务接口和负载消息的结构。

### 优势

让我们讨论 gRPC 的一些优势：

- 轻量且高效。
- 高性能。
- 内置代码生成支持。
- 双向流。

### 劣势

让我们讨论 gRPC 的一些劣势：

- 相比 REST 和 GraphQL 较新。
- 浏览器支持有限。
- 学习曲线较陡。
- 不可人读。

### 用例

以下是 gRPC 的一些良好用例：

- 通过双向流实现实时通信。
- 微服务中高效的服务间通信。
- 低延迟和高吞吐量通信。
- 多语言环境。

### 示例

以下是在 `*.proto` 文件中定义的 gRPC 服务的基本示例。使用此定义，我们可以轻松地在我们选择的编程语言中代码生成 `HelloService` 服务。

```protobuf
service HelloService {
  rpc SayHello (HelloRequest) returns (HelloResponse);
}

message HelloRequest {
  string greeting = 1;
}

message HelloResponse {
  string reply = 1;
}
```

## REST vs GraphQL vs gRPC

现在我们了解了这些 API 设计技术的工作原理，让我们基于以下参数进行比较：

- 是否会导致紧耦合？
- API 的_"健谈程度"_（获取所需信息需要的不同 API 调用次数）如何？
- 性能如何？
- 集成复杂度如何？
- 缓存效果如何？
- 是否有内置工具和代码生成？
- API 的可发现性如何？
- API 版本管理有多容易？

| Type    | Coupling | Chattiness | Performance | Complexity | Caching | Codegen | Discoverability | Versioning |
| ------- | -------- | ---------- | ----------- | ---------- | ------- | ------- | --------------- | ---------- |
| REST    | Low      | High       | Good        | Medium     | Great   | Bad     | Good            | Easy       |
| GraphQL | Medium   | Low        | Good        | High       | Custom  | Good    | Good            | Custom     |
| gRPC    | High     | Medium     | Great       | Low        | Custom  | Great   | Bad             | Hard       |

### 哪种 API 技术更好？

答案是没有哪种是绝对最好的。没有银弹，因为这些技术各有优劣。用户只关心以一致的方式使用我们的 API，因此在设计 API 时，请确保专注于你的领域和需求。

# Long Polling（长轮询）、WebSocket、Server-Sent Events (SSE)

Web 应用程序最初是围绕客户端-服务器模型开发的，其中 Web 客户端始终是事务的发起者，例如向服务器请求数据。因此，服务器没有机制可以在客户端未先发出请求的情况下独立地向客户端发送或推送数据。让我们讨论一些克服这一问题的方法。

## 长轮询

HTTP Long Polling（长轮询）是一种技术，用于尽快从服务器向客户端推送信息。因此，服务器不必等待客户端发送请求。

在长轮询中，服务器在收到客户端的请求后不会关闭连接。相反，服务器仅在有新消息可用或达到超时阈值时才进行响应。

![long-polling](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/long-polling.png)

一旦客户端收到响应，它会立即向服务器发送新请求，以建立新的挂起连接来向客户端发送数据，如此反复操作。通过这种方法，服务器模拟了实时服务器推送功能。

### 工作原理

让我们理解长轮询的工作方式：

1. 客户端发出初始请求并等待响应。
2. 服务器收到请求并延迟发送任何内容，直到有更新可用。
3. 一旦有更新可用，响应将发送到客户端。
4. 客户端收到响应后立即或在某个定义的间隔后发出新请求，以再次建立连接。

### 优势

以下是长轮询的一些优势：

- 实现简单，适合小规模项目。
- 几乎被普遍支持。

### 劣势

长轮询的一个主要缺点是通常不具备可扩展性。以下是一些其他原因：

- 每次都创建新连接，这可能对服务器造成较大负担。
- 多个请求的可靠消息排序可能是一个问题。
- 延迟增加，因为服务器需要等待新的请求。

## WebSocket

WebSocket 通过单个 TCP 连接提供全双工通信通道。它是客户端和服务器之间的持久连接，双方都可以随时开始发送数据。

客户端通过称为 WebSocket 握手的过程建立 WebSocket 连接。如果过程成功，服务器和客户端可以随时在两个方向上交换数据。WebSocket 协议以较低的开销实现客户端和服务器之间的通信，促进了与服务器之间的实时数据传输。

![websockets](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/websockets.png)

这是通过提供一种标准化的方式使服务器无需被请求即可向客户端发送内容，并允许在保持连接开放的同时来回传递消息来实现的。

### 工作原理

让我们理解 WebSocket 的工作方式：

1. 客户端通过发送请求发起 WebSocket 握手过程。
2. 该请求还包含一个 [HTTP Upgrade](https://en.wikipedia.org/wiki/HTTP/1.1_Upgrade_header) 头，允许请求切换到 WebSocket 协议（`ws://`）。
3. 服务器向客户端发送响应，确认 WebSocket 握手请求。
4. 一旦客户端收到成功的握手响应，WebSocket 连接将被打开。
5. 现在客户端和服务器可以开始在两个方向上发送数据，实现实时通信。
6. 当服务器或客户端决定关闭连接时，连接将被关闭。

### 优势

以下是 WebSocket 的一些优势：

- 全双工异步消息传递。
- 更好的基于源的安全模型。
- 对客户端和服务器都很轻量。

### 劣势

让我们讨论 WebSocket 的一些劣势：

- 断开的连接不会自动恢复。
- 较旧的浏览器不支持 WebSocket（这一问题已越来越不相关）。

## Server-Sent Events (SSE)

Server-Sent Events (SSE，服务器发送事件) 是一种在客户端和服务器之间建立长期通信的方式，使服务器能够主动向客户端推送数据。

![server-sent-events](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/server-sent-events.png)

它是单向的，意味着一旦客户端发送请求，它只能接收响应，无法通过同一连接发送新的请求。

### 工作原理

让我们理解 SSE 的工作方式：

1. 客户端向服务器发出请求。
2. 客户端和服务器之间建立连接并保持打开状态。
3. 当有新数据可用时，服务器向客户端发送响应或事件。

### 优势

- 客户端和服务器端都易于实现和使用。
- 大多数浏览器支持。
- 不会遇到防火墙问题。

### 劣势

- 单向特性可能存在局限性。
- 最大打开连接数有限制。
- 不支持二进制数据。
# Geohash（地理哈希）与 Quadtree（四叉树）

## Geohash（地理哈希）

Geohash 是一种[地理编码](https://en.wikipedia.org/wiki/Address_geocoding)方法，用于将经纬度等地理坐标编码为短字母数字字符串。它由 [Gustavo Niemeyer](https://twitter.com/gniemeyer) 在 2008 年创建。

例如，旧金山的坐标 `37.7564, -122.4016` 可以用 geohash 表示为 `9q8yy9mf`。

### Geohash 如何工作？

Geohash 是一种使用 Base-32 字母编码的分层空间索引。geohash 中的第一个字符将初始位置标识为 32 个单元格之一，每个单元格又包含 32 个子单元格。这意味着为了表示一个点，世界被递归地划分为越来越小的单元格，每增加一位精度就进一步细分，直到达到所需的精度。精度因子也决定了单元格的大小。

![geohashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/geohashing.png)

Geohash 保证了如果两个点的 geohash 共享更长的前缀，则它们在空间上更接近——也就是说字符串中的字符越多，位置就越精确。例如，geohash `9q8yy9mf` 和 `9q8yy9vx` 在空间上更接近，因为它们共享前缀 `9q8yy9`。

Geohash 还可以用于提供一定程度的匿名性，因为我们不需要暴露用户的确切位置——根据 geohash 的长度，我们只知道他们在某个区域范围内。

不同长度 geohash 的单元格大小如下：

| Geohash 长度 | 单元格宽度 | 单元格高度 |
| ------------ | ---------- | ---------- |
| 1            | 5000 km    | 5000 km    |
| 2            | 1250 km    | 1250 km    |
| 3            | 156 km     | 156 km     |
| 4            | 39.1 km    | 19.5 km    |
| 5            | 4.89 km    | 4.89 km    |
| 6            | 1.22 km    | 0.61 km    |
| 7            | 153 m      | 153 m      |
| 8            | 38.2 m     | 19.1 m     |
| 9            | 4.77 m     | 4.77 m     |
| 10           | 1.19 m     | 0.596 m    |
| 11           | 149 mm     | 149 mm     |
| 12           | 37.2 mm    | 18.6 mm    |

### 使用场景

以下是 Geohash 的一些常见使用场景：

- 它是在数据库中表示和存储位置的简单方式。
- 由于比经纬度更容易分享和记忆，它还可以作为 URL 在社交媒体上分享。
- 我们可以通过非常简单的字符串比较和高效的索引搜索来高效地找到某个点的最近邻。

### 示例

Geohash 被广泛使用，并且受到主流数据库的支持：

- [MySQL](https://www.mysql.com)
- [Redis](http://redis.io)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb)
- [Google Cloud Firestore](https://cloud.google.com/firestore)

## Quadtree（四叉树）

四叉树是一种树形数据结构，其中每个内部节点恰好有四个子节点。它们通常用于通过递归地将二维空间细分为四个象限或区域来对其进行分区。每个子节点或叶节点存储空间信息。四叉树是 [Octree（八叉树）](https://en.wikipedia.org/wiki/Octree)的二维类比，后者用于对三维空间进行分区。

![quadtree](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree.png)

### 四叉树的类型

四叉树可以根据它们所表示的数据类型进行分类，包括区域、点、线和曲线。以下是常见的四叉树类型：

- Point quadtree（点四叉树）
- Point-region (PR) quadtree（点区域四叉树）
- Polygonal map (PM) quadtree（多边形映射四叉树）
- Compressed quadtree（压缩四叉树）
- Edge quadtree（边四叉树）

### 为什么需要四叉树？

经纬度还不够吗？为什么我们需要四叉树？虽然理论上使用经纬度可以通过[欧几里得距离](https://en.wikipedia.org/wiki/Euclidean_distance)来确定点之间的距离等信息，但在实际应用中，由于处理大数据集时 CPU 密集型的特性，这种方法根本无法扩展。

![quadtree-subdivision](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree-subdivision.png)

四叉树使我们能够高效地在二维范围内搜索点，这些点可以定义为经纬度坐标或笛卡尔 (x, y) 坐标。此外，我们可以通过仅在超过某个阈值后才对节点进行细分来节省进一步的计算。借助 [Hilbert curve（希尔伯特曲线）](https://en.wikipedia.org/wiki/Hilbert_curve)等映射算法的应用，我们可以轻松提高范围查询的性能。

### 使用场景

以下是四叉树的一些常见用途：

- 图像表示、处理和压缩。
- 空间索引和范围查询。
- 基于位置的服务，如 Google Maps、Uber 等。
- 网格生成和计算机图形学。
- 稀疏数据存储。

# Circuit Breaker（熔断器）

熔断器是一种设计模式，用于检测故障并封装防止故障在维护期间、临时外部系统故障或意外系统问题期间持续复发的逻辑。

![circuit-breaker](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/circuit-breaker/circuit-breaker.png)

熔断器背后的基本思想非常简单。我们将受保护的函数调用包装在一个熔断器对象中，该对象负责监控故障。一旦故障达到某个阈值，熔断器就会跳闸，此后所有对熔断器的调用都会直接返回错误，而不会执行受保护的调用。通常，我们还希望在熔断器跳闸时能够触发某种监控告警。

## 为什么需要熔断？

软件系统通常会对运行在不同进程中的软件进行远程调用，这些进程可能分布在网络上的不同机器上。内存调用和远程调用之间的一个重大区别是，远程调用可能会失败，或者在达到超时限制之前一直挂起而没有响应。更糟糕的是，如果我们有许多调用方都在等待一个无响应的供应方，那么关键资源可能会被耗尽，导致跨多个系统的级联故障。

## 状态

让我们讨论熔断器的各种状态：

### Closed（关闭状态）

当一切正常时，熔断器保持关闭状态，所有请求正常通过并到达服务。如果故障次数超过阈值，熔断器就会跳闸并进入打开状态。

### Open（打开状态）

在此状态下，熔断器会立即返回错误，甚至不会调用服务。经过一定的超时时间后，熔断器进入半开状态。通常会有一个监控系统来指定超时时间。

### Half-Open（半开状态）

在此状态下，熔断器允许有限数量的请求通过并调用操作。如果请求成功，则熔断器将回到关闭状态。但是，如果请求继续失败，则熔断器会回到打开状态。

# Rate Limiting（速率限制）

速率限制是指防止某项操作的频率超过定义的限制。在大规模系统中，速率限制通常用于保护底层服务和资源。速率限制通常作为分布式系统中的防御机制使用，以确保共享资源能够保持可用性。它还通过限制在给定时间段内能够到达 API 的请求数量来保护我们的 API 免受无意或恶意的过度使用。

![rate-limiting](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/rate-limiting/rate-limiting.png)

## 为什么需要速率限制？

速率限制是任何大规模系统中非常重要的部分，它可以用来实现以下目标：

- 避免因 DoS（Denial of Service，拒绝服务）攻击导致的资源耗尽。
- 速率限制通过对资源自动扩展设置虚拟上限来帮助控制运营成本，如果不加监控，可能会导致指数级的账单增长。
- 速率限制可以作为防御或缓解某些常见攻击的手段。
- 对于处理大量数据的 API，速率限制可以用来控制数据流量。

## 算法

API 速率限制有多种算法，每种都有其优缺点。让我们简要讨论其中一些算法：

### Leaky Bucket（漏桶算法）

漏桶算法通过队列提供了一种简单直观的速率限制方法。当注册一个请求时，系统将其追加到队列末尾。队列中第一个元素的处理按照固定间隔或先进先出（FIFO）的方式进行。如果队列已满，则额外的请求将被丢弃（即"漏出"）。

### Token Bucket（令牌桶算法）

这里我们使用了_桶_的概念。当请求到来时，必须从桶中取出一个令牌进行处理。如果桶中没有可用的令牌，请求将被拒绝，请求者需要稍后重试。令牌桶会在一定时间周期后被刷新补充。

### Fixed Window（固定窗口算法）

系统使用 `n` 秒的窗口大小来追踪固定窗口算法的速率。每个传入的请求都会递增该窗口的计数器。如果计数器超过阈值，则丢弃该请求。

### Sliding Log（滑动日志算法）

滑动日志速率限制涉及为每个请求追踪一个带有时间戳的日志。系统将这些日志存储在一个按时间排序的哈希集或表中，并丢弃时间戳超过阈值的日志。当新请求到来时，我们计算日志总和以确定请求速率。如果该请求会导致超过阈值速率，则将其保留等待。

### Sliding Window（滑动窗口算法）

滑动窗口是一种混合方法，结合了固定窗口算法的低处理成本和滑动日志改进的边界条件处理。与固定窗口算法类似，我们为每个固定窗口追踪一个计数器。然后，我们根据当前时间戳对前一个窗口的请求速率取加权值，以平滑流量突发。

## 分布式系统中的速率限制

当涉及分布式系统时，速率限制变得更加复杂。分布式系统中速率限制面临的两个主要问题是：

### 不一致性

当使用多节点集群时，我们可能需要执行全局速率限制策略。因为如果每个节点各自追踪自己的速率限制，当消费者向不同节点发送请求时，可能会超过全局速率限制。节点数量越多，用户超过全局限制的可能性就越大。

解决此问题最简单的方法是在负载均衡器中使用 Sticky Session（粘性会话），使每个消费者只被发送到一个固定节点，但这会导致容错性不足和扩展性问题。另一种方法可能是使用集中式数据存储（如 [Redis](https://redis.io)），但这会增加延迟并导致竞态条件。

### 竞态条件

当我们使用朴素的_"先读后写"_方法时会出现这个问题——即检索当前速率限制计数器、递增它、然后将其推回数据存储。这种模型的问题在于，在完成一个完整的读取-递增-存储周期所需的时间内，额外的请求可能会通过，每个请求都试图用一个无效的（较低的）计数器值来存储递增后的计数器。这使得消费者能够发送大量请求来绕过速率限制控制。

避免此问题的一种方法是在键周围使用某种分布式锁机制，防止任何其他进程访问或写入计数器。但锁会成为一个重要的瓶颈，并且无法很好地扩展。更好的方法可能是使用_"先写后读"_方法，允许我们快速递增和检查计数器值，而不会让原子操作成为障碍。

# Service Discovery（服务发现）

服务发现是在计算机网络中检测服务的过程。Service Discovery Protocol（SDP，服务发现协议）是一种通过识别资源来实现网络检测的网络标准。

## 为什么需要服务发现？

在单体应用中，服务通过语言级别的方法或过程调用来相互调用。然而，现代基于微服务的应用通常运行在虚拟化或容器化环境中，服务实例的数量及其位置会动态变化。因此，我们需要一种机制，使服务的客户端能够向动态变化的临时服务实例集发出请求。

## 实现方式

主要有两种服务发现模式：

### 客户端发现

![client-side-service-discovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/service-discovery/client-side-service-discovery.png)

在这种方式中，客户端通过查询 Service Registry（服务注册中心）来获取另一个服务的位置，服务注册中心负责管理和存储所有服务的网络位置。

### 服务端发现

![server-side-service-discovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/service-discovery/server-side-service-discovery.png)

在这种方式中，我们使用一个中间组件，如 Load Balancer（负载均衡器）。客户端通过负载均衡器向服务发出请求，负载均衡器再将请求转发到可用的服务实例。

## 服务注册中心

服务注册中心本质上是一个数据库，包含客户端可以访问的服务实例的网络位置。服务注册中心必须具备高可用性并保持数据最新。

## 服务注册

我们还需要一种获取服务信息的方式，通常称为服务注册。让我们看看两种可能的服务注册方式：

### 自注册

使用自注册模型时，服务实例自己负责在服务注册中心进行注册和注销。此外，如果需要，服务实例会发送心跳请求以保持其注册状态。

### 第三方注册

注册中心通过轮询部署环境或订阅事件来追踪运行实例的变化。当它检测到新的可用服务实例时，会将其记录到数据库中。服务注册中心也会注销已终止的服务实例。

## Service Mesh（服务网格）

在分布式应用中，服务间通信至关重要，但随着服务数量的增长，在应用集群内部和集群之间路由这些通信变得越来越复杂。服务网格实现了各个服务之间受管理的、可观测的、安全的通信。它与服务发现协议配合使用来检测服务。[Istio](https://istio.io/latest/about/service-mesh) 和 [Envoy](https://www.envoyproxy.io) 是一些最常用的服务网格技术。

## 示例

以下是一些常用的服务发现基础设施工具：

- [etcd](https://etcd.io)
- [Consul](https://www.consul.io)
- [Apache Thrift](https://thrift.apache.org)
- [Apache Zookeeper](https://zookeeper.apache.org)

# SLA、SLO、SLI

让我们简要讨论 SLA、SLO 和 SLI。这些主要与业务和站点可靠性相关，但了解它们仍然很有价值。

## 为什么它们很重要？

SLA、SLO 和 SLI 使公司能够定义、追踪和监控对用户的服务承诺。SLA、SLO 和 SLI 共同帮助团队建立用户对其服务的信任，同时更加重视事故管理和响应流程的持续改进。

## SLA

SLA（Service Level Agreement，服务级别协议）是公司与其给定服务的用户之间达成的协议。SLA 定义了公司在特定指标方面对用户做出的各种承诺，例如服务可用性。

_SLA 通常由公司的业务或法务团队编写。_

## SLO

SLO（Service Level Objective，服务级别目标）是公司就特定指标（如事故响应时间或正常运行时间）对用户做出的承诺。SLO 作为 SLA 中的单个承诺存在于完整的用户协议中。SLO 是服务为了遵守 SLA 而必须达到的具体目标。SLO 应该始终是简单的、定义清晰的、易于衡量的，以确定目标是否正在被实现。

## SLI

SLI（Service Level Indicator，服务级别指标）是用于确定 SLO 是否被满足的关键指标。它是 SLO 中所描述指标的实际测量值。为了保持对 SLA 的合规性，SLI 的值必须始终达到或超过 SLO 确定的值。

# Disaster Recovery（灾难恢复）

灾难恢复（DR）是在自然灾害、网络攻击甚至业务中断等事件之后恢复基础设施访问和功能的过程。

灾难恢复依赖于在不受灾害影响的异地位置复制数据和计算处理。当服务器因灾难而宕机时，企业需要从数据备份的第二个位置恢复丢失的数据。理想情况下，组织还可以将其计算处理转移到该远程位置以继续运营。

_灾难恢复在系统设计面试中通常不会被主动讨论，但对这个主题有一些基本了解是很重要的。你可以从 [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html) 了解更多关于灾难恢复的知识。_

## 为什么灾难恢复很重要？

灾难恢复可以带来以下好处：

- 最小化中断和停机时间
- 限制损害范围
- 快速恢复
- 更好的客户留存

## 术语

让我们讨论一些与灾难恢复相关的重要术语：

![disaster-recovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/disaster-recovery/disaster-recovery.png)

### RTO

RTO（Recovery Time Objective，恢复时间目标）是从服务中断到服务恢复之间可接受的最大延迟时间。它决定了服务不可用时可接受的时间窗口。

### RPO

RPO（Recovery Point Objective，恢复点目标）是自上一个数据恢复点以来可接受的最大时间量。它决定了上一个恢复点和服务中断之间可接受的数据丢失量。

## 策略

多种灾难恢复（DR）策略可以作为灾难恢复计划的一部分。

### 备份

这是最简单的灾难恢复类型，涉及将数据存储在异地或可移动驱动器上。

### Cold Site（冷站点）

在这种灾难恢复类型中，组织在第二个站点设置基础设施。

### Hot Site（热站点）

热站点始终维护最新的数据副本。热站点的设置比冷站点更耗时且更昂贵，但它们能显著减少停机时间。

# Virtual Machine（虚拟机）与 Container（容器）

在讨论虚拟化与容器化之前，让我们先了解什么是虚拟机（VM）和容器。

## 虚拟机（VM）

虚拟机（VM）是一种在物理硬件系统上创建的虚拟环境，它作为虚拟计算机系统运行，拥有自己的 CPU、内存、网络接口和存储。一种称为 Hypervisor（虚拟机管理程序）的软件将机器的资源与硬件分离，并适当地分配给虚拟机使用。

虚拟机与系统的其余部分隔离，多个虚拟机可以存在于单个硬件（如服务器）上。它们可以根据需求在宿主服务器之间迁移，或者为了更高效地利用资源。

### 什么是 Hypervisor？

Hypervisor 有时也称为 VMM（Virtual Machine Monitor，虚拟机监视器），它将操作系统和资源与虚拟机隔离，并实现这些虚拟机的创建和管理。Hypervisor 将 CPU、内存和存储等资源视为资源池，可以在现有虚拟机或新虚拟机之间轻松重新分配。

### 为什么使用虚拟机？

服务器整合是使用虚拟机的首要原因。大多数操作系统和应用部署只使用了少量可用的物理资源。通过虚拟化我们的服务器，我们可以在每台物理服务器上放置多个虚拟服务器，以提高硬件利用率。这使我们不需要购买额外的物理资源。

虚拟机提供了与系统其余部分隔离的环境，因此虚拟机内部运行的任何内容都不会干扰宿主硬件上运行的其他任务。因为虚拟机是隔离的，所以它们是测试新应用或搭建生产环境的好选择。我们还可以运行单一用途的虚拟机来支持特定的用例。

## 容器

容器是标准的软件单元，它将代码及其所有依赖项（如特定版本的运行时和库）打包在一起，使应用能够从一个计算环境快速可靠地运行到另一个计算环境。容器提供了一种逻辑打包机制，使应用可以从其实际运行的环境中抽象出来。这种解耦使基于容器的应用能够轻松且一致地部署，而不受目标环境的影响。

### 为什么需要容器？

让我们讨论使用容器的一些优势：

**职责分离**

容器化提供了清晰的职责分离——开发人员专注于应用逻辑和依赖项，而运维团队可以专注于部署和管理。

**工作负载可移植性**

容器几乎可以在任何地方运行，极大地简化了开发和部署。

**应用隔离**

容器在操作系统级别虚拟化 CPU、内存、存储和网络资源，为开发人员提供了与其他应用逻辑隔离的操作系统视图。

**敏捷开发**

容器使开发人员能够更快地行动，避免了对依赖项和环境的担忧。

**高效运维**

容器是轻量级的，允许我们仅使用所需的计算资源。

## 虚拟化 vs 容器化

![virtualization-vs-containerization](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/virtual-machines-and-containers/virtualization-vs-containerization.png)

在传统虚拟化中，hypervisor 虚拟化物理硬件。结果是每个虚拟机都包含一个客户操作系统、操作系统运行所需的硬件虚拟副本，以及应用及其相关库和依赖项。

容器不是虚拟化底层硬件，而是虚拟化操作系统，因此每个容器仅包含应用及其依赖项，这使得它们比虚拟机轻量得多。容器还共享操作系统内核，只使用虚拟机所需内存的一小部分。

# OAuth 2.0 与 OpenID Connect (OIDC)

## OAuth 2.0

OAuth 2.0（Open Authorization，开放授权）是一个标准，旨在代表用户提供对资源的授权访问，而无需共享用户的凭证。OAuth 2.0 是一个授权协议而非认证协议，它主要设计为一种授予对一组资源（例如远程 API 或用户数据）访问权限的手段。

### 核心概念

OAuth 2.0 协议定义了以下实体：

- **Resource Owner（资源所有者）**：拥有受保护资源并可以授予访问权限的用户或系统。
- **Client（客户端）**：需要访问受保护资源的系统。
- **Authorization Server（授权服务器）**：接收客户端的 Access Token（访问令牌）请求，在资源所有者成功认证和同意后签发令牌。
- **Resource Server（资源服务器）**：保护用户资源并接收客户端访问请求的服务器。它接受并验证来自客户端的访问令牌，并返回相应的资源。
- **Scopes（作用域）**：用于精确指定授予资源访问权限的原因。可接受的作用域值以及它们关联的资源取决于资源服务器。
- **Access Token（访问令牌）**：代表代替最终用户访问资源的授权的一段数据。

### OAuth 2.0 如何工作？

让我们了解 OAuth 2.0 的工作流程：

![oauth2](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/oauth2-and-openid-connect/oauth2.png)

1. 客户端向授权服务器请求授权，提供 client id 和 secret 作为身份标识。它还提供作用域和一个用于接收访问令牌或授权码的端点 URI。
2. 授权服务器对客户端进行认证，并验证请求的作用域是否被允许。
3. 资源所有者与授权服务器交互以授予访问权限。
4. 授权服务器重定向回客户端，并附带授权码或访问令牌（取决于授权类型）。还可能返回一个 Refresh Token（刷新令牌）。
5. 客户端使用访问令牌向资源服务器请求访问资源。

### 缺点

以下是 OAuth 2.0 最常见的缺点：

- 缺乏内置的安全特性。
- 没有标准化的实现。
- 没有通用的作用域集合。

## OpenID Connect

OAuth 2.0 仅为_授权_而设计，用于将数据和功能的访问权限从一个应用授予另一个应用。OpenID Connect (OIDC) 是建立在 OAuth 2.0 之上的一个薄层，添加了登录用户的身份和个人信息。

当授权服务器支持 OIDC 时，它有时被称为 Identity Provider（IdP，身份提供者），因为它将资源所有者的信息提供回客户端。OpenID Connect 相对较新，与 OAuth 相比，其采用率和行业最佳实践的实现程度较低。

### 核心概念

OpenID Connect (OIDC) 协议定义了以下实体：

- **Relying Party（依赖方）**：当前应用。
- **OpenID Provider（OpenID 提供者）**：本质上是一个中间服务，向依赖方提供一次性代码。
- **Token Endpoint（令牌端点）**：一个接受一次性代码（OTC）并提供有效期为一小时的访问代码的 Web 服务器。OIDC 与 OAuth 2.0 之间的主要区别在于令牌使用 JWT（JSON Web Token）提供。
- **UserInfo Endpoint（用户信息端点）**：依赖方与此端点通信，提供安全令牌并接收关于最终用户的信息。

OAuth 2.0 和 OIDC 都易于实现且基于 JSON，大多数 Web 和移动应用都支持。然而，OpenID Connect (OIDC) 规范比基本的 OAuth 更加严格。

# SSO（Single Sign-On，单点登录）

SSO 是一种认证过程，用户只需使用一组登录凭证即可访问多个应用或网站。这免去了用户分别登录不同应用的需要。

用户凭证和其他身份识别信息由一个称为 Identity Provider（IdP，身份提供者）的集中系统存储和管理。身份提供者是一个受信任的系统，可以提供对其他网站和应用的访问。

基于 SSO 的认证系统常用于企业环境中，员工需要访问组织内的多个应用。

## 组件

让我们讨论 SSO 的一些关键组件。

### 身份提供者（IdP）

用户身份信息由称为身份提供者（IdP）的集中系统存储和管理。身份提供者对用户进行认证并提供对服务提供者的访问。

身份提供者可以通过验证用户名和密码直接认证用户，或者通过验证由另一个身份提供者提供的关于用户身份的断言来进行认证。身份提供者负责管理用户身份，从而使服务提供者免除这一职责。

### Service Provider（服务提供者）

服务提供者向最终用户提供服务。它们依赖身份提供者来断言用户的身份，通常用户的某些属性由身份提供者管理。服务提供者也可以维护用户的本地账户以及其服务特有的属性。

### Identity Broker（身份代理）

身份代理充当中介，将多个服务提供者与各种不同的身份提供者连接起来。使用身份代理，我们可以在任何应用上实现单点登录，而无需考虑其遵循的协议。

## SAML

SAML（Security Assertion Markup Language，安全断言标记语言）是一种开放标准，允许客户端跨不同系统共享关于身份、认证和权限的安全信息。SAML 使用 XML（Extensible Markup Language，可扩展标记语言）标准来共享数据。

SAML 特别支持身份联合，使身份提供者（IdP）能够无缝且安全地将经过认证的身份及其属性传递给服务提供者。

## SSO 如何工作？

现在，让我们讨论单点登录的工作流程：

![sso](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/single-sign-on/sso.png)

1. 用户从其所需的应用请求资源。
2. 应用将用户重定向到身份提供者（IdP）进行认证。
3. 用户使用其凭证（通常是用户名和密码）登录。
4. 身份提供者（IdP）将单点登录响应发送回客户端应用。
5. 应用授予用户访问权限。

## SAML vs OAuth 2.0 和 OpenID Connect (OIDC)

SAML、OAuth 和 OIDC 之间有许多区别。SAML 使用 XML 传递消息，而 OAuth 和 OIDC 使用 JSON。OAuth 提供更简单的体验，而 SAML 面向企业安全。

OAuth 和 OIDC 广泛使用 RESTful 通信，这就是为什么移动端和现代 Web 应用认为 OAuth 和 OIDC 能提供更好的用户体验。另一方面，SAML 在浏览器中放置一个会话 cookie，允许用户访问某些网页。这对于短期工作负载非常有效。

OIDC 对开发者友好且更容易实现，这拓宽了它可能被实施的使用场景。它可以使用所有常见编程语言中免费可用的库从零开始快速实现。SAML 的安装和维护可能很复杂，只有企业级公司才能很好地处理。

OpenID Connect 本质上是 OAuth 框架之上的一层。因此，它可以提供一个内置的权限层，要求用户同意服务提供者可能访问的内容。虽然 SAML 也能够实现同意流程，但这是通过开发者硬编码实现的，而非协议本身的一部分。

_这两种认证协议都擅长各自的领域。一如既往，很大程度上取决于我们的具体使用场景和目标受众。_

## 优势

以下是使用单点登录的好处：

- 使用便捷，用户只需记住一组凭证。
- 访问便利，无需经过冗长的授权流程。
- 强制安全性和合规性以保护敏感数据。
- 简化管理，降低 IT 支持成本和管理时间。

## 劣势

以下是单点登录的一些缺点：

- 单一密码漏洞——如果 SSO 主密码被泄露，所有支持的应用都会被波及。
- 使用单点登录的认证过程比传统认证更慢，因为每个应用都需要向 SSO 提供者请求验证。

## 示例

以下是一些常用的身份提供者（IdP）：

- [Okta](https://www.okta.com)
- [Google](https://cloud.google.com/architecture/identity/single-sign-on)
- [Auth0](https://auth0.com)
- [OneLogin](https://www.onelogin.com)

# SSL、TLS、mTLS

让我们简要讨论一些重要的通信安全协议，如 SSL、TLS 和 mTLS。从_"宏观"_系统设计的角度来看，这个主题并不是最重要的，但了解它仍然是有益的。

## SSL

SSL（Secure Sockets Layer，安全套接层）是指一种用于加密和保护互联网通信的协议。它最初于 1995 年开发，但此后已被弃用，取而代之的是 TLS（Transport Layer Security，传输层安全）。

### 既然已经弃用，为什么还叫 SSL 证书？

大多数主要的证书提供商仍然将证书称为 SSL 证书，这就是为什么这个命名惯例一直沿用至今。

### 为什么 SSL 如此重要？

最初，网络上的数据以明文传输，任何截获消息的人都可以读取。SSL 的创建就是为了纠正这个问题并保护用户隐私。通过加密用户和 Web 服务器之间的所有数据，SSL 还能阻止某些类型的网络攻击，防止攻击者在传输过程中篡改数据。

## TLS

TLS（Transport Layer Security，传输层安全）是一种广泛采用的安全协议，旨在促进互联网通信的隐私和数据安全。TLS 从之前称为 SSL 的加密协议演变而来。TLS 的主要用例是加密 Web 应用和服务器之间的通信。

TLS 协议实现三个主要功能：

- **Encryption（加密）**：对传输的数据进行隐藏，防止第三方窃取。
- **Authentication（认证）**：确保交换信息的各方确实是他们声称的身份。
- **Integrity（完整性）**：验证数据没有被伪造或篡改。

## mTLS

mTLS（Mutual TLS，双向 TLS）是一种双向认证方法。mTLS 通过验证网络连接两端的各方都拥有正确的私钥来确保它们的身份。各自 TLS 证书中的信息提供额外的验证。

### 为什么使用 mTLS？

mTLS 有助于确保客户端和服务器之间双向的流量是安全和可信的。这为登录组织网络或应用的用户提供了额外的安全层。它还可以验证不遵循登录流程的客户端设备的连接，例如 IoT（Internet of Things，物联网）设备。

如今，mTLS 常被微服务或分布式系统在 [Zero Trust（零信任）安全模型](https://en.wikipedia.org/wiki/Zero_trust_security_model)中用于相互验证。

# 系统设计面试

系统设计是一个非常广泛的主题，系统设计面试旨在评估你针对抽象问题产出技术方案的能力，因此它们不追求特定的答案。系统设计面试的独特之处在于候选人和面试官之间的双向互动。

不同工程级别的期望也大不相同。这是因为拥有丰富实践经验的人会以与行业新人截然不同的方式来解决问题。因此，很难提出一个单一的策略来帮助我们在面试中保持条理清晰。

让我们看看系统设计面试的一些常见策略：

## 需求澄清

系统设计面试题本质上是模糊或抽象的。在面试早期提出关于问题确切范围的问题、澄清功能需求是至关重要的。通常，需求分为三个部分：

### 功能需求

这些是最终用户明确要求系统应提供的基本功能。所有这些功能都必须作为合同的一部分纳入系统。

例如：

- "我们需要为这个系统设计哪些功能？"
- "在我们的设计中需要考虑哪些边界情况（如果有的话）？"

### 非功能需求

这些是系统根据项目合同必须满足的质量约束。这些因素的实现优先级或程度因项目而异。它们也被称为非行为需求。例如，可移植性、可维护性、可靠性、可扩展性、安全性等。

例如：

- "每个请求应以最小延迟处理"
- "系统应具有高可用性"

### 扩展需求

这些基本上是"锦上添花"的需求，可能超出系统的范围。

例如：

- "我们的系统应该记录指标和分析数据"
- "服务健康状况和性能监控？"

## 估算与约束

估算我们将要设计的系统的规模。提出以下问题很重要：

- "该系统需要处理的期望规模是多少？"
- "我们系统的读写比是多少？"
- "每秒多少请求？"
- "需要多少存储空间？"

这些问题将帮助我们在后续对设计进行扩展。

## 数据模型设计

一旦我们有了估算数据，就可以开始定义数据库 Schema（模式）。在面试的早期阶段这样做有助于我们理解数据流——这是每个系统的核心。在这一步中，我们基本上定义所有实体及其之间的关系。

- "系统中有哪些不同的实体？"
- "这些实体之间有什么关系？"
- "我们需要多少张表？"
- "NoSQL 在这里是更好的选择吗？"

## API 设计

接下来，我们可以开始设计系统的 API。这些 API 将帮助我们明确定义对系统的期望。我们不需要编写任何代码，只需一个简单的接口来定义 API 需求，如参数、函数、类、类型、实体等。

例如：

```tsx
createUser(name: string, email: string): User
```

建议保持接口尽可能简单，在讨论扩展需求时再回来补充。

## 高层组件设计

现在我们已经建立了数据模型和 API 设计，是时候确定解决问题所需的系统组件（如负载均衡器、API Gateway 等）并绘制系统的初步设计了。

- "设计单体架构还是微服务架构更好？"
- "我们应该使用什么类型的数据库？"

一旦我们有了基本的架构图，就可以开始与面试官讨论系统从客户端角度如何运作。

## 详细设计

现在是深入探讨我们所设计系统主要组件细节的时候了。一如既往，与面试官讨论哪些组件可能需要进一步改进。

这是展示你在专业领域经验的好机会。提出不同的方法、优缺点。解释你的设计决策，并用实例来支撑。这也是讨论系统可能支持的任何附加功能的好时机，尽管这是可选的。

- "我们应该如何对数据进行分区？"
- "负载分配怎么做？"
- "应该使用缓存吗？"
- "如何处理突发的流量高峰？"

另外，尽量不要对某些技术过于偏执，类似"我认为 NoSQL 数据库就是更好，SQL 数据库不可扩展"这样的言论会给人不好的印象。作为一个多年来面试过很多人的人，我的建议是对自己知道和不知道的东西保持谦逊。用你现有的知识和实例来引导面试的这一部分。

## 识别和解决瓶颈

最后，是时候讨论瓶颈和缓解方法了。以下是一些需要提出的重要问题：

- "我们有足够的数据库副本吗？"
- "是否存在单点故障？"
- "是否需要数据库分片？"
- "如何使我们的系统更加健壮？"
- "如何提高缓存的可用性？"

确保阅读你要面试的公司的工程博客。这将帮助你了解他们使用的技术栈以及哪些问题对他们来说是重要的。
# URL 短链接服务

让我们设计一个类似 [Bitly](https://bitly.com)、[TinyURL](https://tinyurl.com/app) 的 URL 短链接服务（URL Shortener）。

## 什么是 URL 短链接服务？

URL 短链接服务为长 URL 创建一个别名或短链接。当用户访问这些短链接时，会被重定向到原始 URL。

例如，以下长 URL 可以被转换为更短的 URL。

**长 URL**：[https://karanpratapsingh.com/courses/system-design/url-shortener](https://karanpratapsingh.com/courses/system-design/url-shortener)

**短 URL**：[https://bit.ly/3I71d3o](https://bit.ly/3I71d3o)

## 为什么需要 URL 短链接服务？

URL 短链接服务在分享 URL 时可以节省空间。用户也不太容易输错较短的 URL。此外，我们还可以跨设备优化链接，从而追踪每个链接的访问情况。

## 需求

我们的 URL 短链接系统应满足以下需求：

### 功能性需求

- 给定一个 URL，我们的服务应该为其生成一个_更短且唯一_的别名。
- 当用户访问短链接时，应被重定向到原始 URL。
- 链接应在默认时间段后过期。

### 非功能性需求

- 高可用性，延迟最小化。
- 系统应具备可扩展性和高效性。

### 扩展需求

- 防止服务被滥用。
- 记录重定向的分析数据和指标。

## 估算与约束

让我们从估算和约束开始。

_注意：务必与面试官确认任何关于规模或流量的假设。_

### 流量

这将是一个读密集型（read-heavy）系统，假设读写比为 `100:1`，每月生成 1 亿条链接。

**每月读/写量**

每月读取量：

$$
100 \times 100 \space million = 10 \space billion/month
$$

每月写入量：

$$
1 \times 100 \space million = 100 \space million/month
$$

**系统的每秒请求数（RPS）是多少？**

每月 1 亿请求折算为每秒约 40 个请求。

$$
\frac{100 \space million}{(30 \space days \times 24 \space hrs \times 3600 \space seconds)} = \sim 40 \space URLs/second
$$

以 `100:1` 的读写比计算，重定向请求数为：

$$
100 \times 40 \space URLs/second = 4000 \space requests/second
$$

### 带宽

由于我们预计每秒约有 40 个 URL 写入，假设每个请求大小为 500 字节，则写入请求的总入站数据为：

$$
40 \times 500 \space bytes = 20 \space KB/second
$$

类似地，对于读取请求，由于预计每秒约 4K 次重定向，总出站数据为：

$$
4000 \space URLs/second \times 500 \space bytes = \sim 2 \space MB/second
$$

### 存储

对于存储，我们假设每条链接记录在数据库中保存 10 年。由于每月约有 1 亿条新请求，需要存储的记录总数为：

$$
100 \space million \times 10\space years \times 12 \space months = 12 \space billion
$$

同样假设每条记录约 500 字节，我们将需要约 6TB 的存储空间：

$$
12 \space billion \times 500 \space bytes = 6 \space TB
$$

### 缓存

对于缓存，我们遵循经典的[帕累托法则](https://en.wikipedia.org/wiki/Pareto_principle)，也称为 80/20 法则。这意味着 80% 的请求集中在 20% 的数据上，因此我们可以缓存约 20% 的请求数据。

由于每秒约有 4K 次读取或重定向请求，折算为每天约 3.5 亿次请求。

$$
4000 \space URLs/second \times 24 \space hours \times 3600 \space seconds = \sim 350 \space million \space requests/day
$$

因此，我们每天需要约 35GB 的缓存内存。

$$
20 \space percent \times 350 \space million \times 500 \space bytes = 35 \space GB/day
$$

### 高层估算

以下是我们的高层估算：

| 类型 | 估算值 |
| -------------------- | ---------- |
| 写入（新 URL） | 40/s |
| 读取（重定向） | 4K/s |
| 带宽（入站） | 20 KB/s |
| 带宽（出站） | 2 MB/s |
| 存储（10 年） | 6 TB |
| 内存（缓存） | ~35 GB/天 |

## 数据模型设计

接下来，我们将关注数据模型设计。以下是我们的数据库架构：

![url-shortener-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-datamodel.png)

初始阶段，我们可以从两张表开始：

**users**

存储用户详细信息，如 `name`、`email`、`createdAt` 等。

**urls**

包含新短 URL 的属性，如 `expiration`、`hash`、`originalURL`，以及创建该短 URL 的用户的 `userID`。我们还可以将 `hash` 列用作[索引](https://karanpratapsingh.com/courses/system-design/indexes)以提升查询性能。

### 应该使用哪种数据库？

由于数据不是强关系型的，NoSQL 数据库如 [Amazon DynamoDB](https://aws.amazon.com/dynamodb)、[Apache Cassandra](https://cassandra.apache.org/_/index.html) 或 [MongoDB](https://www.mongodb.com) 会是更好的选择。如果决定使用 SQL 数据库，可以选择 [Azure SQL Database](https://azure.microsoft.com/en-in/products/azure-sql/database) 或 [Amazon RDS](https://aws.amazon.com/rds)。

_更多详情请参考 [SQL vs NoSQL](https://karanpratapsingh.com/courses/system-design/sql-vs-nosql-databases)。_

## API 设计

让我们为服务做一个基本的 API 设计：

### 创建 URL

此 API 应在系统中根据原始 URL 创建一个新的短 URL。

```tsx
createURL(apiKey: string, originalURL: string, expiration?: Date): string
```

**参数**

API Key (`string`)：用户提供的 API 密钥。

Original URL (`string`)：待缩短的原始 URL。

Expiration (`Date`)：新 URL 的过期日期_（可选）_。

**返回值**

Short URL (`string`)：新生成的短 URL。

### 获取 URL

此 API 应从给定的短 URL 中检索原始 URL。

```tsx
getURL(apiKey: string, shortURL: string): string
```

**参数**

API Key (`string`)：用户提供的 API 密钥。

Short URL (`string`)：映射到原始 URL 的短 URL。

**返回值**

Original URL (`string`)：待检索的原始 URL。

### 删除 URL

此 API 应从系统中删除给定的短 URL。

```tsx
deleteURL(apiKey: string, shortURL: string): boolean
```

**参数**

API Key (`string`)：用户提供的 API 密钥。

Short URL (`string`)：待删除的短 URL。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 为什么需要 API 密钥？

你可能已经注意到，我们使用 API 密钥来防止服务被滥用。通过 API 密钥，我们可以限制用户每秒或每分钟的请求次数。这是开发者 API 的标准做法，能够满足我们的扩展需求。

## 高层设计

现在让我们进行系统的高层设计。

### URL 编码

我们系统的主要目标是缩短给定的 URL，让我们看看不同的方案：

**Base62 方案**

在此方案中，我们可以使用 [Base62](https://en.wikipedia.org/wiki/Base62) 编码原始 URL，它包含大写字母 A-Z、小写字母 a-z 和数字 0-9。

$$
Number \space of \space URLs = 62^N
$$

其中，

`N`：生成 URL 中的字符数。

如果我们想生成 7 个字符长的 URL，可以生成约 3.5 万亿个不同的 URL。

$$
\begin{gather*}
62^5 = \sim 916 \space million \space URLs \\
62^6 = \sim 56.8 \space billion \space URLs \\
62^7 = \sim 3.5 \space trillion \space URLs
\end{gather*}
$$

这是最简单的方案，但不能保证键的不重复或抗碰撞性。

**MD5 方案**

[MD5 消息摘要算法](https://en.wikipedia.org/wiki/MD5)是一种广泛使用的哈希函数，生成 128 位哈希值（或 32 个十六进制数字）。我们可以使用这 32 个十六进制数字来生成 7 个字符长的 URL。

$$
MD5(original\_url) \rightarrow base62encode \rightarrow hash
$$

然而，这带来了新问题——重复和碰撞。我们可以尝试重新计算哈希直到找到唯一值，但这会增加系统开销。最好寻找更具扩展性的方案。

**计数器方案**

在此方案中，我们从一台服务器开始维护已生成键的计数。当服务收到请求时，会向计数器请求一个唯一编号并递增计数器。下一个请求到来时，计数器再次返回唯一编号，以此类推。

$$
Counter(0-3.5 \space trillion) \rightarrow base62encode \rightarrow hash
$$

此方案的问题在于计数器很快会成为单点故障（Single Point of Failure）。如果运行多个计数器实例，由于本质上是分布式系统，可能会发生碰撞。

为解决此问题，我们可以使用分布式系统管理器如 [Zookeeper](https://zookeeper.apache.org)，它可以提供分布式同步。Zookeeper 可以为我们的服务器维护多个范围。

$$
\begin{align*}
& Range \space 1: \space 1 \rightarrow 1,000,000 \\
& Range \space 2: \space 1,000,001 \rightarrow 2,000,000 \\
& Range \space 3: \space 2,000,001 \rightarrow 3,000,000 \\
& ...
\end{align*}
$$

当服务器达到其最大范围时，Zookeeper 会分配一个未使用的计数器范围给新服务器。此方案可以保证 URL 不重复且抗碰撞。同时，我们可以运行多个 Zookeeper 实例以消除单点故障。

### 密钥生成服务（KGS）

如前所述，在大规模场景下生成不重复、无碰撞的唯一键是一个挑战。为解决此问题，我们可以创建一个独立的密钥生成服务（Key Generation Service, KGS），它提前生成唯一键并存储在单独的数据库中供后续使用。这种方案可以简化我们的系统。

**如何处理并发访问？**

一旦密钥被使用，我们可以在数据库中将其标记为已用，以确保不会重复使用。然而，如果有多个服务器实例并发读取数据，两个或更多服务器可能会尝试使用同一个密钥。

最简单的解决方案是将密钥存储在两张表中。一旦密钥被使用，我们将其移动到一张单独的表中，并加上适当的锁。此外，为了提升读取性能，我们可以将部分密钥保存在内存中。

**KGS 数据库估算**

根据之前的讨论，我们最多可以生成约 568 亿个 6 字符长的唯一键，这意味着需要存储约 390 GB 的密钥。

$$
6 \space characters \times 56.8 \space billion = \sim 390 \space GB
$$

虽然 390 GB 对于这个简单用例来说看起来很多，但要记住这是整个服务生命周期的用量，且密钥数据库的大小不会像主数据库那样持续增长。

### 缓存

现在让我们谈谈[缓存](https://karanpratapsingh.com/courses/system-design/caching)。根据我们的估算，每天需要约 35 GB 的内存来缓存 20% 的入站请求。对于此用例，我们可以在 API 服务器旁使用 [Redis](https://redis.io) 或 [Memcached](https://memcached.org) 服务器。

_更多详情请参考[缓存](https://karanpratapsingh.com/courses/system-design/caching)。_

### 设计

既然我们已经确定了一些核心组件，让我们做系统设计的初稿。

![url-shortener-basic-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-basic-design.png)

工作流程如下：

**创建新 URL**

1. 当用户创建新 URL 时，API 服务器向密钥生成服务（KGS）请求一个新的唯一键。
2. 密钥生成服务向 API 服务器提供唯一键，并将该键标记为已用。
3. API 服务器将新的 URL 条目写入数据库和缓存。
4. 服务向用户返回 HTTP 201（Created）响应。

**访问 URL**

1. 当客户端导航到某个短 URL 时，请求被发送到 API 服务器。
2. 请求首先命中缓存，如果未找到条目，则从数据库中检索，并发出 HTTP 301（Redirect）重定向到原始 URL。
3. 如果数据库中也找不到该键，则向用户发送 HTTP 404（Not found）错误。

## 详细设计

是时候讨论设计的细节了。

### 数据分区

为了水平扩展数据库，我们需要对数据进行分区。水平分区（即[分片](https://karanpratapsingh.com/courses/system-design/sharding)，Sharding）是一个良好的第一步。我们可以使用以下分区方案：

- 基于哈希的分区（Hash-Based Partitioning）
- 基于列表的分区（List-Based Partitioning）
- 基于范围的分区（Range Based Partitioning）
- 组合分区（Composite Partitioning）

上述方案仍可能导致数据和负载分布不均，我们可以使用[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)来解决这个问题。

_更多详情请参考[分片](https://karanpratapsingh.com/courses/system-design/sharding)和[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)。_

### 数据库清理

这更多是服务的维护步骤，取决于我们是保留还是删除过期条目。如果决定删除过期条目，可以采用两种不同的方式：

**主动清理**

在主动清理中，我们运行一个单独的清理服务，定期从存储和缓存中删除过期链接。这将是一个非常轻量级的服务，类似于 [cron 任务](https://en.wikipedia.org/wiki/Cron)。

**被动清理**

对于被动清理，我们可以在用户尝试访问过期链接时删除条目。这可以确保数据库和缓存的延迟清理。

### 缓存

现在让我们讨论[缓存](https://karanpratapsingh.com/courses/system-design/caching)。

**应该使用哪种缓存淘汰策略？**

如前所述，我们可以使用 [Redis](https://redis.io) 或 [Memcached](https://memcached.org) 等方案缓存 20% 的每日流量，但哪种缓存淘汰策略最适合我们的需求？

[最近最少使用（LRU）](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>)对于我们的系统是一个不错的策略。在此策略中，我们优先丢弃最近最少使用的键。

**如何处理缓存未命中？**

每当发生缓存未命中（cache miss）时，服务器可以直接查询数据库，并用新条目更新缓存。

### 指标和分析

记录分析数据和指标是我们的扩展需求之一。我们可以在数据库中与 URL 条目一起存储和更新元数据，如访问者的国家、平台、浏览次数等。

### 安全性

对于安全性，我们可以引入私有 URL 和授权机制。可以使用一张单独的表来存储有权访问特定 URL 的用户 ID。如果用户没有适当的权限，我们可以返回 HTTP 401（Unauthorized）错误。

我们还可以使用 [API 网关](https://karanpratapsingh.com/courses/system-design/api-gateway)，因为它开箱即用地支持授权、限流和负载均衡等功能。

## 识别并解决瓶颈

![url-shortener-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-advanced-design.png)

让我们识别并解决设计中的瓶颈，如单点故障：

- "如果 API 服务或密钥生成服务崩溃怎么办？"
- "如何在组件之间分配流量？"
- "如何减轻数据库的负载？"
- "如果 KGS 使用的密钥数据库故障怎么办？"
- "如何提升缓存的可用性？"

为了使系统更具弹性，我们可以采取以下措施：

- 运行多个服务器和密钥生成服务实例。
- 在客户端、服务器、数据库和缓存服务器之间引入[负载均衡器](https://karanpratapsingh.com/courses/system-design/load-balancing)。
- 由于是读密集型系统，为数据库使用多个只读副本。
- 为密钥数据库准备备用副本以防故障。
- 为分布式缓存使用多个实例和副本。

# WhatsApp

让我们设计一个类似 [WhatsApp](https://whatsapp.com) 的即时通讯服务，类似于 [Facebook Messenger](https://www.messenger.com) 和 [WeChat](https://www.wechat.com)。

## 什么是 WhatsApp？

WhatsApp 是一款为用户提供即时通讯服务的聊天应用。它是全球使用最广泛的移动应用之一，连接了 180 多个国家超过 20 亿用户。WhatsApp 也有网页版。

## 需求

我们的系统应满足以下需求：

### 功能性需求

- 支持一对一聊天。
- 群聊（最多 100 人）。
- 支持文件分享（图片、视频等）。

### 非功能性需求

- 高可用性，延迟最小化。
- 系统应具备可扩展性和高效性。

### 扩展需求

- 消息的已发送、已送达和已读回执。
- 显示用户的最后在线时间。
- 推送通知。

## 估算与约束

让我们从估算和约束开始。

_注意：务必与面试官确认任何关于规模或流量的假设。_

### 流量

假设我们有 5000 万日活跃用户（DAU），平均每个用户每天至少向 4 个不同的人发送 10 条消息。这给我们带来每天 20 亿条消息。

$$
50 \space million \times 40 \space messages = 2 \space billion/day
$$

消息还可能包含图片、视频或其他文件等媒体内容。我们可以假设 5% 的消息是用户分享的媒体文件，这意味着每天额外有 1 亿个文件需要存储。

$$
5 \space percent \times 2 \space billion = 100 \space million/day
$$

**系统的每秒请求数（RPS）是多少？**

每天 20 亿请求折算为每秒约 24K 请求。

$$
\frac{2 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 24K \space requests/second
$$

### 存储

假设每条消息平均 100 字节，每天需要约 200 GB 的数据库存储。

$$
2 \space billion \times 100 \space bytes = \sim 200 \space GB/day
$$

根据需求，我们还知道约 5% 的每日消息（1 亿条）是媒体文件。假设每个文件平均 100 KB，每天需要 10 TB 的存储。

$$
100 \space million \times 100 \space KB = 10 \space TB/day
$$

10 年内，我们将需要约 38 PB 的存储。

$$
(10 \space TB + 0.2 \space TB) \times 10 \space years \times 365 \space days = \sim 38 \space PB
$$

### 带宽

由于系统每天处理 10.2 TB 的入站数据，我们需要最低约 120 MB/s 的带宽。

$$
\frac{10.2 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 120 \space MB/second
$$

### 高层估算

以下是我们的高层估算：

| 类型 | 估算值 |
| ------------------------- | ---------- |
| 日活跃用户（DAU） | 5000 万 |
| 每秒请求数（RPS） | 24K/s |
| 存储（每天） | ~10.2 TB |
| 存储（10 年） | ~38 PB |
| 带宽 | ~120 MB/s |

## 数据模型设计

以下是反映我们需求的通用数据模型。

![whatsapp-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-datamodel.png)

我们有以下表：

**users**

此表包含用户信息，如 `name`、`phoneNumber` 及其他详情。

**messages**

顾名思义，此表存储消息及其属性，如 `type`（文本、图片、视频等）、`content` 和消息送达的时间戳。消息还会关联一个 `chatID` 或 `groupID`。

**chats**

此表代表两个用户之间的私聊，可以包含多条消息。

**users_chats**

此表映射用户和聊天的关系，因为多个用户可以有多个聊天（N:M 关系），反之亦然。

**groups**

此表代表由多个用户组成的群组。

**users_groups**

此表映射用户和群组的关系，因为多个用户可以属于多个群组（N:M 关系），反之亦然。

### 应该使用哪种数据库？

虽然我们的数据模型看起来相当关系化，但不一定需要将所有数据存储在单个数据库中，因为这会限制可扩展性并很快成为瓶颈。

我们将数据拆分到不同的服务中，每个服务拥有特定表的所有权。然后可以使用关系型数据库如 [PostgreSQL](https://www.postgresql.org)，或分布式 NoSQL 数据库如 [Apache Cassandra](https://cassandra.apache.org/_/index.html)。

## API 设计

让我们为服务做一个基本的 API 设计：

### 获取所有聊天或群组

此 API 将获取给定 `userID` 的所有聊天或群组。

```tsx
getAll(userID: UUID): Chat[] | Group[]
```

**参数**

User ID (`UUID`)：当前用户的 ID。

**返回值**

Result (`Chat[] | Group[]`)：用户参与的所有聊天和群组。

### 获取消息

获取给定 `channelID`（聊天或群组 ID）中用户的所有消息。

```tsx
getMessages(userID: UUID, channelID: UUID): Message[]
```

**参数**

User ID (`UUID`)：当前用户的 ID。

Channel ID (`UUID`)：需要检索消息的频道（聊天或群组）的 ID。

**返回值**

Messages (`Message[]`)：给定聊天或群组中的所有消息。

### 发送消息

从用户向频道（聊天或群组）发送消息。

```tsx
sendMessage(userID: UUID, channelID: UUID, message: Message): boolean
```

**参数**

User ID (`UUID`)：当前用户的 ID。

Channel ID (`UUID`)：用户想要发送消息的频道（聊天或群组）的 ID。

Message (`Message`)：用户想要发送的消息（文本、图片、视频等）。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 加入或离开频道

允许用户加入或离开频道（聊天或群组）。

```tsx
joinGroup(userID: UUID, channelID: UUID): boolean
leaveGroup(userID: UUID, channelID: UUID): boolean
```

**参数**

User ID (`UUID`)：当前用户的 ID。

Channel ID (`UUID`)：用户想要加入或离开的频道（聊天或群组）的 ID。

**返回值**

Result (`boolean`)：表示操作是否成功。

## 高层设计

现在让我们进行系统的高层设计。

### 架构

我们将采用[微服务架构](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices)（microservices architecture），因为它更容易水平扩展和解耦服务。每个服务将拥有自己的数据模型。让我们尝试将系统划分为一些核心服务。

**用户服务（User Service）**

这是一个基于 HTTP 的服务，处理用户相关事务，如身份验证和用户信息。

**聊天服务（Chat Service）**

聊天服务将使用 WebSocket 与客户端建立连接，处理聊天和群组消息相关功能。我们还可以使用缓存来跟踪所有活跃连接，类似于会话（session），帮助我们判断用户是否在线。

**通知服务（Notification Service）**

此服务只负责向用户发送推送通知。稍后将单独详细讨论。

**在线状态服务（Presence Service）**

在线状态服务将跟踪所有用户的_最后在线_状态。稍后将单独详细讨论。

**媒体服务（Media Service）**

此服务处理媒体（图片、视频、文件等）的上传。稍后将单独详细讨论。

**服务间通信和服务发现怎么办？**

由于我们的架构基于微服务，服务之间也需要相互通信。通常 REST 或 HTTP 表现良好，但我们可以使用更轻量高效的 [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) 进一步提升性能。

[服务发现](https://karanpratapsingh.com/courses/system-design/service-discovery)（Service Discovery）是另一个需要考虑的问题。我们还可以使用服务网格（Service Mesh）来实现各服务之间可管理、可观测和安全的通信。

_注意：了解更多关于 [REST、GraphQL、gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) 及其对比。_

### 实时消息

如何高效地发送和接收消息？我们有两种不同的选择：

**拉模型（Pull Model）**

客户端可以定期向服务器发送 HTTP 请求，检查是否有新消息。这可以通过[长轮询](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#long-polling)（Long Polling）实现。

**推模型（Push Model）**

客户端与服务器建立长连接，一旦有新数据可用就会推送给客户端。我们可以使用 [WebSocket](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) 或[服务器发送事件（SSE）](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse)来实现。

拉模型方案不具备可扩展性，因为它会在服务器上产生不必要的请求开销，且大多数时候响应为空，浪费资源。为了最小化延迟，使用带有 [WebSocket](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) 的推模型是更好的选择，因为一旦数据可用就可以无延迟地推送给客户端（前提是与客户端的连接保持打开）。此外，WebSocket 提供全双工通信，不像[服务器发送事件（SSE）](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse)只支持单向通信。

_注意：了解更多关于[长轮询、WebSocket、服务器发送事件（SSE）](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events)。_

### 最后在线

要实现最后在线功能，我们可以使用[心跳](https://en.wikipedia.org/wiki/Heartbeat_(computing))机制，客户端定期 ping 服务器以表示其存活状态。由于需要尽可能低的开销，我们可以在缓存中存储最后活跃时间戳，如下所示：

| Key | Value |
| ------ | ------------------- |
| User A | 2022-07-01T14:32:50 |
| User B | 2022-07-05T05:10:35 |
| User C | 2022-07-10T04:33:25 |

这将告诉我们用户最后的活跃时间。此功能将由在线状态服务结合 [Redis](https://redis.io) 或 [Memcached](https://memcached.org) 作为缓存来处理。

另一种实现方式是跟踪用户的最新操作，一旦最后一次活动超过某个阈值，如 _"用户在过去 30 秒内没有执行任何操作"_，我们就将用户显示为离线，并显示最后记录的时间戳作为最后在线时间。这是一种懒更新方式，在某些场景下可能比心跳机制更有优势。

### 通知

一旦消息在聊天或群组中发送，我们首先检查接收者是否在线，可以通过用户的活跃连接和最后在线状态来获取此信息。

如果接收者不在线，聊天服务会向[消息队列](https://karanpratapsingh.com/courses/system-design/message-queues)添加一个事件，附带额外的元数据如客户端的设备平台，以便后续将通知路由到正确的平台。

通知服务随后从消息队列消费事件，并将请求转发给 [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) 或 [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications)，由它们处理向用户设备推送通知。我们还可以添加对电子邮件和短信的支持。

**为什么使用消息队列？**

由于大多数消息队列提供尽力排序（best-effort ordering），确保消息通常按发送顺序送达，且消息至少送达一次——这是我们服务功能的重要组成部分。

虽然这看起来像是经典的[发布-订阅](https://karanpratapsingh.com/courses/system-design/publish-subscribe)用例，但实际上并非如此，因为移动设备和浏览器各自有不同的推送通知处理方式。通常，通知通过 Firebase Cloud Messaging (FCM) 或 Apple Push Notification Service (APNS) 外部处理，不同于我们在后端服务中常见的消息扇出（fan-out）。我们可以使用 [Amazon SQS](https://aws.amazon.com/sqs) 或 [RabbitMQ](https://www.rabbitmq.com) 来支持此功能。

### 已读回执

处理已读回执可能比较复杂。对于此用例，我们可以等待客户端的某种[确认（ACK）](<https://en.wikipedia.org/wiki/Acknowledgement_(data_networks)>)来判断消息是否已送达，并更新相应的 `deliveredAt` 字段。类似地，当用户打开聊天时，我们将消息标记为已读，并更新相应的 `seenAt` 时间戳字段。

### 设计

既然我们已经确定了一些核心组件，让我们做系统设计的初稿。

![whatsapp-basic-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-basic-design.png)

## 详细设计

是时候详细讨论我们的设计决策了。

### 数据分区

为了水平扩展数据库，我们需要对数据进行分区。水平分区（即[分片](https://karanpratapsingh.com/courses/system-design/sharding)）是一个良好的第一步。我们可以使用以下分区方案：

- 基于哈希的分区
- 基于列表的分区
- 基于范围的分区
- 组合分区

上述方案仍可能导致数据和负载分布不均，我们可以使用[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)来解决这个问题。

_更多详情请参考[分片](https://karanpratapsingh.com/courses/system-design/sharding)和[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)。_

### 缓存

在即时通讯应用中，使用缓存需要谨慎，因为用户期望获取最新数据，但许多用户会请求相同的消息，尤其是在群聊中。因此，为了防止资源使用高峰，我们可以缓存较旧的消息。

某些群聊可能有数千条消息，通过网络发送这些消息效率很低。为了提高效率，我们可以为系统 API 添加分页功能。这对网络带宽有限的用户很有帮助，因为除非主动请求，否则不需要检索旧消息。

**应该使用哪种缓存淘汰策略？**

我们可以使用 [Redis](https://redis.io) 或 [Memcached](https://memcached.org) 等方案缓存 20% 的每日流量，但哪种缓存淘汰策略最适合？

[最近最少使用（LRU）](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>)对于我们的系统是一个不错的策略。在此策略中，我们优先丢弃最近最少使用的键。

**如何处理缓存未命中？**

每当发生缓存未命中时，服务器可以直接查询数据库，并用新条目更新缓存。

_更多详情请参考[缓存](https://karanpratapsingh.com/courses/system-design/caching)。_

### 媒体访问与存储

如我们所知，大部分存储空间将用于存储媒体文件，如图片、视频或其他文件。我们的媒体服务将同时处理用户媒体文件的访问和存储。

但我们在哪里可以大规模存储文件呢？[对象存储](https://karanpratapsingh.com/courses/system-design/storage#object-storage)（Object Storage）正是我们需要的。对象存储将数据文件拆分为称为对象的片段，然后将这些对象存储在单个仓库中，该仓库可以分布在多个网络系统中。我们还可以使用分布式文件存储，如 [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs) 或 [GlusterFS](https://www.gluster.org)。

_趣闻：WhatsApp 会在用户下载媒体后从服务器上删除该媒体。_

我们可以使用 [Amazon S3](https://aws.amazon.com/s3)、[Azure Blob Storage](https://azure.microsoft.com/en-in/services/storage/blobs) 或 [Google Cloud Storage](https://cloud.google.com/storage) 等对象存储服务。

### 内容分发网络（CDN）

[内容分发网络（CDN）](https://karanpratapsingh.com/courses/system-design/content-delivery-network)提升了内容的可用性和冗余性，同时降低了带宽成本。通常，图片和视频等静态文件从 CDN 提供服务。我们可以使用 [Amazon CloudFront](https://aws.amazon.com/cloudfront) 或 [Cloudflare CDN](https://www.cloudflare.com/cdn)。

### API 网关

由于我们将使用多种协议如 HTTP、WebSocket、TCP/IP，为每种协议单独部署多个 L4（传输层）或 L7（应用层）类型的负载均衡器成本较高。相反，我们可以使用 [API 网关](https://karanpratapsingh.com/courses/system-design/api-gateway)，它可以无障碍地支持多种协议。

API 网关还提供身份验证、授权、限流、节流和 API 版本管理等功能，这将提升我们服务的质量。

我们可以使用 [Amazon API Gateway](https://aws.amazon.com/api-gateway) 或 [Azure API Gateway](https://azure.microsoft.com/en-in/services/api-management)。

## 识别并解决瓶颈

![whatsapp-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-advanced-design.png)

让我们识别并解决设计中的瓶颈，如单点故障：

- "如果某个服务崩溃怎么办？"
- "如何在组件之间分配流量？"
- "如何减轻数据库的负载？"
- "如何提升缓存的可用性？"
- "API 网关会不会成为单点故障？"
- "如何使通知系统更健壮？"
- "如何降低媒体存储成本？"
- "聊天服务是否承担了过多的职责？"

为了使系统更具弹性，我们可以采取以下措施：

- 运行每个服务的多个实例。
- 在客户端、服务器、数据库和缓存服务器之间引入[负载均衡器](https://karanpratapsingh.com/courses/system-design/load-balancing)。
- 为数据库使用多个只读副本。
- 为分布式缓存使用多个实例和副本。
- 为 API 网关准备备用副本。
- 在分布式系统中实现精确一次投递和消息排序是有挑战的，我们可以使用专用的[消息代理](https://karanpratapsingh.com/courses/system-design/message-brokers)（Message Broker）如 [Apache Kafka](https://kafka.apache.org) 或 [NATS](https://nats.io) 来使通知系统更加健壮。
- 我们可以为媒体服务添加媒体处理和压缩功能，类似于 WhatsApp 那样压缩大文件，这将节省大量存储空间并降低成本。
- 我们可以创建一个独立于聊天服务的群组服务，以进一步解耦服务。

# Twitter

让我们设计一个类似 [Twitter](https://twitter.com) 的社交媒体服务，类似于 [Facebook](https://facebook.com)、[Instagram](https://instagram.com) 等。

## 什么是 Twitter？

Twitter 是一种社交媒体服务，用户可以在上面阅读或发布称为推文（tweet）的短消息（最多 280 个字符）。它可在网页和移动平台（如 Android 和 iOS）上使用。

## 需求

我们的系统应满足以下需求：

### 功能性需求

- 能够发布新推文（可以是文本、图片、视频等）。
- 能够关注其他用户。
- 应有信息流（newsfeed）功能，显示用户所关注的人的推文。
- 能够搜索推文。

### 非功能性需求

- 高可用性，延迟最小化。
- 系统应具备可扩展性和高效性。

### 扩展需求

- 指标和分析。
- 转推功能。
- 收藏推文。

## 估算与约束

让我们从估算和约束开始。

_注意：务必与面试官确认任何关于规模或流量的假设。_

### 流量

这将是一个读密集型系统。假设我们有 10 亿总用户，2 亿日活跃用户（DAU），平均每个用户每天发布 5 条推文。这给我们带来每天 10 亿条推文。

$$
200 \space million \times 5 \space tweets = 1 \space billion/day
$$

推文还可能包含图片或视频等媒体内容。我们假设 10% 的推文是用户分享的媒体文件，这意味着每天额外有 1 亿个文件需要存储。

$$
10 \space percent \times 1 \space billion = 100 \space million/day
$$

**系统的每秒请求数（RPS）是多少？**

每天 10 亿请求折算为每秒约 12K 请求。

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### 存储

假设每条消息平均 100 字节，每天需要约 100 GB 的数据库存储。

$$
1 \space billion \times 100 \space bytes = \sim 100 \space GB/day
$$

我们还知道根据需求，约 10% 的每日消息（1 亿条）是媒体文件。假设每个文件平均 50 KB，每天需要 5 TB 的存储。

$$
100 \space million \times 50 \space KB = 5 \space TB/day
$$

10 年内，我们将需要约 19 PB 的存储。

$$
(5 \space TB + 0.1 \space TB) \times 365 \space days \times 10 \space years = \sim 19 \space PB
$$

### 带宽

由于系统每天处理 5.1 TB 的入站数据，我们需要最低约 60 MB/s 的带宽。

$$
\frac{5.1 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 60 \space MB/second
$$

### 高层估算

以下是我们的高层估算：

| 类型 | 估算值 |
| ------------------------- | ----------- |
| 日活跃用户（DAU） | 1 亿 |
| 每秒请求数（RPS） | 12K/s |
| 存储（每天） | ~5.1 TB |
| 存储（10 年） | ~19 PB |
| 带宽 | ~60 MB/s |

## 数据模型设计

以下是反映我们需求的通用数据模型。

![twitter-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/twitter-datamodel.png)

我们有以下表：

**users**

此表包含用户信息，如 `name`、`email`、`dob` 及其他详情。

**tweets**

顾名思义，此表存储推文及其属性，如 `type`（文本、图片、视频等）、`content` 等。我们还会存储对应的 `userID`。

**favorites**

此表映射推文与用户的关系，用于应用中的收藏推文功能。

**followers**

此表映射关注者和[被关注者](https://en.wiktionary.org/wiki/followee)的关系，因为用户可以互相关注（N:M 关系）。

**feeds**

此表存储信息流属性及对应的 `userID`。

**feeds_tweets**

此表映射推文和信息流的关系（N:M 关系）。

### 应该使用哪种数据库？

虽然我们的数据模型看起来相当关系化，但不一定需要将所有数据存储在单个数据库中，因为这会限制可扩展性并很快成为瓶颈。

我们将数据拆分到不同的服务中，每个服务拥有特定表的所有权。然后可以使用关系型数据库如 [PostgreSQL](https://www.postgresql.org)，或分布式 NoSQL 数据库如 [Apache Cassandra](https://cassandra.apache.org/_/index.html)。

## API 设计

让我们为服务做一个基本的 API 设计：

### 发布推文

此 API 允许用户在平台上发布推文。

```tsx
postTweet(userID: UUID, content: string, mediaURL?: string): boolean
```

**参数**

User ID (`UUID`)：用户的 ID。

Content (`string`)：推文的内容。

Media URL (`string`)：附加媒体的 URL_（可选）_。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 关注或取消关注用户

此 API 允许用户关注或取消关注另一个用户。

```tsx
follow(followerID: UUID, followeeID: UUID): boolean
unfollow(followerID: UUID, followeeID: UUID): boolean
```

**参数**

Follower ID (`UUID`)：当前用户的 ID。

Followee ID (`UUID`)：我们想要关注或取消关注的用户的 ID。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 获取信息流

此 API 返回给定信息流中需要显示的所有推文。

```tsx
getNewsfeed(userID: UUID): Tweet[]
```

**参数**

User ID (`UUID`)：用户的 ID。

**返回值**

Tweets (`Tweet[]`)：给定信息流中需要显示的所有推文。

## 高层设计

现在让我们进行系统的高层设计。

### 架构

我们将采用[微服务架构](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices)，因为它更容易水平扩展和解耦服务。每个服务将拥有自己的数据模型。让我们尝试将系统划分为一些核心服务。

**用户服务（User Service）**

此服务处理用户相关事务，如身份验证和用户信息。

**信息流服务（Newsfeed Service）**

此服务处理用户信息流的生成和发布。稍后将单独详细讨论。

**推文服务（Tweet Service）**

推文服务处理与推文相关的用例，如发布推文、收藏等。

**搜索服务（Search Service）**

此服务负责处理搜索相关功能。稍后将单独详细讨论。

**媒体服务（Media Service）**

此服务处理媒体（图片、视频、文件等）的上传。稍后将单独详细讨论。

**通知服务（Notification Service）**

此服务只负责向用户发送推送通知。

**分析服务（Analytics Service）**

此服务用于指标和分析用例。

**服务间通信和服务发现怎么办？**

由于我们的架构基于微服务，服务之间也需要相互通信。通常 REST 或 HTTP 表现良好，但我们可以使用更轻量高效的 [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) 进一步提升性能。

[服务发现](https://karanpratapsingh.com/courses/system-design/service-discovery)是另一个需要考虑的问题。我们还可以使用服务网格来实现各服务之间可管理、可观测和安全的通信。

_注意：了解更多关于 [REST、GraphQL、gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) 及其对比。_

### 信息流

谈到信息流，它看起来很容易实现，但有很多因素可能成败在此。让我们将问题分为两部分：

**生成**

假设我们要为用户 A 生成信息流，我们将执行以下步骤：

1. 检索用户 A 关注的所有用户和实体（标签、话题等）的 ID。
2. 获取每个检索到的 ID 的相关推文。
3. 使用排名算法根据相关性、时间、互动量等参数对推文进行排名。
4. 以分页方式将排名后的推文数据返回给客户端。

信息流生成是一个密集型过程，可能需要相当长的时间，特别是对于关注了很多人的用户。为了提升性能，可以预先生成信息流并存储在缓存中，然后通过机制定期更新信息流，将排名算法应用于新推文。

**发布**

发布是将信息流数据推送给每个特定用户的步骤。这可能是一个相当繁重的操作，因为一个用户可能有数百万的好友或关注者。为此，我们有三种不同的方案：

- 拉模型（Pull Model，又称读时扇出 Fan-out on load）

![newsfeed-pull-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/newsfeed-pull-model.png)

当用户创建推文，而关注者刷新信息流时，信息流被创建并存储在内存中。只有当用户请求时才加载最新的信息流。此方案减少了数据库的写操作次数。

此方案的缺点是用户无法查看最新的信息流，除非从服务器"拉取"数据，这会增加服务器的读操作次数。

- 推模型（Push Model，又称写时扇出 Fan-out on write）

![newsfeed-push-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/newsfeed-push-model.png)

在此模型中，一旦用户创建推文，它会立即被"推送"到所有关注者的信息流中。这避免了系统需要遍历用户的整个关注者列表来检查更新。

然而，此方案的缺点是会增加数据库的写操作次数。

- 混合模型（Hybrid Model）

第三种方案是拉模型和推模型的混合。它结合了上述两种模型的优点，试图在两者之间提供平衡。

混合模型仅允许关注者数量较少的用户使用推模型。对于拥有大量关注者的用户（如名人），则使用拉模型。

### 排名算法

如我们所讨论的，我们需要一个排名算法来根据每条推文与特定用户的相关性进行排名。

例如，Facebook 曾使用 [EdgeRank](https://en.wikipedia.org/wiki/EdgeRank) 算法。其中，每个信息流项目的排名由以下公式描述：

$$
Rank = Affinity \times Weight \times Decay
$$

其中，

`Affinity`（亲密度）：用户与边（edge）创建者的"亲密程度"。如果用户经常点赞、评论或向边的创建者发消息，亲密度值会更高，从而使帖子获得更高的排名。

`Weight`（权重）：根据每条边分配的值。评论的权重可能高于点赞，因此评论更多的帖子更可能获得更高的排名。

`Decay`（衰减）：边创建时间的度量。边越旧，衰减值越小，最终排名也越低。

如今，算法要复杂得多，排名使用机器学习模型完成，可以考虑数千个因素。

### 转推

转推是我们的扩展需求之一。要实现此功能，我们可以简单地用转推用户的用户 ID 创建一条新推文，然后修改新推文的 `type` 枚举和 `content` 属性，使其链接到原始推文。

例如，`type` 枚举属性可以是 tweet 类型，类似于 text、video 等，`content` 可以是原始推文的 ID。下面第一行表示原始推文，第二行表示转推的表示方式。

| id | userID | type | content | createdAt |
| ------------------- | ------------------- | ----- | ---------------------------- | ------------- |
| ad34-291a-45f6-b36c | 7a2c-62c4-4dc8-b1bb | text | Hey, this is my first tweet… | 1658905644054 |
| f064-49ad-9aa2-84a6 | 6aa2-2bc9-4331-879f | tweet | ad34-291a-45f6-b36c | 1658906165427 |

这是一个非常基础的实现。为了改进，我们可以创建一张单独的表来存储转推。

### 搜索

有时传统的 DBMS 性能不够好，我们需要一种能够快速、近实时地存储、搜索和分析大量数据，并在毫秒级返回结果的方案。[Elasticsearch](https://www.elastic.co) 可以帮助我们实现这一点。

[Elasticsearch](https://www.elastic.co) 是一个分布式、免费且开源的搜索和分析引擎，适用于所有类型的数据，包括文本、数值、地理空间、结构化和非结构化数据。它构建在 [Apache Lucene](https://lucene.apache.org) 之上。

**如何识别热门话题？**

热门话题功能将基于搜索功能构建。我们可以缓存过去 `N` 秒内最频繁搜索的查询、标签和话题，并每 `M` 秒使用某种批处理任务机制更新它们。我们的排名算法也可以应用于热门话题，为其赋予更高的权重并为用户进行个性化推荐。

### 通知

推送通知是任何社交媒体平台不可或缺的部分。我们可以使用消息队列或消息代理如 [Apache Kafka](https://kafka.apache.org)，结合通知服务将请求分发到 [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) 或 [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications)，由它们处理向用户设备推送通知。

_更多详情请参考 [WhatsApp](https://karanpratapsingh.com/courses/system-design/whatsapp#notifications) 系统设计中对推送通知的详细讨论。_

## 详细设计

是时候详细讨论我们的设计决策了。

### 数据分区

为了水平扩展数据库，我们需要对数据进行分区。水平分区（即[分片](https://karanpratapsingh.com/courses/system-design/sharding)）是一个良好的第一步。我们可以使用以下分区方案：

- 基于哈希的分区

- 基于列表的分区
- 基于范围的分区
- 组合分区

上述方案仍可能导致数据和负载分布不均，我们可以使用[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)来解决这个问题。

_更多详情请参考[分片](https://karanpratapsingh.com/courses/system-design/sharding)和[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)。_

### 共同好友

对于共同好友功能，我们可以为每个用户构建一个社交图谱。图中的每个节点代表一个用户，有向边代表关注者和被关注者。之后，我们可以遍历用户的关注者来查找和推荐共同好友。这需要图数据库，如 [Neo4j](https://neo4j.com) 或 [ArangoDB](https://www.arangodb.com)。

这是一个相当简单的算法。为了提升推荐准确度，我们需要将使用机器学习的推荐模型纳入算法中。

### 指标和分析

记录分析数据和指标是我们的扩展需求之一。由于我们将使用 [Apache Kafka](https://kafka.apache.org) 发布各种事件，我们可以使用 [Apache Spark](https://spark.apache.org)（一个开源的统一大规模数据处理分析引擎）处理这些事件并运行数据分析。

### 缓存

在社交媒体应用中，使用缓存需要谨慎，因为用户期望获取最新数据。为了防止资源使用高峰，我们可以缓存前 20% 的推文。

为了进一步提高效率，我们可以为系统 API 添加分页功能。这对网络带宽有限的用户很有帮助，因为除非主动请求，否则不需要检索旧消息。

**应该使用哪种缓存淘汰策略？**

我们可以使用 [Redis](https://redis.io) 或 [Memcached](https://memcached.org) 等方案缓存 20% 的每日流量，但哪种缓存淘汰策略最适合？

[最近最少使用（LRU）](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>)对于我们的系统是一个不错的策略。在此策略中，我们优先丢弃最近最少使用的键。

**如何处理缓存未命中？**

每当发生缓存未命中时，服务器可以直接查询数据库，并用新条目更新缓存。

_更多详情请参考[缓存](https://karanpratapsingh.com/courses/system-design/caching)。_

### 媒体访问与存储

如我们所知，大部分存储空间将用于存储媒体文件，如图片、视频或其他文件。我们的媒体服务将同时处理用户媒体文件的访问和存储。

但我们在哪里可以大规模存储文件呢？[对象存储](https://karanpratapsingh.com/courses/system-design/storage#object-storage)正是我们需要的。对象存储将数据文件拆分为称为对象的片段，然后将这些对象存储在单个仓库中，该仓库可以分布在多个网络系统中。我们还可以使用分布式文件存储，如 [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs) 或 [GlusterFS](https://www.gluster.org)。

### 内容分发网络（CDN）

[内容分发网络（CDN）](https://karanpratapsingh.com/courses/system-design/content-delivery-network)提升了内容的可用性和冗余性，同时降低了带宽成本。通常，图片和视频等静态文件从 CDN 提供服务。我们可以使用 [Amazon CloudFront](https://aws.amazon.com/cloudfront) 或 [Cloudflare CDN](https://www.cloudflare.com/cdn)。

## 识别并解决瓶颈

![twitter-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/twitter-advanced-design.png)

让我们识别并解决设计中的瓶颈，如单点故障：

- "如果某个服务崩溃怎么办？"
- "如何在组件之间分配流量？"
- "如何减轻数据库的负载？"
- "如何提升缓存的可用性？"
- "如何使通知系统更健壮？"
- "如何降低媒体存储成本？"

为了使系统更具弹性，我们可以采取以下措施：

- 运行每个服务的多个实例。
- 在客户端、服务器、数据库和缓存服务器之间引入[负载均衡器](https://karanpratapsingh.com/courses/system-design/load-balancing)。
- 为数据库使用多个只读副本。
- 为分布式缓存使用多个实例和副本。
- 在分布式系统中实现精确一次投递和消息排序是有挑战的，我们可以使用专用的[消息代理](https://karanpratapsingh.com/courses/system-design/message-brokers)如 [Apache Kafka](https://kafka.apache.org) 或 [NATS](https://nats.io) 来使通知系统更加健壮。
- 我们可以为媒体服务添加媒体处理和压缩功能来压缩大文件，这将节省大量存储空间并降低成本。

# Netflix

让我们设计一个类似 [Netflix](https://netflix.com) 的视频流媒体服务，类似于 [Amazon Prime Video](https://www.primevideo.com)、[Disney Plus](https://www.disneyplus.com)、[Hulu](https://www.hulu.com)、[Youtube](https://youtube.com)、[Vimeo](https://vimeo.com) 等。

## 什么是 Netflix？

Netflix 是一种基于订阅的流媒体服务，允许其会员在联网设备上观看电视剧和电影。它可在 Web、iOS、Android、TV 等平台上使用。

## 需求

我们的系统应满足以下需求：

### 功能性需求

- 用户应能够流式播放和分享视频。
- 内容团队（或 YouTube 场景下的用户）应能够上传新视频（电影、电视剧集及其他内容）。
- 用户应能够通过标题或标签搜索视频。
- 用户应能够像 YouTube 一样对视频进行评论。

### 非功能性需求

- 高可用性，延迟最小化。
- 高可靠性，不应丢失任何上传内容。
- 系统应具备可扩展性和高效性。

### 扩展需求

- 特定内容应进行[地理封锁](https://en.wikipedia.org/wiki/Geo-blocking)（geo-blocking）。
- 从用户离开的位置恢复视频播放。
- 记录视频的指标和分析数据。

## 估算与约束

让我们从估算和约束开始。

_注意：务必与面试官确认任何关于规模或流量的假设。_

### 流量

这将是一个读密集型系统。假设我们有 10 亿总用户，2 亿日活跃用户（DAU），平均每个用户每天观看 5 个视频。这给我们带来每天 10 亿次视频观看。

$$
200 \space million \times 5 \space videos = 1 \space billion/day
$$

假设读写比为 `200:1`，每天约有 500 万个视频被上传。

$$
\frac{1}{200} \times 1 \space billion = 5 \space million/day
$$

**系统的每秒请求数（RPS）是多少？**

每天 10 亿请求折算为每秒约 12K 请求。

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### 存储

假设每个视频平均 100 MB，每天需要约 500 TB 的存储。

$$
5 \space million \times 100 \space MB = 500 \space TB/day
$$

10 年内，我们将需要惊人的 1,825 PB 的存储。

$$
500 \space TB \times 365 \space days \times 10 \space years = \sim 1,825 \space PB
$$

### 带宽

由于系统每天处理 500 TB 的入站数据，我们需要最低约 5.8 GB/s 的带宽。

$$
\frac{500 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 5.8 \space GB/second
$$

### 高层估算

以下是我们的高层估算：

| 类型 | 估算值 |
| ------------------------- | ----------- |
| 日活跃用户（DAU） | 2 亿 |
| 每秒请求数（RPS） | 12K/s |
| 存储（每天） | ~500 TB |
| 存储（10 年） | ~1,825 PB |
| 带宽 | ~5.8 GB/s |

## 数据模型设计

以下是反映我们需求的通用数据模型。

![netflix-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/netflix-datamodel.png)

我们有以下表：

**users**

此表包含用户信息，如 `name`、`email`、`dob` 及其他详情。

**videos**

顾名思义，此表存储视频及其属性，如 `title`、`streamURL`、`tags` 等。我们还会存储对应的 `userID`。

**tags**

此表简单地存储与视频关联的标签。

**views**

此表帮助我们存储视频收到的所有观看记录。

**comments**

此表存储视频收到的所有评论（类似 YouTube）。

### 应该使用哪种数据库？

虽然我们的数据模型看起来相当关系化，但不一定需要将所有数据存储在单个数据库中，因为这会限制可扩展性并很快成为瓶颈。

我们将数据拆分到不同的服务中，每个服务拥有特定表的所有权。然后可以使用关系型数据库如 [PostgreSQL](https://www.postgresql.org)，或分布式 NoSQL 数据库如 [Apache Cassandra](https://cassandra.apache.org/_/index.html)。

## API 设计

让我们为服务做一个基本的 API 设计：

### 上传视频

给定一个字节流，此 API 允许将视频上传到我们的服务。

```tsx
uploadVideo(title: string, description: string, data: Stream<byte>, tags?: string[]): boolean
```

**参数**

Title (`string`)：新视频的标题。

Description (`string`)：新视频的描述。

Data (`byte[]`)：视频数据的字节流。

Tags (`string[]`)：视频的标签_（可选）_。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 流式播放视频

此 API 允许用户以首选的编解码器和分辨率流式播放视频。

```tsx
streamVideo(videoID: UUID, codec: Enum<string>, resolution: Tuple<int>, offset?: int): VideoStream
```

**参数**

Video ID (`UUID`)：需要流式播放的视频 ID。

Codec (`Enum<string>`)：请求视频所需的[编解码器](https://en.wikipedia.org/wiki/Video_codec)，如 `h.265`、`h.264`、`VP9` 等。

Resolution (`Tuple<int>`)：请求视频的[分辨率](https://en.wikipedia.org/wiki/Display_resolution)。

Offset (`int`)：视频流的偏移量（以秒为单位），可从视频的任意位置开始播放_（可选）_。

**返回值**

Stream (`VideoStream`)：请求视频的数据流。

### 搜索视频

此 API 允许用户根据标题或标签搜索视频。

```tsx
searchVideo(query: string, nextPage?: string): Video[]
```

**参数**

Query (`string`)：用户的搜索查询。

Next Page (`string`)：下一页的令牌，可用于分页_（可选）_。

**返回值**

Videos (`Video[]`)：特定搜索查询可用的所有视频。

### 添加评论

此 API 允许用户对视频发表评论（类似 YouTube）。

```tsx
comment(videoID: UUID, comment: string): boolean
```

**参数**

VideoID (`UUID`)：用户想要评论的视频 ID。

Comment (`string`)：评论的文本内容。

**返回值**

Result (`boolean`)：表示操作是否成功。

## 高层设计

现在让我们进行系统的高层设计。

### 架构

我们将采用[微服务架构](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices)，因为它更容易水平扩展和解耦服务。每个服务将拥有自己的数据模型。让我们尝试将系统划分为一些核心服务。

**用户服务（User Service）**

此服务处理用户相关事务，如身份验证和用户信息。

**流媒体服务（Stream Service）**

流媒体服务处理视频流相关功能。

**搜索服务（Search Service）**

此服务负责处理搜索相关功能。稍后将单独详细讨论。

**媒体服务（Media Service）**

此服务处理视频的上传和处理。稍后将单独详细讨论。

**分析服务（Analytics Service）**

此服务用于指标和分析用例。

**服务间通信和服务发现怎么办？**

由于我们的架构基于微服务，服务之间也需要相互通信。通常 REST 或 HTTP 表现良好，但我们可以使用更轻量高效的 [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) 进一步提升性能。

[服务发现](https://karanpratapsingh.com/courses/system-design/service-discovery)是另一个需要考虑的问题。我们还可以使用服务网格来实现各服务之间可管理、可观测和安全的通信。

_注意：了解更多关于 [REST、GraphQL、gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) 及其对比。_

### 视频处理

![video-processing-pipeline](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/video-processing-pipeline.png)

视频处理涉及很多变量。例如，一段两小时的高端相机拍摄的原始 8K 素材，平均数据量可以轻松达到 4 TB，因此我们需要某种处理来降低存储和分发成本。

以下是内容团队（或 YouTube 场景下的用户）上传视频后，视频在[消息队列](https://karanpratapsingh.com/courses/system-design/message-queues)中排队等待处理时的处理流程。

让我们讨论它是如何工作的：

- **文件分块器（File Chunker）**

![file-chunking](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/file-chunking.png)

这是处理管道的第一步。文件分块是将文件拆分为称为块（chunk）的较小片段的过程。它可以帮助消除存储上重复数据的副本，并通过仅选择已更改的块来减少通过网络发送的数据量。

通常，视频文件可以基于时间戳拆分为等大小的块，但 Netflix 改为基于场景拆分块。这个细微的变化成为改善用户体验的重要因素，因为每当客户端从服务器请求一个块时，中断的可能性更低，因为会检索到一个完整的场景。

- **内容过滤器（Content Filter）**

此步骤检查视频是否符合平台的内容政策。对于 Netflix，这可以根据媒体的[内容分级](https://en.wikipedia.org/wiki/Motion_picture_content_rating_system)进行预审批；对于 YouTube，则会被严格执行。

整个过程由机器学习模型完成，执行版权、盗版和 NSFW（不适合工作场所内容）检查。如果发现问题，我们可以将任务推送到[死信队列（DLQ）](https://karanpratapsingh.com/courses/system-design/message-queues#dead-letter-queues)，由审核团队的人员进行进一步检查。

- **转码器（Transcoder）**

[转码](https://en.wikipedia.org/wiki/Transcoding)（Transcoding）是将原始数据解码为中间未压缩格式，然后编码为目标格式的过程。此过程使用不同的[编解码器](https://en.wikipedia.org/wiki/Video_codec)进行码率调整、图像降采样或媒体重新编码。

这会生成更小的文件和针对目标设备更优化的格式。可以使用独立解决方案如 [FFmpeg](https://ffmpeg.org) 或基于云的解决方案如 [AWS Elemental MediaConvert](https://aws.amazon.com/mediaconvert) 来实现此管道步骤。

- **质量转换（Quality Conversion）**

这是处理管道的最后一步。顾名思义，此步骤将上一步转码后的媒体转换为不同的分辨率，如 4K、1440p、1080p、720p 等。

它允许我们根据用户请求获取所需质量的视频。媒体文件处理完成后，会上传到分布式文件存储如 [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs)、[GlusterFS](https://www.gluster.org)，或[对象存储](https://karanpratapsingh.com/courses/system-design/storage#object-storage)如 [Amazon S3](https://aws.amazon.com/s3)，以便在流式播放时检索。

_注意：我们可以在管道中添加额外步骤，如字幕和缩略图的生成。_

**为什么使用消息队列？**

将视频处理作为长时间运行的任务并使用[消息队列](https://karanpratapsingh.com/courses/system-design/message-queues)更为合理。它还将视频处理管道与上传功能解耦。我们可以使用 [Amazon SQS](https://aws.amazon.com/sqs) 或 [RabbitMQ](https://www.rabbitmq.com) 来支持此功能。

### 视频流式播放

从客户端和服务端的角度来看，视频流式播放都是一项具有挑战性的任务。而且，不同用户的互联网连接速度差异很大。为确保用户不会重复获取相同的内容，我们可以使用[内容分发网络（CDN）](https://karanpratapsingh.com/courses/system-design/content-delivery-network)。

Netflix 通过其 [Open Connect](https://openconnect.netflix.com) 项目更进一步。在此方案中，他们与数千家互联网服务提供商（ISP）合作，将流量本地化并更高效地分发内容。

**Netflix 的 Open Connect 与传统 CDN 有什么区别？**

Netflix Open Connect 是一个专门构建的[内容分发网络（CDN）](https://karanpratapsingh.com/courses/system-design/content-delivery-network)，负责提供 Netflix 的视频流量。全球约 95% 的流量通过 Open Connect 与客户用于访问互联网的 ISP 之间的直接连接来分发。

目前，他们在全球超过 1000 个不同位置部署了 Open Connect Appliances (OCA)。如果出现问题，OCA 可以进行故障转移，流量可以重新路由到 Netflix 服务器。

此外，我们可以使用[自适应码率流](https://en.wikipedia.org/wiki/Adaptive_bitrate_streaming)（Adaptive Bitrate Streaming）协议，如 [HTTP Live Streaming (HLS)](https://en.wikipedia.org/wiki/HTTP_Live_Streaming)，它专为可靠性设计，通过优化播放以适应可用的连接速度来动态适应网络条件。

最后，对于从用户离开的位置恢复播放（属于我们的扩展需求），我们可以简单地使用存储在 `views` 表中的 `offset` 属性来检索特定时间戳处的场景块，并为用户恢复播放。

### 搜索

有时传统的 DBMS 性能不够好，我们需要一种能够快速、近实时地存储、搜索和分析大量数据，并在毫秒级返回结果的方案。[Elasticsearch](https://www.elastic.co) 可以帮助我们实现这一点。

[Elasticsearch](https://www.elastic.co) 是一个分布式、免费且开源的搜索和分析引擎，适用于所有类型的数据，包括文本、数值、地理空间、结构化和非结构化数据。它构建在 [Apache Lucene](https://lucene.apache.org) 之上。

**如何识别热门内容？**

热门内容功能将基于搜索功能构建。我们可以缓存过去 `N` 秒内最频繁搜索的查询，并每 `M` 秒使用某种批处理任务机制更新它们。

### 分享

内容分享是任何平台的重要组成部分。为此，我们可以准备某种 URL 短链接服务来为用户生成短 URL 用于分享。

_更多详情请参考 [URL 短链接服务](https://karanpratapsingh.com/courses/system-design/url-shortener)系统设计。_

## 详细设计

是时候详细讨论我们的设计决策了。

### 数据分区

为了水平扩展数据库，我们需要对数据进行分区。水平分区（即[分片](https://karanpratapsingh.com/courses/system-design/sharding)）是一个良好的第一步。我们可以使用以下分区方案：

- 基于哈希的分区
- 基于列表的分区
- 基于范围的分区
- 组合分区

上述方案仍可能导致数据和负载分布不均，我们可以使用[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)来解决这个问题。

_更多详情请参考[分片](https://karanpratapsingh.com/courses/system-design/sharding)和[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)。_

### 地理封锁

Netflix 和 YouTube 等平台使用[地理封锁](https://en.wikipedia.org/wiki/Geo-blocking)来限制特定地理区域或国家的内容访问。这主要是因为 Netflix 在与制作和发行公司签约时需要遵守法律分发条款。对于 YouTube，这将由用户在发布内容时控制。

我们可以通过用户的 [IP](https://karanpratapsingh.com/courses/system-design/ip) 或其个人资料中的区域设置来确定用户位置，然后使用支持地理限制功能的 [Amazon CloudFront](https://aws.amazon.com/cloudfront) 或 [Amazon Route53](https://aws.amazon.com/route53) 的[地理位置路由策略](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html)来限制内容，如果内容在特定区域或国家不可用，则将用户重新路由到错误页面。

### 推荐

Netflix 使用机器学习模型，利用用户的观看历史来预测用户可能想看的下一个内容，可以使用[协同过滤](https://en.wikipedia.org/wiki/Collaborative_filtering)（Collaborative Filtering）等算法。

然而，Netflix（和 YouTube 一样）使用自己的算法，称为 Netflix 推荐引擎，它可以跟踪多个数据点，如：

- 用户个人资料信息，如年龄、性别和位置。
- 用户的浏览和滚动行为。
- 用户观看某个标题的时间和日期。
- 用于流式播放内容的设备。
- 搜索次数和搜索词。

_更多详情请参考 [Netflix 推荐研究](https://research.netflix.com/research-area/recommendations)。_

### 指标和分析

记录分析数据和指标是我们的扩展需求之一。我们可以从不同服务捕获数据，并使用 [Apache Spark](https://spark.apache.org)（一个开源的统一大规模数据处理分析引擎）运行数据分析。此外，我们可以在 views 表中存储关键元数据以增加数据点。

### 缓存

在流媒体平台中，缓存非常重要。我们需要能够尽可能多地缓存静态媒体内容以改善用户体验。我们可以使用 [Redis](https://redis.io) 或 [Memcached](https://memcached.org) 等方案，但哪种缓存淘汰策略最适合我们的需求？

**应该使用哪种缓存淘汰策略？**

[最近最少使用（LRU）](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>)对于我们的系统是一个不错的策略。在此策略中，我们优先丢弃最近最少使用的键。

**如何处理缓存未命中？**

每当发生缓存未命中时，服务器可以直接查询数据库，并用新条目更新缓存。

_更多详情请参考[缓存](https://karanpratapsingh.com/courses/system-design/caching)。_

### 媒体流和存储

由于大部分存储空间将用于存储缩略图和视频等媒体文件，根据之前的讨论，媒体服务将同时处理媒体文件的上传和处理。

我们将使用分布式文件存储如 [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs)、[GlusterFS](https://www.gluster.org)，或[对象存储](https://karanpratapsingh.com/courses/system-design/storage#object-storage)如 [Amazon S3](https://aws.amazon.com/s3) 来存储和流式传输内容。

### 内容分发网络（CDN）

[内容分发网络（CDN）](https://karanpratapsingh.com/courses/system-design/content-delivery-network)提升了内容的可用性和冗余性，同时降低了带宽成本。通常，图片和视频等静态文件从 CDN 提供服务。我们可以使用 [Amazon CloudFront](https://aws.amazon.com/cloudfront) 或 [Cloudflare CDN](https://www.cloudflare.com/cdn)。

## 识别并解决瓶颈

![netflix-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/netflix-advanced-design.png)

让我们识别并解决设计中的瓶颈，如单点故障：

- "如果某个服务崩溃怎么办？"
- "如何在组件之间分配流量？"
- "如何减轻数据库的负载？"
- "如何提升缓存的可用性？"

为了使系统更具弹性，我们可以采取以下措施：

- 运行每个服务的多个实例。
- 在客户端、服务器、数据库和缓存服务器之间引入[负载均衡器](https://karanpratapsingh.com/courses/system-design/load-balancing)。
- 为数据库使用多个只读副本。
- 为分布式缓存使用多个实例和副本。

# Uber

让我们设计一个类似 [Uber](https://uber.com) 的网约车服务，类似于 [Lyft](https://www.lyft.com)、[OLA Cabs](https://www.olacabs.com) 等。

## 什么是 Uber？

Uber 是一家出行服务提供商，允许用户预约乘车，由司机以类似出租车的方式提供运输服务。它可在 Web 和移动平台（如 Android 和 iOS）上使用。

## 需求

我们的系统应满足以下需求：

### 功能性需求

我们将为两类用户设计系统：乘客和司机。

**乘客**

- 乘客应能够看到附近所有出租车及其预计到达时间和价格信息。
- 乘客应能够预约出租车到目的地。
- 乘客应能够看到司机的位置。

**司机**

- 司机应能够接受或拒绝乘客的乘车请求。
- 一旦司机接受乘车请求，应能看到乘客的上车位置。
- 司机应能够在到达目的地时将行程标记为完成。

### 非功能性需求

- 高可靠性。
- 高可用性，延迟最小化。
- 系统应具备可扩展性和高效性。

### 扩展需求

- 乘客可以在行程结束后对行程进行评价。
- 支付处理。
- 指标和分析。

## 估算与约束

让我们从估算和约束开始。

_注意：务必与面试官确认任何关于规模或流量的假设。_

### 流量

假设我们有 1 亿日活跃用户（DAU），100 万司机，平台平均每天完成 1000 万次行程。

如果平均每个用户执行 10 个操作（如查看可用车辆、票价、预约乘车等），我们每天需要处理 10 亿个请求。

$$
100 \space million \times 10 \space actions = 1 \space billion/day
$$

**系统的每秒请求数（RPS）是多少？**

每天 10 亿请求折算为每秒约 12K 请求。

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### 存储

假设每条消息平均 400 字节，每天需要约 400 GB 的数据库存储。

$$
1 \space billion \times 400 \space bytes = \sim 400 \space GB/day
$$

10 年内，我们将需要约 1.4 PB 的存储。

$$
400 \space GB \times 10 \space years \times 365 \space days = \sim 1.4 \space PB
$$

### 带宽

由于系统每天处理 400 GB 的入站数据，我们需要最低约 5 MB/s 的带宽。

$$
\frac{400 \space GB}{(24 \space hrs \times 3600 \space seconds)} = \sim 5 \space MB/second
$$

### 高层估算

以下是我们的高层估算：

| 类型 | 估算值 |
| ------------------------- | ----------- |
| 日活跃用户（DAU） | 1 亿 |
| 每秒请求数（RPS） | 12K/s |
| 存储（每天） | ~400 GB |
| 存储（10 年） | ~1.4 PB |
| 带宽 | ~5 MB/s |

## 数据模型设计

以下是反映我们需求的通用数据模型。

![uber-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-datamodel.png)

我们有以下表：

**customers**

此表包含乘客信息，如 `name`、`email` 及其他详情。

**drivers**

此表包含司机信息，如 `name`、`email`、`dob` 及其他详情。

**trips**

此表代表乘客的行程，存储 `source`（出发地）、`destination`（目的地）和行程 `status`（状态）等数据。

**cabs**

此表存储出租车的数据，如车辆注册号和类型（如 Uber Go、Uber XL 等）。

**ratings**

顾名思义，此表存储行程的 `rating`（评分）和 `feedback`（反馈）。

**payments**

payments 表包含与支付相关的数据及对应的 `tripID`。

### 应该使用哪种数据库？

虽然我们的数据模型看起来相当关系化，但不一定需要将所有数据存储在单个数据库中，因为这会限制可扩展性并很快成为瓶颈。

我们将数据拆分到不同的服务中，每个服务拥有特定表的所有权。然后可以使用关系型数据库如 [PostgreSQL](https://www.postgresql.org)，或分布式 NoSQL 数据库如 [Apache Cassandra](https://cassandra.apache.org/_/index.html)。

## API 设计

让我们为服务做一个基本的 API 设计：

### 请求乘车

通过此 API，乘客可以请求乘车。

```tsx
requestRide(customerID: UUID, source: Tuple<float>, destination: Tuple<float>, cabType: Enum<string>, paymentMethod: Enum<string>): Ride
```

**参数**

Customer ID (`UUID`)：乘客的 ID。

Source (`Tuple<float>`)：包含行程起始位置经纬度的元组。

Destination (`Tuple<float>`)：包含行程目的地经纬度的元组。

**返回值**

Result (`Ride`)：行程的关联乘车信息。

### 取消乘车

此 API 允许乘客取消乘车。

```tsx
cancelRide(customerID: UUID, reason?: string): boolean
```

**参数**

Customer ID (`UUID`)：乘客的 ID。

Reason (`UUID`)：取消乘车的原因_（可选）_。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 接受或拒绝乘车

此 API 允许司机接受或拒绝行程。

```tsx
acceptRide(driverID: UUID, rideID: UUID): boolean
denyRide(driverID: UUID, rideID: UUID): boolean
```

**参数**

Driver ID (`UUID`)：司机的 ID。

Ride ID (`UUID`)：乘客请求的乘车 ID。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 开始或结束行程

使用此 API，司机可以开始和结束行程。

```tsx
startTrip(driverID: UUID, tripID: UUID): boolean
endTrip(driverID: UUID, tripID: UUID): boolean
```

**参数**

Driver ID (`UUID`)：司机的 ID。

Trip ID (`UUID`)：请求的行程 ID。

**返回值**

Result (`boolean`)：表示操作是否成功。

### 评价行程

此 API 允许乘客对行程进行评价。

```tsx
rateTrip(customerID: UUID, tripID: UUID, rating: int, feedback?: string): boolean
```

**参数**

Customer ID (`UUID`)：乘客的 ID。

Trip ID (`UUID`)：已完成行程的 ID。

Rating (`int`)：行程的评分。

Feedback (`string`)：乘客对行程的反馈_（可选）_。

**返回值**

Result (`boolean`)：表示操作是否成功。

## 高层设计

现在让我们进行系统的高层设计。

### 架构

我们将采用[微服务架构](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices)，因为它更容易水平扩展和解耦服务。每个服务将拥有自己的数据模型。让我们尝试将系统划分为一些核心服务。

**乘客服务（Customer Service）**

此服务处理乘客相关事务，如身份验证和乘客信息。

**司机服务（Driver Service）**

此服务处理司机相关事务，如身份验证和司机信息。

**乘车服务（Ride Service）**

此服务负责乘车匹配和四叉树聚合。稍后将单独详细讨论。

**行程服务（Trip Service）**

此服务处理系统中与行程相关的功能。

**支付服务（Payment Service）**

此服务负责处理系统中的支付。

**通知服务（Notification Service）**

此服务只负责向用户发送推送通知。稍后将单独详细讨论。

**分析服务（Analytics Service）**

此服务用于指标和分析用例。

**服务间通信和服务发现怎么办？**

由于我们的架构基于微服务，服务之间也需要相互通信。通常 REST 或 HTTP 表现良好，但我们可以使用更轻量高效的 [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) 进一步提升性能。

[服务发现](https://karanpratapsingh.com/courses/system-design/service-discovery)是另一个需要考虑的问题。我们还可以使用服务网格来实现各服务之间可管理、可观测和安全的通信。

_注意：了解更多关于 [REST、GraphQL、gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) 及其对比。_

### 服务预期工作流程

以下是服务的预期工作方式：

![uber-working](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-working.png)

1. 乘客通过指定出发地、目的地、车型、支付方式等请求乘车。
2. 乘车服务注册此请求，查找附近的司机并计算预计到达时间（ETA）。
3. 请求随后广播给附近的司机，由他们接受或拒绝。
4. 如果司机接受，乘客在等待接驾时会收到司机的实时位置和预计到达时间通知。
5. 乘客上车，司机可以开始行程。
6. 到达目的地后，司机将行程标记为完成并收取费用。
7. 支付完成后，乘客可以选择对行程留下评分和反馈。

### 位置追踪

如何高效地从客户端（乘客和司机）向后端发送和接收实时位置数据？我们有两种不同的选择：

**拉模型**

客户端可以定期向服务器发送 HTTP 请求，报告当前位置并接收 ETA 和价格信息。这可以通过[长轮询](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#long-polling)实现。

**推模型**

客户端与服务器建立长连接，一旦有新数据可用就会推送给客户端。我们可以使用 [WebSocket](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) 或[服务器发送事件（SSE）](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse)来实现。

拉模型方案不具备可扩展性，因为它会在服务器上产生不必要的请求开销，且大多数时候响应为空，浪费资源。为了最小化延迟，使用带有 [WebSocket](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) 的推模型是更好的选择，因为一旦数据可用就可以无延迟地推送给客户端（前提是与客户端的连接保持打开）。此外，WebSocket 提供全双工通信，不像[服务器发送事件（SSE）](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse)只支持单向通信。

另外，客户端应用应具备某种后台任务机制，以便在应用处于后台时继续 ping GPS 位置。

_注意：了解更多关于[长轮询、WebSocket、服务器发送事件（SSE）](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events)。_

### 乘车匹配

我们需要一种高效存储和查询附近司机的方式。让我们探索可以纳入设计的不同方案。

**SQL**

我们已经有乘客的经纬度信息，使用 [PostgreSQL](https://www.postgresql.org) 和 [MySQL](https://www.mysql.com) 等数据库，我们可以执行查询来查找给定经纬度 (X, Y) 在半径 (R) 内的附近司机位置。

```sql
SELECT * FROM locations WHERE lat BETWEEN X-R AND X+R AND long BETWEEN Y-R AND Y+R
```

然而，这不具备可扩展性，在大数据集上执行此查询会非常慢。

**Geohashing**

[Geohashing](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#geohashing) 是一种[地理编码](https://en.wikipedia.org/wiki/Address_geocoding)方法，用于将经纬度等地理坐标编码为短的字母数字字符串。它由 [Gustavo Niemeyer](https://twitter.com/gniemeyer) 于 2008 年创建。

Geohash 是一种层次化的空间索引，使用 Base-32 字母编码。Geohash 中的第一个字符将初始位置标识为 32 个单元格之一。该单元格还包含 32 个单元格。这意味着为了表示一个点，世界被递归地划分为越来越小的单元格，每增加一个位直到达到所需的精度。精度因子也决定了单元格的大小。

![geohashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/geohashing.png)

例如，旧金山的坐标 `37.7564, -122.4016` 可以用 geohash 表示为 `9q8yy9mf`。

现在，使用乘客的 geohash，我们可以通过简单地与司机的 geohash 进行比较来确定最近的可用司机。为了获得更好的性能，我们将在内存中索引和存储司机的 geohash 以便更快地检索。

**四叉树（Quadtree）**

[四叉树](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#quadtrees)是一种树形数据结构，其中每个内部节点恰好有四个子节点。它们通常用于将二维空间递归地细分为四个象限或区域来进行分区。每个子节点或叶节点存储空间信息。四叉树是[八叉树](https://en.wikipedia.org/wiki/Octree)（用于三维空间分区）的二维版本。

![quadtree](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree.png)

四叉树使我们能够在二维范围内高效搜索点，这些点定义为经纬度坐标或笛卡尔 (x, y) 坐标。

我们可以通过仅在超过某个阈值后才细分节点来节省进一步的计算。

![quadtree-subdivision](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree-subdivision.png)

[四叉树](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#quadtrees)非常适合我们的用例，每次从司机收到新的位置更新时，我们都可以更新四叉树。为了减轻四叉树服务器的负载，我们可以使用内存数据存储如 [Redis](https://redis.io) 来缓存最新更新。并且通过应用映射算法如[希尔伯特曲线](https://en.wikipedia.org/wiki/Hilbert_curve)，我们可以执行高效的范围查询来为乘客查找附近的司机。

**竞态条件怎么办？**

当大量乘客同时请求乘车时，竞态条件（race condition）很容易发生。为避免这种情况，我们可以将乘车匹配逻辑包装在[互斥锁（Mutex）](<https://en.wikipedia.org/wiki/Lock_(computer_science)>)中以避免任何竞态条件。此外，每个操作都应该是事务性的。

_更多详情请参考[事务](https://karanpratapsingh.com/courses/system-design/transactions)和[分布式事务](https://karanpratapsingh.com/courses/system-design/distributed-transactions)。_

**如何找到最佳的附近司机？**

从四叉树服务器获取附近司机列表后，我们可以根据平均评分、相关性、过往乘客反馈等参数进行某种排名。这将允许我们优先向最佳可用司机广播通知。

**应对高需求**

在高需求场景中，我们可以使用动态定价（Surge Pricing）的概念。动态定价是一种临时提高价格以应对需求增加和供应有限的动态定价方法。这个加价可以添加到行程的基本价格上。

_更多详情，了解 Uber 的[动态定价如何运作](https://www.uber.com/us/en/drive/driver-app/how-surge-works)。_

### 支付

大规模处理支付具有挑战性。为简化系统，我们可以使用第三方支付处理器如 [Stripe](https://stripe.com) 或 [PayPal](https://www.paypal.com)。支付完成后，支付处理器会将用户重定向回我们的应用，我们可以设置 [webhook](https://en.wikipedia.org/wiki/Webhook) 来捕获所有与支付相关的数据。

### 通知

推送通知将是我们平台不可或缺的部分。我们可以使用消息队列或消息代理如 [Apache Kafka](https://kafka.apache.org)，结合通知服务将请求分发到 [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) 或 [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications)，由它们处理向用户设备推送通知。

_更多详情请参考 [WhatsApp](https://karanpratapsingh.com/courses/system-design/whatsapp#notifications) 系统设计中对推送通知的详细讨论。_

## 详细设计

是时候详细讨论我们的设计决策了。

### 数据分区

为了水平扩展数据库，我们需要对数据进行分区。水平分区（即[分片](https://karanpratapsingh.com/courses/system-design/sharding)）是一个良好的第一步。我们可以基于现有的[分区方案](https://karanpratapsingh.com/courses/system-design/sharding#partitioning-criteria)或区域进行分片。如果我们使用邮政编码等将位置划分为区域，可以有效地将给定区域的所有数据存储在固定节点上。但这仍可能导致数据和负载分布不均，我们可以使用[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)来解决。

_更多详情请参考[分片](https://karanpratapsingh.com/courses/system-design/sharding)和[一致性哈希](https://karanpratapsingh.com/courses/system-design/consistent-hashing)。_

### 指标和分析

记录分析数据和指标是我们的扩展需求之一。我们可以从不同服务捕获数据，并使用 [Apache Spark](https://spark.apache.org)（一个开源的统一大规模数据处理分析引擎）运行数据分析。此外，我们可以在 views 表中存储关键元数据以增加数据点。

### 缓存

在基于位置服务的平台中，缓存非常重要。我们需要能够缓存乘客和司机的最近位置以实现快速检索。我们可以使用 [Redis](https://redis.io) 或 [Memcached](https://memcached.org) 等方案，但哪种缓存淘汰策略最适合我们的需求？

**应该使用哪种缓存淘汰策略？**

[最近最少使用（LRU）](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>)对于我们的系统是一个不错的策略。在此策略中，我们优先丢弃最近最少使用的键。

**如何处理缓存未命中？**

每当发生缓存未命中时，服务器可以直接查询数据库，并用新条目更新缓存。

_更多详情请参考[缓存](https://karanpratapsingh.com/courses/system-design/caching)。_

## 识别并解决瓶颈

![uber-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-advanced-design.png)

让我们识别并解决设计中的瓶颈，如单点故障：

- "如果某个服务崩溃怎么办？"
- "如何在组件之间分配流量？"
- "如何减轻数据库的负载？"
- "如何提升缓存的可用性？"
- "如何使通知系统更健壮？"

为了使系统更具弹性，我们可以采取以下措施：

- 运行每个服务的多个实例。
- 在客户端、服务器、数据库和缓存服务器之间引入[负载均衡器](https://karanpratapsingh.com/courses/system-design/load-balancing)。
- 为数据库使用多个只读副本。
- 为分布式缓存使用多个实例和副本。
- 在分布式系统中实现精确一次投递和消息排序是有挑战的，我们可以使用专用的[消息代理](https://karanpratapsingh.com/courses/system-design/message-brokers)如 [Apache Kafka](https://kafka.apache.org) 或 [NATS](https://nats.io) 来使通知系统更加健壮。

# 下一步

恭喜，你已经完成了本课程！

现在你已经了解了系统设计的基础知识，以下是一些额外的资源：

- [Distributed Systems](https://www.youtube.com/watch?v=UEAMfLPZZhE&list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB)（Dr. Martin Kleppmann）
- [System Design Interview: An Insider's Guide](https://www.amazon.in/System-Design-Interview-insiders-Second/dp/B08CMF2CQF)
- [Microservices](https://microservices.io)（Chris Richardson）
- [Serverless computing](https://en.wikipedia.org/wiki/Serverless_computing)
- [Kubernetes](https://kubernetes.io)

同时也建议积极关注各公司的工程博客，了解我们在课程中学到的知识如何在实践中大规模应用：

- [Microsoft Engineering](https://engineering.microsoft.com)
- [Google Research Blog](http://googleresearch.blogspot.com)
- [Netflix Tech Blog](http://techblog.netflix.com)
- [AWS Blog](https://aws.amazon.com/blogs/aws)
- [Facebook Engineering](https://www.facebook.com/Engineering)
- [Uber Engineering Blog](http://eng.uber.com)
- [Airbnb Engineering](http://nerds.airbnb.com)
- [GitHub Engineering Blog](https://github.blog/category/engineering)
- [Intel Software Blog](https://software.intel.com/en-us/blogs)
- [LinkedIn Engineering](http://engineering.linkedin.com/blog)
- [Paypal Developer Blog](https://medium.com/paypal-engineering)
- [Twitter Engineering](https://blog.twitter.com/engineering)

最后但同样重要的是，在公司中主动参与新项目，向资深工程师和架构师学习，以进一步提升你的系统设计技能。

希望本课程为你带来了很好的学习体验。非常期待收到你的反馈。

祝你在未来的学习中一切顺利！

# 参考资料

以下是创建本课程时参考的资源。

- [Cloudflare learning center](https://www.cloudflare.com/learning)
- [IBM Blogs](https://www.ibm.com/blogs)
- [Fastly Blogs](https://www.fastly.com/blog)
- [NS1 Blogs](https://ns1.com/blog)
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview)
- [Grokking Microservices Design Patterns](https://www.designgurus.io/course/grokking-microservices-design-patterns)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [AWS Blogs](https://aws.amazon.com/blogs)
- [Architecture Patterns by Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns)
- [Martin Fowler](https://martinfowler.com)
- [PagerDuty resources](https://www.pagerduty.com/resources)
- [VMWare Blogs](https://blogs.vmware.com/learning)

_所有图表均使用 [Excalidraw](https://excalidraw.com) 制作，可在[此处](https://github.com/karanpratapsingh/system-design/tree/main/diagrams)获取。_

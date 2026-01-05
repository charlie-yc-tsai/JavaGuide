---
title: RPC基礎知識總結
category: 分佈式
tag:
  - rpc
---

這篇文章會簡單介紹一下 RPC 相關的基礎概念。

## RPC 是什麼?

**RPC（Remote Procedure Call）** 即遠程過程調用，通過名字我們就能看出 RPC 關注的是遠程調用而非本地調用。

**爲什麼要 RPC ？** 因爲，兩個不同的服務器上的服務提供的方法不在一個內存空間，所以，需要通過網絡編程才能傳遞方法調用所需要的參數。並且，方法調用的結果也需要通過網絡編程來接收。但是，如果我們自己手動網絡編程來實現這個調用過程的話工作量是非常大的，因爲，我們需要考慮底層傳輸方式（TCP 還是 UDP）、序列化方式等等方面。

**RPC 能幫助我們做什麼呢？** 簡單來說，通過 RPC 可以幫助我們調用遠程計算機上某個服務的方法，這個過程就像調用本地方法一樣簡單。並且！我們不需要了解底層網絡編程的具體細節。

舉個例子：兩個不同的服務 A、B 部署在兩臺不同的機器上，服務 A 如果想要調用服務 B 中的某個方法的話就可以通過 RPC 來做。

一言蔽之：**RPC 的出現就是爲了讓你調用遠程方法像調用本地方法一樣簡單。**

## RPC 的原理是什麼?

爲了能夠幫助小夥伴們理解 RPC 原理，我們可以將整個 RPC 的 核心功能看作是下面 👇 5 個部分實現的：

1. **客戶端（服務消費端）**：調用遠程方法的一端。
1. **客戶端 Stub（樁）**：這其實就是一代理類。代理類主要做的事情很簡單，就是把你調用方法、類、方法參數等信息傳遞到服務端。
1. **網絡傳輸**：網絡傳輸就是你要把你調用的方法的信息比如說參數啊這些東西傳輸到服務端，然後服務端執行完之後再把返回結果通過網絡傳輸給你傳輸回來。網絡傳輸的實現方式有很多種比如最基本的 Socket 或者性能以及封裝更加優秀的 Netty（推薦）。
1. **服務端 Stub（樁）**：這個樁就不是代理類了。我覺得理解爲樁實際不太好，大家注意一下就好。這裏的服務端 Stub 實際指的就是接收到客戶端執行方法的請求後，去執行對應的方法然後返回結果給客戶端的類。
1. **服務端（服務提供端）**：提供遠程方法的一端。

具體原理圖如下，後面我會串起來將整個 RPC 的過程給大家說一下。

![RPC原理圖](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/37345851.jpg)

1. 服務消費端（client）以本地調用的方式調用遠程服務；
1. 客戶端 Stub（client stub） 接收到調用後負責將方法、參數等組裝成能夠進行網絡傳輸的消息體（序列化）：`RpcRequest`；
1. 客戶端 Stub（client stub） 找到遠程服務的地址，並將消息發送到服務提供端；
1. 服務端 Stub（樁）收到消息將消息反序列化爲 Java 對象: `RpcRequest`；
1. 服務端 Stub（樁）根據`RpcRequest`中的類、方法、方法參數等信息調用本地的方法；
1. 服務端 Stub（樁）得到方法執行結果並將組裝成能夠進行網絡傳輸的消息體：`RpcResponse`（序列化）發送至消費方；
1. 客戶端 Stub（client stub）接收到消息並將消息反序列化爲 Java 對象:`RpcResponse` ，這樣也就得到了最終結果。over!

相信小夥伴們看完上面的講解之後，已經瞭解了 RPC 的原理。

雖然篇幅不多，但是基本把 RPC 框架的核心原理講清楚了！另外，對於上面的技術細節，我會在後面的章節介紹到。

**最後，對於 RPC 的原理，希望小夥伴不單單要理解，還要能夠自己畫出來並且能夠給別人講出來。因爲，在面試中這個問題在面試官問到 RPC 相關內容的時候基本都會碰到。**

## 有哪些常見的 RPC 框架？

我們這裏說的 RPC 框架指的是可以讓客戶端直接調用服務端方法，就像調用本地方法一樣簡單的框架，比如我下面介紹的 Dubbo、Motan、gRPC 這些。 如果需要和 HTTP 協議打交道，解析和封裝 HTTP 請求和響應。這類框架並不能算是“RPC 框架”，比如 Feign。

### Dubbo

![](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/image-20220716111053081.png)

Apache Dubbo 是一款微服務框架，爲大規模微服務實踐提供高性能 RPC 通信、流量治理、可觀測性等解決方案，
涵蓋 Java、Golang 等多種語言 SDK 實現。

Dubbo 提供了從服務定義、服務發現、服務通信到流量管控等幾乎所有的服務治理能力，支持 Triple 協議（基於 HTTP/2 之上定義的下一代 RPC 通信協議）、應用級服務發現、Dubbo Mesh （Dubbo3 賦予了很多雲原生友好的新特性）等特性。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/image-20220716111545343.png)

Dubbo 是由阿里開源，後來加入了 Apache 。正是由於 Dubbo 的出現，才使得越來越多的公司開始使用以及接受分佈式架構。

Dubbo 算的是比較優秀的國產開源項目了，它的源碼也是非常值得學習和閱讀的！

- GitHub：[https://github.com/apache/incubator-dubbo](https://github.com/apache/incubator-dubbo "https://github.com/apache/incubator-dubbo")
- 官網：<https://dubbo.apache.org/zh/>

### Motan

Motan 是新浪微博開源的一款 RPC 框架，據說在新浪微博正支撐着千億次調用。不過筆者倒是很少看到有公司使用，而且網上的資料也比較少。

很多人喜歡拿 Motan 和 Dubbo 作比較，畢竟都是國內大公司開源的。筆者在查閱了很多資料，以及簡單查看了其源碼之後發現：**Motan 更像是一個精簡版的 Dubbo，可能是借鑑了 Dubbo 的思想，Motan 的設計更加精簡，功能更加純粹。**

不過，我不推薦你在實際項目中使用 Motan。如果你要是公司實際使用的話，還是推薦 Dubbo ，其社區活躍度以及生態都要好很多。

- 從 Motan 看 RPC 框架設計：[http://kriszhang.com/motan-rpc-impl/](http://kriszhang.com/motan-rpc-impl/ "http://kriszhang.com/motan-rpc-impl/")
- Motan 中文文檔：[https://github.com/weibocom/motan/wiki/zh_overview](https://github.com/weibocom/motan/wiki/zh_overview "https://github.com/weibocom/motan/wiki/zh_overview")

### gRPC

![](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/2843b10d-0c2f-4b7e-9c3e-ea4466792a8b.png)

gRPC 是 Google 開源的一個高性能、通用的開源 RPC 框架。其由主要面向移動應用開發並基於 HTTP/2 協議標準而設計（支持雙向流、消息頭壓縮等功能，更加節省帶寬），基於 ProtoBuf 序列化協議開發，並且支持衆多開發語言。

**何謂 ProtoBuf？** [ProtoBuf（ Protocol Buffer）](https://github.com/protocolbuffers/protobuf) 是一種更加靈活、高效的數據格式，可用於通訊協議、數據存儲等領域，基本支持所有主流編程語言且與平臺無關。不過，通過 ProtoBuf 定義接口和數據類型還挺繁瑣的，這是一個小問題。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/image-20220716104304033.png)

不得不說，gRPC 的通信層的設計還是非常優秀的，[Dubbo-go 3.0](https://dubbogo.github.io/) 的通信層改進主要借鑑了 gRPC。

不過，gRPC 的設計導致其幾乎沒有服務治理能力。如果你想要解決這個問題的話，就需要依賴其他組件比如騰訊的 PolarisMesh（北極星）了。

- GitHub：[https://github.com/grpc/grpc](https://github.com/grpc/grpc "https://github.com/grpc/grpc")
- 官網：[https://grpc.io/](https://grpc.io/ "https://grpc.io/")

### Thrift

Apache Thrift 是 Facebook 開源的跨語言的 RPC 通信框架，目前已經捐獻給 Apache 基金會管理，由於其跨語言特性和出色的性能，在很多互聯網公司得到應用，有能力的公司甚至會基於 thrift 研發一套分佈式服務框架，增加諸如服務註冊、服務發現等功能。

`Thrift`支持多種不同的**編程語言**，包括`C++`、`Java`、`Python`、`PHP`、`Ruby`等（相比於 gRPC 支持的語言更多 ）。

- 官網：[https://thrift.apache.org/](https://thrift.apache.org/ "https://thrift.apache.org/")
- Thrift 簡單介紹：[https://www.jianshu.com/p/8f25d057a5a9](https://www.jianshu.com/p/8f25d057a5a9 "https://www.jianshu.com/p/8f25d057a5a9")

### 總結

gRPC 和 Thrift 雖然支持跨語言的 RPC 調用，但是它們只提供了最基本的 RPC 框架功能，缺乏一系列配套的服務化組件和服務治理功能的支撐。

Dubbo 不論是從功能完善程度、生態系統還是社區活躍度來說都是最優秀的。而且，Dubbo 在國內有很多成功的案例比如噹噹網、滴滴等等，是一款經得起生產考驗的成熟穩定的 RPC 框架。最重要的是你還能找到非常多的 Dubbo 參考資料，學習成本相對也較低。

下圖展示了 Dubbo 的生態系統。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/eee98ff2-8e06-4628-a42b-d30ffcd2831e.png)

Dubbo 也是 Spring Cloud Alibaba 裏面的一個組件。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/0d195dae-72bc-4956-8451-3eaf6dd11cbd.png)

但是，Dubbo 和 Motan 主要是給 Java 語言使用。雖然，Dubbo 和 Motan 目前也能兼容部分語言，但是不太推薦。如果需要跨多種語言調用的話，可以考慮使用 gRPC。

綜上，如果是 Java 後端技術棧，並且你在糾結選擇哪一種 RPC 框架的話，我推薦你考慮一下 Dubbo。

## 如何設計並實現一個 RPC 框架？

**《手寫 RPC 框架》** 是我的[知識星球](https://javaguide.cn/about-the-author/zhishixingqiu-two-years.html)的一個內部小冊，我寫了 12 篇文章來講解如何從零開始基於 Netty+Kyro+Zookeeper 實現一個簡易的 RPC 框架。

麻雀雖小五臟俱全，項目代碼註釋詳細，結構清晰，並且集成了 Check Style 規範代碼結構，非常適合閱讀和學習。

**內容概覽**：

![](https://oss.javaguide.cn/github/javaguide/image-20220308100605485.png)

## 既然有了 HTTP 協議，爲什麼還要有 RPC ？

關於這個問題的詳細答案，請看這篇文章：[有了 HTTP 協議，爲什麼還要有 RPC ？](http&rpc.md) 。

<!-- @include: @article-footer.snippet.md -->

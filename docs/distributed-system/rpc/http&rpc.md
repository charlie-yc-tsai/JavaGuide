---
title: 有了 HTTP 協議，爲什麼還要有 RPC ？
category: 分佈式
tag:
  - rpc
---

> 本文來自[小白 debug](https://juejin.cn/user/4001878057422087)投稿，原文：<https://juejin.cn/post/7121882245605883934> 。

我想起了我剛工作的時候，第一次接觸 RPC 協議，當時就很懵，我 HTTP 協議用的好好的，爲什麼還要用 RPC 協議？

於是就到網上去搜。

不少解釋顯得非常官方，我相信大家在各種平臺上也都看到過，解釋了又好像沒解釋，都在**用一個我們不認識的概念去解釋另外一個我們不認識的概念**，懂的人不需要看，不懂的人看了還是不懂。

這種看了，又好像沒看的感覺，雲裏霧裏的很難受，**我懂**。

爲了避免大家有強烈的**審醜疲勞**，今天我們來嘗試重新換個方式講一講。

## 從 TCP 聊起

作爲一個程序員，假設我們需要在 A 電腦的進程發一段數據到 B 電腦的進程，我們一般會在代碼裏使用 socket 進行編程。

這時候，我們可選項一般也就**TCP 和 UDP 二選一。TCP 可靠，UDP 不可靠。** 除非是馬總這種神級程序員（早期 QQ 大量使用 UDP），否則，只要稍微對可靠性有些要求，普通人一般無腦選 TCP 就對了。

類似下面這樣。

```ini
fd = socket(AF_INET,SOCK_STREAM,0);
```

其中`SOCK_STREAM`，是指使用**字節流**傳輸數據，說白了就是**TCP 協議**。

在定義了 socket 之後，我們就可以愉快的對這個 socket 進行操作，比如用`bind()`綁定 IP 端口，用`connect()`發起建連。

![握手建立連接流程](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/f410977cda814d32b0eff3645c385a8a~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

在連接建立之後，我們就可以使用`send()`發送數據，`recv()`接收數據。

光這樣一個純裸的 TCP 連接，就可以做到收發數據了，那是不是就夠了？

不行，這麼用會有問題。

## 使用純裸 TCP 會有什麼問題

八股文常背，TCP 是有三個特點，**面向連接**、**可靠**、基於**字節流**。

![TCP是什麼](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/acb4508111cb47d8a3df6734d04818bc~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

這三個特點真的概括的 **非常精闢** ，這個八股文我們沒白背。

每個特點展開都能聊一篇文章，而今天我們需要關注的是 **基於字節流** 這一點。

字節流可以理解爲一個雙向的通道里流淌的二進制數據，也就是 **01 串** 。純裸 TCP 收發的這些 01 串之間是 **沒有任何邊界** 的，你根本不知道到哪個地方纔算一條完整消息。

![01二進制字節流](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/b82d4fcdd0c4491e979856c93c1750d7~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

正因爲這個沒有任何邊界的特點，所以當我們選擇使用 TCP 發送 **"夏洛"和"特煩惱"** 的時候，接收端收到的就是 **"夏洛特煩惱"** ，這時候接收端沒發區分你是想要表達 **"夏洛"+"特煩惱"** 還是 **"夏洛特"+"煩惱"** 。

![消息對比](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/4e120d0f1152419585565f693e744a3a~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

這就是所謂的 **粘包問題**，之前也寫過一篇專門的[文章](https://mp.weixin.qq.com/s/0-YBxU1cSbDdzcZEZjmQYA)聊過這個問題。

說這個的目的是爲了告訴大家，純裸 TCP 是不能直接拿來用的，你需要在這個基礎上加入一些 **自定義的規則** ，用於區分 **消息邊界** 。

於是我們會把每條要發送的數據都包裝一下，比如加入 **消息頭** ，消息頭裏寫清楚一個完整的包長度是多少，根據這個長度可以繼續接收數據，截取出來後它們就是我們真正要傳輸的 **消息體** 。

![消息邊界長度標誌](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/cb29659d4907446e9f70551c44c6369f~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

而這裏頭提到的 **消息頭** ，還可以放各種東西，比如消息體是否被壓縮過和消息體格式之類的，只要上下游都約定好了，互相都認就可以了，這就是所謂的 **協議。**

每個使用 TCP 的項目都可能會定義一套類似這樣的協議解析標準，他們可能 **有區別，但原理都類似**。

**於是基於 TCP，就衍生了非常多的協議，比如 HTTP 和 RPC。**

## HTTP 和 RPC

### RPC 其實是一種調用方式

我們回過頭來看網絡的分層圖。

![四層網絡協議](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/04b603b5bd2443209233deea87816161~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

**TCP 是傳輸層的協議** ，而基於 TCP 造出來的 HTTP 和各類 RPC 協議，它們都只是定義了不同消息格式的 **應用層協議** 而已。

**HTTP**（**H**yper **T**ext **T**ransfer **P**rotocol）協議又叫做 **超文本傳輸協議** 。我們用的比較多，平時上網在瀏覽器上敲個網址就能訪問網頁，這裏用到的就是 HTTP 協議。

![HTTP調用](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/8f07a5d1c72a4c4fa811c6c3b5aadd3d~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

而 **RPC**（**R**emote **P**rocedure **C**all）又叫做 **遠程過程調用**，它本身並不是一個具體的協議，而是一種 **調用方式** 。

舉個例子，我們平時調用一個 **本地方法** 就像下面這樣。

```ini
 res = localFunc(req)
```

如果現在這不是個本地方法，而是個**遠端服務器**暴露出來的一個方法`remoteFunc`，如果我們還能像調用本地方法那樣去調用它，這樣就可以**屏蔽掉一些網絡細節**，用起來更方便，豈不美哉？

```ini
res = remoteFunc(req)
```

![RPC可以像調用本地方法那樣調用遠端方法](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/761da6c30af244e19b1c44075d8b4254~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

基於這個思路，大佬們造出了非常多款式的 RPC 協議，比如比較有名的`gRPC`，`thrift`。

值得注意的是，雖然大部分 RPC 協議底層使用 TCP，但實際上 **它們不一定非得使用 TCP，改用 UDP 或者 HTTP，其實也可以做到類似的功能。**

到這裏，我們回到文章標題的問題。

### 那既然有 RPC 了，爲什麼還要有 HTTP 呢？

其實，TCP 是 **70 年** 代出來的協議，而 HTTP 是 **90 年代** 纔開始流行的。而直接使用裸 TCP 會有問題，可想而知，這中間這麼多年有多少自定義的協議，而這裏面就有 **80 年代** 出來的`RPC`。

所以我們該問的不是 **既然有 HTTP 協議爲什麼要有 RPC** ，而是 **爲什麼有 RPC 還要有 HTTP 協議?**

現在電腦上裝的各種聯網軟件，比如 xx 管家，xx 衛士，它們都作爲客戶端（Client） 需要跟服務端（Server） 建立連接收發消息，此時都會用到應用層協議，在這種 Client/Server (C/S) 架構下，它們可以使用自家造的 RPC 協議，因爲它只管連自己公司的服務器就 ok 了。

但有個軟件不同，瀏覽器（Browser） ，不管是 Chrome 還是 IE，它們不僅要能訪問自家公司的**服務器（Server）** ，還需要訪問其他公司的網站服務器，因此它們需要有個統一的標準，不然大家沒法交流。於是，HTTP 就是那個時代用於統一 **Browser/Server (B/S)** 的協議。

也就是說在多年以前，**HTTP 主要用於 B/S 架構，而 RPC 更多用於 C/S 架構。但現在其實已經沒分那麼清了，B/S 和 C/S 在慢慢融合。** 很多軟件同時支持多端，比如某度雲盤，既要支持**網頁版**，還要支持**手機端和 PC 端**，如果通信協議都用 HTTP 的話，那服務器只用同一套就夠了。而 RPC 就開始退居幕後，一般用於公司內部集羣裏，各個微服務之間的通訊。

那這麼說的話，**都用 HTTP 得了，還用什麼 RPC？**

彷彿又回到了文章開頭的樣子，那這就要從它們之間的區別開始說起。

### HTTP 和 RPC 有什麼區別

我們來看看 RPC 和 HTTP 區別比較明顯的幾個點。

#### 服務發現

首先要向某個服務器發起請求，你得先建立連接，而建立連接的前提是，你得知道 **IP 地址和端口** 。這個找到服務對應的 IP 端口的過程，其實就是 **服務發現**。

在 **HTTP** 中，你知道服務的域名，就可以通過 **DNS 服務** 去解析得到它背後的 IP 地址，默認 **80 端口**。

而 **RPC** 的話，就有些區別，一般會有專門的中間服務去保存服務名和 IP 信息，比如 **Consul、Etcd、Nacos、ZooKeeper，甚至是 Redis**。想要訪問某個服務，就去這些中間服務去獲得 IP 和端口信息。由於 DNS 也是服務發現的一種，所以也有基於 DNS 去做服務發現的組件，比如 **CoreDNS**。

可以看出服務發現這一塊，兩者是有些區別，但不太能分高低。

#### 底層連接形式

以主流的 **HTTP1.1** 協議爲例，其默認在建立底層 TCP 連接之後會一直保持這個連接（**keep alive**），之後的請求和響應都會複用這條連接。

而 **RPC** 協議，也跟 HTTP 類似，也是通過建立 TCP 長鏈接進行數據交互，但不同的地方在於，RPC 協議一般還會再建個 **連接池**，在請求量大的時候，建立多條連接放在池內，要發數據的時候就從池裏取一條連接出來，用完放回去，下次再複用，可以說非常環保。

![connection_pool](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/72fcad064c9e4103a11f1a2d579f79b2~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

由於連接池有利於提升網絡請求性能，所以不少編程語言的網絡庫裏都會給 HTTP 加個連接池，比如 Go 就是這麼幹的。

可以看出這一塊兩者也沒太大區別，所以也不是關鍵。

#### 傳輸的內容

基於 TCP 傳輸的消息，說到底，無非都是 **消息頭 Header 和消息體 Body。**

**Header** 是用於標記一些特殊信息，其中最重要的是 **消息體長度**。

**Body** 則是放我們真正需要傳輸的內容，而這些內容只能是二進制 01 串，畢竟計算機只認識這玩意。所以 TCP 傳字符串和數字都問題不大，因爲字符串可以轉成編碼再變成 01 串，而數字本身也能直接轉爲二進制。但結構體呢，我們得想個辦法將它也轉爲二進制 01 串，這樣的方案現在也有很多現成的，比如 **JSON，Protocol Buffers (Protobuf)** 。

這個將結構體轉爲二進制數組的過程就叫 **序列化** ，反過來將二進制數組復原成結構體的過程叫 **反序列化**。

![序列化和反序列化](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/d501dfc6f764430188ce61fda0f3e5d9~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

對於主流的 HTTP1.1，雖然它現在叫超文本協議，支持音頻視頻，但 HTTP 設計 初是用於做網頁文本展示的，所以它傳的內容以字符串爲主。Header 和 Body 都是如此。在 Body 這塊，它使用 **JSON** 來 **序列化** 結構體數據。

我們可以隨便截個圖直觀看下。

![HTTP報文](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/04e8a79ddb7247759df23f1132c01655~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

可以看到這裏面的內容非常多的冗餘，顯得非常囉嗦。最明顯的，像 Header 裏的那些信息，其實如果我們約定好頭部的第幾位是 `Content-Type`，就不需要每次都真的把 `Content-Type` 這個字段都傳過來，類似的情況其實在 Body 的 JSON 結構裏也特別明顯。

而 RPC，因爲它定製化程度更高，可以採用體積更小的 Protobuf 或其他序列化協議去保存結構體數據，同時也不需要像 HTTP 那樣考慮各種瀏覽器行爲，比如 302 重定向跳轉啥的。**因此性能也會更好一些，這也是在公司內部微服務中拋棄 HTTP，選擇使用 RPC 的最主要原因。**

![HTTP原理](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/284c26bb7f2848889d1d9b95cf49decb~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

![RPC原理](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/edb050d383c644e895e505253f1c4d90~tplv-k3u1fbpfcp-zoom-in-crop-mark:3024:0:0:0.awebp.png)

當然上面說的 HTTP，其實 **特指的是現在主流使用的 HTTP1.1**，`HTTP2`在前者的基礎上做了很多改進，所以 **性能可能比很多 RPC 協議還要好**，甚至連`gRPC`底層都直接用的`HTTP2`。

那麼問題又來了。

### 爲什麼既然有了 HTTP2，還要有 RPC 協議？

這個是由於 HTTP2 是 2015 年出來的。那時候很多公司內部的 RPC 協議都已經跑了好些年了，基於歷史原因，一般也沒必要去換了。

## 總結

- 純裸 TCP 是能收發數據，但它是個無邊界的數據流，上層需要定義消息格式用於定義 **消息邊界** 。於是就有了各種協議，HTTP 和各類 RPC 協議就是在 TCP 之上定義的應用層協議。
- **RPC 本質上不算是協議，而是一種調用方式**，而像 gRPC 和 Thrift 這樣的具體實現，纔是協議，它們是實現了 RPC 調用的協議。目的是希望程序員能像調用本地方法那樣去調用遠端的服務方法。同時 RPC 有很多種實現方式，**不一定非得基於 TCP 協議**。
- 從發展歷史來說，**HTTP 主要用於 B/S 架構，而 RPC 更多用於 C/S 架構。但現在其實已經沒分那麼清了，B/S 和 C/S 在慢慢融合。** 很多軟件同時支持多端，所以對外一般用 HTTP 協議，而內部集羣的微服務之間則採用 RPC 協議進行通訊。
- RPC 其實比 HTTP 出現的要早，且比目前主流的 HTTP1.1 性能要更好，所以大部分公司內部都還在使用 RPC。
- **HTTP2.0** 在 **HTTP1.1** 的基礎上做了優化，性能可能比很多 RPC 協議都要好，但由於是這幾年纔出來的，所以也不太可能取代掉 RPC。

<!-- @include: @article-footer.snippet.md -->

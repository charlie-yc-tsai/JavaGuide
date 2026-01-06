---
title: API網關基礎知識總結
category: 分佈式
---

## 什麼是網關？

微服務背景下，一個系統被拆分爲多個服務，但是像安全認證，流量控制，日誌，監控等功能是每個服務都需要的，沒有網關的話，我們就需要在每個服務中單獨實現，這使得我們做了很多重複的事情並且沒有一個全局的視圖來統一管理這些功能。

![網關示意圖](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway-overview.png)

一般情況下，網關可以爲我們提供請求轉發、安全認證（身份/權限認證）、流量控制、負載均衡、降級熔斷、日誌、監控、參數校驗、協議轉換等功能。

上面介紹了這麼多功能，實際上，網關主要做了兩件事情：**請求轉發** + **請求過濾**。

由於引入網關之後，會多一步網絡轉發，因此性能會有一點影響（幾乎可以忽略不計，尤其是內網訪問的情況下）。 另外，我們需要保障網關服務的高可用，避免單點風險。

如下圖所示，網關服務外層通過 Nginx（其他負載均衡設備/軟件也行） 進⾏負載轉發以達到⾼可⽤。Nginx 在部署的時候，儘量也要考慮高可用，避免單點風險。

![基於 Nginx 的服務端負載均衡](https://oss.javaguide.cn/github/javaguide/high-performance/load-balancing/server-load-balancing.png)

## 網關能提供哪些功能？

絕大部分網關可以提供下面這些功能（有一些功能需要藉助其他框架或者中間件）：

- **請求轉發**：將請求轉發到目標微服務。
- **負載均衡**：根據各個微服務實例的負載情況或者具體的負載均衡策略配置對請求實現動態的負載均衡。
- **安全認證**：對用戶請求進行身份驗證並僅允許可信客戶端訪問 API，並且還能夠使用類似 RBAC 等方式來授權。
- **參數校驗**：支持參數映射與校驗邏輯。
- **日誌記錄**：記錄所有請求的行爲日誌供後續使用。
- **監控告警**：從業務指標、機器指標、JVM 指標等方面進行監控並提供配套的告警機制。
- **流量控制**：對請求的流量進行控制，也就是限制某一時刻內的請求數。
- **熔斷降級**：實時監控請求的統計信息，達到配置的失敗閾值後，自動熔斷，返回默認值。
- **響應緩存**：當用戶請求獲取的是一些靜態的或更新不頻繁的數據時，一段時間內多次請求獲取到的數據很可能是一樣的。對於這種情況可以將響應緩存起來。這樣用戶請求可以直接在網關層得到響應數據，無需再去訪問業務服務，減輕業務服務的負擔。
- **響應聚合**：某些情況下用戶請求要獲取的響應內容可能會來自於多個業務服務。網關作爲業務服務的調用方，可以把多個服務的響應整合起來，再一併返回給用戶。
- **灰度發佈**：將請求動態分流到不同的服務版本（最基本的一種灰度發佈）。
- **異常處理**：對於業務服務返回的異常響應，可以在網關層在返回給用戶之前做轉換處理。這樣可以把一些業務側返回的異常細節隱藏，轉換成用戶友好的錯誤提示返回。
- **API 文檔：** 如果計劃將 API 暴露給組織以外的開發人員，那麼必須考慮使用 API 文檔，例如 Swagger 或 OpenAPI。
- **協議轉換**：通過協議轉換整合後臺基於 REST、AMQP、Dubbo 等不同風格和實現技術的微服務，面向 Web Mobile、開放平臺等特定客戶端提供統一服務。
- **證書管理**：將 SSL 證書部署到 API 網關，由一個統一的入口管理接口，降低了證書更換時的複雜度。

下圖來源於[百億規模 API 網關服務 Shepherd 的設計與實現 - 美團技術團隊 - 2021](https://mp.weixin.qq.com/s/iITqdIiHi3XGKq6u6FRVdg)這篇文章。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/api-gateway/up-35e102c633bbe8e0dea1e075ea3fee5dcfb.png)

## 有哪些常見的網關係統？

### Netflix Zuul

Zuul 是 Netflix 開發的一款提供動態路由、監控、彈性、安全的網關服務，基於 Java 技術棧開發，可以和 Eureka、Ribbon、Hystrix 等組件配合使用。

Zuul 核心架構如下：

![Zuul 核心架構](https://oss.javaguide.cn/github/javaguide/distributed-system/api-gateway/zuul-core-architecture.webp)

Zuul 主要通過過濾器（類似於 AOP）來過濾請求，從而實現網關必備的各種功能。

![Zuul 請求聲明週期](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/zuul-request-lifecycle.webp)

我們可以自定義過濾器來處理請求，並且，Zuul 生態本身就有很多現成的過濾器供我們使用。就比如限流可以直接用國外朋友寫的 [spring-cloud-zuul-ratelimit](https://github.com/marcosbarbero/spring-cloud-zuul-ratelimit) (這裏只是舉例說明，一般是配合 hystrix 來做限流)：

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-zuul</artifactId>
</dependency>
<dependency>
    <groupId>com.marcosbarbero.cloud</groupId>
    <artifactId>spring-cloud-zuul-ratelimit</artifactId>
    <version>2.2.0.RELEASE</version>
</dependency>
```

[Zuul 1.x](https://netflixtechblog.com/announcing-zuul-edge-service-in-the-cloud-ab3af5be08ee) 基於同步 IO，性能較差。[Zuul 2.x](https://netflixtechblog.com/open-sourcing-zuul-2-82ea476cb2b3) 基於 Netty 實現了異步 IO，性能得到了大幅改進。

![Zuul2 架構](https://oss.javaguide.cn/github/javaguide/distributed-system/api-gateway/zuul2-core-architecture.png)

- GitHub 地址： <https://github.com/Netflix/zuul>
- 官方 Wiki： <https://github.com/Netflix/zuul/wiki>

### Spring Cloud Gateway

SpringCloud Gateway 屬於 Spring Cloud 生態系統中的網關，其誕生的目標是爲了替代老牌網關 **Zuul**。準確點來說，應該是 Zuul 1.x。SpringCloud Gateway 起步要比 Zuul 2.x 更早。

爲了提升網關的性能，SpringCloud Gateway 基於 Spring WebFlux 。Spring WebFlux 使用 Reactor 庫來實現響應式編程模型，底層基於 Netty 實現同步非阻塞的 I/O。

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/springcloud-gateway-%20demo.png)

Spring Cloud Gateway 不僅提供統一的路由方式，並且基於 Filter 鏈的方式提供了網關基本的功能，例如：安全，監控/指標，限流。

Spring Cloud Gateway 和 Zuul 2.x 的差別不大，也是通過過濾器來處理請求。不過，目前更加推薦使用 Spring Cloud Gateway 而非 Zuul，Spring Cloud 生態對其支持更加友好。

- Github 地址： <https://github.com/spring-cloud/spring-cloud-gateway>
- 官網： <https://spring.io/projects/spring-cloud-gateway>

### OpenResty

根據官方介紹：

> OpenResty 是一個基於 Nginx 與 Lua 的高性能 Web 平臺，其內部集成了大量精良的 Lua 庫、第三方模塊以及大多數的依賴項。用於方便地搭建能夠處理超高併發、擴展性極高的動態 Web 應用、Web 服務和動態網關。

![OpenResty 和 Nginx 以及 Lua 的關係](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gatewaynginx-lua-openresty.png)

OpenResty 基於 Nginx，主要還是看中了其優秀的高併發能力。不過，由於 Nginx 採用 C 語言開發，二次開發門檻較高。如果想在 Nginx 上實現一些自定義的邏輯或功能，就需要編寫 C 語言的模塊，並重新編譯 Nginx。

爲了解決這個問題，OpenResty 通過實現 `ngx_lua` 和 `stream_lua` 等 Nginx 模塊，把 Lua/LuaJIT 完美地整合進了 Nginx，從而讓我們能夠在 Nginx 內部裏嵌入 Lua 腳本，使得可以通過簡單的 Lua 語言來擴展網關的功能，比如實現自定義的路由規則、過濾器、緩存策略等。

> Lua 是一種非常快速的動態腳本語言，它的運行速度接近於 C 語言。LuaJIT 是 Lua 的一個即時編譯器，它可以顯著提高 Lua 代碼的執行效率。LuaJIT 將一些常用的 Lua 函數和工具庫預編譯並緩存，這樣在下次調用時就可以直接使用緩存的字節碼，從而大大加快了執行速度。

關於 OpenResty 的入門以及網關安全實戰推薦閱讀這篇文章：[每個後端都應該瞭解的 OpenResty 入門以及網關安全實戰](https://mp.weixin.qq.com/s/3HglZs06W95vF3tSa3KrXw)。

- Github 地址： <https://github.com/openresty/openresty>
- 官網地址： <https://openresty.org/>

### Kong

Kong 是一款基於 [OpenResty](https://github.com/openresty/) （Nginx + Lua）的高性能、雲原生、可擴展、生態豐富的網關係統，主要由 3 個組件組成：

- Kong Server：基於 Nginx 的服務器，用來接收 API 請求。
- Apache Cassandra/PostgreSQL：用來存儲操作數據。
- Kong Dashboard：官方推薦 UI 管理工具，當然，也可以使用 RESTful 方式 管理 Admin api。

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/kong-way.webp)

由於默認使用 Apache Cassandra/PostgreSQL 存儲數據，Kong 的整個架構比較臃腫，並且會帶來高可用的問題。

Kong 提供了插件機制來擴展其功能，插件在 API 請求響應循環的生命週期中被執行。比如在服務上啓用 Zipkin 插件：

```shell
$ curl -X POST http://kong:8001/services/{service}/plugins \
    --data "name=zipkin"  \
    --data "config.http_endpoint=http://your.zipkin.collector:9411/api/v2/spans" \
    --data "config.sample_ratio=0.001"
```

Kong 本身就是一個 Lua 應用程序，並且是在 Openresty 的基礎之上做了一層封裝的應用。歸根結底就是利用 Lua 嵌入 Nginx 的方式，賦予了 Nginx 可編程的能力，這樣以插件的形式在 Nginx 這一層能夠做到無限想象的事情。例如限流、安全訪問策略、路由、負載均衡等等。編寫一個 Kong 插件，就是按照 Kong 插件編寫規範，寫一個自己自定義的 Lua 腳本，然後加載到 Kong 中，最後引用即可。

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/kong-gateway-overview.png)

除了 Lua，Kong 還可以基於 Go 、JavaScript、Python 等語言開發插件，得益於對應的 PDK（插件開發工具包）。

關於 Kong 插件的詳細介紹，推薦閱讀官方文檔：<https://docs.konghq.com/gateway/latest/kong-plugins/>，寫的比較詳細。

- Github 地址： <https://github.com/Kong/kong>
- 官網地址： <https://konghq.com/kong>

### APISIX

APISIX 是一款基於 OpenResty 和 etcd 的高性能、雲原生、可擴展的網關係統。

> etcd 是使用 Go 語言開發的一個開源的、高可用的分佈式 key-value 存儲系統，使用 Raft 協議做分佈式共識。

與傳統 API 網關相比，APISIX 具有動態路由和插件熱加載，特別適合微服務系統下的 API 管理。並且，APISIX 與 SkyWalking（分佈式鏈路追蹤系統）、Zipkin（分佈式鏈路追蹤系統）、Prometheus（監控系統） 等 DevOps 生態工具對接都十分方便。

![APISIX 架構圖](https://oss.javaguide.cn/github/javaguide/distributed-system/api-gateway/apisix-architecture.png)

作爲 Nginx 和 Kong 的替代項目，APISIX 目前已經是 Apache 頂級開源項目，並且是最快畢業的國產開源項目。國內目前已經有很多知名企業（比如金山、有贊、愛奇藝、騰訊、貝殼）使用 APISIX 處理核心的業務流量。

根據官網介紹：“APISIX 已經生產可用，功能、性能、架構全面優於 Kong”。

APISIX 同樣支持定製化的插件開發。開發者除了能夠使用 Lua 語言開發插件，還能通過下面兩種方式開發來避開 Lua 語言的學習成本：

- 通過 Plugin Runner 來支持更多的主流編程語言（比如 Java、Python、Go 等等）。通過這樣的方式，可以讓後端工程師通過本地 RPC 通信，使用熟悉的編程語言開發 APISIX 的插件。這樣做的好處是減少了開發成本，提高了開發效率，但是在性能上會有一些損失。
- 使用 Wasm（WebAssembly） 開發插件。Wasm 被嵌入到了 APISIX 中，用戶可以使用 Wasm 去編譯成 Wasm 的字節碼在 APISIX 中運行。

> Wasm 是基於堆棧的虛擬機的二進制指令格式，一種低級彙編語言，旨在非常接近已編譯的機器代碼，並且非常接近本機性能。Wasm 最初是爲瀏覽器構建的，但是隨着技術的成熟，在服務器端看到了越來越多的用例。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/api-gateway/up-a240d3b113cde647f5850f4c7cc55d4ff5c.png)

- Github 地址：<https://github.com/apache/apisix>
- 官網地址： <https://apisix.apache.org/zh/>

相關閱讀：

- [爲什麼說 Apache APISIX 是最好的 API 網關？](https://mp.weixin.qq.com/s/j8ggPGEHFu3x5ekJZyeZnA)
- [有了 NGINX 和 Kong，爲什麼還需要 Apache APISIX](https://www.apiseven.com/zh/blog/why-we-need-Apache-APISIX)
- [APISIX 技術博客](https://www.apiseven.com/zh/blog)
- [APISIX 用戶案例](https://www.apiseven.com/zh/usercases)（推薦）

### Shenyu

Shenyu 是一款基於 WebFlux 的可擴展、高性能、響應式網關，Apache 頂級開源項目。

![Shenyu 架構](https://oss.javaguide.cn/github/javaguide/distributed-system/api-gateway/shenyu-architecture.png)

Shenyu 通過插件擴展功能，插件是 ShenYu 的靈魂，並且插件也是可擴展和熱插拔的。不同的插件實現不同的功能。Shenyu 自帶了諸如限流、熔斷、轉發、重寫、重定向、和路由監控等插件。

- Github 地址： <https://github.com/apache/incubator-shenyu>
- 官網地址： <https://shenyu.apache.org/>

## 如何選擇？

上面介紹的幾個常見的網關係統，最常用的是 Spring Cloud Gateway、Kong、APISIX 這三個。

對於公司業務以 Java 爲主要開發語言的情況下，Spring Cloud Gateway 通常是個不錯的選擇，其優點有：簡單易用、成熟穩定、與 Spring Cloud 生態系統兼容、Spring 社區成熟等等。不過，Spring Cloud Gateway 也有一些侷限性和不足之處， 一般還需要結合其他網關一起使用比如 OpenResty。並且，其性能相比較於 Kong 和 APISIX，還是差一些。如果對性能要求比較高的話，Spring Cloud Gateway 不是一個好的選擇。

Kong 和 APISIX 功能更豐富，性能更強大，技術架構更貼合雲原生。Kong 是開源 API 網關的鼻祖，生態豐富，用戶羣體龐大。APISIX 屬於後來者，更優秀一些，根據 APISIX 官網介紹：“APISIX 已經生產可用，功能、性能、架構全面優於 Kong”。下面簡單對比一下二者：

- APISIX 基於 etcd 來做配置中心，不存在單點問題，雲原生友好；而 Kong 基於 Apache Cassandra/PostgreSQL ，存在單點風險，需要額外的基礎設施保障做高可用。
- APISIX 支持熱更新，並且實現了毫秒級別的熱更新響應；而 Kong 不支持熱更新。
- APISIX 的性能要優於 Kong 。
- APISIX 支持的插件更多，功能更豐富。

## 參考

- Kong 插件開發教程[通俗易懂]：<https://cloud.tencent.com/developer/article/2104299>
- API 網關 Kong 實戰：<https://xie.infoq.cn/article/10e4dab2de0bdb6f2c3c93da6>
- Spring Cloud Gateway 原理介紹和應用：<https://blog.fintopia.tech/60e27b0e2078082a378ec5ed/>
- 微服務爲什麼要用到 API 網關？：<https://apisix.apache.org/zh/blog/2023/03/08/why-do-microservices-need-an-api-gateway/>

<!-- @include: @article-footer.snippet.md -->

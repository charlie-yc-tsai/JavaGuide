---
title: 負載均衡原理及算法詳解
category: 高性能
head:
  - - meta
    - name: keywords
      content: 客戶端負載均衡,服務負載均衡,Nginx,負載均衡算法,七層負載均衡,DNS解析
  - - meta
    - name: description
      content: 負載均衡指的是將用戶請求分攤到不同的服務器上處理，以提高系統整體的併發處理能力。負載均衡可以簡單分爲服務端負載均衡和客戶端負載均衡 這兩種。服務端負載均衡涉及到的知識點更多，工作中遇到的也比較多，因爲，我會花更多時間來介紹。
---

## 什麼是負載均衡？

**負載均衡** 指的是將用戶請求分攤到不同的服務器上處理，以提高系統整體的併發處理能力以及可靠性。負載均衡服務可以有由專門的軟件或者硬件來完成，一般情況下，硬件的性能更好，軟件的價格更便宜（後文會詳細介紹到）。

下圖是[《Java 面試指北》](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247519384&idx=1&sn=bc7e71af75350b755f04ca4178395b1a&chksm=cea1c353f9d64a458f797696d4144b4d6e58639371a4612b8e4d106d83a66d2289e7b2cd7431&token=660789642&lang=zh_CN&scene=21#wechat_redirect) 「高併發篇」中的一篇文章的配圖，從圖中可以看出，系統的商品服務部署了多份在不同的服務器上，爲了實現訪問商品服務請求的分流，我們用到了負載均衡。

![多服務實例-負載均衡](https://oss.javaguide.cn/github/javaguide/high-performance/load-balancing/multi-service-load-balancing.drawio.png)

負載均衡是一種比較常用且實施起來較爲簡單的提高系統併發能力和可靠性的手段，不論是單體架構的系統還是微服務架構的系統幾乎都會用到。

## 負載均衡分爲哪幾種？

負載均衡可以簡單分爲 **服務端負載均衡** 和 **客戶端負載均衡** 這兩種。

服務端負載均衡涉及到的知識點更多，工作中遇到的也比較多，因此，我會花更多時間來介紹。

### 服務端負載均衡

**服務端負載均衡** 主要應用在 **系統外部請求** 和 **網關層** 之間，可以使用 **軟件** 或者 **硬件** 實現。

下圖是我畫的一個簡單的基於 Nginx 的服務端負載均衡示意圖：

![基於 Nginx 的服務端負載均衡](https://oss.javaguide.cn/github/javaguide/high-performance/load-balancing/server-load-balancing.png)

**硬件負載均衡** 通過專門的硬件設備（比如 **F5、A10、Array** ）實現負載均衡功能。

硬件負載均衡的優勢是性能很強且穩定，缺點就是實在是太貴了。像基礎款的 F5 最低也要 20 多萬，絕大部分公司是根本負擔不起的，業務量不大的話，真沒必要非要去弄個硬件來做負載均衡，用軟件負載均衡就足夠了！

在我們日常開發中，一般很難接觸到硬件負載均衡，接觸的比較多的還是 **軟件負載均衡** 。軟件負載均衡通過軟件（比如 **LVS、Nginx、HAproxy** ）實現負載均衡功能，性能雖然差一些，但價格便宜啊！像基礎款的 Linux 服務器也就幾千，性能好一點的 2~3 萬的就很不錯了。

根據 OSI 模型，服務端負載均衡還可以分爲：

- 二層負載均衡
- 三層負載均衡
- 四層負載均衡
- 七層負載均衡

最常見的是四層和七層負載均衡，因此，本文也是重點介紹這兩種負載均衡。

> Nginx 官網對四層負載和七層負載均衡均衡做了詳細介紹，感興趣的可以看看。
>
> - [What Is Layer 4 Load Balancing?](https://www.nginx.com/resources/glossary/layer-4-load-balancing/)
> - [What Is Layer 7 Load Balancing?](https://www.nginx.com/resources/glossary/layer-7-load-balancing/)

![OSI 七層模型](https://oss.javaguide.cn/github/javaguide/cs-basics/network/osi-7-model.png)

- **四層負載均衡** 工作在 OSI 模型第四層，也就是傳輸層，這一層的主要協議是 TCP/UDP，負載均衡器在這一層能夠看到數據包裏的源端口地址以及目的端口地址，會基於這些信息通過一定的負載均衡算法將數據包轉發到後端真實服務器。也就是說，四層負載均衡的核心就是 IP+端口層面的負載均衡，不涉及具體的報文內容。
- **七層負載均衡** 工作在 OSI 模型第七層，也就是應用層，這一層的主要協議是 HTTP 。這一層的負載均衡比四層負載均衡路由網絡請求的方式更加複雜，它會讀取報文的數據部分（比如說我們的 HTTP 部分的報文），然後根據讀取到的數據內容（如 URL、Cookie）做出負載均衡決策。也就是說，七層負載均衡器的核心是報文內容（如 URL、Cookie）層面的負載均衡，執行第七層負載均衡的設備通常被稱爲 **反向代理服務器** 。

七層負載均衡比四層負載均衡會消耗更多的性能，不過，也相對更加靈活，能夠更加智能地路由網絡請求，比如說你可以根據請求的內容進行優化如緩存、壓縮、加密。

簡單來說，**四層負載均衡性能很強，七層負載均衡功能更強！** 不過，對於絕大部分業務場景來說，四層負載均衡和七層負載均衡的性能差異基本可以忽略不計的。

下面這段話摘自 Nginx 官網的 [What Is Layer 4 Load Balancing?](https://www.nginx.com/resources/glossary/layer-4-load-balancing/) 這篇文章。

> Layer 4 load balancing was a popular architectural approach to traffic handling when commodity hardware was not as powerful as it is now, and the interaction between clients and application servers was much less complex. It requires less computation than more sophisticated load balancing methods (such as Layer 7), but CPU and memory are now sufficiently fast and cheap that the performance advantage for Layer 4 load balancing has become negligible or irrelevant in most situations.
>
> 第 4 層負載平衡是一種流行的流量處理體系結構方法，當時商用硬件沒有現在這麼強大，客戶端和應用程序服務器之間的交互也不那麼複雜。它比更復雜的負載平衡方法(如第 7 層)需要更少的計算量，但是 CPU 和內存現在足夠快和便宜，在大多數情況下，第 4 層負載平衡的性能優勢已經變得微不足道或無關緊要。

在工作中，我們通常會使用 **Nginx** 來做七層負載均衡，LVS(Linux Virtual Server 虛擬服務器， Linux 內核的 4 層負載均衡)來做四層負載均衡。

關於 Nginx 的常見知識點總結，[《Java 面試指北》](https://javaguide.cn/zhuanlan/java-mian-shi-zhi-bei.html) 中「技術面試題篇」中已經有對應的內容了，感興趣的小夥伴可以去看看。

![](https://oss.javaguide.cn/github/javaguide/image-20220328105759300.png)

不過，LVS 這個絕大部分公司真用不上，像阿里、百度、騰訊、eBay 等大廠纔會使用到，用的最多的還是 Nginx。

### 客戶端負載均衡

**客戶端負載均衡** 主要應用於系統內部的不同的服務之間，可以使用現成的負載均衡組件來實現。

在客戶端負載均衡中，客戶端會自己維護一份服務器的地址列表，發送請求之前，客戶端會根據對應的負載均衡算法來選擇具體某一臺服務器處理請求。

客戶端負載均衡器和服務運行在同一個進程或者說 Java 程序裏，不存在額外的網絡開銷。不過，客戶端負載均衡的實現會受到編程語言的限制，比如說 Spring Cloud Load Balancer 就只能用於 Java 語言。

Java 領域主流的微服務框架 Dubbo、Spring Cloud 等都內置了開箱即用的客戶端負載均衡實現。Dubbo 屬於是默認自帶了負載均衡功能，Spring Cloud 是通過組件的形式實現的負載均衡，屬於可選項，比較常用的是 Spring Cloud Load Balancer（官方，推薦） 和 Ribbon（Netflix，已被棄用）。

下圖是我畫的一個簡單的基於 Spring Cloud Load Balancer（Ribbon 也類似） 的客戶端負載均衡示意圖：

![](https://oss.javaguide.cn/github/javaguide/high-performance/load-balancing/spring-cloud-lb-gateway.png)

## 負載均衡常見的算法有哪些？

### 隨機法

**隨機法** 是最簡單粗暴的負載均衡算法。

如果沒有配置權重的話，所有的服務器被訪問到的概率都是相同的。如果配置權重的話，權重越高的服務器被訪問的概率就越大。

未加權重的隨機算法適合於服務器性能相近的集羣，其中每個服務器承載相同的負載。加權隨機算法適合於服務器性能不等的集羣，權重的存在可以使請求分配更加合理化。

不過，隨機算法有一個比較明顯的缺陷：部分機器在一段時間之內無法被隨機到，畢竟是概率算法，就算是大家權重一樣， 也可能會出現這種情況。

於是，**輪詢法** 來了！

### 輪詢法

輪詢法是挨個輪詢服務器處理，也可以設置權重。

如果沒有配置權重的話，每個請求按時間順序逐一分配到不同的服務器處理。如果配置權重的話，權重越高的服務器被訪問的次數就越多。

未加權重的輪詢算法適合於服務器性能相近的集羣，其中每個服務器承載相同的負載。加權輪詢算法適合於服務器性能不等的集羣，權重的存在可以使請求分配更加合理化。

在加權輪詢的基礎上，還有進一步改進得到的負載均衡算法，比如平滑的加權輪訓算法。

平滑的加權輪訓算法最早是在 Nginx 中被實現，可以參考這個 commit：<https://github.com/phusion/nginx/commit/27e94984486058d73157038f7950a0a36ecc6e35>。如果你認真學習過 Dubbo 負載均衡策略的話，就會發現 Dubbo 的加權輪詢就借鑑了該算法實現並進一步做了優化。

![Dubbo 加權輪詢負載均衡算法](https://oss.javaguide.cn/github/javaguide/high-performance/load-balancing/dubbo-round-robin-load-balance.png)

### 兩次隨機法

兩次隨機法在隨機法的基礎上多增加了一次隨機，多選出一個服務器。隨後再根據兩臺服務器的負載等情況，從其中選擇出一個最合適的服務器。

兩次隨機法的好處是可以動態地調節後端節點的負載，使其更加均衡。如果只使用一次隨機法，可能會導致某些服務器過載，而某些服務器空閒。

### 哈希法

將請求的參數信息通過哈希函數轉換成一個哈希值，然後根據哈希值來決定請求被哪一臺服務器處理。

在服務器數量不變的情況下，相同參數的請求總是發到同一臺服務器處理，比如同個 IP 的請求、同一個用戶的請求。

### 一致性 Hash 法

和哈希法類似，一致性 Hash 法也可以讓相同參數的請求總是發到同一臺服務器處理。不過，它解決了哈希法存在的一些問題。

常規哈希法在服務器數量變化時，哈希值會重新落在不同的服務器上，這明顯違背了使用哈希法的本意。而一致性哈希法的核心思想是將數據和節點都映射到一個哈希環上，然後根據哈希值的順序來確定數據屬於哪個節點。當服務器增加或刪除時，隻影響該服務器的哈希，而不會導致整個服務集羣的哈希鍵值重新分佈。

### 最小連接法

當有新的請求出現時，遍歷服務器節點列表並選取其中連接數最小的一臺服務器來響應當前請求。相同連接的情況下，可以進行加權隨機。

最少連接數基於一個服務器連接數越多，負載就越高這一理想假設。然而， 實際情況是連接數並不能代表服務器的實際負載，有些連接耗費系統資源更多，有些連接不怎麼耗費系統資源。

### 最少活躍法

最少活躍法和最小連接法類似，但要更科學一些。最少活躍法以活動連接數爲標準，活動連接數可以理解爲當前正在處理的請求數。活躍數越低，說明處理能力越強，這樣就可以使處理能力強的服務器處理更多請求。相同活躍數的情況下，可以進行加權隨機。

### 最快響應時間法

不同於最小連接法和最少活躍法，最快響應時間法以響應時間爲標準來選擇具體是哪一臺服務器處理。客戶端會維持每個服務器的響應時間，每次請求挑選響應時間最短的。相同響應時間的情況下，可以進行加權隨機。

這種算法可以使得請求被更快處理，但可能會造成流量過於集中於高性能服務器的問題。

## 七層負載均衡可以怎麼做？

簡單介紹兩種項目中常用的七層負載均衡解決方案：DNS 解析和反向代理。

除了我介紹的這兩種解決方案之外，HTTP 重定向等手段也可以用來實現負載均衡，不過，相對來說，還是 DNS 解析和反向代理用的更多一些，也更推薦一些。

### DNS 解析

DNS 解析是比較早期的七層負載均衡實現方式，非常簡單。

DNS 解析實現負載均衡的原理是這樣的：在 DNS 服務器中爲同一個主機記錄配置多個 IP 地址，這些 IP 地址對應不同的服務器。當用戶請求域名的時候，DNS 服務器採用輪詢算法返回 IP 地址，這樣就實現了輪詢版負載均衡。

![](https://oss.javaguide.cn/github/javaguide/high-performance/load-balancing/6997605302452f07e8b28d257d349bf0.png)

現在的 DNS 解析幾乎都支持 IP 地址的權重配置，這樣的話，在服務器性能不等的集羣中請求分配會更加合理化。像我自己目前正在用的阿里雲 DNS 就支持權重配置。

![](https://oss.javaguide.cn/github/javaguide/aliyun-dns-weight-setting.png)

### 反向代理

客戶端將請求發送到反向代理服務器，由反向代理服務器去選擇目標服務器，獲取數據後再返回給客戶端。對外暴露的是反向代理服務器地址，隱藏了真實服務器 IP 地址。反向代理“代理”的是目標服務器，這一個過程對於客戶端而言是透明的。

Nginx 就是最常用的反向代理服務器，它可以將接收到的客戶端請求以一定的規則（負載均衡策略）均勻地分配到這個服務器集羣中所有的服務器上。

反向代理負載均衡同樣屬於七層負載均衡。

![](https://oss.javaguide.cn/github/javaguide/nginx-load-balance.png)

## 客戶端負載均衡通常是怎麼做的？

我們上面也說了，客戶端負載均衡可以使用現成的負載均衡組件來實現。

**Netflix Ribbon** 和 **Spring Cloud Load Balancer** 就是目前 Java 生態最流行的兩個負載均衡組件。

Ribbon 是老牌負載均衡組件，由 Netflix 開發，功能比較全面，支持的負載均衡策略也比較多。 Spring Cloud Load Balancer 是 Spring 官方爲了取代 Ribbon 而推出的，功能相對更簡單一些，支持的負載均衡也少一些。

Ribbon 支持的 7 種負載均衡策略：

- `RandomRule`：隨機策略。
- `RoundRobinRule`（默認）：輪詢策略
- `WeightedResponseTimeRule`：權重（根據響應時間決定權重）策略
- `BestAvailableRule`：最小連接數策略
- `RetryRule`：重試策略（按照輪詢策略來獲取服務，如果獲取的服務實例爲 null 或已經失效，則在指定的時間之內不斷地進行重試來獲取服務，如果超過指定時間依然沒獲取到服務實例則返回 null）
- `AvailabilityFilteringRule`：可用敏感性策略（先過濾掉非健康的服務實例，然後再選擇連接數較小的服務實例）
- `ZoneAvoidanceRule`：區域敏感性策略（根據服務所在區域的性能和服務的可用性來選擇服務實例）

Spring Cloud Load Balancer 支持的 2 種負載均衡策略：

- `RandomLoadBalancer`：隨機策略
- `RoundRobinLoadBalancer`（默認）：輪詢策略

```java
public class CustomLoadBalancerConfiguration {

    @Bean
    ReactorLoadBalancer<ServiceInstance> randomLoadBalancer(Environment environment,
            LoadBalancerClientFactory loadBalancerClientFactory) {
        String name = environment.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(loadBalancerClientFactory
                .getLazyProvider(name, ServiceInstanceListSupplier.class),
                name);
    }
}
```

不過，Spring Cloud Load Balancer 支持的負載均衡策略其實不止這兩種，`ServiceInstanceListSupplier` 的實現類同樣可以讓其支持類似於 Ribbon 的負載均衡策略。這個應該是後續慢慢完善引入的，不看官方文檔還真發現不了，所以說閱讀官方文檔真的很重要！

這裏舉兩個官方的例子：

- `ZonePreferenceServiceInstanceListSupplier`：實現基於區域的負載平衡
- `HintBasedServiceInstanceListSupplier`：實現基於 hint 提示的負載均衡

```java
public class CustomLoadBalancerConfiguration {
    // 使用基於區域的負載平衡方法
    @Bean
    public ServiceInstanceListSupplier discoveryClientServiceInstanceListSupplier(
            ConfigurableApplicationContext context) {
        return ServiceInstanceListSupplier.builder()
                    .withDiscoveryClient()
                    .withZonePreference()
                    .withCaching()
                    .build(context);
    }
}
```

關於 Spring Cloud Load Balancer 更詳細更新的介紹，推薦大家看看官方文檔：<https://docs.spring.io/spring-cloud-commons/docs/current/reference/html/#spring-cloud-loadbalancer> ，一切以官方文檔爲主。

輪詢策略基本可以滿足絕大部分項目的需求，我們的實際項目中如果沒有特殊需求的話，通常使用的就是默認的輪詢策略。並且，Ribbon 和 Spring Cloud Load Balancer 都支持自定義負載均衡策略。

個人建議如非必需 Ribbon 某個特有的功能或者負載均衡策略的話，就優先選擇 Spring 官方提供的 Spring Cloud Load Balancer。

最後再說說爲什麼我不太推薦使用 Ribbon 。

Spring Cloud 2020.0.0 版本移除了 Netflix 除 Eureka 外的所有組件。Spring Cloud Hoxton.M2 是第一個支持 Spring Cloud Load Balancer 來替代 Netfix Ribbon 的版本。

我們早期學習微服務，肯定接觸過 Netflix 公司開源的 Feign、Ribbon、Zuul、Hystrix、Eureka 等知名的微服務系統構建所必須的組件，直到現在依然有非常非常多的公司在使用這些組件。不誇張地說，Netflix 公司引領了 Java 技術棧下的微服務發展。

![](https://oss.javaguide.cn/github/javaguide/SpringCloudNetflix.png)

**那爲什麼 Spring Cloud 這麼急着移除 Netflix 的組件呢？** 主要是因爲在 2018 年的時候，Netflix 宣佈其開源的核心組件 Hystrix、Ribbon、Zuul、Eureka 等進入維護狀態，不再進行新特性開發，只修 BUG。於是，Spring 官方不得不考慮移除 Netflix 的組件。

**Spring Cloud Alibaba** 是一個不錯的選擇，尤其是對於國內的公司和個人開發者來說。

## 參考

- 乾貨 | eBay 的 4 層軟件負載均衡實現：<https://mp.weixin.qq.com/s/bZMxLTECOK3mjdgiLbHj-g>
- HTTP Load Balancing（Nginx 官方文檔）：<https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/>
- 深入淺出負載均衡 - vivo 互聯網技術：<https://www.cnblogs.com/vivotech/p/14859041.html>

<!-- @include: @article-footer.snippet.md -->

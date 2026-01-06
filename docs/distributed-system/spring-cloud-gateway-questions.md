---
title: Spring Cloud Gateway常見問題總結
category: 分佈式
---

> 本文重構完善自[6000 字 | 16 圖 | 深入理解 Spring Cloud Gateway 的原理 - 悟空聊架構](https://mp.weixin.qq.com/s/XjFYsP1IUqNzWqXZdJn-Aw)這篇文章。

## 什麼是 Spring Cloud Gateway？

Spring Cloud Gateway 屬於 Spring Cloud 生態系統中的網關，其誕生的目標是爲了替代老牌網關 **Zuul**。準確點來說，應該是 Zuul 1.x。Spring Cloud Gateway 起步要比 Zuul 2.x 更早。

爲了提升網關的性能，Spring Cloud Gateway 基於 Spring WebFlux 。Spring WebFlux 使用 Reactor 庫來實現響應式編程模型，底層基於 Netty 實現同步非阻塞的 I/O。

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/springcloud-gateway-%20demo.png)

Spring Cloud Gateway 不僅提供統一的路由方式，並且基於 Filter 鏈的方式提供了網關基本的功能，例如：安全，監控/指標，限流。

Spring Cloud Gateway 和 Zuul 2.x 的差別不大，也是通過過濾器來處理請求。不過，目前更加推薦使用 Spring Cloud Gateway 而非 Zuul，Spring Cloud 生態對其支持更加友好。

- GitHub 地址： <https://github.com/spring-cloud/spring-cloud-gateway>
- 官網： <https://spring.io/projects/spring-cloud-gateway>

## Spring Cloud Gateway 的工作流程？

Spring Cloud Gateway 的工作流程如下圖所示：

![Spring Cloud Gateway 的工作流程](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/spring-cloud-gateway-workflow.png)

這是 Spring 官方博客中的一張圖，原文地址：<https://spring.io/blog/2022/08/26/creating-a-custom-spring-cloud-gateway-filter>。

具體的流程分析：

1. **路由判斷**：客戶端的請求到達網關後，先經過 Gateway Handler Mapping 處理，這裏面會做斷言（Predicate）判斷，看下符合哪個路由規則，這個路由映射後端的某個服務。
2. **請求過濾**：然後請求到達 Gateway Web Handler，這裏面有很多過濾器，組成過濾器鏈（Filter Chain），這些過濾器可以對請求進行攔截和修改，比如添加請求頭、參數校驗等等，有點像淨化污水。然後將請求轉發到實際的後端服務。這些過濾器邏輯上可以稱作 Pre-Filters，Pre 可以理解爲“在...之前”。
3. **服務處理**：後端服務會對請求進行處理。
4. **響應過濾**：後端處理完結果後，返回給 Gateway 的過濾器再次做處理，邏輯上可以稱作 Post-Filters，Post 可以理解爲“在...之後”。
5. **響應返回**：響應經過過濾處理後，返回給客戶端。

總結：客戶端的請求先通過匹配規則找到合適的路由，就能映射到具體的服務。然後請求經過過濾器處理後轉發給具體的服務，服務處理後，再次經過過濾器處理，最後返回給客戶端。

## Spring Cloud Gateway 的斷言是什麼？

斷言（Predicate）這個詞聽起來極其深奧，它是一種編程術語，我們生活中根本就不會用它。說白了它就是對一個表達式進行 if 判斷，結果爲真或假，如果爲真則做這件事，否則做那件事。

在 Gateway 中，如果客戶端發送的請求滿足了斷言的條件，則映射到指定的路由器，就能轉發到指定的服務上進行處理。

斷言配置的示例如下，配置了兩個路由規則，有一個 predicates 斷言配置，當請求 url 中包含 `api/thirdparty`，就匹配到了第一個路由 `route_thirdparty`。

![斷言配置示例](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/spring-cloud-gateway-predicate-example.png)

常見的路由斷言規則如下圖所示：

![Spring Cloud GateWay 路由斷言規則](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/spring-cloud-gateway-predicate-rules.png)

## Spring Cloud Gateway 的路由和斷言是什麼關係？

Route 路由和 Predicate 斷言的對應關係如下：：

![路由和斷言的對應關係](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/spring-cloud-gateway-predicate-route.png)

- **一對多**：一個路由規則可以包含多個斷言。如上圖中路由 Route1 配置了三個斷言 Predicate。
- **同時滿足**：如果一個路由規則中有多個斷言，則需要同時滿足才能匹配。如上圖中路由 Route2 配置了兩個斷言，客戶端發送的請求必須同時滿足這兩個斷言，才能匹配路由 Route2。
- **第一個匹配成功**：如果一個請求可以匹配多個路由，則映射第一個匹配成功的路由。如上圖所示，客戶端發送的請求滿足 Route3 和 Route4 的斷言，但是 Route3 的配置在配置文件中靠前，所以只會匹配 Route3。

## Spring Cloud Gateway 如何實現動態路由？

在使用 Spring Cloud Gateway 的時候，官方文檔提供的方案總是基於配置文件或代碼配置的方式。

Spring Cloud Gateway 作爲微服務的入口，需要儘量避免重啓，而現在配置更改需要重啓服務不能滿足實際生產過程中的動態刷新、實時變更的業務需求，所以我們需要在 Spring Cloud Gateway 運行時動態配置網關。

實現動態路由的方式有很多種，其中一種推薦的方式是基於 Nacos 註冊中心來做。 Spring Cloud Gateway 可以從註冊中心獲取服務的元數據（例如服務名稱、路徑等），然後根據這些信息自動生成路由規則。這樣，當你添加、移除或更新服務實例時，網關會自動感知並相應地調整路由規則，無需手動維護路由配置。

其實這些複雜的步驟並不需要我們手動實現，通過 Nacos Server 和 Spring Cloud Alibaba Nacos Config 即可實現配置的動態變更，官方文檔地址：<https://github.com/alibaba/spring-cloud-alibaba/wiki/Nacos-config> 。

## Spring Cloud Gateway 的過濾器有哪些？

過濾器 Filter 按照請求和響應可以分爲兩種：

- **Pre 類型**：在請求被轉發到微服務之前，對請求進行攔截和修改，例如參數校驗、權限校驗、流量監控、日誌輸出以及協議轉換等操作。
- **Post 類型**：微服務處理完請求後，返回響應給網關，網關可以再次進行處理，例如修改響應內容或響應頭、日誌輸出、流量監控等。

另外一種分類是按照過濾器 Filter 作用的範圍進行劃分：

- **GatewayFilter**：局部過濾器，應用在單個路由或一組路由上的過濾器。標紅色表示比較常用的過濾器。
- **GlobalFilter**：全局過濾器，應用在所有路由上的過濾器。

### 局部過濾器

常見的局部過濾器如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/spring-cloud-gateway-gatewayfilters.png)

具體怎麼用呢？這裏有個示例，如果 URL 匹配成功，則去掉 URL 中的 “api”。

```yaml
filters: #過濾器
  - RewritePath=/api/(?<segment>.*),/$\{segment} # 將跳轉路徑中包含的 “api” 替換成空
```

當然我們也可以自定義過濾器，本篇不做展開。

### 全局過濾器

常見的全局過濾器如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/api-gateway/spring-cloud-gateway-globalfilters.png)

全局過濾器最常見的用法是進行負載均衡。配置如下所示：

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: route_member # 第三方微服務路由規則
          uri: lb://passjava-member # 負載均衡，將請求轉發到註冊中心註冊的 passjava-member 服務
          predicates: # 斷言
            - Path=/api/member/** # 如果前端請求路徑包含 api/member，則應用這條路由規則
          filters: #過濾器
            - RewritePath=/api/(?<segment>.*),/$\{segment} # 將跳轉路徑中包含的api替換成空
```

這裏有個關鍵字 `lb`，用到了全局過濾器 `LoadBalancerClientFilter`，當匹配到這個路由後，會將請求轉發到 passjava-member 服務，且支持負載均衡轉發，也就是先將 passjava-member 解析成實際的微服務的 host 和 port，然後再轉發給實際的微服務。

## Spring Cloud Gateway 支持限流嗎？

Spring Cloud Gateway 自帶了限流過濾器，對應的接口是 `RateLimiter`，`RateLimiter` 接口只有一個實現類 `RedisRateLimiter` （基於 Redis + Lua 實現的限流），提供的限流功能比較簡易且不易使用。

從 Sentinel 1.6.0 版本開始，Sentinel 引入了 Spring Cloud Gateway 的適配模塊，可以提供兩種資源維度的限流：route 維度和自定義 API 維度。也就是說，Spring Cloud Gateway 可以結合 Sentinel 實現更強大的網關流量控制。

## Spring Cloud Gateway 如何自定義全局異常處理？

在 SpringBoot 項目中，我們捕獲全局異常只需要在項目中配置 `@RestControllerAdvice`和 `@ExceptionHandler`就可以了。不過，這種方式在 Spring Cloud Gateway 下不適用。

Spring Cloud Gateway 提供了多種全局處理的方式，比較常用的一種是實現`ErrorWebExceptionHandler`並重寫其中的`handle`方法。

```java
@Order(-1)
@Component
@RequiredArgsConstructor
public class GlobalErrorWebExceptionHandler implements ErrorWebExceptionHandler {
    private final ObjectMapper objectMapper;

    @Override
    public Mono<Void> handle(ServerWebExchange exchange, Throwable ex) {
    // ...
    }
}
```

## 參考

- Spring Cloud Gateway 官方文檔：<https://cloud.spring.io/spring-cloud-gateway/reference/html/>
- Creating a custom Spring Cloud Gateway Filter：<https://spring.io/blog/2022/08/26/creating-a-custom-spring-cloud-gateway-filter>
- 全局異常處理: <https://zhuanlan.zhihu.com/p/347028665>

<!-- @include: @article-footer.snippet.md -->

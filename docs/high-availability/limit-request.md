---
title: 服務限流詳解
category: 高可用
icon: limit_rate
---

針對軟件系統來說，限流就是對請求的速率進行限制，避免瞬時的大量請求擊垮軟件系統。畢竟，軟件系統的處理能力是有限的。如果說超過了其處理能力的範圍，軟件系統可能直接就掛掉了。

限流可能會導致用戶的請求無法被正確處理或者無法立即被處理，不過，這往往也是權衡了軟件系統的穩定性之後得到的最優解。

現實生活中，處處都有限流的實際應用，就比如排隊買票是爲了避免大量用戶湧入購票而導致售票員無法處理。

## 常見限流算法有哪些？

簡單介紹 4 種非常好理解並且容易實現的限流算法！

> 圖片來源於 InfoQ 的一篇文章[《分佈式服務限流實戰，已經爲你排好坑了》](https://www.infoq.cn/article/Qg2tX8fyw5Vt-f3HH673)。

### 固定窗口計數器算法

固定窗口其實就是時間窗口，其原理是將時間劃分爲固定大小的窗口，在每個窗口內限制請求的數量或速率，即固定窗口計數器算法規定了系統單位時間處理的請求數量。

假如我們規定系統中某個接口 1 分鐘只能被訪問 33 次的話，使用固定窗口計數器算法的實現思路如下：

- 將時間劃分固定大小窗口，這裏是 1 分鐘一個窗口。
- 給定一個變量 `counter` 來記錄當前接口處理的請求數量，初始值爲 0（代表接口當前 1 分鐘內還未處理請求）。
- 1 分鐘之內每處理一個請求之後就將 `counter+1` ，當 `counter=33` 之後（也就是說在這 1 分鐘內接口已經被訪問 33 次的話），後續的請求就會被全部拒絕。
- 等到 1 分鐘結束後，將 `counter` 重置 0，重新開始計數。

![固定窗口計數器算法](https://static001.infoq.cn/resource/image/8d/15/8ded7a2b90e1482093f92fff555b3615.png)

優點：實現簡單，易於理解。

缺點：

- 限流不夠平滑。例如，我們限制某個接口每分鐘只能訪問 30 次，假設前 30 秒就有 30 個請求到達的話，那後續 30 秒將無法處理請求，這是不可取的，用戶體驗極差！
- 無法保證限流速率，因而無法應對突然激增的流量。例如，我們限制某個接口 1 分鐘只能訪問 1000 次，該接口的 QPS 爲 500，前 55s 這個接口 1 個請求沒有接收，後 1s 突然接收了 1000 個請求。然後，在當前場景下，這 1000 個請求在 1s 內是沒辦法被處理的，系統直接就被瞬時的大量請求給擊垮了。

### 滑動窗口計數器算法

**滑動窗口計數器算法** 算的上是固定窗口計數器算法的升級版，限流的顆粒度更小。

滑動窗口計數器算法相比於固定窗口計數器算法的優化在於：**它把時間以一定比例分片** 。

例如我們的接口限流每分鐘處理 60 個請求，我們可以把 1 分鐘分爲 60 個窗口。每隔 1 秒移動一次，每個窗口一秒只能處理不大於 `60(請求數)/60（窗口數）` 的請求， 如果當前窗口的請求計數總和超過了限制的數量的話就不再處理其他請求。

很顯然， **當滑動窗口的格子劃分的越多，滑動窗口的滾動就越平滑，限流的統計就會越精確。**

![滑動窗口計數器算法](https://static001.infoq.cn/resource/image/ae/15/ae4d3cd14efb8dc7046d691c90264715.png)

優點：

- 相比於固定窗口算法，滑動窗口計數器算法可以應對突然激增的流量。
- 相比於固定窗口算法，滑動窗口計數器算法的顆粒度更小，可以提供更精確的限流控制。

缺點：

- 與固定窗口計數器算法類似，滑動窗口計數器算法依然存在限流不夠平滑的問題。
- 相比較於固定窗口計數器算法，滑動窗口計數器算法實現和理解起來更復雜一些。

### 漏桶算法

我們可以把發請求的動作比作成注水到桶中，我們處理請求的過程可以比喻爲漏桶漏水。我們往桶中以任意速率流入水，以一定速率流出水。當水超過桶流量則丟棄，因爲桶容量是不變的，保證了整體的速率。

如果想要實現這個算法的話也很簡單，準備一個隊列用來保存請求，然後我們定期從隊列中拿請求來執行就好了（和消息隊列削峯/限流的思想是一樣的）。

![漏桶算法](https://static001.infoq.cn/resource/image/75/03/75938d1010138ce66e38c6ed0392f103.png)

優點：

- 實現簡單，易於理解。
- 可以控制限流速率，避免網絡擁塞和系統過載。

缺點：

- 無法應對突然激增的流量，因爲只能以固定的速率處理請求，對系統資源利用不夠友好。
- 桶流入水（發請求）的速率如果一直大於桶流出水（處理請求）的速率的話，那麼桶會一直是滿的，一部分新的請求會被丟棄，導致服務質量下降。

實際業務場景中，基本不會使用漏桶算法。

### 令牌桶算法

令牌桶算法也比較簡單。和漏桶算法算法一樣，我們的主角還是桶（這限流算法和桶過不去啊）。不過現在桶裏裝的是令牌了，請求在被處理之前需要拿到一個令牌，請求處理完畢之後將這個令牌丟棄（刪除）。我們根據限流大小，按照一定的速率往桶裏添加令牌。如果桶裝滿了，就不能繼續往裏面繼續添加令牌了。

![令牌桶算法](https://static001.infoq.cn/resource/image/ec/93/eca0e5eaa35dac938c673fecf2ec9a93.png)

優點：

- 可以限制平均速率和應對突然激增的流量。
- 可以動態調整生成令牌的速率。

缺點：

- 如果令牌產生速率和桶的容量設置不合理，可能會出現問題比如大量的請求被丟棄、系統過載。
- 相比於其他限流算法，實現和理解起來更復雜一些。

## 針對什麼來進行限流？

實際項目中，還需要確定限流對象，也就是針對什麼來進行限流。常見的限流對象如下：

- IP ：針對 IP 進行限流，適用面較廣，簡單粗暴。
- 業務 ID：挑選唯一的業務 ID 以實現更針對性地限流。例如，基於用戶 ID 進行限流。
- 個性化：根據用戶的屬性或行爲，進行不同的限流策略。例如， VIP 用戶不限流，而普通用戶限流。根據系統的運行指標（如 QPS、併發調用數、系統負載等），動態調整限流策略。例如，當系統負載較高的時候，控制每秒通過的請求減少。

針對 IP 進行限流是目前比較常用的一個方案。不過，實際應用中需要注意用戶真實 IP 地址的正確獲取。常用的真實 IP 獲取方法有 X-Forwarded-For 和 TCP Options 字段承載真實源 IP 信息。雖然 X-Forwarded-For 字段可能會被僞造，但因爲其實現簡單方便，很多項目還是直接用的這種方法。

除了我上面介紹到的限流對象之外，還有一些其他較爲複雜的限流對象策略，比如阿里的 Sentinel 還支持 [基於調用關係的限流](https://github.com/alibaba/Sentinel/wiki/流量控制#基於調用關係的流量控制)（包括基於調用方限流、基於調用鏈入口限流、關聯流量限流等）以及更細維度的 [熱點參數限流](https://github.com/alibaba/Sentinel/wiki/熱點參數限流)（實時的統計熱點參數並針對熱點參數的資源調用進行流量控制）。

另外，一個項目可以根據具體的業務需求選擇多種不同的限流對象搭配使用。

## 單機限流怎麼做？

單機限流針對的是單體架構應用。

單機限流可以直接使用 Google Guava 自帶的限流工具類 `RateLimiter` 。 `RateLimiter` 基於令牌桶算法，可以應對突發流量。

> Guava 地址：<https://github.com/google/guava>

除了最基本的令牌桶算法(平滑突發限流)實現之外，Guava 的`RateLimiter`還提供了 **平滑預熱限流** 的算法實現。

平滑突發限流就是按照指定的速率放令牌到桶裏，而平滑預熱限流會有一段預熱時間，預熱時間之內，速率會逐漸提升到配置的速率。

我們下面通過兩個簡單的小例子來詳細瞭解吧！

我們直接在項目中引入 Guava 相關的依賴即可使用。

```xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>31.0.1-jre</version>
</dependency>
```

下面是一個簡單的 Guava 平滑突發限流的 Demo。

```java
import com.google.common.util.concurrent.RateLimiter;

/**
 * 微信搜 JavaGuide 回覆"面試突擊"即可免費領取個人原創的 Java 面試手冊
 *
 * @author Guide哥
 * @date 2021/10/08 19:12
 **/
public class RateLimiterDemo {

    public static void main(String[] args) {
        // 1s 放 5 個令牌到桶裏也就是 0.2s 放 1個令牌到桶裏
        RateLimiter rateLimiter = RateLimiter.create(5);
        for (int i = 0; i < 10; i++) {
            double sleepingTime = rateLimiter.acquire(1);
            System.out.printf("get 1 tokens: %ss%n", sleepingTime);
        }
    }
}

```

輸出：

```bash
get 1 tokens: 0.0s
get 1 tokens: 0.188413s
get 1 tokens: 0.197811s
get 1 tokens: 0.198316s
get 1 tokens: 0.19864s
get 1 tokens: 0.199363s
get 1 tokens: 0.193997s
get 1 tokens: 0.199623s
get 1 tokens: 0.199357s
get 1 tokens: 0.195676s
```

下面是一個簡單的 Guava 平滑預熱限流的 Demo。

```java
import com.google.common.util.concurrent.RateLimiter;
import java.util.concurrent.TimeUnit;

/**
 * 微信搜 JavaGuide 回覆"面試突擊"即可免費領取個人原創的 Java 面試手冊
 *
 * @author Guide哥
 * @date 2021/10/08 19:12
 **/
public class RateLimiterDemo {

    public static void main(String[] args) {
        // 1s 放 5 個令牌到桶裏也就是 0.2s 放 1個令牌到桶裏
        // 預熱時間爲3s,也就說剛開始的 3s 內發牌速率會逐漸提升到 0.2s 放 1 個令牌到桶裏
        RateLimiter rateLimiter = RateLimiter.create(5, 3, TimeUnit.SECONDS);
        for (int i = 0; i < 20; i++) {
            double sleepingTime = rateLimiter.acquire(1);
            System.out.printf("get 1 tokens: %sds%n", sleepingTime);
        }
    }
}
```

輸出：

```bash
get 1 tokens: 0.0s
get 1 tokens: 0.561919s
get 1 tokens: 0.516931s
get 1 tokens: 0.463798s
get 1 tokens: 0.41286s
get 1 tokens: 0.356172s
get 1 tokens: 0.300489s
get 1 tokens: 0.252545s
get 1 tokens: 0.203996s
get 1 tokens: 0.198359s
```

另外，**Bucket4j** 是一個非常不錯的基於令牌/漏桶算法的限流庫。

> Bucket4j 地址：<https://github.com/vladimir-bukhtoyarov/bucket4j>

相對於，Guava 的限流工具類來說，Bucket4j 提供的限流功能更加全面。不僅支持單機限流和分佈式限流，還可以集成監控，搭配 Prometheus 和 Grafana 使用。

不過，畢竟 Guava 也只是一個功能全面的工具類庫，其提供的開箱即用的限流功能在很多單機場景下還是比較實用的。

Spring Cloud Gateway 中自帶的單機限流的早期版本就是基於 Bucket4j 實現的。後來，替換成了 **Resilience4j**。

Resilience4j 是一個輕量級的容錯組件，其靈感來自於 Hystrix。自[Netflix 宣佈不再積極開發 Hystrix](https://github.com/Netflix/Hystrix/commit/a7df971cbaddd8c5e976b3cc5f14013fe6ad00e6) 之後，Spring 官方和 Netflix 都更推薦使用 Resilience4j 來做限流熔斷。

> Resilience4j 地址: <https://github.com/resilience4j/resilience4j>

一般情況下，爲了保證系統的高可用，項目的限流和熔斷都是要一起做的。

Resilience4j 不僅提供限流，還提供了熔斷、負載保護、自動重試等保障系統高可用開箱即用的功能。並且，Resilience4j 的生態也更好，很多網關都使用 Resilience4j 來做限流熔斷的。

因此，在絕大部分場景下 Resilience4j 或許會是更好的選擇。如果是一些比較簡單的限流場景的話，Guava 或者 Bucket4j 也是不錯的選擇。

## 分佈式限流怎麼做？

分佈式限流針對的分佈式/微服務應用架構應用，在這種架構下，單機限流就不適用了，因爲會存在多種服務，並且一種服務也可能會被部署多份。

分佈式限流常見的方案：

- **藉助中間件限流**：可以藉助 Sentinel 或者使用 Redis 來自己實現對應的限流邏輯。
- **網關層限流**：比較常用的一種方案，直接在網關層把限流給安排上了。不過，通常網關層限流通常也需要藉助到中間件/框架。就比如 Spring Cloud Gateway 的分佈式限流實現`RedisRateLimiter`就是基於 Redis+Lua 來實現的，再比如 Spring Cloud Gateway 還可以整合 Sentinel 來做限流。

如果你要基於 Redis 來手動實現限流邏輯的話，建議配合 Lua 腳本來做。

**爲什麼建議 Redis+Lua 的方式？** 主要有兩點原因：

- **減少了網絡開銷**：我們可以利用 Lua 腳本來批量執行多條 Redis 命令，這些 Redis 命令會被提交到 Redis 服務器一次性執行完成，大幅減小了網絡開銷。
- **原子性**：一段 Lua 腳本可以視作一條命令執行，一段 Lua 腳本執行過程中不會有其他腳本或 Redis 命令同時執行，保證了操作不會被其他指令插入或打擾。

我這裏就不放具體的限流腳本代碼了，網上也有很多現成的優秀的限流腳本供你參考，就比如 Apache 網關項目 ShenYu 的 RateLimiter 限流插件就基於 Redis + Lua 實現了令牌桶算法/併發令牌桶算法、漏桶算法、滑動窗口算法。

> ShenYu 地址: <https://github.com/apache/incubator-shenyu>

![ShenYu 限流腳本](https://oss.javaguide.cn/github/javaguide/high-availability/limit-request/shenyu-ratelimit-lua-scripts.png)

另外，如果不想自己寫 Lua 腳本的話，也可以直接利用 Redisson 中的 `RRateLimiter` 來實現分佈式限流，其底層實現就是基於 Lua 代碼+令牌桶算法。

Redisson 是一個開源的 Java 語言 Redis 客戶端，提供了很多開箱即用的功能，比如 Java 中常用的數據結構實現、分佈式鎖、延遲隊列等等。並且，Redisson 還支持 Redis 單機、Redis Sentinel、Redis Cluster 等多種部署架構。

`RRateLimiter` 的使用方式非常簡單。我們首先需要獲取一個`RRateLimiter`對象，直接通過 Redisson 客戶端獲取即可。然後，設置限流規則就好。

```java
// 創建一個 Redisson 客戶端實例
RedissonClient redissonClient = Redisson.create();
// 獲取一個名爲 "javaguide.limiter" 的限流器對象
RRateLimiter rateLimiter = redissonClient.getRateLimiter("javaguide.limiter");
// 嘗試設置限流器的速率爲每小時 100 次
// RateType 有兩種，OVERALL是全侷限流,ER_CLIENT是單Client限流（可以認爲就是單機限流）
rateLimiter.trySetRate(RateType.OVERALL, 100, 1, RateIntervalUnit.HOURS);
```

接下來我們調用`acquire()`方法或`tryAcquire()`方法即可獲取許可。

```java
// 獲取一個許可，如果超過限流器的速率則會等待
// acquire()是同步方法，對應的異步方法：acquireAsync()
rateLimiter.acquire(1);
// 嘗試在 5 秒內獲取一個許可，如果成功則返回 true，否則返回 false
// tryAcquire()是同步方法，對應的異步方法：tryAcquireAsync()
boolean res = rateLimiter.tryAcquire(1, 5, TimeUnit.SECONDS);
```

## 總結

這篇文章主要介紹了常見的限流算法、限流對象的選擇以及單機限流和分佈式限流分別應該怎麼做。

## 參考

- 服務治理之輕量級熔斷框架 Resilience4j：<https://xie.infoq.cn/article/14786e571c1a4143ad1ef8f19>
- 超詳細的 Guava RateLimiter 限流原理解析：<https://cloud.tencent.com/developer/article/1408819>
- 實戰 Spring Cloud Gateway 之限流篇 👍：<https://www.aneasystone.com/archives/2020/08/spring-cloud-gateway-current-limiting.html>
- 詳解 Redisson 分佈式限流的實現原理：<https://juejin.cn/post/7199882882138898489>
- 一文詳解 Java 限流接口實現 - 阿里雲開發者：<https://mp.weixin.qq.com/s/A5VYjstIDeVvizNK2HkrTQ>
- 分佈式限流方案的探索與實踐 - 騰訊雲開發者：<https://mp.weixin.qq.com/s/MJbEQROGlThrHSwCjYB_4Q>

<!-- @include: @article-footer.snippet.md -->

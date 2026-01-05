---
title: Dubbo常見問題總結
category: 分佈式
tag:
  - rpc
---

::: tip

- Dubbo3 已經發布，這篇文章是基於 Dubbo2 寫的。Dubbo3 基於 Dubbo2 演進而來，在保持原有核心功能特性的同時， Dubbo3 在易用性、超大規模微服務實踐、雲原生基礎設施適配、安全設計等幾大方向上進行了全面升級。
- 本文中的很多鏈接已經失效，主要原因是因爲 Dubbo 官方文檔進行了修改導致 URL 失效。

:::

這篇文章是我根據官方文檔以及自己平時的使用情況，對 Dubbo 所做的一個總結。歡迎補充！

## Dubbo 基礎

### 什麼是 Dubbo?

![Dubbo 官網](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/rpc/dubbo.org-overview.png)

[Apache Dubbo](https://github.com/apache/dubbo) |ˈdʌbəʊ| 是一款高性能、輕量級的開源 WEB 和 RPC 框架。

根據 [Dubbo 官方文檔](https://dubbo.apache.org/zh/)的介紹，Dubbo 提供了六大核心能力

1. 面向接口代理的高性能 RPC 調用。
2. 智能容錯和負載均衡。
3. 服務自動註冊和發現。
4. 高度可擴展能力。
5. 運行期流量調度。
6. 可視化的服務治理與運維。

![Dubbo提供的六大核心能力](https://oss.javaguide.cn/%E6%BA%90%E7%A0%81/dubbo/dubbo%E6%8F%90%E4%BE%9B%E7%9A%84%E5%85%AD%E5%A4%A7%E6%A0%B8%E5%BF%83%E8%83%BD%E5%8A%9B.png)

簡單來說就是：**Dubbo 不光可以幫助我們調用遠程服務，還提供了一些其他開箱即用的功能比如智能負載均衡。**

Dubbo 目前已經有接近 34.4 k 的 Star 。

在 **2020 年度 OSC 中國開源項目** 評選活動中，Dubbo 位列開發框架和基礎組件類項目的第 7 名。相比幾年前來說，熱度和排名有所下降。

![](https://oss.javaguide.cn/%E6%BA%90%E7%A0%81/dubbo/image-20210107153159545.png)

Dubbo 是由阿里開源，後來加入了 Apache 。正是由於 Dubbo 的出現，才使得越來越多的公司開始使用以及接受分佈式架構。

### 爲什麼要用 Dubbo?

隨着互聯網的發展，網站的規模越來越大，用戶數量越來越多。單一應用架構、垂直應用架構無法滿足我們的需求，這個時候分佈式服務架構就誕生了。

分佈式服務架構下，系統被拆分成不同的服務比如短信服務、安全服務，每個服務獨立提供系統的某個核心服務。

我們可以使用 Java RMI（Java Remote Method Invocation）、Hessian 這種支持遠程調用的框架來簡單地暴露和引用遠程服務。但是！當服務越來越多之後，服務調用關係越來越複雜。當應用訪問壓力越來越大後，負載均衡以及服務監控的需求也迫在眉睫。我們可以用 F5 這類硬件來做負載均衡，但這樣增加了成本，並且存在單點故障的風險。

不過，Dubbo 的出現讓上述問題得到了解決。**Dubbo 幫助我們解決了什麼問題呢？**

1. **負載均衡**：同一個服務部署在不同的機器時該調用哪一臺機器上的服務。
2. **服務調用鏈路生成**：隨着系統的發展，服務越來越多，服務間依賴關係變得錯蹤複雜，甚至分不清哪個應用要在哪個應用之前啓動，架構師都不能完整的描述應用的架構關係。Dubbo 可以爲我們解決服務之間互相是如何調用的。
3. **服務訪問壓力以及時長統計、資源調度和治理**：基於訪問壓力實時管理集羣容量，提高集羣利用率。
4. ……

![Dubbo 能力概覽](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/rpc/dubbo-features-overview.jpg)

另外，Dubbo 除了能夠應用在分佈式系統中，也可以應用在現在比較火的微服務系統中。不過，由於 Spring Cloud 在微服務中應用更加廣泛，所以，我覺得一般我們提 Dubbo 的話，大部分是分佈式系統的情況。

**我們剛剛提到了分佈式這個概念，下面再給大家介紹一下什麼是分佈式？爲什麼要分佈式？**

## 分佈式基礎

### 什麼是分佈式?

分佈式或者說 SOA 分佈式重要的就是面向服務，說簡單的分佈式就是我們把整個系統拆分成不同的服務然後將這些服務放在不同的服務器上減輕單體服務的壓力提高併發量和性能。比如電商系統可以簡單地拆分成訂單系統、商品系統、登錄系統等等，拆分之後的每個服務可以部署在不同的機器上，如果某一個服務的訪問量比較大的話也可以將這個服務同時部署在多臺機器上。

![分佈式事務示意圖](https://oss.javaguide.cn/java-guide-blog/%E5%88%86%E5%B8%83%E5%BC%8F%E4%BA%8B%E5%8A%A1%E7%A4%BA%E6%84%8F%E5%9B%BE.png)

### 爲什麼要分佈式?

從開發角度來講單體應用的代碼都集中在一起，而分佈式系統的代碼根據業務被拆分。所以，每個團隊可以負責一個服務的開發，這樣提升了開發效率。另外，代碼根據業務拆分之後更加便於維護和擴展。

另外，我覺得將系統拆分成分佈式之後不光便於系統擴展和維護，更能提高整個系統的性能。你想一想嘛？把整個系統拆分成不同的服務/系統，然後每個服務/系統 單獨部署在一臺服務器上，是不是很大程度上提高了系統性能呢？

## Dubbo 架構

### Dubbo 架構中的核心角色有哪些？

[官方文檔中的框架設計章節](https://dubbo.apache.org/zh/docs/v2.7/dev/design/) 已經介紹的非常詳細了，我這裏把一些比較重要的點再提一下。

![dubbo-relation](https://oss.javaguide.cn/%E6%BA%90%E7%A0%81/dubbo/dubbo-relation.jpg)

上述節點簡單介紹以及他們之間的關係：

- **Container：** 服務運行容器，負責加載、運行服務提供者。必須。
- **Provider：** 暴露服務的服務提供方，會向註冊中心註冊自己提供的服務。必須。
- **Consumer：** 調用遠程服務的服務消費方，會向註冊中心訂閱自己所需的服務。必須。
- **Registry：** 服務註冊與發現的註冊中心。註冊中心會返回服務提供者地址列表給消費者。非必須。
- **Monitor：** 統計服務的調用次數和調用時間的監控中心。服務消費者和提供者會定時發送統計數據到監控中心。 非必須。

### Dubbo 中的 Invoker 概念瞭解麼？

`Invoker` 是 Dubbo 領域模型中非常重要的一個概念，你如果閱讀過 Dubbo 源碼的話，你會無數次看到這玩意。就比如下面我要說的負載均衡這塊的源碼中就有大量 `Invoker` 的身影。

簡單來說，`Invoker` 就是 Dubbo 對遠程調用的抽象。

![dubbo_rpc_invoke.jpg](https://oss.javaguide.cn/java-guide-blog/dubbo_rpc_invoke.jpg)

按照 Dubbo 官方的話來說，`Invoker` 分爲

- 服務提供 `Invoker`
- 服務消費 `Invoker`

假如我們需要調用一個遠程方法，我們需要動態代理來屏蔽遠程調用的細節吧！我們屏蔽掉的這些細節就依賴對應的 `Invoker` 實現， `Invoker` 實現了真正的遠程服務調用。

### Dubbo 的工作原理了解麼？

下圖是 Dubbo 的整體設計，從下至上分爲十層，各層均爲單向依賴。

> 左邊淡藍背景的爲服務消費方使用的接口，右邊淡綠色背景的爲服務提供方使用的接口，位於中軸線上的爲雙方都用到的接口。

![dubbo-framework](https://oss.javaguide.cn/source-code/dubbo/dubbo-framework.jpg)

- **config 配置層**：Dubbo 相關的配置。支持代碼配置，同時也支持基於 Spring 來做配置，以 `ServiceConfig`, `ReferenceConfig` 爲中心
- **proxy 服務代理層**：調用遠程方法像調用本地的方法一樣簡單的一個關鍵，真實調用過程依賴代理類，以 `ServiceProxy` 爲中心。
- **registry 註冊中心層**：封裝服務地址的註冊與發現。
- **cluster 路由層**：封裝多個提供者的路由及負載均衡，並橋接註冊中心，以 `Invoker` 爲中心。
- **monitor 監控層**：RPC 調用次數和調用時間監控，以 `Statistics` 爲中心。
- **protocol 遠程調用層**：封裝 RPC 調用，以 `Invocation`, `Result` 爲中心。
- **exchange 信息交換層**：封裝請求響應模式，同步轉異步，以 `Request`, `Response` 爲中心。
- **transport 網絡傳輸層**：抽象 mina 和 netty 爲統一接口，以 `Message` 爲中心。
- **serialize 數據序列化層**：對需要在網絡傳輸的數據進行序列化。

### Dubbo 的 SPI 機制瞭解麼？ 如何擴展 Dubbo 中的默認實現？

SPI（Service Provider Interface） 機制被大量用在開源項目中，它可以幫助我們動態尋找服務/功能（比如負載均衡策略）的實現。

SPI 的具體原理是這樣的：我們將接口的實現類放在配置文件中，我們在程序運行過程中讀取配置文件，通過反射加載實現類。這樣，我們可以在運行的時候，動態替換接口的實現類。和 IoC 的解耦思想是類似的。

Java 本身就提供了 SPI 機制的實現。不過，Dubbo 沒有直接用，而是對 Java 原生的 SPI 機制進行了增強，以便更好滿足自己的需求。

**那我們如何擴展 Dubbo 中的默認實現呢？**

比如說我們想要實現自己的負載均衡策略，我們創建對應的實現類 `XxxLoadBalance` 實現 `LoadBalance` 接口或者 `AbstractLoadBalance` 類。

```java
package com.xxx;

import org.apache.dubbo.rpc.cluster.LoadBalance;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.RpcException;

public class XxxLoadBalance implements LoadBalance {
    public <T> Invoker<T> select(List<Invoker<T>> invokers, Invocation invocation) throws RpcException {
        // ...
    }
}
```

我們將這個實現類的路徑寫入到`resources` 目錄下的 `META-INF/dubbo/org.apache.dubbo.rpc.cluster.LoadBalance`文件中即可。

```java
src
 |-main
    |-java
        |-com
            |-xxx
                |-XxxLoadBalance.java (實現LoadBalance接口)
    |-resources
        |-META-INF
            |-dubbo
                |-org.apache.dubbo.rpc.cluster.LoadBalance (純文本文件，內容爲：xxx=com.xxx.XxxLoadBalance)
```

`org.apache.dubbo.rpc.cluster.LoadBalance`

```plain
xxx=com.xxx.XxxLoadBalance
```

其他還有很多可供擴展的選擇，你可以在[官方文檔](https://cn.dubbo.apache.org/zh-cn/overview/home/)中找到。

### Dubbo 的微內核架構瞭解嗎？

Dubbo 採用 微內核（Microkernel） + 插件（Plugin） 模式，簡單來說就是微內核架構。微內核只負責組裝插件。

**何爲微內核架構呢？** 《軟件架構模式》 這本書是這樣介紹的：

> 微內核架構模式（有時被稱爲插件架構模式）是實現基於產品應用程序的一種自然模式。基於產品的應用程序是已經打包好並且擁有不同版本，可作爲第三方插件下載的。然後，很多公司也在開發、發佈自己內部商業應用像有版本號、說明及可加載插件式的應用軟件（這也是這種模式的特徵）。微內核系統可讓用戶添加額外的應用如插件，到核心應用，繼而提供了可擴展性和功能分離的用法。

微內核架構包含兩類組件：**核心系統（core system）** 和 **插件模塊（plug-in modules）**。

![](https://oss.javaguide.cn/source-code/dubbo/%E5%BE%AE%E5%86%85%E6%A0%B8%E6%9E%B6%E6%9E%84%E7%A4%BA%E6%84%8F%E5%9B%BE.png)

核心系統提供系統所需核心能力，插件模塊可以擴展系統的功能。因此， 基於微內核架構的系統，非常易於擴展功能。

我們常見的一些 IDE，都可以看作是基於微內核架構設計的。絕大多數 IDE 比如 IDEA、VSCode 都提供了插件來豐富自己的功能。

正是因爲 Dubbo 基於微內核架構，才使得我們可以隨心所欲替換 Dubbo 的功能點。比如你覺得 Dubbo 的序列化模塊實現的不滿足自己要求，沒關係啊！你自己實現一個序列化模塊就好了啊！

通常情況下，微核心都會採用 Factory、IoC、OSGi 等方式管理插件生命週期。Dubbo 不想依賴 Spring 等 IoC 容器，也不想自己造一個小的 IoC 容器（過度設計），因此採用了一種最簡單的 Factory 方式管理插件：**JDK 標準的 SPI 擴展機制** （`java.util.ServiceLoader`）。

### 關於 Dubbo 架構的一些自測小問題

#### 註冊中心的作用瞭解麼？

註冊中心負責服務地址的註冊與查找，相當於目錄服務，服務提供者和消費者只在啓動時與註冊中心交互。

#### 服務提供者宕機後，註冊中心會做什麼？

註冊中心會立即推送事件通知消費者。

#### 監控中心的作用呢？

監控中心負責統計各服務調用次數，調用時間等。

#### 註冊中心和監控中心都宕機的話，服務都會掛掉嗎？

不會。兩者都宕機也不影響已運行的提供者和消費者，消費者在本地緩存了提供者列表。註冊中心和監控中心都是可選的，服務消費者可以直連服務提供者。

## Dubbo 的負載均衡策略

### 什麼是負載均衡？

先來看一下稍微官方點的解釋。下面這段話摘自維基百科對負載均衡的定義：

> 負載均衡改善了跨多個計算資源（例如計算機，計算機集羣，網絡鏈接，中央處理單元或磁盤驅動）的工作負載分佈。負載平衡旨在優化資源使用，最大化吞吐量，最小化響應時間，並避免任何單個資源的過載。使用具有負載平衡而不是單個組件的多個組件可以通過冗餘提高可靠性和可用性。負載平衡通常涉及專用軟件或硬件。

**上面講的大家可能不太好理解，再用通俗的話給大家說一下。**

我們的系統中的某個服務的訪問量特別大，我們將這個服務部署在了多臺服務器上，當客戶端發起請求的時候，多臺服務器都可以處理這個請求。那麼，如何正確選擇處理該請求的服務器就很關鍵。假如，你就要一臺服務器來處理該服務的請求，那該服務部署在多臺服務器的意義就不復存在了。負載均衡就是爲了避免單個服務器響應同一請求，容易造成服務器宕機、崩潰等問題，我們從負載均衡的這四個字就能明顯感受到它的意義。

### Dubbo 提供的負載均衡策略有哪些？

在集羣負載均衡時，Dubbo 提供了多種均衡策略，默認爲 `random` 隨機調用。我們還可以自行擴展負載均衡策略（參考 Dubbo SPI 機制）。

在 Dubbo 中，所有負載均衡實現類均繼承自 `AbstractLoadBalance`，該類實現了 `LoadBalance` 接口，並封裝了一些公共的邏輯。

```java
public abstract class AbstractLoadBalance implements LoadBalance {

    static int calculateWarmupWeight(int uptime, int warmup, int weight) {
    }

    @Override
    public <T> Invoker<T> select(List<Invoker<T>> invokers, URL url, Invocation invocation) {
    }

    protected abstract <T> Invoker<T> doSelect(List<Invoker<T>> invokers, URL url, Invocation invocation);


    int getWeight(Invoker<?> invoker, Invocation invocation) {

    }
}
```

`AbstractLoadBalance` 的實現類有下面這些：

![](https://oss.javaguide.cn/java-guide-blog/image-20210326105257812.png)

官方文檔對負載均衡這部分的介紹非常詳細，推薦小夥伴們看看，地址：[https://dubbo.apache.org/zh/docs/v2.7/dev/source/loadbalance/#m-zhdocsv27devsourceloadbalance](https://dubbo.apache.org/zh/docs/v2.7/dev/source/loadbalance/#m-zhdocsv27devsourceloadbalance) 。

#### RandomLoadBalance

根據權重隨機選擇（對加權隨機算法的實現）。這是 Dubbo 默認採用的一種負載均衡策略。

`RandomLoadBalance` 具體的實現原理非常簡單，假如有兩個提供相同服務的服務器 S1,S2，S1 的權重爲 7，S2 的權重爲 3。

我們把這些權重值分佈在座標區間會得到：S1->[0, 7) ，S2->[7, 10)。我們生成[0, 10) 之間的隨機數，隨機數落到對應的區間，我們就選擇對應的服務器來處理請求。

![RandomLoadBalance](https://oss.javaguide.cn/java-guide-blog/%20RandomLoadBalance.png)

`RandomLoadBalance` 的源碼非常簡單，簡單花幾分鐘時間看一下。

> 以下源碼來自 Dubbo master 分支上的最新的版本 2.7.9。

```java
public class RandomLoadBalance extends AbstractLoadBalance {

    public static final String NAME = "random";

    @Override
    protected <T> Invoker<T> doSelect(List<Invoker<T>> invokers, URL url, Invocation invocation) {

        int length = invokers.size();
        boolean sameWeight = true;
        int[] weights = new int[length];
        int totalWeight = 0;
        // 下面這個for循環的主要作用就是計算所有該服務的提供者的權重之和 totalWeight（），
        // 除此之外，還會檢測每個服務提供者的權重是否相同
        for (int i = 0; i < length; i++) {
            int weight = getWeight(invokers.get(i), invocation);
            totalWeight += weight;
            weights[i] = totalWeight;
            if (sameWeight && totalWeight != weight * (i + 1)) {
                sameWeight = false;
            }
        }
        if (totalWeight > 0 && !sameWeight) {
            // 隨機生成一個 [0, totalWeight) 區間內的數字
            int offset = ThreadLocalRandom.current().nextInt(totalWeight);
            // 判斷會落在哪個服務提供者的區間
            for (int i = 0; i < length; i++) {
                if (offset < weights[i]) {
                    return invokers.get(i);
                }
            }

        return invokers.get(ThreadLocalRandom.current().nextInt(length));
    }

}

```

#### LeastActiveLoadBalance

`LeastActiveLoadBalance` 直譯過來就是**最小活躍數負載均衡**。

這個名字起得有點不直觀，不仔細看官方對活躍數的定義，你壓根不知道這玩意是幹嘛的。

我這麼說吧！初始狀態下所有服務提供者的活躍數均爲 0（每個服務提供者的中特定方法都對應一個活躍數，我在後面的源碼中會提到），每收到一個請求後，對應的服務提供者的活躍數 +1，當這個請求處理完之後，活躍數 -1。

因此，**Dubbo 就認爲誰的活躍數越少，誰的處理速度就越快，性能也越好，這樣的話，我就優先把請求給活躍數少的服務提供者處理。**

**如果有多個服務提供者的活躍數相等怎麼辦？**

很簡單，那就再走一遍 `RandomLoadBalance` 。

```java
public class LeastActiveLoadBalance extends AbstractLoadBalance {

    public static final String NAME = "leastactive";

    @Override
    protected <T> Invoker<T> doSelect(List<Invoker<T>> invokers, URL url, Invocation invocation) {
        int length = invokers.size();
        int leastActive = -1;
        int leastCount = 0;
        int[] leastIndexes = new int[length];
        int[] weights = new int[length];
        int totalWeight = 0;
        int firstWeight = 0;
        boolean sameWeight = true;
        // 這個 for 循環的主要作用是遍歷 invokers 列表，找出活躍數最小的 Invoker
        // 如果有多個 Invoker 具有相同的最小活躍數，還會記錄下這些 Invoker 在 invokers 集合中的下標，並累加它們的權重，比較它們的權重值是否相等
        for (int i = 0; i < length; i++) {
            Invoker<T> invoker = invokers.get(i);
            // 獲取 invoker 對應的活躍(active)數
            int active = RpcStatus.getStatus(invoker.getUrl(), invocation.getMethodName()).getActive();
            int afterWarmup = getWeight(invoker, invocation);
            weights[i] = afterWarmup;
            if (leastActive == -1 || active < leastActive) {
                leastActive = active;
                leastCount = 1;
                leastIndexes[0] = i;
                totalWeight = afterWarmup;
                firstWeight = afterWarmup;
                sameWeight = true;
            } else if (active == leastActive) {
                leastIndexes[leastCount++] = i;
                totalWeight += afterWarmup;
                if (sameWeight && afterWarmup != firstWeight) {
                    sameWeight = false;
                }
            }
        }
       // 如果只有一個 Invoker 具有最小的活躍數，此時直接返回該 Invoker 即可
        if (leastCount == 1) {
            return invokers.get(leastIndexes[0]);
        }
        // 如果有多個 Invoker 具有相同的最小活躍數，但它們之間的權重不同
        // 這裏的處理方式就和  RandomLoadBalance 一致了
        if (!sameWeight && totalWeight > 0) {
            int offsetWeight = ThreadLocalRandom.current().nextInt(totalWeight);
            for (int i = 0; i < leastCount; i++) {
                int leastIndex = leastIndexes[i];
                offsetWeight -= weights[leastIndex];
                if (offsetWeight < 0) {
                    return invokers.get(leastIndex);
                }
            }
        }
        return invokers.get(leastIndexes[ThreadLocalRandom.current().nextInt(leastCount)]);
    }
}

```

活躍數是通過 `RpcStatus` 中的一個 `ConcurrentMap` 保存的，根據 URL 以及服務提供者被調用的方法的名稱，我們便可以獲取到對應的活躍數。也就是說服務提供者中的每一個方法的活躍數都是互相獨立的。

```java
public class RpcStatus {

    private static final ConcurrentMap<String, ConcurrentMap<String, RpcStatus>> METHOD_STATISTICS =
            new ConcurrentHashMap<String, ConcurrentMap<String, RpcStatus>>();

   public static RpcStatus getStatus(URL url, String methodName) {
        String uri = url.toIdentityString();
        ConcurrentMap<String, RpcStatus> map = METHOD_STATISTICS.computeIfAbsent(uri, k -> new ConcurrentHashMap<>());
        return map.computeIfAbsent(methodName, k -> new RpcStatus());
    }
    public int getActive() {
        return active.get();
    }

}
```

#### ConsistentHashLoadBalance

`ConsistentHashLoadBalance` 小夥伴們應該也不會陌生，在分庫分表、各種集羣中就經常使用這個負載均衡策略。

`ConsistentHashLoadBalance` 即**一致性 Hash 負載均衡策略**。 `ConsistentHashLoadBalance` 中沒有權重的概念，具體是哪個服務提供者處理請求是由你的請求的參數決定的，也就是說相同參數的請求總是發到同一個服務提供者。

![](https://oss.javaguide.cn/java-guide-blog/consistent-hash-data-incline.jpg)

另外，Dubbo 爲了避免數據傾斜問題（節點不夠分散，大量請求落到同一節點），還引入了虛擬節點的概念。通過虛擬節點可以讓節點更加分散，有效均衡各個節點的請求量。

![](https://oss.javaguide.cn/java-guide-blog/consistent-hash-invoker.jpg)

官方有詳細的源碼分析：[https://dubbo.apache.org/zh/docs/v2.7/dev/source/loadbalance/#23-consistenthashloadbalance](https://dubbo.apache.org/zh/docs/v2.7/dev/source/loadbalance/#23-consistenthashloadbalance) 。這裏還有一個相關的 [PR#5440](https://github.com/apache/dubbo/pull/5440) 來修復老版本中 ConsistentHashLoadBalance 存在的一些 Bug。感興趣的小夥伴，可以多花點時間研究一下。我這裏不多分析了，這個作業留給你們！

#### RoundRobinLoadBalance

加權輪詢負載均衡。

輪詢就是把請求依次分配給每個服務提供者。加權輪詢就是在輪詢的基礎上，讓更多的請求落到權重更大的服務提供者上。比如假如有兩個提供相同服務的服務器 S1,S2，S1 的權重爲 7，S2 的權重爲 3。

如果我們有 10 次請求，那麼 7 次會被 S1 處理，3 次被 S2 處理。

但是，如果是 `RandomLoadBalance` 的話，很可能存在 10 次請求有 9 次都被 S1 處理的情況（概率性問題）。

Dubbo 中的 `RoundRobinLoadBalance` 的代碼實現被修改重建了好幾次，Dubbo-2.6.5 版本的 `RoundRobinLoadBalance` 爲平滑加權輪詢算法。

## Dubbo 序列化協議

### Dubbo 支持哪些序列化方式呢？

![Dubbo 支持的序列化協議](https://oss.javaguide.cn/github/javaguide/csdn/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM0MzM3Mjcy,size_16,color_FFFFFF,t_70-20230309234143460.png)

Dubbo 支持多種序列化方式：JDK 自帶的序列化、hessian2、JSON、Kryo、FST、Protostuff，ProtoBuf 等等。

Dubbo 默認使用的序列化方式是 hessian2。

### 談談你對這些序列化協議瞭解？

一般我們不會直接使用 JDK 自帶的序列化方式。主要原因有兩個：

1. **不支持跨語言調用** : 如果調用的是其他語言開發的服務的時候就不支持了。
2. **性能差**：相比於其他序列化框架性能更低，主要原因是序列化之後的字節數組體積較大，導致傳輸成本加大。

JSON 序列化由於性能問題，我們一般也不會考慮使用。

像 Protostuff，ProtoBuf、hessian2 這些都是跨語言的序列化方式，如果有跨語言需求的話可以考慮使用。

Kryo 和 FST 這兩種序列化方式是 Dubbo 後來才引入的，性能非常好。不過，這兩者都是專門針對 Java 語言的。Dubbo 官網的一篇文章中提到說推薦使用 Kryo 作爲生產環境的序列化方式。

Dubbo 官方文檔中還有一個關於這些[序列化協議的性能對比圖](https://dubbo.apache.org/zh/docs/v2.7/user/serialization/#m-zhdocsv27userserialization)可供參考。

![序列化協議的性能對比](https://oss.javaguide.cn/github/javaguide/distributed-system/rpc/dubbo-serialization-protocol-performance-comparison.png)

<!-- @include: @article-footer.snippet.md -->

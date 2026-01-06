---
title: 一致性哈希算法詳解
category: 分佈式
tag:
  - 分佈式協議&算法
  - 哈希算法
---

開始之前，先說兩個常見的場景：

1. **負載均衡**：由於訪問人數太多，我們的網站部署了多臺服務器個共同提供相同的服務，但每臺服務器上存儲的數據不同。爲了保證請求的正確響應，相同參數（key）的請求（比如同個 IP 的請求、同一個用戶的請求）需要發到同一臺服務器處理。
2. **分佈式緩存**：由於緩存數據量太大，我們部署了多臺緩存服務器共同提供緩存服務。緩存數據需要儘可能均勻地分佈式在這些緩存服務器上，通過 key 可以找到對應的緩存服務器。

這兩種場景的本質，都是需要建立一個**從 key 到服務器/節點的穩定映射關係**。

爲了實現這個目標，你首先會想到什麼方案呢？

## 普通哈希算法

相信大家很快就能想到 **“哈希+取模”** 這個經典組合。通過哈希函數計算出 key 的哈希值，再對服務器數量取模，從而將 key 映射到固定的服務器上。

公式也很簡單：

```java
node_number = hash(key) % N
```

- `hash(key)`: 使用哈希函數（建議使用性能較好的非加密哈希函數，例如 SipHash、MurMurHash3、CRC32、DJB）對唯一鍵進行哈希。
- `% N`: 對哈希值取模，將哈希值映射到一個介於 0 到 N-1 之間的值，N 爲節點數/服務器數。

![哈希取模](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/consistent-hashing/hashqumo.png)

然而，傳統的哈希取模算法有一個比較大的缺陷就是：**無法很好的解決機器/節點動態減少（比如某臺機器宕機）或者增加的場景（比如又增加了一臺機器）。**

想象一下，服務器的初始數量爲 4 臺 (N = 4)，如果其中一臺服務器宕機，N 就變成了 3。此時，對於同一個 key，`hash(key) % 3` 的結果很可能與 `hash(key) % 4` 完全不同。

![哈希取模-移除節點Node2](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/consistent-hashing/hashqumo-remove-node2.png)

這意味着幾乎所有的數據映射關係都會錯亂。在分佈式緩存場景下，這會導致**大規模的緩存失效和緩存穿透**，瞬間將壓力全部打到後端的數據庫上，引發系統雪崩。

據估算，當節點數量從 N 變爲 N-1 時，平均有 (N-1)/N 比例的數據需要遷移，這個比例 **趨近於 100%** 。這種“牽一髮而動全身”的效應，在生產環境中是完全不可接受的。

爲了更好地解決這個問題，一致性哈希算法誕生了。

## 一致性哈希算法

一致性哈希算法在 1997 年由麻省理工學院提出（這篇論文的 PDF 在線閱讀地址：<https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf>），是一種特殊的哈希算法，在移除或者添加一個服務器時，能夠儘可能小地改變已存在的服務請求與處理請求服務器之間的映射關係。一致性哈希解決了傳統哈希算法在分佈式[哈希表](https://baike.baidu.com/item/哈希表/5981869)（Distributed Hash Table，DHT）中存在的動態伸縮等問題 。

一致性哈希算法的底層原理也很簡單，關鍵在於**哈希環**的引入。

### 哈希環

一致性哈希算法將哈希空間組織成一個環形結構，將數據和節點都映射到這個環上，然後根據順時針的規則確定數據或請求應該分配到哪個節點上。通常情況下，哈希環的起點是 0，終點是 2^32 - 1，並且起點與終點連接，故這個環的整數分佈範圍是 **[0, 2^32-1]** 。

傳統哈希算法是對服務器數量取模，一致性哈希算法是對哈希環的範圍取模，固定值，通常爲 2^32：

```java
node_number = hash(key) % 2^32
```

服務器/節點如何映射到哈希環上呢？也是哈希取模。例如，一般我們會根據服務器的 IP 或者主機名進行哈希，然後再取模。

```java
hash（服務器ip）% 2^32
```

如下圖所示：

![哈希環](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/consistent-hashing/consistent-hashing-circle.png)

我們將數據和節點都映射到哈希環上，環上的每個節點都負責一個區間。對於上圖來說，每個節點負責的數據情況如下：

- **Node1:** 負責 Node4 到 Node1 之間的區域（包含 value6）。
- **Node2:** 負責 Node1 到 Node2 之間的區域（包含 value1, value2）。
- **Node3:** 負責 Node2 到 Node3 之間的區域（包含 value3）。
- **Node4:** 負責 Node3 到 Node4 之間的區域（包含 value4, value5）。

### 節點移除/增加

新增節點和移除節點的情況下，哈希環的引入可以避免影響範圍太大，減少需要遷移的數據。

還是用上面分享的哈希環示意圖爲例，假設 Node2 節點被移除的話，那 Node3 就要負責 Node2 的數據，直接遷移 Node2 的數據到 Node3 即可，其他節點不受影響。

![節點移除](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/consistent-hashing/consistent-hashing-circle-remove-node2.png)

同樣地，如果我們在 Node1 和 Node2 之間新增一個節點 Node5，那麼原本應該由 Node2 負責的一部分數據（即哈希值落在 Node1 和 Node5 之間的數據，如圖中的 value1）現在會由 Node5 負責。我們只需要將這部分數據從 Node2 遷移到 Node5 即可，同樣隻影響了相鄰的節點，影響範圍非常小。

![節點增加](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/consistent-hashing/consistent-hashing-circle-add-node5.png)

### 數據傾斜問題

理想情況下，節點在環上是均勻分佈的。然而，現實可能並不是這樣的，尤其是節點數量比較少的時候。節點可能被映射到附近的區域，這樣的話，就會導致絕大部分數據都由其中一個節點負責。

![數據傾斜](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/consistent-hashing/consistent-hashing-circle-unbalance.png)

對於上圖來說，每個節點負責的數據情況如下：

- **Node1:** 負責 Node4 到 Node1 之間的區域（包含 value6）。
- **Node2:** 負責 Node1 到 Node2 之間的區域（包含 value1）。
- **Node3:** 負責 Node2 到 Node3 之間的區域（包含 value2，value3， value4, value5）。
- **Node4:** 負責 Node3 到 Node4 之間的區域。

除了數據傾斜問題，還有一個隱患。當新增或者刪除節點的時候，數據分配不均衡。例如，Node3 被移除的話，Node3 負責的所有數據都要交給 Node4，隨後所有的請求都要達到 Node4 上。假設 Node4 的服務器處理能力比較差的話，那可能直接就被幹崩了。理想情況下，應該有更多節點來分擔壓力。

如何解決這些問題呢？答案是引入**虛擬節點**。

### 虛擬節點

虛擬節點就是對真實的物理節點在哈希環上虛擬出幾個它的分身節點。數據落到分身節點上實際上就是落到真實的物理節點上，通過將虛擬節點均勻分散在哈希環的各個部分。

如下圖所示，Node1、Node2、Node3、Node4 這 4 個節點都對應 3 個虛擬節點（下圖只是爲了演示，實際情況節點分佈不會這麼有規律）。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/consistent-hashing/consistent-hashing-circle-virtual-node.png)

對於上圖來說，每個節點最終負責的數據情況如下：

- **Node1**:value4
- **Node2**:value1,value3
- **Node3**:value5
- **Node4**:value2,value6

**引入虛擬節點的好處是巨大的：**

1. **數據均衡：** 虛擬節點越多，環上的“服務器點”就越密集，數據分佈自然就越均勻，從根本上解決了數據傾斜問題。通常，每個真實節點對應的虛擬節點數在 100 到 200 之間，例如 Nginx 選擇爲每個權重分配 160 個虛擬節點。這裏的權重的是爲了區分服務器，例如處理能力更強的服務器權重越高，進而導致對應的虛擬節點越多，被命中的概率越大。
2. **容錯性增強：** 這纔是虛擬節點最精妙的地方。當一個物理節點宕機，它相當於在環上的多個虛擬節點同時下線。這些虛擬節點原本負責的數據和流量，會**自然地、均勻地分散**給環上其他**多個不同**的物理節點去接管，而不會將壓力集中於某一個鄰居節點。這極大地提升了系統的穩定性和容錯能力。

## 參考

- 深入剖析 Nginx 負載均衡算法：<https://www.taohui.tech/2021/02/08/nginx/%E6%B7%B1%E5%85%A5%E5%89%96%E6%9E%90Nginx%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1%E7%AE%97%E6%B3%95/>
- 讀源碼學架構系列：一致性哈希：<https://zhaoyang.me/posts/consistent-hash-algorithm/>
- 一致性 Hash 算法原理總結：<https://mp.weixin.qq.com/s/WTz1KA9kOGrqFVTtALJzjQ>

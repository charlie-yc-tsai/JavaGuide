---
title: Gossip 協議詳解
category: 分佈式
tag:
  - 分佈式協議&算法
  - 共識算法
---

## 背景

在分佈式系統中，不同的節點進行數據/信息共享是一個基本的需求。

一種比較簡單粗暴的方法就是 **集中式發散消息**，簡單來說就是一個主節點同時共享最新信息給其他所有節點，比較適閤中心化系統。這種方法的缺陷也很明顯，節點多的時候不光同步消息的效率低，還太依賴與中心節點，存在單點風險問題。

於是，**分散式發散消息** 的 **Gossip 協議** 就誕生了。

## Gossip 協議介紹

Gossip 直譯過來就是閒話、流言蜚語的意思。流言蜚語有什麼特點呢？容易被傳播且傳播速度還快，你傳我我傳他，然後大家都知道了。

![](./images/gossip/gossip.png)

**Gossip 協議** 也叫 Epidemic 協議（流行病協議）或者 Epidemic propagation 算法（疫情傳播算法），別名很多。不過，這些名字的特點都具有 **隨機傳播特性** （聯想一下病毒傳播、癌細胞擴散等生活中常見的情景），這也正是 Gossip 協議最主要的特點。

Gossip 協議最早是在 ACM 上的一篇 1987 年發表的論文 [《Epidemic Algorithms for Replicated Database Maintenance》](https://dl.acm.org/doi/10.1145/41840.41841)中被提出的。根據論文標題，我們大概就能知道 Gossip 協議當時提出的主要應用是在分佈式數據庫系統中各個副本節點同步數據。

正如 Gossip 協議其名一樣，這是一種隨機且帶有傳染性的方式將信息傳播到整個網絡中，並在一定時間內，使得系統內的所有節點數據一致。

在 Gossip 協議下，沒有所謂的中心節點，每個節點週期性地隨機找一個節點互相同步彼此的信息，理論上來說，各個節點的狀態最終會保持一致。

下面我們來對 Gossip 協議的定義做一個總結：**Gossip 協議是一種允許在分佈式系統中共享狀態的去中心化通信協議，通過這種通信協議，我們可以將信息傳播給網絡或集羣中的所有成員。**

## Gossip 協議應用

NoSQL 數據庫 Redis 和 Apache Cassandra、服務網格解決方案 Consul 等知名項目都用到了 Gossip 協議，學習 Gossip 協議有助於我們搞清很多技術的底層原理。

我們這裏以 Redis Cluster 爲例說明 Gossip 協議的實際應用。

我們經常使用的分佈式緩存 Redis 的官方集羣解決方案（3.0 版本引入） Redis Cluster 就是基於 Gossip 協議來實現集羣中各個節點數據的最終一致性。

![Redis 的官方集羣解決方案](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/up-fcacc1eefca6e51354a5f1fc9f2919f51ec.png)

Redis Cluster 是一個典型的分佈式系統，分佈式系統中的各個節點需要互相通信。既然要相互通信就要遵循一致的通信協議，Redis Cluster 中的各個節點基於 **Gossip 協議** 來進行通信共享信息，每個 Redis 節點都維護了一份集羣的狀態信息。

Redis Cluster 的節點之間會相互發送多種 Gossip 消息：

- **MEET**：在 Redis Cluster 中的某個 Redis 節點上執行 `CLUSTER MEET ip port` 命令，可以向指定的 Redis 節點發送一條 MEET 信息，用於將其添加進 Redis Cluster 成爲新的 Redis 節點。
- **PING/PONG**：Redis Cluster 中的節點都會定時地向其他節點發送 PING 消息，來交換各個節點狀態信息，檢查各個節點狀態，包括在線狀態、疑似下線狀態 PFAIL 和已下線狀態 FAIL。
- **FAIL**：Redis Cluster 中的節點 A 發現 B 節點 PFAIL ，並且在下線報告的有效期限內集羣中半數以上的節點將 B 節點標記爲 PFAIL，節點 A 就會向集羣廣播一條 FAIL 消息，通知其他節點將故障節點 B 標記爲 FAIL 。
- ……

下圖就是主從架構的 Redis Cluster 的示意圖，圖中的虛線代表的就是各個節點之間使用 Gossip 進行通信 ，實線表示主從複製。

![](./images/gossip/redis-cluster-gossip.png)

有了 Redis Cluster 之後，不需要專門部署 Sentinel 集羣服務了。Redis Cluster 相當於是內置了 Sentinel 機制，Redis Cluster 內部的各個 Redis 節點通過 Gossip 協議共享集羣內信息。

關於 Redis Cluster 的詳細介紹，可以查看這篇文章 [Redis 集羣詳解(付費)](https://javaguide.cn/database/redis/redis-cluster.html) 。

## Gossip 協議消息傳播模式

Gossip 設計了兩種可能的消息傳播模式：**反熵（Anti-Entropy）** 和 **傳謠（Rumor-Mongering）**。

### 反熵(Anti-entropy)

根據維基百科：

> 熵的概念最早起源於[物理學](https://zh.wikipedia.org/wiki/物理學)，用於度量一個熱力學系統的混亂程度。熵最好理解爲不確定性的量度而不是確定性的量度，因爲越隨機的信源的熵越大。

在這裏，你可以把反熵中的熵理解爲節點之間數據的混亂程度/差異性，反熵就是指消除不同節點中數據的差異，提升節點間數據的相似度，從而降低熵值。

具體是如何反熵的呢？集羣中的節點，每隔段時間就隨機選擇某個其他節點，然後通過互相交換自己的所有數據來消除兩者之間的差異，實現數據的最終一致性。

在實現反熵的時候，主要有推、拉和推拉三種方式：

- 推方式，就是將自己的所有副本數據，推給對方，修復對方副本中的熵。
- 拉方式，就是拉取對方的所有副本數據，修復自己副本中的熵。
- 推拉就是同時修復自己副本和對方副本中的熵。

僞代碼如下：

![反熵僞代碼](https://oss.javaguide.cn/github/javaguide/distributed-system/protocol/up-df16e98bf71e872a7e1f01ca31cee93d77b.png)

在我們實際應用場景中，一般不會採用隨機的節點進行反熵，而是可以設計成一個閉環。這樣的話，我們能夠在一個確定的時間範圍內實現各個節點數據的最終一致性，而不是基於隨機的概率。像 InfluxDB 就是這樣來實現反熵的。

![](./images/gossip/反熵-閉環.png)

1. 節點 A 推送數據給節點 B，節點 B 獲取到節點 A 中的最新數據。
2. 節點 B 推送數據給 C，節點 C 獲取到節點 A，B 中的最新數據。
3. 節點 C 推送數據給 A，節點 A 獲取到節點 B，C 中的最新數據。
4. 節點 A 再推送數據給 B 形成閉環，這樣節點 B 就獲取到節點 C 中的最新數據。

雖然反熵很簡單實用，但是，節點過多或者節點動態變化的話，反熵就不太適用了。這個時候，我們想要實現最終一致性就要靠 **謠言傳播(Rumor mongering)** 。

### 謠言傳播(Rumor mongering)

謠言傳播指的是分佈式系統中的一個節點一旦有了新數據之後，就會變爲活躍節點，活躍節點會週期性地聯繫其他節點向其發送新數據，直到所有的節點都存儲了該新數據。

如下圖所示（下圖來自於[INTRODUCTION TO GOSSIP](https://managementfromscratch.wordpress.com/2016/04/01/introduction-to-gossip/) 這篇文章）：

![Gossip 傳播示意圖](./images/gossip/gossip-rumor-mongering.gif)

僞代碼如下：

![](https://oss.javaguide.cn/github/javaguide/csdn/20210605170707933.png)

謠言傳播比較適合節點數量比較多的情況，不過，這種模式下要儘量避免傳播的信息包不能太大，避免網絡消耗太大。

### 總結

- 反熵（Anti-Entropy）會傳播節點的所有數據，而謠言傳播（Rumor-Mongering）只會傳播節點新增的數據。
- 我們一般會給反熵設計一個閉環。
- 謠言傳播（Rumor-Mongering）比較適合節點數量比較多或者節點動態變化的場景。

## Gossip 協議優勢和缺陷

**優勢：**

1、相比於其他分佈式協議/算法來說，Gossip 協議理解起來非常簡單。

2、能夠容忍網絡上節點的隨意地增加或者減少，宕機或者重啓，因爲 Gossip 協議下這些節點都是平等的，去中心化的。新增加或者重啓的節點在理想情況下最終是一定會和其他節點的狀態達到一致。

3、速度相對較快。節點數量比較多的情況下，擴散速度比一個主節點向其他節點傳播信息要更快（多播）。

**缺陷** :

1、消息需要通過多個傳播的輪次才能傳播到整個網絡中，因此，必然會出現各節點狀態不一致的情況。畢竟，Gossip 協議強調的是最終一致，至於達到各個節點的狀態一致需要多長時間，誰也無從得知。

2、由於拜占庭將軍問題，不允許存在惡意節點。

3、可能會出現消息冗餘的問題。由於消息傳播的隨機性，同一個節點可能會重複收到相同的消息。

## 總結

- Gossip 協議是一種允許在分佈式系統中共享狀態的通信協議，通過這種通信協議，我們可以將信息傳播給網絡或集羣中的所有成員。
- Gossip 協議被 Redis、Apache Cassandra、Consul 等項目應用。
- 謠言傳播（Rumor-Mongering）比較適合節點數量比較多或者節點動態變化的場景。

## 參考

- 一萬字詳解 Redis Cluster Gossip 協議：<https://segmentfault.com/a/1190000038373546>
- 《分佈式協議與算法實戰》
- 《Redis 設計與實現》

<!-- @include: @article-footer.snippet.md -->

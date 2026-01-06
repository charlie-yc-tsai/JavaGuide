---
title: ZooKeeper相關概念總結(入門)
category: 分佈式
tag:
  - ZooKeeper
---

相信大家對 ZooKeeper 應該不算陌生。但是你真的瞭解 ZooKeeper 到底有啥用不？如果別人/面試官讓你給他講講對於 ZooKeeper 的認識，你能回答到什麼地步呢？

拿我自己來說吧！我本人在大學曾經使用 Dubbo 來做分佈式項目的時候，使用了 ZooKeeper 作爲註冊中心。爲了保證分佈式系統能夠同步訪問某個資源，我還使用 ZooKeeper 做過分佈式鎖。另外，我在學習 Kafka 的時候，知道 Kafka 很多功能的實現依賴了 ZooKeeper。

前幾天，總結項目經驗的時候，我突然問自己 ZooKeeper 到底是個什麼東西？想了半天，腦海中只是簡單的能浮現出幾句話：

1. ZooKeeper 可以被用作註冊中心、分佈式鎖；
2. ZooKeeper 是 Hadoop 生態系統的一員；
3. 構建 ZooKeeper 集羣的時候，使用的服務器最好是奇數臺。

由此可見，我對於 ZooKeeper 的理解僅僅是停留在了表面。

所以，通過本文，希望帶大家稍微詳細的瞭解一下 ZooKeeper 。如果沒有學過 ZooKeeper ，那麼本文將會是你進入 ZooKeeper 大門的墊腳磚。如果你已經接觸過 ZooKeeper ，那麼本文將帶你回顧一下 ZooKeeper 的一些基礎概念。

另外，本文不光會涉及到 ZooKeeper 的一些概念，後面的文章會介紹到 ZooKeeper 常見命令的使用以及使用 Apache Curator 作爲 ZooKeeper 的客戶端。

_如果文章有任何需要改善和完善的地方，歡迎在評論區指出，共同進步！_

## ZooKeeper 介紹

### ZooKeeper 由來

正式介紹 ZooKeeper 之前，我們先來看看 ZooKeeper 的由來，還挺有意思的。

下面這段內容摘自《從 Paxos 到 ZooKeeper》第四章第一節，推薦大家閱讀一下：

> ZooKeeper 最早起源於雅虎研究院的一個研究小組。在當時，研究人員發現，在雅虎內部很多大型系統基本都需要依賴一個類似的系統來進行分佈式協調，但是這些系統往往都存在分佈式單點問題。所以，雅虎的開發人員就試圖開發一個通用的無單點問題的分佈式協調框架，以便讓開發人員將精力集中在處理業務邏輯上。
>
> 關於“ZooKeeper”這個項目的名字，其實也有一段趣聞。在立項初期，考慮到之前內部很多項目都是使用動物的名字來命名的（例如著名的 Pig 項目),雅虎的工程師希望給這個項目也取一個動物的名字。時任研究院的首席科學家 RaghuRamakrishnan 開玩笑地說：“在這樣下去，我們這兒就變成動物園了！”此話一出，大家紛紛表示就叫動物園管理員吧一一一因爲各個以動物命名的分佈式組件放在一起，雅虎的整個分佈式系統看上去就像一個大型的動物園了，而 ZooKeeper 正好要用來進行分佈式環境的協調一一於是，ZooKeeper 的名字也就由此誕生了。

### ZooKeeper 概覽

ZooKeeper 是一個開源的**分佈式協調服務**，它的設計目標是將那些複雜且容易出錯的分佈式一致性服務封裝起來，構成一個高效可靠的原語集，並以一系列簡單易用的接口提供給用戶使用。

> **原語：** 操作系統或計算機網絡用語範疇。是由若干條指令組成的，用於完成一定功能的一個過程。具有不可分割性，即原語的執行必須是連續的，在執行過程中不允許被中斷。

ZooKeeper 爲我們提供了高可用、高性能、穩定的分佈式數據一致性解決方案，通常被用於實現諸如數據發佈/訂閱、負載均衡、命名服務、分佈式協調/通知、集羣管理、Master 選舉、分佈式鎖和分佈式隊列等功能。這些功能的實現主要依賴於 ZooKeeper 提供的 **數據存儲+事件監聽** 功能（後文會詳細介紹到） 。

ZooKeeper 將數據保存在內存中，性能是不錯的。 在“讀”多於“寫”的應用程序中尤其地高性能，因爲“寫”會導致所有的服務器間同步狀態。（“讀”多於“寫”是協調服務的典型場景）。

另外，很多頂級的開源項目都用到了 ZooKeeper，比如：

- **Kafka** : ZooKeeper 主要爲 Kafka 提供 Broker 和 Topic 的註冊以及多個 Partition 的負載均衡等功能。不過，在 Kafka 2.8 之後，引入了基於 Raft 協議的 KRaft 模式，不再依賴 Zookeeper，大大簡化了 Kafka 的架構。
- **Hbase** : ZooKeeper 爲 Hbase 提供確保整個集羣只有一個 Master 以及保存和提供 regionserver 狀態信息（是否在線）等功能。
- **Hadoop** : ZooKeeper 爲 Namenode 提供高可用支持。

### ZooKeeper 特點

- **順序一致性：** 從同一客戶端發起的事務請求，最終將會嚴格地按照順序被應用到 ZooKeeper 中去。
- **原子性：** 所有事務請求的處理結果在整個集羣中所有機器上的應用情況是一致的，也就是說，要麼整個集羣中所有的機器都成功應用了某一個事務，要麼都沒有應用。
- **單一系統映像：** 無論客戶端連到哪一個 ZooKeeper 服務器上，其看到的服務端數據模型都是一致的。
- **可靠性：** 一旦一次更改請求被應用，更改的結果就會被持久化，直到被下一次更改覆蓋。
- **實時性：** 一旦數據發生變更，其他節點會實時感知到。每個客戶端的系統視圖都是最新的。
- **集羣部署**：3~5 臺（最好奇數臺）機器就可以組成一個集羣，每臺機器都在內存保存了 ZooKeeper 的全部數據，機器之間互相通信同步數據，客戶端連接任何一臺機器都可以。
- **高可用：**如果某臺機器宕機，會保證數據不丟失。集羣中掛掉不超過一半的機器，都能保證集羣可用。比如 3 臺機器可以掛 1 臺，5 臺機器可以掛 2 臺。

### ZooKeeper 應用場景

ZooKeeper 概覽中，我們介紹到使用其通常被用於實現諸如數據發佈/訂閱、負載均衡、命名服務、分佈式協調/通知、集羣管理、Master 選舉、分佈式鎖和分佈式隊列等功能。

下面選 3 個典型的應用場景來專門說說：

1. **命名服務**：可以通過 ZooKeeper 的順序節點生成全局唯一 ID。
2. **數據發佈/訂閱**：通過 **Watcher 機制** 可以很方便地實現數據發佈/訂閱。當你將數據發佈到 ZooKeeper 被監聽的節點上，其他機器可通過監聽 ZooKeeper 上節點的變化來實現配置的動態更新。
3. **分佈式鎖**：通過創建唯一節點獲得分佈式鎖，當獲得鎖的一方執行完相關代碼或者是掛掉之後就釋放鎖。分佈式鎖的實現也需要用到 **Watcher 機制** ，我在 [分佈式鎖詳解](https://javaguide.cn/distributed-system/distributed-lock.html) 這篇文章中有詳細介紹到如何基於 ZooKeeper 實現分佈式鎖。

實際上，這些功能的實現基本都得益於 ZooKeeper 可以保存數據的功能，但是 ZooKeeper 不適合保存大量數據，這一點需要注意。

## ZooKeeper 重要概念

_破音：拿出小本本，下面的內容非常重要哦！_

### Data model（數據模型）

ZooKeeper 數據模型採用層次化的多叉樹形結構，每個節點上都可以存儲數據，這些數據可以是數字、字符串或者是二進制序列。並且。每個節點還可以擁有 N 個子節點，最上層是根節點以“/”來代表。每個數據節點在 ZooKeeper 中被稱爲 **znode**，它是 ZooKeeper 中數據的最小單元。並且，每個 znode 都有一個唯一的路徑標識。

強調一句：**ZooKeeper 主要是用來協調服務的，而不是用來存儲業務數據的，所以不要放比較大的數據在 znode 上，ZooKeeper 給出的每個節點的數據大小上限是 1M 。**

從下圖可以更直觀地看出：ZooKeeper 節點路徑標識方式和 Unix 文件系統路徑非常相似，都是由一系列使用斜槓"/"進行分割的路徑表示，開發人員可以向這個節點中寫入數據，也可以在節點下面創建子節點。這些操作我們後面都會介紹到。

![ZooKeeper 數據模型](https://oss.javaguide.cn/github/javaguide/distributed-system/zookeeper/znode-structure.png)

### znode（數據節點）

介紹了 ZooKeeper 樹形數據模型之後，我們知道每個數據節點在 ZooKeeper 中被稱爲 **znode**，它是 ZooKeeper 中數據的最小單元。你要存放的數據就放在上面，是你使用 ZooKeeper 過程中經常需要接觸到的一個概念。

我們通常是將 znode 分爲 4 大類：

- **持久（PERSISTENT）節點**：一旦創建就一直存在即使 ZooKeeper 集羣宕機，直到將其刪除。
- **臨時（EPHEMERAL）節點**：臨時節點的生命週期是與 **客戶端會話（session）** 綁定的，**會話消失則節點消失**。並且，**臨時節點只能做葉子節點** ，不能創建子節點。
- **持久順序（PERSISTENT_SEQUENTIAL）節點**：除了具有持久（PERSISTENT）節點的特性之外， 子節點的名稱還具有順序性。比如 `/node1/app0000000001`、`/node1/app0000000002` 。
- **臨時順序（EPHEMERAL_SEQUENTIAL）節點**：除了具備臨時（EPHEMERAL）節點的特性之外，子節點的名稱還具有順序性

每個 znode 由 2 部分組成:

- **stat**：狀態信息
- **data**：節點存放的數據的具體內容

如下所示，我通過 get 命令來獲取 根目錄下的 dubbo 節點的內容。（get 命令在下面會介紹到）。

```shell
[zk: 127.0.0.1:2181(CONNECTED) 6] get /dubbo
# 該數據節點關聯的數據內容爲空
null
# 下面是該數據節點的一些狀態信息，其實就是 Stat 對象的格式化輸出
cZxid = 0x2
ctime = Tue Nov 27 11:05:34 CST 2018
mZxid = 0x2
mtime = Tue Nov 27 11:05:34 CST 2018
pZxid = 0x3
cversion = 1
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 0
numChildren = 1
```

Stat 類中包含了一個數據節點的所有狀態信息的字段，包括事務 ID（cZxid）、節點創建時間（ctime） 和子節點個數（numChildren） 等等。

下面我們來看一下每個 znode 狀態信息究竟代表的是什麼吧！（下面的內容來源於《從 Paxos 到 ZooKeeper 分佈式一致性原理與實踐》，因爲 Guide 確實也不是特別清楚，要學會參考資料的嘛！ ）：

| znode 狀態信息 | 解釋                                                                                                |
| -------------- | --------------------------------------------------------------------------------------------------- |
| cZxid          | create ZXID，即該數據節點被創建時的事務 id                                                          |
| ctime          | create time，即該節點的創建時間                                                                     |
| mZxid          | modified ZXID，即該節點最終一次更新時的事務 id                                                      |
| mtime          | modified time，即該節點最後一次的更新時間                                                           |
| pZxid          | 該節點的子節點列表最後一次修改時的事務 id，只有子節點列表變更纔會更新 pZxid，子節點內容變更不會更新 |
| cversion       | 子節點版本號，當前節點的子節點每次變化時值增加 1                                                    |
| dataVersion    | 數據節點內容版本號，節點創建時爲 0，每更新一次節點內容(不管內容有無變化)該版本號的值增加 1          |
| aclVersion     | 節點的 ACL 版本號，表示該節點 ACL 信息變更次數                                                      |
| ephemeralOwner | 創建該臨時節點的會話的 sessionId；如果當前節點爲持久節點，則 ephemeralOwner=0                       |
| dataLength     | 數據節點內容長度                                                                                    |
| numChildren    | 當前節點的子節點個數                                                                                |

### 版本（version）

在前面我們已經提到，對應於每個 znode，ZooKeeper 都會爲其維護一個叫作 **Stat** 的數據結構，Stat 中記錄了這個 znode 的三個相關的版本：

- **dataVersion**：當前 znode 節點的版本號
- **cversion**：當前 znode 子節點的版本
- **aclVersion**：當前 znode 的 ACL 的版本。

### ACL（權限控制）

ZooKeeper 採用 ACL（AccessControlLists）策略來進行權限控制，類似於 UNIX 文件系統的權限控制。

對於 znode 操作的權限，ZooKeeper 提供了以下 5 種：

- **CREATE** : 能創建子節點
- **READ**：能獲取節點數據和列出其子節點
- **WRITE** : 能設置/更新節點數據
- **DELETE** : 能刪除子節點
- **ADMIN** : 能設置節點 ACL 的權限

其中尤其需要注意的是，**CREATE** 和 **DELETE** 這兩種權限都是針對 **子節點** 的權限控制。

對於身份認證，提供了以下幾種方式：

- **world**：默認方式，所有用戶都可無條件訪問。
- **auth** :不使用任何 id，代表任何已認證的用戶。
- **digest** :用戶名:密碼認證方式：_username:password_ 。
- **ip** : 對指定 ip 進行限制。

### Watcher（事件監聽器）

Watcher（事件監聽器），是 ZooKeeper 中的一個很重要的特性。ZooKeeper 允許用戶在指定節點上註冊一些 Watcher，並且在一些特定事件觸發的時候，ZooKeeper 服務端會將事件通知到感興趣的客戶端上去，該機制是 ZooKeeper 實現分佈式協調服務的重要特性。

![ZooKeeper Watcher 機制](https://oss.javaguide.cn/github/javaguide/distributed-system/zookeeper/zookeeper-watcher.png)

_破音：非常有用的一個特性，都拿出小本本記好了，後面用到 ZooKeeper 基本離不開 Watcher（事件監聽器）機制。_

### 會話（Session）

Session 可以看作是 ZooKeeper 服務器與客戶端的之間的一個 TCP 長連接，通過這個連接，客戶端能夠通過心跳檢測與服務器保持有效的會話，也能夠向 ZooKeeper 服務器發送請求並接受響應，同時還能夠通過該連接接收來自服務器的 Watcher 事件通知。

Session 有一個屬性叫做：`sessionTimeout` ，`sessionTimeout` 代表會話的超時時間。當由於服務器壓力太大、網絡故障或是客戶端主動斷開連接等各種原因導致客戶端連接斷開時，只要在`sessionTimeout`規定的時間內能夠重新連接上集羣中任意一臺服務器，那麼之前創建的會話仍然有效。

另外，在爲客戶端創建會話之前，服務端首先會爲每個客戶端都分配一個 `sessionID`。由於 `sessionID`是 ZooKeeper 會話的一個重要標識，許多與會話相關的運行機制都是基於這個 `sessionID` 的，因此，無論是哪臺服務器爲客戶端分配的 `sessionID`，都務必保證全局唯一。

## ZooKeeper 集羣

爲了保證高可用，最好是以集羣形態來部署 ZooKeeper，這樣只要集羣中大部分機器是可用的（能夠容忍一定的機器故障），那麼 ZooKeeper 本身仍然是可用的。通常 3 臺服務器就可以構成一個 ZooKeeper 集羣了。ZooKeeper 官方提供的架構圖就是一個 ZooKeeper 集羣整體對外提供服務。

![ZooKeeper 集羣架構](https://oss.javaguide.cn/github/javaguide/distributed-system/zookeeper/zookeeper-cluster.png)

上圖中每一個 Server 代表一個安裝 ZooKeeper 服務的服務器。組成 ZooKeeper 服務的服務器都會在內存中維護當前的服務器狀態，並且每臺服務器之間都互相保持着通信。集羣間通過 ZAB 協議（ZooKeeper Atomic Broadcast）來保持數據的一致性。

**最典型集羣模式：Master/Slave 模式（主備模式）**。在這種模式中，通常 Master 服務器作爲主服務器提供寫服務，其他的 Slave 服務器從服務器通過異步複製的方式獲取 Master 服務器最新的數據提供讀服務。

### ZooKeeper 集羣角色

但是，在 ZooKeeper 中沒有選擇傳統的 Master/Slave 概念，而是引入了 Leader、Follower 和 Observer 三種角色。如下圖所示

![ZooKeeper 集羣中角色](https://oss.javaguide.cn/github/javaguide/distributed-system/zookeeper/zookeeper-cluser-roles.png)

ZooKeeper 集羣中的所有機器通過一個 **Leader 選舉過程** 來選定一臺稱爲 “**Leader**” 的機器，Leader 既可以爲客戶端提供寫服務又能提供讀服務。除了 Leader 外，**Follower** 和 **Observer** 都只能提供讀服務。Follower 和 Observer 唯一的區別在於 Observer 機器不參與 Leader 的選舉過程，也不參與寫操作的“過半寫成功”策略，因此 Observer 機器可以在不影響寫性能的情況下提升集羣的讀性能。

| 角色     | 說明                                                                                                                                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Leader   | 爲客戶端提供讀和寫的服務，負責投票的發起和決議，更新系統狀態。                                                                                                                    |
| Follower | 爲客戶端提供讀服務，如果是寫服務則轉發給 Leader。參與選舉過程中的投票。                                                                                                           |
| Observer | 爲客戶端提供讀服務，如果是寫服務則轉發給 Leader。不參與選舉過程中的投票，也不參與“過半寫成功”策略。在不影響寫性能的情況下提升集羣的讀性能。此角色於 ZooKeeper3.3 系列新增的角色。 |

### ZooKeeper 集羣 Leader 選舉過程

當 Leader 服務器出現網絡中斷、崩潰退出與重啓等異常情況時，就會進入 Leader 選舉過程，這個過程會選舉產生新的 Leader 服務器。

這個過程大致是這樣的：

1. **Leader election（選舉階段）**：節點在一開始都處於選舉階段，只要有一個節點得到超半數節點的票數，它就可以當選準 leader。
2. **Discovery（發現階段）**：在這個階段，followers 跟準 leader 進行通信，同步 followers 最近接收的事務提議。
3. **Synchronization（同步階段）**：同步階段主要是利用 leader 前一階段獲得的最新提議歷史，同步集羣中所有的副本。同步完成之後準 leader 纔會成爲真正的 leader。
4. **Broadcast（廣播階段）**：到了這個階段，ZooKeeper 集羣才能正式對外提供事務服務，並且 leader 可以進行消息廣播。同時如果有新的節點加入，還需要對新節點進行同步。

ZooKeeper 集羣中的服務器狀態有下面幾種：

- **LOOKING**：尋找 Leader。
- **LEADING**：Leader 狀態，對應的節點爲 Leader。
- **FOLLOWING**：Follower 狀態，對應的節點爲 Follower。
- **OBSERVING**：Observer 狀態，對應節點爲 Observer，該節點不參與 Leader 選舉。

### ZooKeeper 集羣爲啥最好奇數臺？

ZooKeeper 集羣在宕掉幾個 ZooKeeper 服務器之後，如果剩下的 ZooKeeper 服務器個數大於宕掉的個數的話整個 ZooKeeper 才依然可用。假如我們的集羣中有 n 臺 ZooKeeper 服務器，那麼也就是剩下的服務數必須大於 n/2。先說一下結論，2n 和 2n-1 的容忍度是一樣的，都是 n-1，大家可以先自己仔細想一想，這應該是一個很簡單的數學問題了。

比如假如我們有 3 臺，那麼最大允許宕掉 1 臺 ZooKeeper 服務器，如果我們有 4 臺的時候也同樣只允許宕掉 1 臺。
假如我們有 5 臺，那麼最大允許宕掉 2 臺 ZooKeeper 服務器，如果我們有 6 臺的時候也同樣只允許宕掉 2 臺。

綜上，何必增加那一個不必要的 ZooKeeper 呢？

### ZooKeeper 選舉的過半機制防止腦裂

**何爲集羣腦裂？**

對於一個集羣，通常多臺機器會部署在不同機房，來提高這個集羣的可用性。保證可用性的同時，會發生一種機房間網絡線路故障，導致機房間網絡不通，而集羣被割裂成幾個小集羣。這時候子集羣各自選主導致“腦裂”的情況。

舉例說明：比如現在有一個由 6 臺服務器所組成的一個集羣，部署在了 2 個機房，每個機房 3 臺。正常情況下只有 1 個 leader，但是當兩個機房中間網絡斷開的時候，每個機房的 3 臺服務器都會認爲另一個機房的 3 臺服務器下線，而選出自己的 leader 並對外提供服務。若沒有過半機制，當網絡恢復的時候會發現有 2 個 leader。彷彿是 1 個大腦（leader）分散成了 2 個大腦，這就發生了腦裂現象。腦裂期間 2 個大腦都可能對外提供了服務，這將會帶來數據一致性等問題。

**過半機制是如何防止腦裂現象產生的？**

ZooKeeper 的過半機制導致不可能產生 2 個 leader，因爲少於等於一半是不可能產生 leader 的，這就使得不論機房的機器如何分配都不可能發生腦裂。

## ZAB 協議和 Paxos 算法

Paxos 算法應該可以說是 ZooKeeper 的靈魂了。但是，ZooKeeper 並沒有完全採用 Paxos 算法 ，而是使用 ZAB 協議作爲其保證數據一致性的核心算法。另外，在 ZooKeeper 的官方文檔中也指出，ZAB 協議並不像 Paxos 算法那樣，是一種通用的分佈式一致性算法，它是一種特別爲 Zookeeper 設計的崩潰可恢復的原子消息廣播算法。

### ZAB 協議介紹

ZAB（ZooKeeper Atomic Broadcast，原子廣播） 協議是爲分佈式協調服務 ZooKeeper 專門設計的一種支持崩潰恢復的原子廣播協議。 在 ZooKeeper 中，主要依賴 ZAB 協議來實現分佈式數據一致性，基於該協議，ZooKeeper 實現了一種主備模式的系統架構來保持集羣中各個副本之間的數據一致性。

### ZAB 協議兩種基本的模式：崩潰恢復和消息廣播

ZAB 協議包括兩種基本的模式，分別是

- **崩潰恢復**：當整個服務框架在啓動過程中，或是當 Leader 服務器出現網絡中斷、崩潰退出與重啓等異常情況時，ZAB 協議就會進入恢復模式並選舉產生新的 Leader 服務器。當選舉產生了新的 Leader 服務器，同時集羣中已經有過半的機器與該 Leader 服務器完成了狀態同步之後，ZAB 協議就會退出恢復模式。其中，**所謂的狀態同步是指數據同步，用來保證集羣中存在過半的機器能夠和 Leader 服務器的數據狀態保持一致**。
- **消息廣播**：**當集羣中已經有過半的 Follower 服務器完成了和 Leader 服務器的狀態同步，那麼整個服務框架就可以進入消息廣播模式了。** 當一臺同樣遵守 ZAB 協議的服務器啓動後加入到集羣中時，如果此時集羣中已經存在一個 Leader 服務器在負責進行消息廣播，那麼新加入的服務器就會自覺地進入數據恢復模式：找到 Leader 所在的服務器，並與其進行數據同步，然後一起參與到消息廣播流程中去。

### ZAB 協議&Paxos 算法文章推薦

關於 **ZAB 協議&Paxos 算法** 需要講和理解的東西太多了，具體可以看下面這幾篇文章：

- [Paxos 算法詳解](https://javaguide.cn/distributed-system/protocol/paxos-algorithm.html)
- [ZooKeeper 與 Zab 協議 · Analyze](https://wingsxdu.com/posts/database/zookeeper/)
- [Raft 算法詳解](https://javaguide.cn/distributed-system/protocol/raft-algorithm.html)

## ZooKeeper VS ETCD

[ETCD](https://etcd.io/) 是一種強一致性的分佈式鍵值存儲，它提供了一種可靠的方式來存儲需要由分佈式系統或機器集羣訪問的數據。ETCD 內部採用 [Raft 算法](https://javaguide.cn/distributed-system/protocol/raft-algorithm.html)作爲一致性算法，基於 Go 語言實現。

與 ZooKeeper 類似，ETCD 也可用於數據發佈/訂閱、負載均衡、命名服務、分佈式協調/通知、分佈式鎖等場景。那二者如何選擇呢？

得物技術的[淺析如何基於 ZooKeeper 實現高可用架構](https://mp.weixin.qq.com/s/pBI3rjv5NdS1124Z7HQ-JA)這篇文章給出瞭如下的對比表格（我進一步做了優化），可以作爲參考：

|                  | ZooKeeper                                                             | ETCD                                                   |
| ---------------- | --------------------------------------------------------------------- | ------------------------------------------------------ |
| **語言**         | Java                                                                  | Go                                                     |
| **協議**         | TCP                                                                   | Grpc                                                   |
| **接口調用**     | 必須要使用自己的 client 進行調用                                      | 可通過 HTTP 傳輸，即可通過 CURL 等命令實現調用         |
| **一致性算法**   | Zab 協議                                                              | Raft 算法                                              |
| **Watcher 機制** | 較侷限，一次性觸發器                                                  | 一次 Watch 可以監聽所有的事件                          |
| **數據模型**     | 基於目錄的層次模式                                                    | 參考了 zk 的數據模型，是個扁平的 kv 模型               |
| **存儲**         | kv 存儲，使用的是 ConcurrentHashMap，內存存儲，一般不建議存儲較多數據 | kv 存儲，使用 bbolt 存儲引擎，可以處理幾個 GB 的數據。 |
| **MVCC**         | 不支持                                                                | 支持，通過兩個 B+ Tree 進行版本控制                    |
| **全局 Session** | 存在缺陷                                                              | 實現更靈活，避免了安全性問題                           |
| **權限校驗**     | ACL                                                                   | RBAC                                                   |
| **事務能力**     | 提供了簡易的事務能力                                                  | 只提供了版本號的檢查能力                               |
| **部署維護**     | 複雜                                                                  | 簡單                                                   |

ZooKeeper 在存儲性能、全局 Session、Watcher 機制等方面存在一定侷限性，越來越多的開源項目在替換 ZooKeeper 爲 Raft 實現或其它分佈式協調服務，例如：[Kafka Needs No Keeper - Removing ZooKeeper Dependency (confluent.io)](https://www.confluent.io/blog/removing-zookeeper-dependency-in-kafka/)、[Moving Toward a ZooKeeper-Less Apache Pulsar (streamnative.io)](https://streamnative.io/blog/moving-toward-zookeeper-less-apache-pulsar)。

ETCD 相對來說更優秀一些，提供了更穩定的高負載讀寫能力，對 ZooKeeper 暴露的許多問題進行了改進優化。並且，ETCD 基本能夠覆蓋 ZooKeeper 的所有應用場景，實現對其的替代。

## 總結

1. ZooKeeper 本身就是一個分佈式程序（只要半數以上節點存活，ZooKeeper 就能正常服務）。
2. 爲了保證高可用，最好是以集羣形態來部署 ZooKeeper，這樣只要集羣中大部分機器是可用的（能夠容忍一定的機器故障），那麼 ZooKeeper 本身仍然是可用的。
3. ZooKeeper 將數據保存在內存中，這也就保證了 高吞吐量和低延遲（但是內存限制了能夠存儲的容量不太大，此限制也是保持 znode 中存儲的數據量較小的進一步原因）。
4. ZooKeeper 是高性能的。 在“讀”多於“寫”的應用程序中尤其地明顯，因爲“寫”會導致所有的服務器間同步狀態。（“讀”多於“寫”是協調服務的典型場景。）
5. ZooKeeper 有臨時節點的概念。 當創建臨時節點的客戶端會話一直保持活動，瞬時節點就一直存在。而當會話終結時，瞬時節點被刪除。持久節點是指一旦這個 znode 被創建了，除非主動進行 znode 的移除操作，否則這個 znode 將一直保存在 ZooKeeper 上。
6. ZooKeeper 底層其實只提供了兩個功能：① 管理（存儲、讀取）用戶程序提交的數據；② 爲用戶程序提供數據節點監聽服務。

## 參考

- 《從 Paxos 到 ZooKeeper 分佈式一致性原理與實踐》
- 談談 ZooKeeper 的侷限性：<https://wingsxdu.com/posts/database/zookeeper-limitations/>

<!-- @include: @article-footer.snippet.md -->

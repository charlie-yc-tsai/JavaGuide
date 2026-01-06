---
title: Kafka常見問題總結
category: 高性能
tag:
  - 消息隊列
---

## Kafka 基礎

### Kafka 是什麼？主要應用場景有哪些？

Kafka 是一個分佈式流式處理平臺。這到底是什麼意思呢？

流平臺具有三個關鍵功能：

1. **消息隊列**：發佈和訂閱消息流，這個功能類似於消息隊列，這也是 Kafka 也被歸類爲消息隊列的原因。
2. **容錯的持久方式存儲記錄消息流**：Kafka 會把消息持久化到磁盤，有效避免了消息丟失的風險。
3. **流式處理平臺：** 在消息發佈的時候進行處理，Kafka 提供了一個完整的流式處理類庫。

Kafka 主要有兩大應用場景：

1. **消息隊列**：建立實時流數據管道，以可靠地在系統或應用程序之間獲取數據。
2. **數據處理：** 構建實時的流數據處理程序來轉換或處理數據流。

### 和其他消息隊列相比,Kafka 的優勢在哪裏？

我們現在經常提到 Kafka 的時候就已經默認它是一個非常優秀的消息隊列了，我們也會經常拿它跟 RocketMQ、RabbitMQ 對比。我覺得 Kafka 相比其他消息隊列主要的優勢如下：

1. **極致的性能**：基於 Scala 和 Java 語言開發，設計中大量使用了批量處理和異步的思想，最高可以每秒處理千萬級別的消息。
2. **生態系統兼容性無可匹敵**：Kafka 與周邊生態系統的兼容性是最好的沒有之一，尤其在大數據和流計算領域。

實際上在早期的時候 Kafka 並不是一個合格的消息隊列，早期的 Kafka 在消息隊列領域就像是一個衣衫襤褸的孩子一樣，功能不完備並且有一些小問題比如丟失消息、不保證消息可靠性等等。當然，這也和 LinkedIn 最早開發 Kafka 用於處理海量的日誌有很大關係，哈哈哈，人家本來最開始就不是爲了作爲消息隊列滴，誰知道後面誤打誤撞在消息隊列領域佔據了一席之地。

隨着後續的發展，這些短板都被 Kafka 逐步修復完善。所以，**Kafka 作爲消息隊列不可靠這個說法已經過時！**

### 隊列模型瞭解嗎？Kafka 的消息模型知道嗎？

> 題外話：早期的 JMS 和 AMQP 屬於消息服務領域權威組織所做的相關的標準，我在 [JavaGuide](https://github.com/Snailclimb/JavaGuide)的 [《消息隊列其實很簡單》](https://github.com/Snailclimb/JavaGuide#%E6%95%B0%E6%8D%AE%E9%80%9A%E4%BF%A1%E4%B8%AD%E9%97%B4%E4%BB%B6)這篇文章中介紹過。但是，這些標準的進化跟不上消息隊列的演進速度，這些標準實際上已經屬於廢棄狀態。所以，可能存在的情況是：不同的消息隊列都有自己的一套消息模型。

#### 隊列模型：早期的消息模型

![隊列模型](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/%E9%98%9F%E5%88%97%E6%A8%A1%E5%9E%8B23.png)

**使用隊列（Queue）作爲消息通信載體，滿足生產者與消費者模式，一條消息只能被一個消費者使用，未被消費的消息在隊列中保留直到被消費或超時。** 比如：我們生產者發送 100 條消息的話，兩個消費者來消費一般情況下兩個消費者會按照消息發送的順序各自消費一半（也就是你一個我一個的消費。）

**隊列模型存在的問題：**

假如我們存在這樣一種情況：我們需要將生產者產生的消息分發給多個消費者，並且每個消費者都能接收到完整的消息內容。

這種情況，隊列模型就不好解決了。很多比較槓精的人就說：我們可以爲每個消費者創建一個單獨的隊列，讓生產者發送多份。這是一種非常愚蠢的做法，浪費資源不說，還違背了使用消息隊列的目的。

#### 發佈-訂閱模型:Kafka 消息模型

發佈-訂閱模型主要是爲了解決隊列模型存在的問題。

![發佈訂閱模型](https://oss.javaguide.cn/java-guide-blog/%E5%8F%91%E5%B8%83%E8%AE%A2%E9%98%85%E6%A8%A1%E5%9E%8B.png)

發佈訂閱模型（Pub-Sub） 使用**主題（Topic）** 作爲消息通信載體，類似於**廣播模式**；發佈者發佈一條消息，該消息通過主題傳遞給所有的訂閱者，**在一條消息廣播之後才訂閱的用戶則是收不到該條消息的**。

**在發佈 - 訂閱模型中，如果只有一個訂閱者，那它和隊列模型就基本是一樣的了。所以說，發佈 - 訂閱模型在功能層面上是可以兼容隊列模型的。**

**Kafka 採用的就是發佈 - 訂閱模型。**

> **RocketMQ 的消息模型和 Kafka 基本是完全一樣的。唯一的區別是 Kafka 中沒有隊列這個概念，與之對應的是 Partition（分區）。**

## Kafka 核心概念

### 什麼是 Producer、Consumer、Broker、Topic、Partition？

Kafka 將生產者發佈的消息發送到 **Topic（主題）** 中，需要這些消息的消費者可以訂閱這些 **Topic（主題）**，如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue20210507200944439.png)

上面這張圖也爲我們引出了，Kafka 比較重要的幾個概念：

1. **Producer（生產者）** : 產生消息的一方。
2. **Consumer（消費者）** : 消費消息的一方。
3. **Broker（代理）** : 可以看作是一個獨立的 Kafka 實例。多個 Kafka Broker 組成一個 Kafka Cluster。

同時，你一定也注意到每個 Broker 中又包含了 Topic 以及 Partition 這兩個重要的概念：

- **Topic（主題）** : Producer 將消息發送到特定的主題，Consumer 通過訂閱特定的 Topic(主題) 來消費消息。
- **Partition（分區）** : Partition 屬於 Topic 的一部分。一個 Topic 可以有多個 Partition ，並且同一 Topic 下的 Partition 可以分佈在不同的 Broker 上，這也就表明一個 Topic 可以橫跨多個 Broker 。這正如我上面所畫的圖一樣。

> 劃重點：**Kafka 中的 Partition（分區） 實際上可以對應成爲消息隊列中的隊列。這樣是不是更好理解一點？**

### Kafka 的多副本機制瞭解嗎？帶來了什麼好處？

還有一點我覺得比較重要的是 Kafka 爲分區（Partition）引入了多副本（Replica）機制。分區（Partition）中的多個副本之間會有一個叫做 leader 的傢伙，其他副本稱爲 follower。我們發送的消息會被髮送到 leader 副本，然後 follower 副本才能從 leader 副本中拉取消息進行同步。

> 生產者和消費者只與 leader 副本交互。你可以理解爲其他副本只是 leader 副本的拷貝，它們的存在只是爲了保證消息存儲的安全性。當 leader 副本發生故障時會從 follower 中選舉出一個 leader,但是 follower 中如果有和 leader 同步程度達不到要求的參加不了 leader 的競選。

**Kafka 的多分區（Partition）以及多副本（Replica）機制有什麼好處呢？**

1. Kafka 通過給特定 Topic 指定多個 Partition, 而各個 Partition 可以分佈在不同的 Broker 上, 這樣便能提供比較好的併發能力（負載均衡）。
2. Partition 可以指定對應的 Replica 數, 這也極大地提高了消息存儲的安全性, 提高了容災能力，不過也相應的增加了所需要的存儲空間。

## Zookeeper 和 Kafka

### Zookeeper 在 Kafka 中的作用是什麼？

> 要想搞懂 zookeeper 在 Kafka 中的作用 一定要自己搭建一個 Kafka 環境然後自己進 zookeeper 去看一下有哪些文件夾和 Kafka 有關，每個節點又保存了什麼信息。 一定不要光看不實踐，這樣學來的也終會忘記！這部分內容參考和借鑑了這篇文章：<https://www.jianshu.com/p/a036405f989c> 。

下圖就是我的本地 Zookeeper ，它成功和我本地的 Kafka 關聯上（以下文件夾結構藉助 idea 插件 Zookeeper tool 實現）。

<img src="https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/zookeeper-kafka.jpg" style="zoom:50%;" />

ZooKeeper 主要爲 Kafka 提供元數據的管理的功能。

從圖中我們可以看出，Zookeeper 主要爲 Kafka 做了下面這些事情：

1. **Broker 註冊**：在 Zookeeper 上會有一個專門**用來進行 Broker 服務器列表記錄**的節點。每個 Broker 在啓動時，都會到 Zookeeper 上進行註冊，即到 `/brokers/ids` 下創建屬於自己的節點。每個 Broker 就會將自己的 IP 地址和端口等信息記錄到該節點中去
2. **Topic 註冊**：在 Kafka 中，同一個**Topic 的消息會被分成多個分區**並將其分佈在多個 Broker 上，**這些分區信息及與 Broker 的對應關係**也都是由 Zookeeper 在維護。比如我創建了一個名字爲 my-topic 的主題並且它有兩個分區，對應到 zookeeper 中會創建這些文件夾：`/brokers/topics/my-topic/Partitions/0`、`/brokers/topics/my-topic/Partitions/1`
3. **負載均衡**：上面也說過了 Kafka 通過給特定 Topic 指定多個 Partition, 而各個 Partition 可以分佈在不同的 Broker 上, 這樣便能提供比較好的併發能力。 對於同一個 Topic 的不同 Partition，Kafka 會盡力將這些 Partition 分佈到不同的 Broker 服務器上。當生產者產生消息後也會盡量投遞到不同 Broker 的 Partition 裏面。當 Consumer 消費的時候，Zookeeper 可以根據當前的 Partition 數量以及 Consumer 數量來實現動態負載均衡。
4. ……

### 使用 Kafka 能否不引入 Zookeeper?

在 Kafka 2.8 之前，Kafka 最被大家詬病的就是其重度依賴於 Zookeeper。在 Kafka 2.8 之後，引入了基於 Raft 協議的 KRaft 模式，不再依賴 Zookeeper，大大簡化了 Kafka 的架構，讓你可以以一種輕量級的方式來使用 Kafka。

不過，要提示一下：**如果要使用 KRaft 模式的話，建議選擇較高版本的 Kafka，因爲這個功能還在持續完善優化中。Kafka 3.3.1 版本是第一個將 KRaft（Kafka Raft）共識協議標記爲生產就緒的版本。**

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/kafka3.3.1-kraft-production-ready.png)

## Kafka 消費順序、消息丟失和重複消費

### Kafka 如何保證消息的消費順序？

我們在使用消息隊列的過程中經常有業務場景需要嚴格保證消息的消費順序，比如我們同時發了 2 個消息，這 2 個消息對應的操作分別對應的數據庫操作是：

1. 更改用戶會員等級。
2. 根據會員等級計算訂單價格。

假如這兩條消息的消費順序不一樣造成的最終結果就會截然不同。

我們知道 Kafka 中 Partition(分區)是真正保存消息的地方，我們發送的消息都被放在了這裏。而我們的 Partition(分區) 又存在於 Topic(主題) 這個概念中，並且我們可以給特定 Topic 指定多個 Partition。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/KafkaTopicPartionsLayout.png)

每次添加消息到 Partition(分區) 的時候都會採用尾加法，如上圖所示。 **Kafka 只能爲我們保證 Partition(分區) 中的消息有序。**

> 消息在被追加到 Partition(分區)的時候都會分配一個特定的偏移量（offset）。Kafka 通過偏移量（offset）來保證消息在分區內的順序性。

所以，我們就有一種很簡單的保證消息消費順序的方法：**1 個 Topic 只對應一個 Partition**。這樣當然可以解決問題，但是破壞了 Kafka 的設計初衷。

Kafka 中發送 1 條消息的時候，可以指定 topic, partition, key,data（數據） 4 個參數。如果你發送消息的時候指定了 Partition 的話，所有消息都會被髮送到指定的 Partition。並且，同一個 key 的消息可以保證只發送到同一個 partition，這個我們可以採用表/對象的 id 來作爲 key 。

總結一下，對於如何保證 Kafka 中消息消費的順序，有了下面兩種方法：

1. 1 個 Topic 只對應一個 Partition。
2. （推薦）發送消息的時候指定 key/Partition。

當然不僅僅只有上面兩種方法，上面兩種方法是我覺得比較好理解的，

### Kafka 如何保證消息不丟失？

#### 生產者丟失消息的情況

生產者(Producer) 調用`send`方法發送消息之後，消息可能因爲網絡問題並沒有發送過去。

所以，我們不能默認在調用`send`方法發送消息之後消息發送成功了。爲了確定消息是發送成功，我們要判斷消息發送的結果。但是要注意的是 Kafka 生產者(Producer) 使用 `send` 方法發送消息實際上是異步的操作，我們可以通過 `get()`方法獲取調用結果，但是這樣也讓它變爲了同步操作，示例代碼如下：

> **詳細代碼見我的這篇文章：[Kafka 系列第三篇！10 分鐘學會如何在 Spring Boot 程序中使用 Kafka 作爲消息隊列?](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247486269&idx=2&sn=ec00417ad641dd8c3d145d74cafa09ce&chksm=cea244f6f9d5cde0c8eb233fcc4cf82e11acd06446719a7af55230649863a3ddd95f78d111de&token=1633957262&lang=zh_CN#rd)**

```java
SendResult<String, Object> sendResult = kafkaTemplate.send(topic, o).get();
if (sendResult.getRecordMetadata() != null) {
  logger.info("生產者成功發送消息到" + sendResult.getProducerRecord().topic() + "-> " + sendRe
              sult.getProducerRecord().value().toString());
}
```

但是一般不推薦這麼做！可以採用爲其添加回調函數的形式，示例代碼如下：

```java
        ListenableFuture<SendResult<String, Object>> future = kafkaTemplate.send(topic, o);
        future.addCallback(result -> logger.info("生產者成功發送消息到topic:{} partition:{}的消息", result.getRecordMetadata().topic(), result.getRecordMetadata().partition()),
                ex -> logger.error("生產者發送消失敗，原因：{}", ex.getMessage()));
```

如果消息發送失敗的話，我們檢查失敗的原因之後重新發送即可！

另外，這裏推薦爲 Producer 的`retries`（重試次數）設置一個比較合理的值，一般是 3 ，但是爲了保證消息不丟失的話一般會設置比較大一點。設置完成之後，當出現網絡問題之後能夠自動重試消息發送，避免消息丟失。另外，建議還要設置重試間隔，因爲間隔太小的話重試的效果就不明顯了，網絡波動一次你 3 次一下子就重試完了。

#### 消費者丟失消息的情況

我們知道消息在被追加到 Partition(分區)的時候都會分配一個特定的偏移量（offset）。偏移量（offset)表示 Consumer 當前消費到的 Partition(分區)的所在的位置。Kafka 通過偏移量（offset）可以保證消息在分區內的順序性。

![kafka offset](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/kafka-offset.jpg)

當消費者拉取到了分區的某個消息之後，消費者會自動提交了 offset。自動提交的話會有一個問題，試想一下，當消費者剛拿到這個消息準備進行真正消費的時候，突然掛掉了，消息實際上並沒有被消費，但是 offset 卻被自動提交了。

**解決辦法也比較粗暴，我們手動關閉自動提交 offset，每次在真正消費完消息之後再自己手動提交 offset 。** 但是，細心的朋友一定會發現，這樣會帶來消息被重新消費的問題。比如你剛剛消費完消息之後，還沒提交 offset，結果自己掛掉了，那麼這個消息理論上就會被消費兩次。

#### Kafka 弄丟了消息

我們知道 Kafka 爲分區（Partition）引入了多副本（Replica）機制。分區（Partition）中的多個副本之間會有一個叫做 leader 的傢伙，其他副本稱爲 follower。我們發送的消息會被髮送到 leader 副本，然後 follower 副本才能從 leader 副本中拉取消息進行同步。生產者和消費者只與 leader 副本交互。你可以理解爲其他副本只是 leader 副本的拷貝，它們的存在只是爲了保證消息存儲的安全性。

**試想一種情況：假如 leader 副本所在的 broker 突然掛掉，那麼就要從 follower 副本重新選出一個 leader ，但是 leader 的數據還有一些沒有被 follower 副本的同步的話，就會造成消息丟失。**

**設置 acks = all**

解決辦法就是我們設置 **acks = all**。acks 是 Kafka 生產者(Producer) 很重要的一個參數。

acks 的默認值即爲 1，代表我們的消息被 leader 副本接收之後就算被成功發送。當我們配置 **acks = all** 表示只有所有 ISR 列表的副本全部收到消息時，生產者纔會接收到來自服務器的響應. 這種模式是最高級別的，也是最安全的，可以確保不止一個 Broker 接收到了消息. 該模式的延遲會很高.

**設置 replication.factor >= 3**

爲了保證 leader 副本能有 follower 副本能同步消息，我們一般會爲 topic 設置 **replication.factor >= 3**。這樣就可以保證每個 分區(partition) 至少有 3 個副本。雖然造成了數據冗餘，但是帶來了數據的安全性。

**設置 min.insync.replicas > 1**

一般情況下我們還需要設置 **min.insync.replicas> 1** ，這樣配置代表消息至少要被寫入到 2 個副本纔算是被成功發送。**min.insync.replicas** 的默認值爲 1 ，在實際生產中應儘量避免默認值 1。

但是，爲了保證整個 Kafka 服務的高可用性，你需要確保 **replication.factor > min.insync.replicas** 。爲什麼呢？設想一下假如兩者相等的話，只要是有一個副本掛掉，整個分區就無法正常工作了。這明顯違反高可用性！一般推薦設置成 **replication.factor = min.insync.replicas + 1**。

**設置 unclean.leader.election.enable = false**

> **Kafka 0.11.0.0 版本開始 unclean.leader.election.enable 參數的默認值由原來的 true 改爲 false**

我們最開始也說了我們發送的消息會被髮送到 leader 副本，然後 follower 副本才能從 leader 副本中拉取消息進行同步。多個 follower 副本之間的消息同步情況不一樣，當我們配置了 **unclean.leader.election.enable = false** 的話，當 leader 副本發生故障時就不會從 follower 副本中和 leader 同步程度達不到要求的副本中選擇出 leader ，這樣降低了消息丟失的可能性。

### Kafka 如何保證消息不重複消費？

**kafka 出現消息重複消費的原因：**

- 服務端側已經消費的數據沒有成功提交 offset（根本原因）。
- Kafka 側 由於服務端處理業務時間長或者網絡鏈接等等原因讓 Kafka 認爲服務假死，觸發了分區 rebalance。

**解決方案：**

- 消費消息服務做冪等校驗，比如 Redis 的 set、MySQL 的主鍵等天然的冪等功能。這種方法最有效。
- 將 **`enable.auto.commit`** 參數設置爲 false，關閉自動提交，開發者在代碼中手動提交 offset。那麼這裏會有個問題：**什麼時候提交 offset 合適？**
  - 處理完消息再提交：依舊有消息重複消費的風險，和自動提交一樣
  - 拉取到消息即提交：會有消息丟失的風險。允許消息延時的場景，一般會採用這種方式。然後，通過定時任務在業務不繁忙（比如凌晨）的時候做數據兜底。

## Kafka 重試機制

在 Kafka 如何保證消息不丟失這裏，我們提到了 Kafka 的重試機制。由於這部分內容較爲重要，我們這裏再來詳細介紹一下。

網上關於 Spring Kafka 的默認重試機制文章很多，但大多都是過時的，和實際運行結果完全不一樣。以下是根據 [spring-kafka-2.9.3](https://mvnrepository.com/artifact/org.springframework.kafka/spring-kafka/2.9.3) 源碼重新梳理一下。

### 消費失敗會怎麼樣？

在消費過程中，當其中一個消息消費異常時，會不會卡住後續隊列消息的消費？這樣業務豈不是卡住了？

生產者代碼：

```Java
 for (int i = 0; i < 10; i++) {
   kafkaTemplate.send(KafkaConst.TEST_TOPIC, String.valueOf(i))
 }
```

消費者消代碼：

```Java
   @KafkaListener(topics = {KafkaConst.TEST_TOPIC},groupId = "apple")
   private void customer(String message) throws InterruptedException {
       log.info("kafka customer:{}",message);
       Integer n = Integer.parseInt(message);
       if (n%5==0){
           throw new  RuntimeException();
       }
   }
```

在默認配置下，當消費異常會進行重試，重試多次後會跳過當前消息，繼續進行後續消息的消費，不會一直卡在當前消息。下面是一段消費的日誌，可以看出當 `test-0@95` 重試多次後會被跳過。

```Java
2023-08-10 12:03:32.918 DEBUG 9700 --- [ntainer#0-0-C-1] o.s.kafka.listener.DefaultErrorHandler   : Skipping seek of: test-0@95
2023-08-10 12:03:32.918 TRACE 9700 --- [ntainer#0-0-C-1] o.s.kafka.listener.DefaultErrorHandler   : Seeking: test-0 to: 96
2023-08-10 12:03:32.918  INFO 9700 --- [ntainer#0-0-C-1] o.a.k.clients.consumer.KafkaConsumer     : [Consumer clientId=consumer-apple-1, groupId=apple] Seeking to offset 96 for partition test-0

```

因此，即使某個消息消費異常，Kafka 消費者仍然能夠繼續消費後續的消息，不會一直卡在當前消息，保證了業務的正常進行。

### 默認會重試多少次？

默認配置下，消費異常會進行重試，重試次數是多少, 重試是否有時間間隔？

看源碼 `FailedRecordTracker` 類有個 `recovered` 函數，返回 Boolean 值判斷是否要進行重試，下面是這個函數中判斷是否重試的邏輯：

```java
	@Override
	public boolean recovered(ConsumerRecord << ? , ? > record, Exception exception,
	    @Nullable MessageListenerContainer container,
	    @Nullable Consumer << ? , ? > consumer) throws InterruptedException {

	    if (this.noRetries) {
         // 不支持重試
	        attemptRecovery(record, exception, null, consumer);
	        return true;
	    }
     // 取已經失敗的消費記錄集合
	    Map < TopicPartition, FailedRecord > map = this.failures.get();
	    if (map == null) {
	        this.failures.set(new HashMap < > ());
	        map = this.failures.get();
	    }
     //  獲取消費記錄所在的Topic和Partition
	    TopicPartition topicPartition = new TopicPartition(record.topic(), record.partition());
	    FailedRecord failedRecord = getFailedRecordInstance(record, exception, map, topicPartition);
     // 通知註冊的重試監聽器，消息投遞失敗
	    this.retryListeners.forEach(rl - >
	        rl.failedDelivery(record, exception, failedRecord.getDeliveryAttempts().get()));
	    // 獲取下一次重試的時間間隔
    long nextBackOff = failedRecord.getBackOffExecution().nextBackOff();
	    if (nextBackOff != BackOffExecution.STOP) {
	        this.backOffHandler.onNextBackOff(container, exception, nextBackOff);
	        return false;
	    } else {
	        attemptRecovery(record, exception, topicPartition, consumer);
	        map.remove(topicPartition);
	        if (map.isEmpty()) {
	            this.failures.remove();
	        }
	        return true;
	    }
	}
```

其中， `BackOffExecution.STOP` 的值爲 -1。

```java
@FunctionalInterface
public interface BackOffExecution {

	long STOP = -1;
	long nextBackOff();

}
```

`nextBackOff` 的值調用 `BackOff` 類的 `nextBackOff()` 函數。如果當前執行次數大於最大執行次數則返回 `STOP`，既超過這個最大執行次數後纔會停止重試。

```Java
public long nextBackOff() {
  this.currentAttempts++;
  if (this.currentAttempts <= getMaxAttempts()) {
    return getInterval();
  }
  else {
    return STOP;
  }
}
```

那麼這個 `getMaxAttempts` 的值又是多少呢？回到最開始，當執行出錯會進入 `DefaultErrorHandler` 。`DefaultErrorHandler` 默認的構造函數是：

```Java
public DefaultErrorHandler() {
  this(null, SeekUtils.DEFAULT_BACK_OFF);
}
```

`SeekUtils.DEFAULT_BACK_OFF` 定義的是:

```Java
public static final int DEFAULT_MAX_FAILURES = 10;

public static final FixedBackOff DEFAULT_BACK_OFF = new FixedBackOff(0, DEFAULT_MAX_FAILURES - 1);
```

`DEFAULT_MAX_FAILURES` 的值是 10，`currentAttempts` 從 0 到 9，所以總共會執行 10 次，每次重試的時間間隔爲 0。

最後，簡單總結一下：Kafka 消費者在默認配置下會進行最多 10 次 的重試，每次重試的時間間隔爲 0，即立即進行重試。如果在 10 次重試後仍然無法成功消費消息，則不再進行重試，消息將被視爲消費失敗。

### 如何自定義重試次數以及時間間隔?

從上面的代碼可以知道，默認錯誤處理器的重試次數以及時間間隔是由 `FixedBackOff` 控制的，`FixedBackOff` 是 `DefaultErrorHandler` 初始化時默認的。所以自定義重試次數以及時間間隔，只需要在 `DefaultErrorHandler` 初始化的時候傳入自定義的 `FixedBackOff` 即可。重新實現一個 `KafkaListenerContainerFactory` ，調用 `setCommonErrorHandler` 設置新的自定義的錯誤處理器就可以實現。

```Java
@Bean
public KafkaListenerContainerFactory kafkaListenerContainerFactory(ConsumerFactory<String, String> consumerFactory) {
    ConcurrentKafkaListenerContainerFactory factory = new ConcurrentKafkaListenerContainerFactory();
    // 自定義重試時間間隔以及次數
    FixedBackOff fixedBackOff = new FixedBackOff(1000, 5);
    factory.setCommonErrorHandler(new DefaultErrorHandler(fixedBackOff));
    factory.setConsumerFactory(consumerFactory);
    return factory;
}
```

### 如何在重試失敗後進行告警?

自定義重試失敗後邏輯，需要手動實現，以下是一個簡單的例子，重寫 `DefaultErrorHandler` 的 `handleRemaining` 函數，加上自定義的告警等操作。

```Java
@Slf4j
public class DelErrorHandler extends DefaultErrorHandler {

    public DelErrorHandler(FixedBackOff backOff) {
        super(null,backOff);
    }

    @Override
    public void handleRemaining(Exception thrownException, List<ConsumerRecord<?, ?>> records, Consumer<?, ?> consumer, MessageListenerContainer container) {
        super.handleRemaining(thrownException, records, consumer, container);
        log.info("重試多次失敗");
        // 自定義操作
    }
}
```

`DefaultErrorHandler` 只是默認的一個錯誤處理器，Spring Kafka 還提供了 `CommonErrorHandler` 接口。手動實現 `CommonErrorHandler` 就可以實現更多的自定義操作，有很高的靈活性。例如根據不同的錯誤類型，實現不同的重試邏輯以及業務邏輯等。

### 重試失敗後的數據如何再次處理?

當達到最大重試次數後，數據會直接被跳過，繼續向後進行。當代碼修復後，如何重新消費這些重試失敗的數據呢？

**死信隊列（Dead Letter Queue，簡稱 DLQ）** 是消息中間件中的一種特殊隊列。它主要用於處理無法被消費者正確處理的消息，通常是因爲消息格式錯誤、處理失敗、消費超時等情況導致的消息被"丟棄"或"死亡"的情況。當消息進入隊列後，消費者會嘗試處理它。如果處理失敗，或者超過一定的重試次數仍無法被成功處理，消息可以發送到死信隊列中，而不是被永久性地丟棄。在死信隊列中，可以進一步分析、處理這些無法正常消費的消息，以便定位問題、修復錯誤，並採取適當的措施。

`@RetryableTopic` 是 Spring Kafka 中的一個註解,它用於配置某個 Topic 支持消息重試，更推薦使用這個註解來完成重試。

```Java
// 重試 5 次，重試間隔 100 毫秒,最大間隔 1 秒
@RetryableTopic(
        attempts = "5",
        backoff = @Backoff(delay = 100, maxDelay = 1000)
)
@KafkaListener(topics = {KafkaConst.TEST_TOPIC}, groupId = "apple")
private void customer(String message) {
    log.info("kafka customer:{}", message);
    Integer n = Integer.parseInt(message);
    if (n % 5 == 0) {
        throw new RuntimeException();
    }
    System.out.println(n);
}
```

當達到最大重試次數後，如果仍然無法成功處理消息，消息會被髮送到對應的死信隊列中。對於死信隊列的處理，既可以用 `@DltHandler` 處理，也可以使用 `@KafkaListener` 重新消費。

## 參考

- Kafka 官方文檔：<https://kafka.apache.org/documentation/>
- 極客時間—《Kafka 核心技術與實戰》第 11 節：無消息丟失配置怎麼實現？

<!-- @include: @article-footer.snippet.md -->

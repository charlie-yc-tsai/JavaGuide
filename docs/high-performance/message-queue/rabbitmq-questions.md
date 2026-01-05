---
title: RabbitMQ常見問題總結
category: 高性能
tag:
  - 消息隊列
head:
  - - meta
    - name: keywords
      content: RabbitMQ,AMQP,Broker,Exchange,優先級隊列,延遲隊列
  - - meta
    - name: description
      content: RabbitMQ 是一個在 AMQP（Advanced Message Queuing Protocol ）基礎上實現的，可複用的企業消息系統。它可以用於大型軟件系統各個模塊之間的高效通信，支持高併發，支持可擴展。它支持多種客戶端如：Python、Ruby、.NET、Java、JMS、C、PHP、ActionScript、XMPP、STOMP等，支持AJAX，持久化，用於在分佈式系統中存儲轉發消息，在易用性、擴展性、高可用性等方面表現不俗。
---

> 本篇文章由 JavaGuide 收集自網絡，原出處不明。

## RabbitMQ 是什麼？

RabbitMQ 是一個在 AMQP（Advanced Message Queuing Protocol ）基礎上實現的，可複用的企業消息系統。它可以用於大型軟件系統各個模塊之間的高效通信，支持高併發，支持可擴展。它支持多種客戶端如：Python、Ruby、.NET、Java、JMS、C、PHP、ActionScript、XMPP、STOMP 等，支持 AJAX，持久化，用於在分佈式系統中存儲轉發消息，在易用性、擴展性、高可用性等方面表現不俗。

RabbitMQ 是使用 Erlang 編寫的一個開源的消息隊列，本身支持很多的協議：AMQP，XMPP, SMTP, STOMP，也正是如此，使的它變的非常重量級，更適合於企業級的開發。它同時實現了一個 Broker 構架，這意味着消息在發送給客戶端時先在中心隊列排隊，對路由(Routing)、負載均衡(Load balance)或者數據持久化都有很好的支持。

PS:也可能直接問什麼是消息隊列？消息隊列就是一個使用隊列來通信的組件。

## RabbitMQ 特點?

- **可靠性**: RabbitMQ 使用一些機制來保證可靠性， 如持久化、傳輸確認及發佈確認等。
- **靈活的路由** : 在消息進入隊列之前，通過交換器來路由消息。對於典型的路由功能， RabbitMQ 己經提供了一些內置的交換器來實現。針對更復雜的路由功能，可以將多個交換器綁定在一起， 也可以通過插件機制來實現自己的交換器。
- **擴展性**: 多個 RabbitMQ 節點可以組成一個集羣，也可以根據實際業務情況動態地擴展 集羣中節點。
- **高可用性** : 隊列可以在集羣中的機器上設置鏡像，使得在部分節點出現問題的情況下隊 列仍然可用。
- **多種協議**: RabbitMQ 除了原生支持 AMQP 協議，還支持 STOMP， MQTT 等多種消息 中間件協議。
- **多語言客戶端** :RabbitMQ 幾乎支持所有常用語言，比如 Java、 Python、 Ruby、 PHP、 C#、 JavaScript 等。
- **管理界面** : RabbitMQ 提供了一個易用的用戶界面，使得用戶可以監控和管理消息、集 羣中的節點等。
- **插件機制** : RabbitMQ 提供了許多插件 ， 以實現從多方面進行擴展，當然也可以編寫自 己的插件。

## RabbitMQ 核心概念？

RabbitMQ 整體上是一個生產者與消費者模型，主要負責接收、存儲和轉發消息。可以把消息傳遞的過程想象成：當你將一個包裹送到郵局，郵局會暫存並最終將郵件通過郵遞員送到收件人的手上，RabbitMQ 就好比由郵局、郵箱和郵遞員組成的一個系統。從計算機術語層面來說，RabbitMQ 模型更像是一種交換機模型。

RabbitMQ 的整體模型架構如下：

![圖1-RabbitMQ 的整體模型架構](https://oss.javaguide.cn/github/javaguide/rabbitmq/96388546.jpg)

下面我會一一介紹上圖中的一些概念。

### Producer(生產者) 和 Consumer(消費者)

- **Producer(生產者)** :生產消息的一方（郵件投遞者）
- **Consumer(消費者)** :消費消息的一方（郵件收件人）

消息一般由 2 部分組成：**消息頭**（或者說是標籤 Label）和 **消息體**。消息體也可以稱爲 payLoad ,消息體是不透明的，而消息頭則由一系列的可選屬性組成，這些屬性包括 routing-key（路由鍵）、priority（相對於其他消息的優先權）、delivery-mode（指出該消息可能需要持久性存儲）等。生產者把消息交由 RabbitMQ 後，RabbitMQ 會根據消息頭把消息發送給感興趣的 Consumer(消費者)。

### Exchange(交換器)

在 RabbitMQ 中，消息並不是直接被投遞到 **Queue(消息隊列)** 中的，中間還必須經過 **Exchange(交換器)** 這一層，**Exchange(交換器)** 會把我們的消息分配到對應的 **Queue(消息隊列)** 中。

**Exchange(交換器)** 用來接收生產者發送的消息並將這些消息路由給服務器中的隊列中，如果路由不到，或許會返回給 **Producer(生產者)** ，或許會被直接丟棄掉 。這裏可以將 RabbitMQ 中的交換器看作一個簡單的實體。

**RabbitMQ 的 Exchange(交換器) 有 4 種類型，不同的類型對應着不同的路由策略**：**direct(默認)**，**fanout**, **topic**, 和 **headers**，不同類型的 Exchange 轉發消息的策略有所區別。這個會在介紹 **Exchange Types(交換器類型)** 的時候介紹到。

Exchange(交換器) 示意圖如下：

![Exchange(交換器) 示意圖](https://oss.javaguide.cn/github/javaguide/rabbitmq/24007899.jpg)

生產者將消息發給交換器的時候，一般會指定一個 **RoutingKey(路由鍵)**，用來指定這個消息的路由規則，而這個 **RoutingKey 需要與交換器類型和綁定鍵(BindingKey)聯合使用才能最終生效**。

RabbitMQ 中通過 **Binding(綁定)** 將 **Exchange(交換器)** 與 **Queue(消息隊列)** 關聯起來，在綁定的時候一般會指定一個 **BindingKey(綁定建)** ,這樣 RabbitMQ 就知道如何正確將消息路由到隊列了,如下圖所示。一個綁定就是基於路由鍵將交換器和消息隊列連接起來的路由規則，所以可以將交換器理解成一個由綁定構成的路由表。Exchange 和 Queue 的綁定可以是多對多的關係。

Binding(綁定) 示意圖：

![Binding(綁定) 示意圖](https://oss.javaguide.cn/github/javaguide/rabbitmq/70553134.jpg)

生產者將消息發送給交換器時，需要一個 RoutingKey,當 BindingKey 和 RoutingKey 相匹配時，消息會被路由到對應的隊列中。在綁定多個隊列到同一個交換器的時候，這些綁定允許使用相同的 BindingKey。BindingKey 並不是在所有的情況下都生效，它依賴於交換器類型，比如 fanout 類型的交換器就會無視，而是將消息路由到所有綁定到該交換器的隊列中。

### Queue(消息隊列)

**Queue(消息隊列)** 用來保存消息直到發送給消費者。它是消息的容器，也是消息的終點。一個消息可投入一個或多個隊列。消息一直在隊列裏面，等待消費者連接到這個隊列將其取走。

**RabbitMQ** 中消息只能存儲在 **隊列** 中，這一點和 **Kafka** 這種消息中間件相反。Kafka 將消息存儲在 **topic（主題）** 這個邏輯層面，而相對應的隊列邏輯只是 topic 實際存儲文件中的位移標識。 RabbitMQ 的生產者生產消息並最終投遞到隊列中，消費者可以從隊列中獲取消息並消費。

**多個消費者可以訂閱同一個隊列**，這時隊列中的消息會被平均分攤（Round-Robin，即輪詢）給多個消費者進行處理，而不是每個消費者都收到所有的消息並處理，這樣避免消息被重複消費。

**RabbitMQ** 不支持隊列層面的廣播消費,如果有廣播消費的需求，需要在其上進行二次開發,這樣會很麻煩，不建議這樣做。

### Broker（消息中間件的服務節點）

對於 RabbitMQ 來說，一個 RabbitMQ Broker 可以簡單地看作一個 RabbitMQ 服務節點，或者 RabbitMQ 服務實例。大多數情況下也可以將一個 RabbitMQ Broker 看作一臺 RabbitMQ 服務器。

下圖展示了生產者將消息存入 RabbitMQ Broker,以及消費者從 Broker 中消費數據的整個流程。

![消息隊列的運轉過程](https://oss.javaguide.cn/github/javaguide/rabbitmq/67952922.jpg)

這樣圖 1 中的一些關於 RabbitMQ 的基本概念我們就介紹完畢了，下面再來介紹一下 **Exchange Types(交換器類型)** 。

### Exchange Types(交換器類型)

RabbitMQ 常用的 Exchange Type 有 **fanout**、**direct**、**topic**、**headers** 這四種（AMQP 規範裏還提到兩種 Exchange Type，分別爲 system 與 自定義，這裏不予以描述）。

**1、fanout**

fanout 類型的 Exchange 路由規則非常簡單，它會把所有發送到該 Exchange 的消息路由到所有與它綁定的 Queue 中，不需要做任何判斷操作，所以 fanout 類型是所有的交換機類型裏面速度最快的。fanout 類型常用來廣播消息。

**2、direct**

direct 類型的 Exchange 路由規則也很簡單，它會把消息路由到那些 Bindingkey 與 RoutingKey 完全匹配的 Queue 中。

![direct 類型交換器](https://oss.javaguide.cn/github/javaguide/rabbitmq/37008021.jpg)

以上圖爲例，如果發送消息的時候設置路由鍵爲“warning”,那麼消息會路由到 Queue1 和 Queue2。如果在發送消息的時候設置路由鍵爲"Info”或者"debug”，消息只會路由到 Queue2。如果以其他的路由鍵發送消息，則消息不會路由到這兩個隊列中。

direct 類型常用在處理有優先級的任務，根據任務的優先級把消息發送到對應的隊列，這樣可以指派更多的資源去處理高優先級的隊列。

**3、topic**

前面講到 direct 類型的交換器路由規則是完全匹配 BindingKey 和 RoutingKey ，但是這種嚴格的匹配方式在很多情況下不能滿足實際業務的需求。topic 類型的交換器在匹配規則上進行了擴展，它與 direct 類型的交換器相似，也是將消息路由到 BindingKey 和 RoutingKey 相匹配的隊列中，但這裏的匹配規則有些不同，它約定：

- RoutingKey 爲一個點號“．”分隔的字符串（被點號“．”分隔開的每一段獨立的字符串稱爲一個單詞），如 “com.rabbitmq.client”、“java.util.concurrent”、“com.hidden.client”;
- BindingKey 和 RoutingKey 一樣也是點號“．”分隔的字符串；
- BindingKey 中可以存在兩種特殊字符串“\*”和“#”，用於做模糊匹配，其中“\*”用於匹配一個單詞，“#”用於匹配多個單詞(可以是零個)。

![topic 類型交換器](https://oss.javaguide.cn/github/javaguide/rabbitmq/73843.jpg)

以上圖爲例：

- 路由鍵爲 “com.rabbitmq.client” 的消息會同時路由到 Queue1 和 Queue2;
- 路由鍵爲 “com.hidden.client” 的消息只會路由到 Queue2 中；
- 路由鍵爲 “com.hidden.demo” 的消息只會路由到 Queue2 中；
- 路由鍵爲 “java.rabbitmq.demo” 的消息只會路由到 Queue1 中；
- 路由鍵爲 “java.util.concurrent” 的消息將會被丟棄或者返回給生產者（需要設置 mandatory 參數），因爲它沒有匹配任何路由鍵。

**4、headers(不推薦)**

headers 類型的交換器不依賴於路由鍵的匹配規則來路由消息，而是根據發送的消息內容中的 headers 屬性進行匹配。在綁定隊列和交換器時指定一組鍵值對，當發送消息到交換器時，RabbitMQ 會獲取到該消息的 headers（也是一個鍵值對的形式)，對比其中的鍵值對是否完全匹配隊列和交換器綁定時指定的鍵值對，如果完全匹配則消息會路由到該隊列，否則不會路由到該隊列。headers 類型的交換器性能會很差，而且也不實用，基本上不會看到它的存在。

## AMQP 是什麼?

RabbitMQ 就是 AMQP 協議的 `Erlang` 的實現(當然 RabbitMQ 還支持 `STOMP2`、 `MQTT3` 等協議 ) AMQP 的模型架構 和 RabbitMQ 的模型架構是一樣的，生產者將消息發送給交換器，交換器和隊列綁定 。

RabbitMQ 中的交換器、交換器類型、隊列、綁定、路由鍵等都是遵循的 AMQP 協議中相 應的概念。目前 RabbitMQ 最新版本默認支持的是 AMQP 0-9-1。

**AMQP 協議的三層**：

- **Module Layer**:協議最高層，主要定義了一些客戶端調用的命令，客戶端可以用這些命令實現自己的業務邏輯。
- **Session Layer**:中間層，主要負責客戶端命令發送給服務器，再將服務端應答返回客戶端，提供可靠性同步機制和錯誤處理。
- **TransportLayer**:最底層，主要傳輸二進制數據流，提供幀的處理、信道複用、錯誤檢測和數據表示等。

**AMQP 模型的三大組件**：

- **交換器 (Exchange)**：消息代理服務器中用於把消息路由到隊列的組件。
- **隊列 (Queue)**：用來存儲消息的數據結構，位於硬盤或內存中。
- **綁定 (Binding)**：一套規則，告知交換器消息應該將消息投遞給哪個隊列。

## **說說生產者 Producer 和消費者 Consumer?**

**生產者** :

- 消息生產者，就是投遞消息的一方。
- 消息一般包含兩個部分：消息體（`payload`)和標籤(`Label`)。

**消費者**：

- 消費消息，也就是接收消息的一方。
- 消費者連接到 RabbitMQ 服務器，並訂閱到隊列上。消費消息時只消費消息體，丟棄標籤。

## 說說 Broker 服務節點、Queue 隊列、Exchange 交換器？

- **Broker**：可以看做 RabbitMQ 的服務節點。一般情況下一個 Broker 可以看做一個 RabbitMQ 服務器。
- **Queue**：RabbitMQ 的內部對象，用於存儲消息。多個消費者可以訂閱同一隊列，這時隊列中的消息會被平攤（輪詢）給多個消費者進行處理。
- **Exchange**：生產者將消息發送到交換器，由交換器將消息路由到一個或者多個隊列中。當路由不到時，或返回給生產者或直接丟棄。

## 什麼是死信隊列？如何導致的？

DLX，全稱爲 `Dead-Letter-Exchange`，死信交換器，死信郵箱。當消息在一個隊列中變成死信 (`dead message`) 之後，它能被重新發送到另一個交換器中，這個交換器就是 DLX，綁定 DLX 的隊列就稱之爲死信隊列。

**導致的死信的幾種原因**：

- 消息被拒（`Basic.Reject /Basic.Nack`) 且 `requeue = false`。
- 消息 TTL 過期。
- 隊列滿了，無法再添加。

## 什麼是延遲隊列？RabbitMQ 怎麼實現延遲隊列？

延遲隊列指的是存儲對應的延遲消息，消息被髮送以後，並不想讓消費者立刻拿到消息，而是等待特定時間後，消費者才能拿到這個消息進行消費。

RabbitMQ 本身是沒有延遲隊列的，要實現延遲消息，一般有兩種方式：

1. 通過 RabbitMQ 本身隊列的特性來實現，需要使用 RabbitMQ 的死信交換機（Exchange）和消息的存活時間 TTL（Time To Live）。
2. 在 RabbitMQ 3.5.7 及以上的版本提供了一個插件（rabbitmq-delayed-message-exchange）來實現延遲隊列功能。同時，插件依賴 Erlang/OPT 18.0 及以上。

也就是說，AMQP 協議以及 RabbitMQ 本身沒有直接支持延遲隊列的功能，但是可以通過 TTL 和 DLX 模擬出延遲隊列的功能。

## 什麼是優先級隊列？

RabbitMQ 自 V3.5.0 有優先級隊列實現，優先級高的隊列會先被消費。

可以通過`x-max-priority`參數來實現優先級隊列。不過，當消費速度大於生產速度且 Broker 沒有堆積的情況下，優先級顯得沒有意義。

## RabbitMQ 有哪些工作模式？

- 簡單模式
- work 工作模式
- pub/sub 發佈訂閱模式
- Routing 路由模式
- Topic 主題模式

## RabbitMQ 消息怎麼傳輸？

由於 TCP 鏈接的創建和銷燬開銷較大，且併發數受系統資源限制，會造成性能瓶頸，所以 RabbitMQ 使用信道的方式來傳輸數據。信道（Channel）是生產者、消費者與 RabbitMQ 通信的渠道，信道是建立在 TCP 鏈接上的虛擬鏈接，且每條 TCP 鏈接上的信道數量沒有限制。就是說 RabbitMQ 在一條 TCP 鏈接上建立成百上千個信道來達到多個線程處理，這個 TCP 被多個線程共享，每個信道在 RabbitMQ 都有唯一的 ID，保證了信道私有性，每個信道對應一個線程使用。

## **如何保證消息的可靠性？**

消息到 MQ 的過程中搞丟，MQ 自己搞丟，MQ 到消費過程中搞丟。

- 生產者到 RabbitMQ：事務機制和 Confirm 機制，注意：事務機制和 Confirm 機制是互斥的，兩者不能共存，會導致 RabbitMQ 報錯。
- RabbitMQ 自身：持久化、集羣、普通模式、鏡像模式。
- RabbitMQ 到消費者：basicAck 機制、死信隊列、消息補償機制。

## 如何保證 RabbitMQ 消息的順序性？

- 拆分多個 queue(消息隊列)，每個 queue(消息隊列) 一個 consumer(消費者)，就是多一些 queue (消息隊列)而已，確實是麻煩點；
- 或者就一個 queue (消息隊列)但是對應一個 consumer(消費者)，然後這個 consumer(消費者)內部用內存隊列做排隊，然後分發給底層不同的 worker 來處理。

## 如何保證 RabbitMQ 高可用的？

RabbitMQ 是比較有代表性的，因爲是基於主從（非分佈式）做高可用性的，我們就以 RabbitMQ 爲例子講解第一種 MQ 的高可用性怎麼實現。RabbitMQ 有三種模式：單機模式、普通集羣模式、鏡像集羣模式。

**單機模式**

Demo 級別的，一般就是你本地啓動了玩玩兒的?，沒人生產用單機模式。

**普通集羣模式**

意思就是在多臺機器上啓動多個 RabbitMQ 實例，每個機器啓動一個。你創建的 queue，只會放在一個 RabbitMQ 實例上，但是每個實例都同步 queue 的元數據（元數據可以認爲是 queue 的一些配置信息，通過元數據，可以找到 queue 所在實例）。

你消費的時候，實際上如果連接到了另外一個實例，那麼那個實例會從 queue 所在實例上拉取數據過來。這方案主要是提高吞吐量的，就是說讓集羣中多個節點來服務某個 queue 的讀寫操作。

**鏡像集羣模式**

這種模式，纔是所謂的 RabbitMQ 的高可用模式。跟普通集羣模式不一樣的是，在鏡像集羣模式下，你創建的 queue，無論元數據還是 queue 裏的消息都會存在於多個實例上，就是說，每個 RabbitMQ 節點都有這個 queue 的一個完整鏡像，包含 queue 的全部數據的意思。然後每次你寫消息到 queue 的時候，都會自動把消息同步到多個實例的 queue 上。RabbitMQ 有很好的管理控制檯，就是在後臺新增一個策略，這個策略是鏡像集羣模式的策略，指定的時候是可以要求數據同步到所有節點的，也可以要求同步到指定數量的節點，再次創建 queue 的時候，應用這個策略，就會自動將數據同步到其他的節點上去了。

這樣的好處在於，你任何一個機器宕機了，沒事兒，其它機器（節點）還包含了這個 queue 的完整數據，別的 consumer 都可以到其它節點上去消費數據。壞處在於，第一，這個性能開銷也太大了吧，消息需要同步到所有機器上，導致網絡帶寬壓力和消耗很重！RabbitMQ 一個 queue 的數據都是放在一個節點裏的，鏡像集羣下，也是每個節點都放這個 queue 的完整數據。

## 如何解決消息隊列的延時以及過期失效問題？

RabbtiMQ 是可以設置過期時間的，也就是 TTL。如果消息在 queue 中積壓超過一定的時間就會被 RabbitMQ 給清理掉，這個數據就沒了。那這就是第二個坑了。這就不是說數據會大量積壓在 mq 裏，而是大量的數據會直接搞丟。我們可以採取一個方案，就是批量重導，這個我們之前線上也有類似的場景幹過。就是大量積壓的時候，我們當時就直接丟棄數據了，然後等過了高峯期以後，比如大家一起喝咖啡熬夜到晚上 12 點以後，用戶都睡覺了。這個時候我們就開始寫程序，將丟失的那批數據，寫個臨時程序，一點一點的查出來，然後重新灌入 mq 裏面去，把白天丟的數據給他補回來。也只能是這樣了。假設 1 萬個訂單積壓在 mq 裏面，沒有處理，其中 1000 個訂單都丟了，你只能手動寫程序把那 1000 個訂單給查出來，手動發到 mq 裏去再補一次。

<!-- @include: @article-footer.snippet.md -->

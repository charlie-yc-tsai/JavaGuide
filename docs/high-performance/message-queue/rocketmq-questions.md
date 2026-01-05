---
title: RocketMQ常見問題總結
category: 高性能
tag:
  - RocketMQ
  - 消息隊列
---

> [本文由 FrancisQ 投稿！](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247485969&idx=1&sn=6bd53abde30d42a778d5a35ec104428c&chksm=cea245daf9d5cccce631f93115f0c2c4a7634e55f5bef9009fd03f5a0ffa55b745b5ef4f0530&token=294077121&lang=zh_CN#rd) 相比原文主要進行了下面這些完善：
>
> - [分析了 RocketMQ 高性能讀寫的原因和順序消費的具體實現](https://github.com/Snailclimb/JavaGuide/pull/2133)
> - [增加了消息類型、消費者類型、消費者組和生產者組的介紹](https://github.com/Snailclimb/JavaGuide/pull/2134)

## 消息隊列掃盲

消息隊列顧名思義就是存放消息的隊列，隊列我就不解釋了，別告訴我你連隊列都不知道是啥吧？

所以問題並不是消息隊列是什麼，而是 **消息隊列爲什麼會出現？消息隊列能用來幹什麼？用它來幹這些事會帶來什麼好處？消息隊列會帶來副作用嗎？**

### 消息隊列爲什麼會出現？

消息隊列算是作爲後端程序員的一個必備技能吧，因爲**分佈式應用必定涉及到各個系統之間的通信問題**，這個時候消息隊列也應運而生了。可以說分佈式的產生是消息隊列的基礎，而分佈式怕是一個很古老的概念了吧，所以消息隊列也是一個很古老的中間件了。

### 消息隊列能用來幹什麼？

#### 異步

你可能會反駁我，應用之間的通信又不是隻能由消息隊列解決，好好的通信爲什麼中間非要插一個消息隊列呢？我不能直接進行通信嗎？

很好 👍，你又提出了一個概念，**同步通信**。就比如現在業界使用比較多的 `Dubbo` 就是一個適用於各個系統之間同步通信的 `RPC` 框架。

我來舉個 🌰 吧，比如我們有一個購票系統，需求是用戶在購買完之後能接收到購買完成的短信。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef37fee7e09230.jpg)

我們省略中間的網絡通信時間消耗，假如購票系統處理需要 150ms ，短信系統處理需要 200ms ，那麼整個處理流程的時間消耗就是 150ms + 200ms = 350ms。

當然，乍看沒什麼問題。可是仔細一想你就感覺有點問題，我用戶購票在購票系統的時候其實就已經完成了購買，而我現在通過同步調用非要讓整個請求拉長時間，而短信系統這玩意又不是很有必要，它僅僅是一個輔助功能增強用戶體驗感而已。我現在整個調用流程就有點 **頭重腳輕** 的感覺了，購票是一個不太耗時的流程，而我現在因爲同步調用，非要等待發送短信這個比較耗時的操作才返回結果。那我如果再加一個發送郵件呢？

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef380429cf373e.jpg)

這樣整個系統的調用鏈又變長了，整個時間就變成了 550ms。

當我們在學生時代需要在食堂排隊的時候，我們和食堂大媽就是一個同步的模型。

我們需要告訴食堂大媽：“姐姐，給我加個雞腿，再加個酸辣土豆絲，幫我澆點汁上去，多打點飯哦 😋😋😋” 咦~~~ 爲了多喫點，真噁心。

然後大媽幫我們打飯配菜，我們看着大媽那顫抖的手和掉落的土豆絲不禁嚥了咽口水。

最終我們從大媽手中接過飯菜然後去尋找座位了...

回想一下，我們在給大媽發送需要的信息之後我們是 **同步等待大媽給我配好飯菜** 的，上面我們只是加了雞腿和土豆絲，萬一我再加一個番茄牛腩，韭菜雞蛋，這樣是不是大媽打飯配菜的流程就會變長，我們等待的時間也會相應的變長。

那後來，我們工作賺錢了有錢去飯店喫飯了，我們告訴服務員來一碗牛肉麪加個荷包蛋 **(傳達一個消息)** ，然後我們就可以在飯桌上安心的玩手機了 **(幹自己其他事情)** ，等到我們的牛肉麪上了我們就可以喫了。這其中我們也就傳達了一個消息，然後我們又轉過頭幹其他事情了。這其中雖然做面的時間沒有變短，但是我們只需要傳達一個消息就可以幹其他事情了，這是一個 **異步** 的概念。

所以，爲了解決這一個問題，聰明的程序員在中間也加了個類似於服務員的中間件——消息隊列。這個時候我們就可以把模型給改造了。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef38124f55eaea.jpg)

這樣，我們在將消息存入消息隊列之後我們就可以直接返回了(我們告訴服務員我們要喫什麼然後玩手機)，所以整個耗時只是 150ms + 10ms = 160ms。

> 但是你需要注意的是，整個流程的時長是沒變的，就像你僅僅告訴服務員要喫什麼是不會影響到做面的速度的。

#### 解耦

回到最初同步調用的過程，我們寫個僞代碼簡單概括一下。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef381a505d3e1f.jpg)

那麼第二步，我們又添加了一個發送郵件，我們就得重新去修改代碼，如果我們又加一個需求：用戶購買完還需要給他加積分，這個時候我們是不是又得改代碼？

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef381c4e1b1ac7.jpg)

如果你覺得還行，那麼我這個時候不要發郵件這個服務了呢，我是不是又得改代碼，又得重啓應用？

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef381f273a66bd.jpg)

這樣改來改去是不是很麻煩，那麼 **此時我們就用一個消息隊列在中間進行解耦** 。你需要注意的是，我們後面的發送短信、發送郵件、添加積分等一些操作都依賴於上面的 `result` ，這東西抽象出來就是購票的處理結果呀，比如訂單號，用戶賬號等等，也就是說我們後面的一系列服務都是需要同樣的消息來進行處理。既然這樣，我們是不是可以通過 **“廣播消息”** 來實現。

我上面所講的“廣播”並不是真正的廣播，而是接下來的系統作爲消費者去 **訂閱** 特定的主題。比如我們這裏的主題就可以叫做 `訂票` ，我們購買系統作爲一個生產者去生產這條消息放入消息隊列，然後消費者訂閱了這個主題，會從消息隊列中拉取消息並消費。就比如我們剛剛畫的那張圖，你會發現，在生產者這邊我們只需要關注 **生產消息到指定主題中** ，而 **消費者只需要關注從指定主題中拉取消息** 就行了。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef382674b66892.jpg)

> 如果沒有消息隊列，每當一個新的業務接入，我們都要在主系統調用新接口、或者當我們取消某些業務，我們也得在主系統刪除某些接口調用。有了消息隊列，我們只需要關心消息是否送達了隊列，至於誰希望訂閱，接下來收到消息如何處理，是下游的事情，無疑極大地減少了開發和聯調的工作量。

#### 削峯

我們再次回到一開始我們使用同步調用系統的情況，並且思考一下，如果此時有大量用戶請求購票整個系統會變成什麼樣？

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef382a9756bb1c.jpg)

如果，此時有一萬的請求進入購票系統，我們知道運行我們主業務的服務器配置一般會比較好，所以這裏我們假設購票系統能承受這一萬的用戶請求，那麼也就意味着我們同時也會出現一萬調用發短信服務的請求。而對於短信系統來說並不是我們的主要業務，所以我們配備的硬件資源並不會太高，那麼你覺得現在這個短信系統能承受這一萬的峯值麼，且不說能不能承受，系統會不會 **直接崩潰** 了？

短信業務又不是我們的主業務，我們能不能 **折中處理** 呢？如果我們把購買完成的信息發送到消息隊列中，而短信系統 **儘自己所能地去消息隊列中取消息和消費消息** ，即使處理速度慢一點也無所謂，只要我們的系統沒有崩潰就行了。

留得江山在，還怕沒柴燒？你敢說每次發送驗證碼的時候是一發你就收到了的麼？

#### 消息隊列能帶來什麼好處？

其實上面我已經說了。**異步、解耦、削峯。** 哪怕你上面的都沒看懂也千萬要記住這六個字，因爲他不僅是消息隊列的精華，更是編程和架構的精華。

#### 消息隊列會帶來副作用嗎？

沒有哪一門技術是“銀彈”，消息隊列也有它的副作用。

比如，本來好好的兩個系統之間的調用，我中間加了個消息隊列，如果消息隊列掛了怎麼辦呢？是不是 **降低了系統的可用性** ？

那這樣是不是要保證 HA(高可用)？是不是要搞集羣？那麼我 **整個系統的複雜度是不是上升了** ？

拋開上面的問題不講，萬一我發送方發送失敗了，然後執行重試，這樣就可能產生重複的消息。

或者我消費端處理失敗了，請求重發，這樣也會產生重複的消息。

對於一些微服務來說，消費重複消息會帶來更大的麻煩，比如增加積分，這個時候我加了多次是不是對其他用戶不公平？

那麼，又 **如何解決重複消費消息的問題** 呢？

如果我們此時的消息需要保證嚴格的順序性怎麼辦呢？比如生產者生產了一系列的有序消息(對一個 id 爲 1 的記錄進行刪除增加修改)，但是我們知道在發佈訂閱模型中，對於主題是無順序的，那麼這個時候就會導致對於消費者消費消息的時候沒有按照生產者的發送順序消費，比如這個時候我們消費的順序爲修改刪除增加，如果該記錄涉及到金額的話是不是會出大事情？

那麼，又 **如何解決消息的順序消費問題** 呢？

就拿我們上面所講的分佈式系統來說，用戶購票完成之後是不是需要增加賬戶積分？在同一個系統中我們一般會使用事務來進行解決，如果用 `Spring` 的話我們在上面僞代碼中加入 `@Transactional` 註解就好了。但是在不同系統中如何保證事務呢？總不能這個系統我扣錢成功了你那積分系統積分沒加吧？或者說我這扣錢明明失敗了，你那積分系統給我加了積分。

那麼，又如何 **解決分佈式事務問題** 呢？

我們剛剛說了，消息隊列可以進行削峯操作，那如果我的消費者如果消費很慢或者生產者生產消息很快，這樣是不是會將消息堆積在消息隊列中？

那麼，又如何 **解決消息堆積的問題** 呢？

可用性降低，複雜度上升，又帶來一系列的重複消費，順序消費，分佈式事務，消息堆積的問題，這消息隊列還怎麼用啊 😵？

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef382d709abc9d.png)

別急，辦法總是有的。

## RocketMQ 是什麼？

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef383014430799.jpg)

哇，你個混蛋！上面給我拋出那麼多問題，你現在又講 `RocketMQ` ，還讓不讓人活了？！🤬

別急別急，話說你現在清楚 `MQ` 的構造嗎，我還沒講呢，我們先搞明白 `MQ` 的內部構造，再來看看如何解決上面的一系列問題吧，不過你最好帶着問題去閱讀和了解喔。

`RocketMQ` 是一個 **隊列模型** 的消息中間件，具有**高性能、高可靠、高實時、分佈式** 的特點。它是一個採用 `Java` 語言開發的分佈式的消息系統，由阿里巴巴團隊開發，在 2016 年底貢獻給 `Apache`，成爲了 `Apache` 的一個頂級項目。 在阿里內部，`RocketMQ` 很好地服務了集團大大小小上千個應用，在每年的雙十一當天，更有不可思議的萬億級消息通過 `RocketMQ` 流轉。

廢話不多說，想要了解 `RocketMQ` 歷史的同學可以自己去搜尋資料。聽完上面的介紹，你只要知道 `RocketMQ` 很快、很牛、而且經歷過雙十一的實踐就行了！

## 隊列模型和主題模型是什麼？

在談 `RocketMQ` 的技術架構之前，我們先來了解一下兩個名詞概念——**隊列模型** 和 **主題模型** 。

首先我問一個問題，消息隊列爲什麼要叫消息隊列？

你可能覺得很弱智，這玩意不就是存放消息的隊列嘛？不叫消息隊列叫什麼？

的確，早期的消息中間件是通過 **隊列** 這一模型來實現的，可能是歷史原因，我們都習慣把消息中間件成爲消息隊列。

但是，如今例如 `RocketMQ`、`Kafka` 這些優秀的消息中間件不僅僅是通過一個 **隊列** 來實現消息存儲的。

### 隊列模型

就像我們理解隊列一樣，消息中間件的隊列模型就真的只是一個隊列。。。我畫一張圖給大家理解。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef3834ae653469.jpg)

在一開始我跟你提到了一個 **“廣播”** 的概念，也就是說如果我們此時我們需要將一個消息發送給多個消費者(比如此時我需要將信息發送給短信系統和郵件系統)，這個時候單個隊列即不能滿足需求了。

當然你可以讓 `Producer` 生產消息放入多個隊列中，然後每個隊列去對應每一個消費者。問題是可以解決，創建多個隊列並且複製多份消息是會很影響資源和性能的。而且，這樣子就會導致生產者需要知道具體消費者個數然後去複製對應數量的消息隊列，這就違揹我們消息中間件的 **解耦** 這一原則。

### 主題模型

那麼有沒有好的方法去解決這一個問題呢？有，那就是 **主題模型** 或者可以稱爲 **發佈訂閱模型** 。

> 感興趣的同學可以去了解一下設計模式裏面的觀察者模式並且手動實現一下，我相信你會有所收穫的。

在主題模型中，消息的生產者稱爲 **發佈者(Publisher)** ，消息的消費者稱爲 **訂閱者(Subscriber)** ，存放消息的容器稱爲 **主題(Topic)** 。

其中，發佈者將消息發送到指定主題中，訂閱者需要 **提前訂閱主題** 才能接受特定主題的消息。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef3837887d9a54sds.jpg)

### RocketMQ 中的消息模型

`RocketMQ` 中的消息模型就是按照 **主題模型** 所實現的。你可能會好奇這個 **主題** 到底是怎麼實現的呢？你上面也沒有講到呀！

其實對於主題模型的實現來說每個消息中間件的底層設計都是不一樣的，就比如 `Kafka` 中的 **分區** ，`RocketMQ` 中的 **隊列** ，`RabbitMQ` 中的 `Exchange` 。我們可以理解爲 **主題模型/發佈訂閱模型** 就是一個標準，那些中間件只不過照着這個標準去實現而已。

所以，`RocketMQ` 中的 **主題模型** 到底是如何實現的呢？首先我畫一張圖，大家嘗試着去理解一下。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef383d3e8c9788.jpg)

我們可以看到在整個圖中有 `Producer Group`、`Topic`、`Consumer Group` 三個角色，我來分別介紹一下他們。

- `Producer Group` 生產者組：代表某一類的生產者，比如我們有多個秒殺系統作爲生產者，這多個合在一起就是一個 `Producer Group` 生產者組，它們一般生產相同的消息。
- `Consumer Group` 消費者組：代表某一類的消費者，比如我們有多個短信系統作爲消費者，這多個合在一起就是一個 `Consumer Group` 消費者組，它們一般消費相同的消息。
- `Topic` 主題：代表一類消息，比如訂單消息，物流消息等等。

你可以看到圖中生產者組中的生產者會向主題發送消息，而 **主題中存在多個隊列**，生產者每次生產消息之後是指定主題中的某個隊列發送消息的。

每個主題中都有多個隊列(分佈在不同的 `Broker`中，如果是集羣的話，`Broker`又分佈在不同的服務器中)，集羣消費模式下，一個消費者集羣多臺機器共同消費一個 `topic` 的多個隊列，**一個隊列只會被一個消費者消費**。如果某個消費者掛掉，分組內其它消費者會接替掛掉的消費者繼續消費。就像上圖中 `Consumer1` 和 `Consumer2` 分別對應着兩個隊列，而 `Consumer3` 是沒有隊列對應的，所以一般來講要控制 **消費者組中的消費者個數和主題中隊列個數相同** 。

當然也可以消費者個數小於隊列個數，只不過不太建議。如下圖。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef3850c808d707.jpg)

**每個消費組在每個隊列上維護一個消費位置** ，爲什麼呢？

因爲我們剛剛畫的僅僅是一個消費者組，我們知道在發佈訂閱模式中一般會涉及到多個消費者組，而每個消費者組在每個隊列中的消費位置都是不同的。如果此時有多個消費者組，那麼消息被一個消費者組消費完之後是不會刪除的(因爲其它消費者組也需要呀)，它僅僅是爲每個消費者組維護一個 **消費位移(offset)** ，每次消費者組消費完會返回一個成功的響應，然後隊列再把維護的消費位移加一，這樣就不會出現剛剛消費過的消息再一次被消費了。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef3857fefaa079.jpg)

可能你還有一個問題，**爲什麼一個主題中需要維護多個隊列** ？

答案是 **提高併發能力** 。的確，每個主題中只存在一個隊列也是可行的。你想一下，如果每個主題中只存在一個隊列，這個隊列中也維護着每個消費者組的消費位置，這樣也可以做到 **發佈訂閱模式** 。如下圖。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef38600cdb6d4b.jpg)

但是，這樣我生產者是不是隻能向一個隊列發送消息？又因爲需要維護消費位置所以一個隊列只能對應一個消費者組中的消費者，這樣是不是其他的 `Consumer` 就沒有用武之地了？從這兩個角度來講，併發度一下子就小了很多。

所以總結來說，`RocketMQ` 通過**使用在一個 `Topic` 中配置多個隊列並且每個隊列維護每個消費者組的消費位置** 實現了 **主題模式/發佈訂閱模式** 。

## RocketMQ 的架構圖

講完了消息模型，我們理解起 `RocketMQ` 的技術架構起來就容易多了。

`RocketMQ` 技術架構中有四大角色 `NameServer`、`Broker`、`Producer`、`Consumer` 。我來向大家分別解釋一下這四個角色是幹啥的。

- `Broker`：主要負責消息的存儲、投遞和查詢以及服務高可用保證。說白了就是消息隊列服務器嘛，生產者生產消息到 `Broker` ，消費者從 `Broker` 拉取消息並消費。

  這裏，我還得普及一下關於 `Broker`、`Topic` 和 隊列的關係。上面我講解了 `Topic` 和隊列的關係——一個 `Topic` 中存在多個隊列，那麼這個 `Topic` 和隊列存放在哪呢？

  **一個 `Topic` 分佈在多個 `Broker`上，一個 `Broker` 可以配置多個 `Topic` ，它們是多對多的關係**。

  如果某個 `Topic` 消息量很大，應該給它多配置幾個隊列(上文中提到了提高併發能力)，並且 **儘量多分佈在不同 `Broker` 上，以減輕某個 `Broker` 的壓力** 。

  `Topic` 消息量都比較均勻的情況下，如果某個 `broker` 上的隊列越多，則該 `broker` 壓力越大。

  ![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef38687488a5a4.jpg)

  > 所以說我們需要配置多個 Broker。

- `NameServer`：不知道你們有沒有接觸過 `ZooKeeper` 和 `Spring Cloud` 中的 `Eureka` ，它其實也是一個 **註冊中心** ，主要提供兩個功能：**Broker 管理** 和 **路由信息管理** 。說白了就是 `Broker` 會將自己的信息註冊到 `NameServer` 中，此時 `NameServer` 就存放了很多 `Broker` 的信息(Broker 的路由表)，消費者和生產者就從 `NameServer` 中獲取路由表然後照着路由表的信息和對應的 `Broker` 進行通信(生產者和消費者定期會向 `NameServer` 去查詢相關的 `Broker` 的信息)。

- `Producer`：消息發佈的角色，支持分佈式集羣方式部署。說白了就是生產者。

- `Consumer`：消息消費的角色，支持分佈式集羣方式部署。支持以 push 推，pull 拉兩種模式對消息進行消費。同時也支持集羣方式和廣播方式的消費，它提供實時消息訂閱機制。說白了就是消費者。

聽完了上面的解釋你可能會覺得，這玩意好簡單。不就是這樣的麼？

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef386c6d1e8bdb.jpg)

嗯？你可能會發現一個問題，這老傢伙 `NameServer` 幹啥用的，這不多餘嗎？直接 `Producer`、`Consumer` 和 `Broker` 直接進行生產消息，消費消息不就好了麼？

但是，我們上文提到過 `Broker` 是需要保證高可用的，如果整個系統僅僅靠着一個 `Broker` 來維持的話，那麼這個 `Broker` 的壓力會不會很大？所以我們需要使用多個 `Broker` 來保證 **負載均衡** 。

如果說，我們的消費者和生產者直接和多個 `Broker` 相連，那麼當 `Broker` 修改的時候必定會牽連着每個生產者和消費者，這樣就會產生耦合問題，而 `NameServer` 註冊中心就是用來解決這個問題的。

> 如果還不是很理解的話，可以去看我介紹 `Spring Cloud` 的那篇文章，其中介紹了 `Eureka` 註冊中心。

當然，`RocketMQ` 中的技術架構肯定不止前面那麼簡單，因爲上面圖中的四個角色都是需要做集羣的。我給出一張官網的架構圖，大家嘗試理解一下。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef386fa3be1e53.jpg)

其實和我們最開始畫的那張乞丐版的架構圖也沒什麼區別，主要是一些細節上的差別。聽我細細道來 🤨。

第一、我們的 `Broker` **做了集羣並且還進行了主從部署** ，由於消息分佈在各個 `Broker` 上，一旦某個 `Broker` 宕機，則該`Broker` 上的消息讀寫都會受到影響。所以 `Rocketmq` 提供了 `master/slave` 的結構，`salve` 定時從 `master` 同步數據(同步刷盤或者異步刷盤)，如果 `master` 宕機，**則 `slave` 提供消費服務，但是不能寫入消息** (後面我還會提到哦)。

第二、爲了保證 `HA` ，我們的 `NameServer` 也做了集羣部署，但是請注意它是 **去中心化** 的。也就意味着它沒有主節點，你可以很明顯地看出 `NameServer` 的所有節點是沒有進行 `Info Replicate` 的，在 `RocketMQ` 中是通過 **單個 Broker 和所有 NameServer 保持長連接** ，並且在每隔 30 秒 `Broker` 會向所有 `Nameserver` 發送心跳，心跳包含了自身的 `Topic` 配置信息，這個步驟就對應這上面的 `Routing Info` 。

第三、在生產者需要向 `Broker` 發送消息的時候，**需要先從 `NameServer` 獲取關於 `Broker` 的路由信息**，然後通過 **輪詢** 的方法去向每個隊列中生產數據以達到 **負載均衡** 的效果。

第四、消費者通過 `NameServer` 獲取所有 `Broker` 的路由信息後，向 `Broker` 發送 `Pull` 請求來獲取消息數據。`Consumer` 可以以兩種模式啓動—— **廣播（Broadcast）和集羣（Cluster）**。廣播模式下，一條消息會發送給 **同一個消費組中的所有消費者** ，集羣模式下消息只會發送給一個消費者。

## RocketMQ 功能特性

### 消息

#### 普通消息

普通消息一般應用於微服務解耦、事件驅動、數據集成等場景，這些場景大多數要求數據傳輸通道具有可靠傳輸的能力，且對消息的處理時機、處理順序沒有特別要求。以在線的電商交易場景爲例，上游訂單系統將用戶下單支付這一業務事件封裝成獨立的普通消息併發送至 RocketMQ 服務端，下游按需從服務端訂閱消息並按照本地消費邏輯處理下游任務。每個消息之間都是相互獨立的，且不需要產生關聯。另外還有日誌系統，以離線的日誌收集場景爲例，通過埋點組件收集前端應用的相關操作日誌，並轉發到 RocketMQ 。

![](https://rocketmq.apache.org/zh/assets/images/lifecyclefornormal-e8a2a7e42a0722f681eb129b51e1bd66.png)

**普通消息生命週期**

- 初始化：消息被生產者構建並完成初始化，待發送到服務端的狀態。
- 待消費：消息被髮送到服務端，對消費者可見，等待消費者消費的狀態。
- 消費中：消息被消費者獲取，並按照消費者本地的業務邏輯進行處理的過程。 此時服務端會等待消費者完成消費並提交消費結果，如果一定時間後沒有收到消費者的響應，RocketMQ 會對消息進行重試處理。
- 消費提交：消費者完成消費處理，並向服務端提交消費結果，服務端標記當前消息已經被處理（包括消費成功和失敗）。RocketMQ 默認支持保留所有消息，此時消息數據並不會立即被刪除，只是邏輯標記已消費。消息在保存時間到期或存儲空間不足被刪除前，消費者仍然可以回溯消息重新消費。
- 消息刪除：RocketMQ 按照消息保存機制滾動清理最早的消息數據，將消息從物理文件中刪除。

#### 定時消息

在分佈式定時調度觸發、任務超時處理等場景，需要實現精準、可靠的定時事件觸發。使用 RocketMQ 的定時消息可以簡化定時調度任務的開發邏輯，實現高性能、可擴展、高可靠的定時觸發能力。定時消息僅支持在 MessageType 爲 Delay 的主題內使用，即定時消息只能發送至類型爲定時消息的主題中，發送的消息的類型必須和主題的類型一致。在 4.x 版本中，只支持延時消息，默認分爲 18 個等級分別爲：1s 5s 10s 30s 1m 2m 3m 4m 5m 6m 7m 8m 9m 10m 20m 30m 1h 2h，也可以在配置文件中增加自定義的延時等級和時長。在 5.x 版本中，開始支持定時消息，在構造消息時提供了 3 個 API 來指定延遲時間或定時時間。

基於定時消息的超時任務處理具備如下優勢：

- **精度高、開發門檻低**：基於消息通知方式不存在定時階梯間隔。可以輕鬆實現任意精度事件觸發，無需業務去重。
- **高性能可擴展**：傳統的數據庫掃描方式較爲複雜，需要頻繁調用接口掃描，容易產生性能瓶頸。RocketMQ 的定時消息具有高併發和水平擴展的能力。

![](https://rocketmq.apache.org/zh/assets/images/lifecyclefordelay-2ce8278df69cd026dd11ffd27ab09a17.png)

**定時消息生命週期**

- 初始化：消息被生產者構建並完成初始化，待發送到服務端的狀態。
- 定時中：消息被髮送到服務端，和普通消息不同的是，服務端不會直接構建消息索引，而是會將定時消息**單獨存儲在定時存儲系統中**，等待定時時刻到達。
- 待消費：定時時刻到達後，服務端將消息重新寫入普通存儲引擎，對下游消費者可見，等待消費者消費的狀態。
- 消費中：消息被消費者獲取，並按照消費者本地的業務邏輯進行處理的過程。 此時服務端會等待消費者完成消費並提交消費結果，如果一定時間後沒有收到消費者的響應，RocketMQ 會對消息進行重試處理。
- 消費提交：消費者完成消費處理，並向服務端提交消費結果，服務端標記當前消息已經被處理（包括消費成功和失敗）。RocketMQ 默認支持保留所有消息，此時消息數據並不會立即被刪除，只是邏輯標記已消費。消息在保存時間到期或存儲空間不足被刪除前，消費者仍然可以回溯消息重新消費。
- 消息刪除：Apache RocketMQ 按照消息保存機制滾動清理最早的消息數據，將消息從物理文件中刪除。

定時消息的實現邏輯需要先經過定時存儲等待觸發，定時時間到達後纔會被投遞給消費者。因此，如果將大量定時消息的定時時間設置爲同一時刻，則到達該時刻後會有大量消息同時需要被處理，會造成系統壓力過大，導致消息分發延遲，影響定時精度。

#### 順序消息

順序消息僅支持使用 MessageType 爲 FIFO 的主題，即順序消息只能發送至類型爲順序消息的主題中，發送的消息的類型必須和主題的類型一致。和普通消息發送相比，順序消息發送必須要設置消息組。（推薦實現 MessageQueueSelector 的方式，見下文）。要保證消息的順序性需要單一生產者串行發送。

單線程使用 MessageListenerConcurrently 可以順序消費，多線程環境下使用 MessageListenerOrderly 才能順序消費。

#### 事務消息

事務消息是 Apache RocketMQ 提供的一種高級消息類型，支持在分佈式場景下保障消息生產和本地事務的最終一致性。簡單來講，就是將本地事務（數據庫的 DML 操作）與發送消息合併在同一個事務中。例如，新增一個訂單。在事務未提交之前，不發送訂閱的消息。發送消息的動作隨着事務的成功提交而發送，隨着事務的回滾而取消。當然真正地處理過程不止這麼簡單，包含了半消息、事務監聽和事務回查等概念，下面有更詳細的說明。

## 關於發送消息

### **不建議單一進程創建大量生產者**

Apache RocketMQ 的生產者和主題是多對多的關係，支持同一個生產者向多個主題發送消息。對於生產者的創建和初始化，建議遵循夠用即可、最大化複用原則，如果有需要發送消息到多個主題的場景，無需爲每個主題都創建一個生產者。

### **不建議頻繁創建和銷燬生產者**

Apache RocketMQ 的生產者是可以重複利用的底層資源，類似數據庫的連接池。因此不需要在每次發送消息時動態創建生產者，且在發送結束後銷燬生產者。這樣頻繁的創建銷燬會在服務端產生大量短連接請求，嚴重影響系統性能。

正確示例：

```java
Producer p = ProducerBuilder.build();
for (int i =0;i<n;i++){
    Message m= MessageBuilder.build();
    p.send(m);
 }
p.shutdown();
```

## 消費者分類

### PushConsumer

高度封裝的消費者類型，消費消息僅僅通過消費監聽器監聽並返回結果。消息的獲取、消費狀態提交以及消費重試都通過 RocketMQ 的客戶端 SDK 完成。

PushConsumer 的消費監聽器執行結果分爲以下三種情況：

- 返回消費成功：以 Java SDK 爲例，返回`ConsumeResult.SUCCESS`，表示該消息處理成功，服務端按照消費結果更新消費進度。
- 返回消費失敗：以 Java SDK 爲例，返回`ConsumeResult.FAILURE`，表示該消息處理失敗，需要根據消費重試邏輯判斷是否進行重試消費。
- 出現非預期失敗：例如拋異常等行爲，該結果按照消費失敗處理，需要根據消費重試邏輯判斷是否進行重試消費。

具體實現可以參見這篇文章[RocketMQ 對 pull 和 push 的實現](http://devedmc.com/archives/1691854198138)。

使用 PushConsumer 消費者消費時，不允許使用以下方式處理消息，否則 RocketMQ 無法保證消息的可靠性。

- 錯誤方式一：消息還未處理完成，就提前返回消費成功結果。此時如果消息消費失敗，RocketMQ 服務端是無法感知的，因此不會進行消費重試。
- 錯誤方式二：在消費監聽器內將消息再次分發到自定義的其他線程，消費監聽器提前返回消費結果。此時如果消息消費失敗，RocketMQ 服務端同樣無法感知，因此也不會進行消費重試。
- PushConsumer 嚴格限制了消息同步處理及每條消息的處理超時時間，適用於以下場景：
  - 消息處理時間可預估：如果不確定消息處理耗時，經常有預期之外的長時間耗時的消息，PushConsumer 的可靠性保證會頻繁觸發消息重試機製造成大量重複消息。
  - 無異步化、高級定製場景：PushConsumer 限制了消費邏輯的線程模型，由客戶端 SDK 內部按最大吞吐量觸發消息處理。該模型開發邏輯簡單，但是不允許使用異步化和自定義處理流程。

### SimpleConsumer

SimpleConsumer 是一種接口原子型的消費者類型，消息的獲取、消費狀態提交以及消費重試都是通過消費者業務邏輯主動發起調用完成。

一個來自官網的例子：

```java
// 消費示例：使用 SimpleConsumer 消費普通消息，主動獲取消息處理並提交。
ClientServiceProvider provider = ClientServiceProvider.loadService();
String topic = "YourTopic";
FilterExpression filterExpression = new FilterExpression("YourFilterTag", FilterExpressionType.TAG);
SimpleConsumer simpleConsumer = provider.newSimpleConsumerBuilder()
        // 設置消費者分組。
        .setConsumerGroup("YourConsumerGroup")
        // 設置接入點。
        .setClientConfiguration(ClientConfiguration.newBuilder().setEndpoints("YourEndpoint").build())
        // 設置預綁定的訂閱關係。
        .setSubscriptionExpressions(Collections.singletonMap(topic, filterExpression))
        // 設置從服務端接受消息的最大等待時間
        .setAwaitDuration(Duration.ofSeconds(1))
        .build();
try {
    // SimpleConsumer 需要主動獲取消息，並處理。
    List<MessageView> messageViewList = simpleConsumer.receive(10, Duration.ofSeconds(30));
    messageViewList.forEach(messageView -> {
        System.out.println(messageView);
        // 消費處理完成後，需要主動調用 ACK 提交消費結果。
        try {
            simpleConsumer.ack(messageView);
        } catch (ClientException e) {
            logger.error("Failed to ack message, messageId={}", messageView.getMessageId(), e);
        }
    });
} catch (ClientException e) {
    // 如果遇到系統流控等原因造成拉取失敗，需要重新發起獲取消息請求。
    logger.error("Failed to receive message", e);
}
```

SimpleConsumer 適用於以下場景：

- 消息處理時長不可控：如果消息處理時長無法預估，經常有長時間耗時的消息處理情況。建議使用 SimpleConsumer 消費類型，可以在消費時自定義消息的預估處理時長，若實際業務中預估的消息處理時長不符合預期，也可以通過接口提前修改。
- 需要異步化、批量消費等高級定製場景：SimpleConsumer 在 SDK 內部沒有複雜的線程封裝，完全由業務邏輯自由定製，可以實現異步分發、批量消費等高級定製場景。
- 需要自定義消費速率：SimpleConsumer 是由業務邏輯主動調用接口獲取消息，因此可以自由調整獲取消息的頻率，自定義控制消費速率。

### PullConsumer

施工中。。。

## 消費者分組和生產者分組

### 生產者分組

RocketMQ 服務端 5.x 版本開始，**生產者是匿名的**，無需管理生產者分組（ProducerGroup）；對於歷史版本服務端 3.x 和 4.x 版本，已經使用的生產者分組可以廢棄無需再設置，且不會對當前業務產生影響。

### 消費者分組

消費者分組是多個消費行爲一致的消費者的負載均衡分組。消費者分組不是具體實體而是一個邏輯資源。通過消費者分組實現消費性能的水平擴展以及高可用容災。

消費者分組中的訂閱關係、投遞順序性、消費重試策略是一致的。

- 訂閱關係：Apache RocketMQ 以消費者分組的粒度管理訂閱關係，實現訂閱關係的管理和追溯。
- 投遞順序性：Apache RocketMQ 的服務端將消息投遞給消費者消費時，支持順序投遞和併發投遞，投遞方式在消費者分組中統一配置。
- 消費重試策略： 消費者消費消息失敗時的重試策略，包括重試次數、死信隊列設置等。

RocketMQ 服務端 5.x 版本：上述消費者的消費行爲從關聯的消費者分組中統一獲取，因此，同一分組內所有消費者的消費行爲必然是一致的，客戶端無需關注。

RocketMQ 服務端 3.x/4.x 歷史版本：上述消費邏輯由消費者客戶端接口定義，因此，您需要自己在消費者客戶端設置時保證同一分組下的消費者的消費行爲一致。(來自官方網站)

## 如何解決順序消費和重複消費？

其實，這些東西都是我在介紹消息隊列帶來的一些副作用的時候提到的，也就是說，這些問題不僅僅掛鉤於 `RocketMQ` ，而是應該每個消息中間件都需要去解決的。

在上面我介紹 `RocketMQ` 的技術架構的時候我已經向你展示了 **它是如何保證高可用的** ，這裏不涉及運維方面的搭建，如果你感興趣可以自己去官網上照着例子搭建屬於你自己的 `RocketMQ` 集羣。

> 其實 `Kafka` 的架構基本和 `RocketMQ` 類似，只是它註冊中心使用了 `Zookeeper`、它的 **分區** 就相當於 `RocketMQ` 中的 **隊列** 。還有一些小細節不同會在後面提到。

### 順序消費

在上面的技術架構介紹中，我們已經知道了 **`RocketMQ` 在主題上是無序的、它只有在隊列層面纔是保證有序** 的。

這又扯到兩個概念——**普通順序** 和 **嚴格順序** 。

所謂普通順序是指 消費者通過 **同一個消費隊列收到的消息是有順序的** ，不同消息隊列收到的消息則可能是無順序的。普通順序消息在 `Broker` **重啓情況下不會保證消息順序性** (短暫時間) 。

所謂嚴格順序是指 消費者收到的 **所有消息** 均是有順序的。嚴格順序消息 **即使在異常情況下也會保證消息的順序性** 。

但是，嚴格順序看起來雖好，實現它可會付出巨大的代價。如果你使用嚴格順序模式，`Broker` 集羣中只要有一臺機器不可用，則整個集羣都不可用。你還用啥？現在主要場景也就在 `binlog` 同步。

一般而言，我們的 `MQ` 都是能容忍短暫的亂序，所以推薦使用普通順序模式。

那麼，我們現在使用了 **普通順序模式** ，我們從上面學習知道了在 `Producer` 生產消息的時候會進行輪詢(取決你的負載均衡策略)來向同一主題的不同消息隊列發送消息。那麼如果此時我有幾個消息分別是同一個訂單的創建、支付、發貨，在輪詢的策略下這 **三個消息會被髮送到不同隊列** ，因爲在不同的隊列此時就無法使用 `RocketMQ` 帶來的隊列有序特性來保證消息有序性了。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef3874585e096e.jpg)

那麼，怎麼解決呢？

其實很簡單，我們需要處理的僅僅是將同一語義下的消息放入同一個隊列(比如這裏是同一個訂單)，那我們就可以使用 **Hash 取模法** 來保證同一個訂單在同一個隊列中就行了。

RocketMQ 實現了兩種隊列選擇算法，也可以自己實現

- 輪詢算法

  - 輪詢算法就是向消息指定的 topic 所在隊列中依次發送消息，保證消息均勻分佈
  - 是 RocketMQ 默認隊列選擇算法

- 最小投遞延遲算法

  - 每次消息投遞的時候統計消息投遞的延遲，選擇隊列時優先選擇消息延時小的隊列，導致消息分佈不均勻,按照如下設置即可。

  - ```java
    producer.setSendLatencyFaultEnable(true);
    ```

- 繼承 MessageQueueSelector 實現

  - ```java
    SendResult sendResult = producer.send(msg, new MessageQueueSelector() {
        @Override
        public MessageQueue select(List<MessageQueue> mqs, Message msg, Object arg) {
            //從mqs中選擇一個隊列,可以根據msg特點選擇
            return null;
        }
    }, new Object());
    ```

### 特殊情況處理

#### 發送異常

選擇隊列後會與 Broker 建立連接，通過網絡請求將消息發送到 Broker 上，如果 Broker 掛了或者網絡波動發送消息超時此時 RocketMQ 會進行重試。

重新選擇其他 Broker 中的消息隊列進行發送，默認重試兩次，可以手動設置。

```java
producer.setRetryTimesWhenSendFailed(5);
```

#### 消息過大

消息超過 4k 時 RocketMQ 會將消息壓縮後在發送到 Broker 上，減少網絡資源的佔用。

### 重複消費

emmm，就兩個字—— **冪等** 。在編程中一個*冪等* 操作的特點是其任意多次執行所產生的影響均與一次執行的影響相同。比如說，這個時候我們有一個訂單的處理積分的系統，每當來一個消息的時候它就負責爲創建這個訂單的用戶的積分加上相應的數值。可是有一次，消息隊列發送給訂單系統 FrancisQ 的訂單信息，其要求是給 FrancisQ 的積分加上 500。但是積分系統在收到 FrancisQ 的訂單信息處理完成之後返回給消息隊列處理成功的信息的時候出現了網絡波動(當然還有很多種情況，比如 Broker 意外重啓等等)，這條回應沒有發送成功。

那麼，消息隊列沒收到積分系統的回應會不會嘗試重發這個消息？問題就來了，我再發這個消息，萬一它又給 FrancisQ 的賬戶加上 500 積分怎麼辦呢？

所以我們需要給我們的消費者實現 **冪等** ，也就是對同一個消息的處理結果，執行多少次都不變。

那麼如何給業務實現冪等呢？這個還是需要結合具體的業務的。你可以使用 **寫入 `Redis`** 來保證，因爲 `Redis` 的 `key` 和 `value` 就是天然支持冪等的。當然還有使用 **數據庫插入法** ，基於數據庫的唯一鍵來保證重複數據不會被插入多條。

不過最主要的還是需要 **根據特定場景使用特定的解決方案** ，你要知道你的消息消費是否是完全不可重複消費還是可以忍受重複消費的，然後再選擇強校驗和弱校驗的方式。畢竟在 CS 領域還是很少有技術銀彈的說法。

而在整個互聯網領域，冪等不僅僅適用於消息隊列的重複消費問題，這些實現冪等的方法，也同樣適用於，**在其他場景中來解決重複請求或者重複調用的問題** 。比如將 HTTP 服務設計成冪等的，**解決前端或者 APP 重複提交表單數據的問題** ，也可以將一個微服務設計成冪等的，解決 `RPC` 框架自動重試導致的 **重複調用問題** 。

## RocketMQ 如何實現分佈式事務？

如何解釋分佈式事務呢？事務大家都知道吧？**要麼都執行要麼都不執行** 。在同一個系統中我們可以輕鬆地實現事務，但是在分佈式架構中，我們有很多服務是部署在不同系統之間的，而不同服務之間又需要進行調用。比如此時我下訂單然後增加積分，如果保證不了分佈式事務的話，就會出現 A 系統下了訂單，但是 B 系統增加積分失敗或者 A 系統沒有下訂單，B 系統卻增加了積分。前者對用戶不友好，後者對運營商不利，這是我們都不願意見到的。

那麼，如何去解決這個問題呢？

如今比較常見的分佈式事務實現有 2PC、TCC 和事務消息(half 半消息機制)。每一種實現都有其特定的使用場景，但是也有各自的問題，**都不是完美的解決方案**。

在 `RocketMQ` 中使用的是 **事務消息加上事務反查機制** 來解決分佈式事務問題的。我畫了張圖，大家可以對照着圖進行理解。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef38798d7a987f.png)

在第一步發送的 half 消息 ，它的意思是 **在事務提交之前，對於消費者來說，這個消息是不可見的** 。

> 那麼，如何做到寫入消息但是對用戶不可見呢？RocketMQ 事務消息的做法是：如果消息是 half 消息，將備份原消息的主題與消息消費隊列，然後 **改變主題** 爲 RMQ_SYS_TRANS_HALF_TOPIC。由於消費組未訂閱該主題，故消費端無法消費 half 類型的消息，**然後 RocketMQ 會開啓一個定時任務，從 Topic 爲 RMQ_SYS_TRANS_HALF_TOPIC 中拉取消息進行消費**，根據生產者組獲取一個服務提供者發送回查事務狀態請求，根據事務狀態來決定是提交或回滾消息。

你可以試想一下，如果沒有從第 5 步開始的 **事務反查機制** ，如果出現網路波動第 4 步沒有發送成功，這樣就會產生 MQ 不知道是不是需要給消費者消費的問題，他就像一個無頭蒼蠅一樣。在 `RocketMQ` 中就是使用的上述的事務反查來解決的，而在 `Kafka` 中通常是直接拋出一個異常讓用戶來自行解決。

你還需要注意的是，在 `MQ Server` 指向系統 B 的操作已經和系統 A 不相關了，也就是說在消息隊列中的分佈式事務是——**本地事務和存儲消息到消息隊列纔是同一個事務**。這樣也就產生了事務的**最終一致性**，因爲整個過程是異步的，**每個系統只要保證它自己那一部分的事務就行了**。

實踐中會遇到的問題：事務消息需要一個事務監聽器來監聽本地事務是否成功，並且事務監聽器接口只允許被實現一次。那就意味着需要把各種事務消息的本地事務都寫在一個接口方法裏面，必將會產生大量的耦合和類型判斷。採用函數 Function 接口來包裝整個業務過程，作爲一個參數傳遞到監聽器的接口方法中。再調用 Function 的 apply() 方法來執行業務，事務也會在 apply() 方法中執行。讓監聽器與業務之間實現解耦，使之具備了真實生產環境中的可行性。

1.模擬一個添加用戶瀏覽記錄的需求

```java
@PostMapping("/add")
@ApiOperation("添加用戶瀏覽記錄")
public Result<TransactionSendResult> add(Long userId, Long forecastLogId) {

        // 函數式編程:瀏覽記錄入庫
        Function<String, Boolean> function = transactionId -> viewHistoryHandler.addViewHistory(transactionId, userId, forecastLogId);

        Map<String, Long> hashMap = new HashMap<>();
        hashMap.put("userId", userId);
        hashMap.put("forecastLogId", forecastLogId);
        String jsonString = JSON.toJSONString(hashMap);

        // 發送事務消息;將本地的事務操作,用函數Function接口接收,作爲一個參數傳入到方法中
        TransactionSendResult transactionSendResult = mqProducerService.sendTransactionMessage(jsonString, MQDestination.TAG_ADD_VIEW_HISTORY, function);
        return Result.success(transactionSendResult);
}
```

2.發送事務消息的方法

```java
/**
 * 發送事務消息
 *
 * @param msgBody
 * @param tag
 * @param function
 * @return
 */
public TransactionSendResult sendTransactionMessage(String msgBody, String tag, Function<String, Boolean> function) {
    // 構建消息體
    Message<String> message = buildMessage(msgBody);

    // 構建消息投遞信息
    String destination = buildDestination(tag);

    TransactionSendResult result = rocketMQTemplate.sendMessageInTransaction(destination, message, function);
    return result;
}
```

3.生產者消息監聽器,只允許一個類去實現該監聽器

```java
@Slf4j
@RocketMQTransactionListener
public class TransactionMsgListener implements RocketMQLocalTransactionListener {

    @Autowired
    private RedisService redisService;

    /**
     * 執行本地事務（在發送消息成功時執行）
     *
     * @param message
     * @param o
     * @return commit or rollback or unknown
     */
    @Override
    public RocketMQLocalTransactionState executeLocalTransaction(Message message, Object o) {

        // 1、獲取事務ID
        String transactionId = null;
        try {
            transactionId = message.getHeaders().get("rocketmq_TRANSACTION_ID").toString();
            // 2、判斷傳入函數對象是否爲空，如果爲空代表沒有要執行的業務直接拋棄消息
            if (o == null) {
                //返回ROLLBACK狀態的消息會被丟棄
                log.info("事務消息回滾，沒有需要處理的業務 transactionId={}", transactionId);
                return RocketMQLocalTransactionState.ROLLBACK;
            }
            // 將Object o轉換成Function對象
            Function<String, Boolean> function = (Function<String, Boolean>) o;
            // 執行業務 事務也會在function.apply中執行
            Boolean apply = function.apply(transactionId);
            if (apply) {
                log.info("事務提交，消息正常處理 transactionId={}", transactionId);
                //返回COMMIT狀態的消息會立即被消費者消費到
                return RocketMQLocalTransactionState.COMMIT;
            }
        } catch (Exception e) {
            log.info("出現異常 返回ROLLBACK transactionId={}", transactionId);
            return RocketMQLocalTransactionState.ROLLBACK;
        }
        return RocketMQLocalTransactionState.ROLLBACK;
    }

    /**
     * 事務回查機制，檢查本地事務的狀態
     *
     * @param message
     * @return
     */
    @Override
    public RocketMQLocalTransactionState checkLocalTransaction(Message message) {

        String transactionId = message.getHeaders().get("rocketmq_TRANSACTION_ID").toString();

        // 查redis
        MqTransaction mqTransaction = redisService.getCacheObject("mqTransaction:" + transactionId);
        if (Objects.isNull(mqTransaction)) {
            return RocketMQLocalTransactionState.ROLLBACK;
        }
        return RocketMQLocalTransactionState.COMMIT;
    }
}
```

4.模擬的業務場景,這裏的方法必須提取出來,放在別的類裏面.如果調用方與被調用方在同一個類中,會發生事務失效的問題.

```java
@Component
public class ViewHistoryHandler {

    @Autowired
    private IViewHistoryService viewHistoryService;

    @Autowired
    private IMqTransactionService mqTransactionService;

    @Autowired
    private RedisService redisService;

    /**
     * 瀏覽記錄入庫
     *
     * @param transactionId
     * @param userId
     * @param forecastLogId
     * @return
     */
    @Transactional
    public Boolean addViewHistory(String transactionId, Long userId, Long forecastLogId) {
        // 構建瀏覽記錄
        ViewHistory viewHistory = new ViewHistory();
        viewHistory.setUserId(userId);
        viewHistory.setForecastLogId(forecastLogId);
        viewHistory.setCreateTime(LocalDateTime.now());
        boolean save = viewHistoryService.save(viewHistory);

        // 本地事務信息
        MqTransaction mqTransaction = new MqTransaction();
        mqTransaction.setTransactionId(transactionId);
        mqTransaction.setCreateTime(new Date());
        mqTransaction.setStatus(MqTransaction.StatusEnum.VALID.getStatus());

        // 1.可以把事務信息存數據庫
        mqTransactionService.save(mqTransaction);

        // 2.也可以選擇存redis,4個小時有效期,'4個小時'是RocketMQ內置的最大回查超時時長,過期未確認將強制回滾
        redisService.setCacheObject("mqTransaction:" + transactionId, mqTransaction, 4L, TimeUnit.HOURS);

        // 放開註釋,模擬異常,事務回滾
        // int i = 10 / 0;

        return save;
    }
}
```

5.消費消息,以及冪等處理

```java
@Service
@RocketMQMessageListener(topic = MQDestination.TOPIC, selectorExpression = MQDestination.TAG_ADD_VIEW_HISTORY, consumerGroup = MQDestination.TAG_ADD_VIEW_HISTORY)
public class ConsumerAddViewHistory implements RocketMQListener<Message> {
    // 監聽到消息就會執行此方法
    @Override
    public void onMessage(Message message) {
        // 冪等校驗
        String transactionId = message.getTransactionId();

        // 查redis
        MqTransaction mqTransaction = redisService.getCacheObject("mqTransaction:" + transactionId);

        // 不存在事務記錄
        if (Objects.isNull(mqTransaction)) {
            return;
        }

        // 已消費
        if (Objects.equals(mqTransaction.getStatus(), MqTransaction.StatusEnum.CONSUMED.getStatus())) {
            return;
        }

        String msg = new String(message.getBody());
        Map<String, Long> map = JSON.parseObject(msg, new TypeReference<HashMap<String, Long>>() {
        });
        Long userId = map.get("userId");
        Long forecastLogId = map.get("forecastLogId");

        // 下游的業務處理
        // TODO 記錄用戶喜好,更新用戶畫像

        // TODO 更新'證券預測文章'的瀏覽量,重新計算文章的曝光排序

        // 更新狀態爲已消費
        mqTransaction.setUpdateTime(new Date());
        mqTransaction.setStatus(MqTransaction.StatusEnum.CONSUMED.getStatus());
        redisService.setCacheObject("mqTransaction:" + transactionId, mqTransaction, 4L, TimeUnit.HOURS);
        log.info("監聽到消息：msg={}", JSON.toJSONString(map));
    }
}
```

## 如何解決消息堆積問題？

在上面我們提到了消息隊列一個很重要的功能——**削峯** 。那麼如果這個峯值太大了導致消息堆積在隊列中怎麼辦呢？

其實這個問題可以將它廣義化，因爲產生消息堆積的根源其實就只有兩個——生產者生產太快或者消費者消費太慢。

我們可以從多個角度去思考解決這個問題，當流量到峯值的時候是因爲生產者生產太快，我們可以使用一些 **限流降級** 的方法，當然你也可以增加多個消費者實例去水平擴展增加消費能力來匹配生產的激增。如果消費者消費過慢的話，我們可以先檢查 **是否是消費者出現了大量的消費錯誤** ，或者打印一下日誌查看是否是哪一個線程卡死，出現了鎖資源不釋放等等的問題。

> 當然，最快速解決消息堆積問題的方法還是增加消費者實例，不過 **同時你還需要增加每個主題的隊列數量** 。
>
> 別忘了在 `RocketMQ` 中，**一個隊列只會被一個消費者消費** ，如果你僅僅是增加消費者實例就會出現我一開始給你畫架構圖的那種情況。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef387d939ab66d.jpg)

## 什麼是回溯消費？

回溯消費是指 `Consumer` 已經消費成功的消息，由於業務上需求需要重新消費，在`RocketMQ` 中， `Broker` 在向`Consumer` 投遞成功消息後，**消息仍然需要保留** 。並且重新消費一般是按照時間維度，例如由於 `Consumer` 系統故障，恢復後需要重新消費 1 小時前的數據，那麼 `Broker` 要提供一種機制，可以按照時間維度來回退消費進度。`RocketMQ` 支持按照時間回溯消費，時間維度精確到毫秒。

這是官方文檔的解釋，我直接照搬過來就當科普了 😁😁😁。

## RocketMQ 如何保證高性能讀寫

### 傳統 IO 方式

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/31699457085_.pic.jpg)

傳統的 IO 讀寫其實就是 read + write 的操作，整個過程會分爲如下幾步

- 用戶調用 read()方法，開始讀取數據，此時發生一次上下文從用戶態到內核態的切換，也就是圖示的切換 1
- 將磁盤數據通過 DMA 拷貝到內核緩存區
- 將內核緩存區的數據拷貝到用戶緩衝區，這樣用戶，也就是我們寫的代碼就能拿到文件的數據
- read()方法返回，此時就會從內核態切換到用戶態，也就是圖示的切換 2
- 當我們拿到數據之後，就可以調用 write()方法，此時上下文會從用戶態切換到內核態，即圖示切換 3
- CPU 將用戶緩衝區的數據拷貝到 Socket 緩衝區
- 將 Socket 緩衝區數據拷貝至網卡
- write()方法返回，上下文重新從內核態切換到用戶態，即圖示切換 4

整個過程發生了 4 次上下文切換和 4 次數據的拷貝，這在高併發場景下肯定會嚴重影響讀寫性能故引入了零拷貝技術

### 零拷貝技術

#### mmap

mmap（memory map）是一種內存映射文件的方法，即將一個文件或者其它對象映射到進程的地址空間，實現文件磁盤地址和進程虛擬地址空間中一段虛擬地址的一一對映關係。

簡單地說就是內核緩衝區和應用緩衝區共享，從而減少了從讀緩衝區到用戶緩衝區的一次 CPU 拷貝。基於此上述架構圖可變爲：

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/41699457086_.pic.jpg)

基於 mmap IO 讀寫其實就變成 mmap + write 的操作，也就是用 mmap 替代傳統 IO 中的 read 操作。

當用戶發起 mmap 調用的時候會發生上下文切換 1，進行內存映射，然後數據被拷貝到內核緩衝區，mmap 返回，發生上下文切換 2；隨後用戶調用 write，發生上下文切換 3，將內核緩衝區的數據拷貝到 Socket 緩衝區，write 返回，發生上下文切換 4。

發生 4 次上下文切換和 3 次 IO 拷貝操作，在 Java 中的實現：

```java
FileChannel fileChannel = new RandomAccessFile("test.txt", "rw").getChannel();
MappedByteBuffer mappedByteBuffer = fileChannel.map(FileChannel.MapMode.READ_WRITE, 0, fileChannel.size());
```

#### sendfile

sendfile()跟 mmap()一樣，也會減少一次 CPU 拷貝，但是它同時也會減少兩次上下文切換。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/51699457087_.pic.jpg)

如圖，用戶在發起 sendfile()調用時會發生切換 1，之後數據通過 DMA 拷貝到內核緩衝區，之後再將內核緩衝區的數據 CPU 拷貝到 Socket 緩衝區，最後拷貝到網卡，sendfile()返回，發生切換 2。發生了 3 次拷貝和兩次切換。Java 也提供了相應 api：

```java
FileChannel channel = FileChannel.open(Paths.get("./test.txt"), StandardOpenOption.WRITE, StandardOpenOption.CREATE);
//調用transferTo方法向目標數據傳輸
channel.transferTo(position, len, target);
```

在如上代碼中，並沒有文件的讀寫操作，而是直接將文件的數據傳輸到 target 目標緩衝區，也就是說，sendfile 是無法知道文件的具體的數據的；但是 mmap 不一樣，他是可以修改內核緩衝區的數據的。假設如果需要對文件的內容進行修改之後再傳輸，只有 mmap 可以滿足。

通過上面的一些介紹，結論是基於零拷貝技術，可以減少 CPU 的拷貝次數和上下文切換次數，從而可以實現文件高效的讀寫操作。

RocketMQ 內部主要是使用基於 mmap 實現的零拷貝(其實就是調用上述提到的 api)，用來讀寫文件，這也是 RocketMQ 爲什麼快的一個很重要原因。

## RocketMQ 的刷盤機制

上面我講了那麼多的 `RocketMQ` 的架構和設計原理，你有沒有好奇

在 `Topic` 中的 **隊列是以什麼樣的形式存在的？**

**隊列中的消息又是如何進行存儲持久化的呢？**

我在上文中提到的 **同步刷盤** 和 **異步刷盤** 又是什麼呢？它們會給持久化帶來什麼樣的影響呢？

下面我將給你們一一解釋。

### 同步刷盤和異步刷盤

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef387fba311cda-20230814005009889.jpg)

如上圖所示，在同步刷盤中需要等待一個刷盤成功的 `ACK` ，同步刷盤對 `MQ` 消息可靠性來說是一種不錯的保障，但是 **性能上會有較大影響** ，一般地適用於金融等特定業務場景。

而異步刷盤往往是開啓一個線程去異步地執行刷盤操作。消息刷盤採用後臺異步線程提交的方式進行， **降低了讀寫延遲** ，提高了 `MQ` 的性能和吞吐量，一般適用於如發驗證碼等對於消息保證要求不太高的業務場景。

一般地，**異步刷盤只有在 `Broker` 意外宕機的時候會丟失部分數據**，你可以設置 `Broker` 的參數 `FlushDiskType` 來調整你的刷盤策略(ASYNC_FLUSH 或者 SYNC_FLUSH)。

### 同步複製和異步複製

上面的同步刷盤和異步刷盤是在單個結點層面的，而同步複製和異步複製主要是指的 `Borker` 主從模式下，主節點返回消息給客戶端的時候是否需要同步從節點。

- 同步複製：也叫 “同步雙寫”，也就是說，**只有消息同步雙寫到主從節點上時才返回寫入成功** 。
- 異步複製：**消息寫入主節點之後就直接返回寫入成功** 。

然而，很多事情是沒有完美的方案的，就比如我們進行消息寫入的節點越多就更能保證消息的可靠性，但是隨之的性能也會下降，所以需要程序員根據特定業務場景去選擇適應的主從複製方案。

那麼，**異步複製會不會也像異步刷盤那樣影響消息的可靠性呢？**

答案是不會的，因爲兩者就是不同的概念，對於消息可靠性是通過不同的刷盤策略保證的，而像異步同步複製策略僅僅是影響到了 **可用性** 。爲什麼呢？其主要原因**是 `RocketMQ` 是不支持自動主從切換的，當主節點掛掉之後，生產者就不能再給這個主節點生產消息了**。

比如這個時候採用異步複製的方式，在主節點還未發送完需要同步的消息的時候主節點掛掉了，這個時候從節點就少了一部分消息。但是此時生產者無法再給主節點生產消息了，**消費者可以自動切換到從節點進行消費**(僅僅是消費)，所以在主節點掛掉的時間只會產生主從結點短暫的消息不一致的情況，降低了可用性，而當主節點重啓之後，從節點那部分未來得及複製的消息還會繼續複製。

在單主從架構中，如果一個主節點掛掉了，那麼也就意味着整個系統不能再生產了。那麼這個可用性的問題能否解決呢？**一個主從不行那就多個主從的唄**，別忘了在我們最初的架構圖中，每個 `Topic` 是分佈在不同 `Broker` 中的。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef38687488a5asadasfg4.jpg)

但是這種複製方式同樣也會帶來一個問題，那就是無法保證 **嚴格順序** 。在上文中我們提到了如何保證的消息順序性是通過將一個語義的消息發送在同一個隊列中，使用 `Topic` 下的隊列來保證順序性的。如果此時我們主節點 A 負責的是訂單 A 的一系列語義消息，然後它掛了，這樣其他節點是無法代替主節點 A 的，如果我們任意節點都可以存入任何消息，那就沒有順序性可言了。

而在 `RocketMQ` 中採用了 `Dledger` 解決這個問題。他要求在寫入消息的時候，要求**至少消息複製到半數以上的節點之後**，纔給客⼾端返回寫⼊成功，並且它是⽀持通過選舉來動態切換主節點的。這裏我就不展開說明了，讀者可以自己去了解。

> 也不是說 `Dledger` 是個完美的方案，至少在 `Dledger` 選舉過程中是無法提供服務的，而且他必須要使用三個節點或以上，如果多數節點同時掛掉他也是無法保證可用性的，而且要求消息複製半數以上節點的效率和直接異步複製還是有一定的差距的。

### 存儲機制

還記得上面我們一開始的三個問題嗎？到這裏第三個問題已經解決了。

但是，在 `Topic` 中的 **隊列是以什麼樣的形式存在的？隊列中的消息又是如何進行存儲持久化的呢？** 還未解決，其實這裏涉及到了 `RocketMQ` 是如何設計它的存儲結構了。我首先想大家介紹 `RocketMQ` 消息存儲架構中的三大角色——`CommitLog`、`ConsumeQueue` 和 `IndexFile` 。

- `CommitLog`：**消息主體以及元數據的存儲主體**，存儲 `Producer` 端寫入的消息主體內容,消息內容不是定長的。單個文件大小默認 1G ，文件名長度爲 20 位，左邊補零，剩餘爲起始偏移量，比如 00000000000000000000 代表了第一個文件，起始偏移量爲 0，文件大小爲 1G=1073741824；當第一個文件寫滿了，第二個文件爲 00000000001073741824，起始偏移量爲 1073741824，以此類推。消息主要是**順序寫入日誌文件**，當文件滿了，寫入下一個文件。
- `ConsumeQueue`：消息消費隊列，**引入的目的主要是提高消息消費的性能**(我們再前面也講了)，由於`RocketMQ` 是基於主題 `Topic` 的訂閱模式，消息消費是針對主題進行的，如果要遍歷 `commitlog` 文件中根據 `Topic` 檢索消息是非常低效的。`Consumer` 即可根據 `ConsumeQueue` 來查找待消費的消息。其中，`ConsumeQueue`（邏輯消費隊列）**作爲消費消息的索引**，保存了指定 `Topic` 下的隊列消息在 `CommitLog` 中的**起始物理偏移量 `offset` **，消息大小 `size` 和消息 `Tag` 的 `HashCode` 值。**`consumequeue` 文件可以看成是基於 `topic` 的 `commitlog` 索引文件**，故 `consumequeue` 文件夾的組織方式如下：topic/queue/file 三層組織結構，具體存儲路徑爲：$HOME/store/consumequeue/{topic}/{queueId}/{fileName}。同樣 `consumequeue` 文件採取定長設計，每一個條目共 20 個字節，分別爲 8 字節的 `commitlog` 物理偏移量、4 字節的消息長度、8 字節 tag `hashcode`，單個文件由 30W 個條目組成，可以像數組一樣隨機訪問每一個條目，每個 `ConsumeQueue`文件大小約 5.72M；
- `IndexFile`：`IndexFile`（索引文件）提供了一種可以通過 key 或時間區間來查詢消息的方法。這裏只做科普不做詳細介紹。

總結來說，整個消息存儲的結構，最主要的就是 `CommitLoq` 和 `ConsumeQueue` 。而 `ConsumeQueue` 你可以大概理解爲 `Topic` 中的隊列。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef3884c02acc72.png)

`RocketMQ` 採用的是 **混合型的存儲結構** ，即爲 `Broker` 單個實例下所有的隊列共用一個日誌數據文件來存儲消息。有意思的是在同樣高併發的 `Kafka` 中會爲每個 `Topic` 分配一個存儲文件。這就有點類似於我們有一大堆書需要裝上書架，`RocketMQ` 是不分書的種類直接成批的塞上去的，而 `Kafka` 是將書本放入指定的分類區域的。

而 `RocketMQ` 爲什麼要這麼做呢？原因是 **提高數據的寫入效率** ，不分 `Topic` 意味着我們有更大的幾率獲取 **成批** 的消息進行數據寫入，但也會帶來一個麻煩就是讀取消息的時候需要遍歷整個大文件，這是非常耗時的。

所以，在 `RocketMQ` 中又使用了 `ConsumeQueue` 作爲每個隊列的索引文件來 **提升讀取消息的效率**。我們可以直接根據隊列的消息序號，計算出索引的全局位置（索引序號\*索引固定⻓度 20），然後直接讀取這條索引，再根據索引中記錄的消息的全局位置，找到消息。

講到這裏，你可能對 `RocketMQ` 的存儲架構還有些模糊，沒事，我們結合着圖來理解一下。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/16ef388763c25c62.jpg)

emmm，是不是有一點複雜 🤣，看英文圖片和英文文檔的時候就不要慫，硬着頭皮往下看就行。

> 如果上面沒看懂的讀者一定要認真看下面的流程分析！

首先，在最上面的那一塊就是我剛剛講的你現在可以直接 **把 `ConsumerQueue` 理解爲 `Queue`**。

在圖中最左邊說明了紅色方塊代表被寫入的消息，虛線方塊代表等待被寫入的。左邊的生產者發送消息會指定 `Topic`、`QueueId` 和具體消息內容，而在 `Broker` 中管你是哪門子消息，他直接 **全部順序存儲到了 CommitLog**。而根據生產者指定的 `Topic` 和 `QueueId` 將這條消息本身在 `CommitLog` 的偏移(offset)，消息本身大小，和 tag 的 hash 值存入對應的 `ConsumeQueue` 索引文件中。而在每個隊列中都保存了 `ConsumeOffset` 即每個消費者組的消費位置(我在架構那裏提到了，忘了的同學可以回去看一下)，而消費者拉取消息進行消費的時候只需要根據 `ConsumeOffset` 獲取下一個未被消費的消息就行了。

上述就是我對於整個消息存儲架構的大概理解(這裏不涉及到一些細節討論，比如稀疏索引等等問題)，希望對你有幫助。

因爲有一個知識點因爲寫嗨了忘講了，想想在哪裏加也不好，所以我留給大家去思考 🤔🤔 一下吧。

爲什麼 `CommitLog` 文件要設計成固定大小的長度呢？提醒：**內存映射機制**。

## 總結

總算把這篇博客寫完了。我講的你們還記得嗎 😅？

這篇文章中我主要想大家介紹了

1. 消息隊列出現的原因
2. 消息隊列的作用(異步，解耦，削峯)
3. 消息隊列帶來的一系列問題(消息堆積、重複消費、順序消費、分佈式事務等等)
4. 消息隊列的兩種消息模型——隊列和主題模式
5. 分析了 `RocketMQ` 的技術架構(`NameServer`、`Broker`、`Producer`、`Consumer`)
6. 結合 `RocketMQ` 回答了消息隊列副作用的解決方案
7. 介紹了 `RocketMQ` 的存儲機制和刷盤策略。

等等。。。

<!-- @include: @article-footer.snippet.md -->

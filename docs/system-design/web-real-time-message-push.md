---
title: Web 實時消息推送詳解
category: 系統設計
icon: "messages"
head:
  - - meta
    - name: keywords
      content: 消息推送,短輪詢,長輪詢,SSE,Websocket,MQTT
  - - meta
    - name: description
      content: 消息推送通常是指網站的運營工作等人員，通過某種工具對用戶當前網頁或移動設備 APP 進行的主動消息推送。
---

> 原文地址：<https://juejin.cn/post/7122014462181113887，JavaGuide> 對本文進行了完善總結。

我有一個朋友做了一個小破站，現在要實現一個站內信 Web 消息推送的功能，對，就是下圖這個小紅點，一個很常用的功能。

![站內信 Web 消息推送](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192380.png)

不過他還沒想好用什麼方式做，這裏我幫他整理了一下幾種方案，並簡單做了實現。

## 什麼是消息推送？

推送的場景比較多，比如有人關注我的公衆號，這時我就會收到一條推送消息，以此來吸引我點擊打開應用。

消息推送通常是指網站的運營工作等人員，通過某種工具對用戶當前網頁或移動設備 APP 進行的主動消息推送。

消息推送一般又分爲 Web 端消息推送和移動端消息推送。

移動端消息推送示例：

![移動端消息推送示例](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/IKleJ9auR1Ojdicyr0bH.png)

Web 端消息推送示例：

![Web 端消息推送示例](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/image-20220819100512941.png)

在具體實現之前，咱們再來分析一下前邊的需求，其實功能很簡單，只要觸發某個事件（主動分享了資源或者後臺主動推送消息），Web 頁面的通知小紅點就會實時的 `+1` 就可以了。

通常在服務端會有若干張消息推送表，用來記錄用戶觸發不同事件所推送不同類型的消息，前端主動查詢（拉）或者被動接收（推）用戶所有未讀的消息數。

![消息推送表](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192384.png)

消息推送無非是推（push）和拉（pull）兩種形式，下邊我們逐個瞭解下。

## 消息推送常見方案

### 短輪詢

**輪詢(polling)** 應該是實現消息推送方案中最簡單的一種，這裏我們暫且將輪詢分爲短輪詢和長輪詢。

短輪詢很好理解，指定的時間間隔，由瀏覽器向服務器發出 HTTP 請求，服務器實時返回未讀消息數據給客戶端，瀏覽器再做渲染顯示。

一個簡單的 JS 定時器就可以搞定，每秒鐘請求一次未讀消息數接口，返回的數據展示即可。

```typescript
setInterval(() => {
  // 方法請求
  messageCount().then((res) => {
    if (res.code === 200) {
      this.messageCount = res.data;
    }
  });
}, 1000);
```

效果還是可以的，短輪詢實現固然簡單，缺點也是顯而易見，由於推送數據並不會頻繁變更，無論後端此時是否有新的消息產生，客戶端都會進行請求，勢必會對服務端造成很大壓力，浪費帶寬和服務器資源。

### 長輪詢

長輪詢是對上邊短輪詢的一種改進版本，在儘可能減少對服務器資源浪費的同時，保證消息的相對實時性。長輪詢在中間件中應用的很廣泛，比如 Nacos 和 Apollo 配置中心，消息隊列 Kafka、RocketMQ 中都有用到長輪詢。

[Nacos 配置中心交互模型是 push 還是 pull？](https://mp.weixin.qq.com/s/94ftESkDoZI9gAGflLiGwg)一文中我詳細介紹過 Nacos 長輪詢的實現原理，感興趣的小夥伴可以瞅瞅。

長輪詢其實原理跟輪詢差不多，都是採用輪詢的方式。不過，如果服務端的數據沒有發生變更，會 一直 hold 住請求，直到服務端的數據發生變化，或者等待一定時間超時纔會返回。返回後，客戶端又會立即再次發起下一次長輪詢。

這次我使用 Apollo 配置中心實現長輪詢的方式，應用了一個類`DeferredResult`，它是在 Servlet3.0 後經過 Spring 封裝提供的一種異步請求機制，直意就是延遲結果。

![長輪詢示意圖](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192386.png)

`DeferredResult`可以允許容器線程快速釋放佔用的資源，不阻塞請求線程，以此接受更多的請求提升系統的吞吐量，然後啓動異步工作線程處理真正的業務邏輯，處理完成調用`DeferredResult.setResult(200)`提交響應結果。

下邊我們用長輪詢來實現消息推送。

因爲一個 ID 可能會被多個長輪詢請求監聽，所以我採用了 Guava 包提供的`Multimap`結構存放長輪詢，一個 key 可以對應多個 value。一旦監聽到 key 發生變化，對應的所有長輪詢都會響應。前端得到非請求超時的狀態碼，知曉數據變更，主動查詢未讀消息數接口，更新頁面數據。

```java
@Controller
@RequestMapping("/polling")
public class PollingController {

    // 存放監聽某個Id的長輪詢集合
    // 線程同步結構
    public static Multimap<String, DeferredResult<String>> watchRequests = Multimaps.synchronizedMultimap(HashMultimap.create());

    /**
     * 設置監聽
     */
    @GetMapping(path = "watch/{id}")
    @ResponseBody
    public DeferredResult<String> watch(@PathVariable String id) {
        // 延遲對象設置超時時間
        DeferredResult<String> deferredResult = new DeferredResult<>(TIME_OUT);
        // 異步請求完成時移除 key，防止內存溢出
        deferredResult.onCompletion(() -> {
            watchRequests.remove(id, deferredResult);
        });
        // 註冊長輪詢請求
        watchRequests.put(id, deferredResult);
        return deferredResult;
    }

    /**
     * 變更數據
     */
    @GetMapping(path = "publish/{id}")
    @ResponseBody
    public String publish(@PathVariable String id) {
        // 數據變更 取出監聽ID的所有長輪詢請求，並一一響應處理
        if (watchRequests.containsKey(id)) {
            Collection<DeferredResult<String>> deferredResults = watchRequests.get(id);
            for (DeferredResult<String> deferredResult : deferredResults) {
                deferredResult.setResult("我更新了" + new Date());
            }
        }
        return "success";
    }
```

當請求超過設置的超時時間，會拋出`AsyncRequestTimeoutException`異常，這裏直接用`@ControllerAdvice`全局捕獲統一返回即可，前端獲取約定好的狀態碼後再次發起長輪詢請求，如此往復調用。

```kotlin
@ControllerAdvice
public class AsyncRequestTimeoutHandler {

    @ResponseStatus(HttpStatus.NOT_MODIFIED)
    @ResponseBody
    @ExceptionHandler(AsyncRequestTimeoutException.class)
    public String asyncRequestTimeoutHandler(AsyncRequestTimeoutException e) {
        System.out.println("異步請求超時");
        return "304";
    }
}
```

我們來測試一下，首先頁面發起長輪詢請求`/polling/watch/10086`監聽消息更變，請求被掛起，不變更數據直至超時，再次發起了長輪詢請求；緊接着手動變更數據`/polling/publish/10086`，長輪詢得到響應，前端處理業務邏輯完成後再次發起請求，如此循環往復。

長輪詢相比於短輪詢在性能上提升了很多，但依然會產生較多的請求，這是它的一點不完美的地方。

### iframe 流

iframe 流就是在頁面中插入一個隱藏的`<iframe>`標籤，通過在`src`中請求消息數量 API 接口，由此在服務端和客戶端之間創建一條長連接，服務端持續向`iframe`傳輸數據。

傳輸的數據通常是 HTML、或是內嵌的 JavaScript 腳本，來達到實時更新頁面的效果。

![iframe 流示意圖](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192388.png)

這種方式實現簡單，前端只要一個`<iframe>`標籤搞定了

```html
<iframe src="/iframe/message" style="display:none"></iframe>
```

服務端直接組裝 HTML、JS 腳本數據向 response 寫入就行了

```java
@Controller
@RequestMapping("/iframe")
public class IframeController {
    @GetMapping(path = "message")
    public void message(HttpServletResponse response) throws IOException, InterruptedException {
        while (true) {
            response.setHeader("Pragma", "no-cache");
            response.setDateHeader("Expires", 0);
            response.setHeader("Cache-Control", "no-cache,no-store");
            response.setStatus(HttpServletResponse.SC_OK);
            response.getWriter().print(" <script type=\"text/javascript\">\n" +
                    "parent.document.getElementById('clock').innerHTML = \"" + count.get() + "\";" +
                    "parent.document.getElementById('count').innerHTML = \"" + count.get() + "\";" +
                    "</script>");
        }
    }
}
```

iframe 流的服務器開銷很大，而且 IE、Chrome 等瀏覽器一直會處於 loading 狀態，圖標會不停旋轉，簡直是強迫症殺手。

![iframe 流效果](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192389.png)

iframe 流非常不友好，強烈不推薦。

### SSE (推薦)

很多人可能不知道，服務端向客戶端推送消息，其實除了可以用`WebSocket`這種耳熟能詳的機制外，還有一種服務器發送事件(Server-Sent Events)，簡稱 SSE。這是一種服務器端到客戶端(瀏覽器)的單向消息推送。

大名鼎鼎的 ChatGPT 就是採用的 SSE。對於需要長時間等待響應的對話場景，ChatGPT 採用了一種巧妙的策略：它會將已經計算出的數據“推送”給用戶，並利用 SSE 技術在計算過程中持續返回數據。這樣做的好處是可以避免用戶因等待時間過長而選擇關閉頁面。

![ChatGPT 使用 SSE 實現對話](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/chatgpt-sse.png)

SSE 基於 HTTP 協議的，我們知道一般意義上的 HTTP 協議是無法做到服務端主動向客戶端推送消息的，但 SSE 是個例外，它變換了一種思路。

![](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192390.png)

SSE 在服務器和客戶端之間打開一個單向通道，服務端響應的不再是一次性的數據包而是`text/event-stream`類型的數據流信息，在有數據變更時從服務器流式傳輸到客戶端。

整體的實現思路有點類似於在線視頻播放，視頻流會連續不斷的推送到瀏覽器，你也可以理解成，客戶端在完成一次用時很長（網絡不暢）的下載。

![SSE 示意圖](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192391.png)

SSE 與 WebSocket 作用相似，都可以建立服務端與瀏覽器之間的通信，實現服務端向客戶端推送消息，但還是有些許不同：

- SSE 是基於 HTTP 協議的，它們不需要特殊的協議或服務器實現即可工作；WebSocket 需單獨服務器來處理協議。
- SSE 單向通信，只能由服務端向客戶端單向通信；WebSocket 全雙工通信，即通信的雙方可以同時發送和接受信息。
- SSE 實現簡單開發成本低，無需引入其他組件；WebSocket 傳輸數據需做二次解析，開發門檻高一些。
- SSE 默認支持斷線重連；WebSocket 則需要自己實現。
- SSE 只能傳送文本消息，二進制數據需要經過編碼後傳送；WebSocket 默認支持傳送二進制數據。

**SSE 與 WebSocket 該如何選擇？**

> 技術並沒有好壞之分，只有哪個更合適

SSE 好像一直不被大家所熟知，一部分原因是出現了 WebSocket，這個提供了更豐富的協議來執行雙向、全雙工通信。對於遊戲、即時通信以及需要雙向近乎實時更新的場景，擁有雙向通道更具吸引力。

但是，在某些情況下，不需要從客戶端發送數據。而你只需要一些服務器操作的更新。比如：站內信、未讀消息數、狀態更新、股票行情、監控數量等場景，SSE 不管是從實現的難易和成本上都更加有優勢。此外，SSE 具有 WebSocket 在設計上缺乏的多種功能，例如：自動重新連接、事件 ID 和發送任意事件的能力。

前端只需進行一次 HTTP 請求，帶上唯一 ID，打開事件流，監聽服務端推送的事件就可以了

```javascript
<script>
    let source = null;
    let userId = 7777
    if (window.EventSource) {
        // 建立連接
        source = new EventSource('http://localhost:7777/sse/sub/'+userId);
        setMessageInnerHTML("連接用戶=" + userId);
        /**
         * 連接一旦建立，就會觸發open事件
         * 另一種寫法：source.onopen = function (event) {}
         */
        source.addEventListener('open', function (e) {
            setMessageInnerHTML("建立連接。。。");
        }, false);
        /**
         * 客戶端收到服務器發來的數據
         * 另一種寫法：source.onmessage = function (event) {}
         */
        source.addEventListener('message', function (e) {
            setMessageInnerHTML(e.data);
        });
    } else {
        setMessageInnerHTML("你的瀏覽器不支持SSE");
    }
</script>
```

服務端的實現更簡單，創建一個`SseEmitter`對象放入`sseEmitterMap`進行管理

```java
private static Map<String, SseEmitter> sseEmitterMap = new ConcurrentHashMap<>();

/**
 * 創建連接
 */
public static SseEmitter connect(String userId) {
    try {
        // 設置超時時間，0表示不過期。默認30秒
        SseEmitter sseEmitter = new SseEmitter(0L);
        // 註冊回調
        sseEmitter.onCompletion(completionCallBack(userId));
        sseEmitter.onError(errorCallBack(userId));
        sseEmitter.onTimeout(timeoutCallBack(userId));
        sseEmitterMap.put(userId, sseEmitter);
        count.getAndIncrement();
        return sseEmitter;
    } catch (Exception e) {
        log.info("創建新的sse連接異常，當前用戶：{}", userId);
    }
    return null;
}

/**
 * 給指定用戶發送消息
 */
public static void sendMessage(String userId, String message) {

    if (sseEmitterMap.containsKey(userId)) {
        try {
            sseEmitterMap.get(userId).send(message);
        } catch (IOException e) {
            log.error("用戶[{}]推送異常:{}", userId, e.getMessage());
            removeUser(userId);
        }
    }
}
```

**注意：** SSE 不支持 IE 瀏覽器，對其他主流瀏覽器兼容性做的還不錯。

![SSE 兼容性](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192393.png)

### Websocket

Websocket 應該是大家都比較熟悉的一種實現消息推送的方式，上邊我們在講 SSE 的時候也和 Websocket 進行過比較。

這是一種在 TCP 連接上進行全雙工通信的協議，建立客戶端和服務器之間的通信渠道。瀏覽器和服務器僅需一次握手，兩者之間就直接可以創建持久性的連接，並進行雙向數據傳輸。

![Websocket 示意圖](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192394.png)

WebSocket 的工作過程可以分爲以下幾個步驟：

1. 客戶端向服務器發送一個 HTTP 請求，請求頭中包含 `Upgrade: websocket` 和 `Sec-WebSocket-Key` 等字段，表示要求升級協議爲 WebSocket；
2. 服務器收到這個請求後，會進行升級協議的操作，如果支持 WebSocket，它將回復一個 HTTP 101 狀態碼，響應頭中包含 ，`Connection: Upgrade`和 `Sec-WebSocket-Accept: xxx` 等字段、表示成功升級到 WebSocket 協議。
3. 客戶端和服務器之間建立了一個 WebSocket 連接，可以進行雙向的數據傳輸。數據以幀（frames）的形式進行傳送，而不是傳統的 HTTP 請求和響應。WebSocket 的每條消息可能會被切分成多個數據幀（最小單位）。發送端會將消息切割成多個幀發送給接收端，接收端接收消息幀，並將關聯的幀重新組裝成完整的消息。
4. 客戶端或服務器可以主動發送一個關閉幀，表示要斷開連接。另一方收到後，也會回覆一個關閉幀，然後雙方關閉 TCP 連接。

另外，建立 WebSocket 連接之後，通過心跳機制來保持 WebSocket 連接的穩定性和活躍性。

SpringBoot 整合 WebSocket，先引入 WebSocket 相關的工具包，和 SSE 相比有額外的開發成本。

```xml
<!-- 引入websocket -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-websocket</artifactId>
</dependency>
```

服務端使用`@ServerEndpoint`註解標註當前類爲一個 WebSocket 服務器，客戶端可以通過`ws://localhost:7777/webSocket/10086`來連接到 WebSocket 服務器端。

```java
@Component
@Slf4j
@ServerEndpoint("/websocket/{userId}")
public class WebSocketServer {
    //與某個客戶端的連接會話，需要通過它來給客戶端發送數據
    private Session session;
    private static final CopyOnWriteArraySet<WebSocketServer> webSockets = new CopyOnWriteArraySet<>();
    // 用來存在線連接數
    private static final Map<String, Session> sessionPool = new HashMap<String, Session>();
    /**
     * 鏈接成功調用的方法
     */
    @OnOpen
    public void onOpen(Session session, @PathParam(value = "userId") String userId) {
        try {
            this.session = session;
            webSockets.add(this);
            sessionPool.put(userId, session);
            log.info("websocket消息: 有新的連接，總數爲:" + webSockets.size());
        } catch (Exception e) {
        }
    }
    /**
     * 收到客戶端消息後調用的方法
     */
    @OnMessage
    public void onMessage(String message) {
        log.info("websocket消息: 收到客戶端消息:" + message);
    }
    /**
     * 此爲單點消息
     */
    public void sendOneMessage(String userId, String message) {
        Session session = sessionPool.get(userId);
        if (session != null && session.isOpen()) {
            try {
                log.info("websocket消: 單點消息:" + message);
                session.getAsyncRemote().sendText(message);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
}
```

服務端還需要注入`ServerEndpointerExporter`，這個 Bean 就會自動註冊使用了`@ServerEndpoint`註解的 WebSocket 服務器。

```java
@Configuration
public class WebSocketConfiguration {

    /**
     * 用於註冊使用了 @ServerEndpoint 註解的 WebSocket 服務器
     */
    @Bean
    public ServerEndpointExporter serverEndpointExporter() {
        return new ServerEndpointExporter();
    }
}
```

前端初始化打開 WebSocket 連接，並監聽連接狀態，接收服務端數據或向服務端發送數據。

```javascript
<script>
    var ws = new WebSocket('ws://localhost:7777/webSocket/10086');
    // 獲取連接狀態
    console.log('ws連接狀態：' + ws.readyState);
    //監聽是否連接成功
    ws.onopen = function () {
        console.log('ws連接狀態：' + ws.readyState);
        //連接成功則發送一個數據
        ws.send('test1');
    }
    // 接聽服務器發回的信息並處理展示
    ws.onmessage = function (data) {
        console.log('接收到來自服務器的消息：');
        console.log(data);
        //完成通信後關閉WebSocket連接
        ws.close();
    }
    // 監聽連接關閉事件
    ws.onclose = function () {
        // 監聽整個過程中websocket的狀態
        console.log('ws連接狀態：' + ws.readyState);
    }
    // 監聽並處理error事件
    ws.onerror = function (error) {
        console.log(error);
    }
    function sendMessage() {
        var content = $("#message").val();
        $.ajax({
            url: '/socket/publish?userId=10086&message=' + content,
            type: 'GET',
            data: { "id": "7777", "content": content },
            success: function (data) {
                console.log(data)
            }
        })
    }
</script>
```

頁面初始化建立 WebSocket 連接，之後就可以進行雙向通信了，效果還不錯。

![](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192395.png)

### MQTT

**什麼是 MQTT 協議？**

MQTT (Message Queue Telemetry Transport)是一種基於發佈/訂閱（publish/subscribe）模式的輕量級通訊協議，通過訂閱相應的主題來獲取消息，是物聯網（Internet of Thing）中的一個標準傳輸協議。

該協議將消息的發佈者（publisher）與訂閱者（subscriber）進行分離，因此可以在不可靠的網絡環境中，爲遠程連接的設備提供可靠的消息服務，使用方式與傳統的 MQ 有點類似。

![MQTT 協議示例](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000022986325.png)

TCP 協議位於傳輸層，MQTT 協議位於應用層，MQTT 協議構建於 TCP/IP 協議上，也就是說只要支持 TCP/IP 協議棧的地方，都可以使用 MQTT 協議。

**爲什麼要用 MQTT 協議？**

MQTT 協議爲什麼在物聯網（IOT）中如此受偏愛？而不是其它協議，比如我們更爲熟悉的 HTTP 協議呢？

- 首先 HTTP 協議它是一種同步協議，客戶端請求後需要等待服務器的響應。而在物聯網（IOT）環境中，設備會很受制於環境的影響，比如帶寬低、網絡延遲高、網絡通信不穩定等，顯然異步消息協議更爲適合 IOT 應用程序。
- HTTP 是單向的，如果要獲取消息客戶端必須發起連接，而在物聯網（IOT）應用程序中，設備或傳感器往往都是客戶端，這意味着它們無法被動地接收來自網絡的命令。
- 通常需要將一條命令或者消息，發送到網絡上的所有設備上。HTTP 要實現這樣的功能不但很困難，而且成本極高。

具體的 MQTT 協議介紹和實踐，這裏我就不再贅述了，大家可以參考我之前的兩篇文章，裏邊寫的也都很詳細了。

- MQTT 協議的介紹：[我也沒想到 SpringBoot + RabbitMQ 做智能家居，會這麼簡單](https://mp.weixin.qq.com/s/udFE6k9pPetIWsa6KeErrA)
- MQTT 實現消息推送：[未讀消息（小紅點），前端 與 RabbitMQ 實時消息推送實踐，賊簡單~](https://mp.weixin.qq.com/s/U-fUGr9i1MVa4PoVyiDFCg)

## 總結

> 以下內容爲 JavaGuide 補充

|           | 介紹                                                                                                          | 優點                   | 缺點                                                 |
| --------- | ------------------------------------------------------------------------------------------------------------- | ---------------------- | ---------------------------------------------------- |
| 短輪詢    | 客戶端定時向服務端發送請求，服務端直接返回響應數據（即使沒有數據更新）                                        | 簡單、易理解、易實現   | 實時性太差，無效請求太多，頻繁建立連接太耗費資源     |
| 長輪詢    | 與短輪詢不同是，長輪詢接收到客戶端請求之後等到有數據更新才返回請求                                            | 減少了無效請求         | 掛起請求會導致資源浪費                               |
| iframe 流 | 服務端和客戶端之間創建一條長連接，服務端持續向`iframe`傳輸數據。                                              | 簡單、易理解、易實現   | 維護一個長連接會增加開銷，效果太差（圖標會不停旋轉） |
| SSE       | 一種服務器端到客戶端(瀏覽器)的單向消息推送。                                                                  | 簡單、易實現，功能豐富 | 不支持雙向通信                                       |
| WebSocket | 除了最初建立連接時用 HTTP 協議，其他時候都是直接基於 TCP 協議進行通信的，可以實現客戶端和服務端的全雙工通信。 | 性能高、開銷小         | 對開發人員要求更高，實現相對複雜一些                 |
| MQTT      | 基於發佈/訂閱（publish/subscribe）模式的輕量級通訊協議，通過訂閱相應的主題來獲取消息。                        | 成熟穩定，輕量級       | 對開發人員要求更高，實現相對複雜一些                 |

<!-- @include: @article-footer.snippet.md -->

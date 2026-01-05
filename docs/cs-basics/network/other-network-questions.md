---
title: 計算機網絡常見面試題總結(上)
category: 計算機基礎
tag:
  - 計算機網絡
head:
  - - meta
    - name: keywords
      content: 計算機網絡面試題,TCP/IP四層模型,HTTP面試,HTTPS vs HTTP,HTTP/1.1 vs HTTP/2,HTTP/3 QUIC,TCP三次握手,UDP區別,DNS解析,WebSocket vs SSE,GET vs POST,應用層協議,網絡分層,隊頭阻塞,PING命令,ARP協議
  - - meta
    - name: description
      content: 最新計算機網絡高頻面試題總結（上）：TCP/IP四層模型、HTTP全版本對比、TCP三次握手、DNS解析、WebSocket/SSE實時推送等，附圖解+⭐️重點標註，一文搞定應用層&傳輸層&網絡層核心考點，快速備戰後端面試！
---

<!-- @include: @small-advertisement.snippet.md -->

上篇主要是計算機網絡基礎和應用層相關的內容。

## 計算機網絡基礎

### 網絡分層模型

#### OSI 七層模型是什麼？每一層的作用是什麼？

**OSI 七層模型** 是國際標準化組織提出的一個網絡分層模型，其大體結構以及每一層提供的功能如下圖所示：

![OSI 七層模型](https://oss.javaguide.cn/github/javaguide/cs-basics/network/osi-7-model.png)

每一層都專注做一件事情，並且每一層都需要使用下一層提供的功能比如傳輸層需要使用網絡層提供的路由和尋址功能，這樣傳輸層才知道把數據傳輸到哪裏去。

**OSI 的七層體系結構概念清楚，理論也很完整，但是它比較複雜而且不實用，而且有些功能在多個層中重複出現。**

上面這種圖可能比較抽象，再來一個比較生動的圖片。下面這個圖片是我在國外的一個網站上看到的，非常贊！

![osi七層模型2](https://oss.javaguide.cn/github/javaguide/osi七層模型2.png)

#### ⭐️TCP/IP 四層模型是什麼？每一層的作用是什麼？

**TCP/IP 四層模型** 是目前被廣泛採用的一種模型,我們可以將 TCP / IP 模型看作是 OSI 七層模型的精簡版本，由以下 4 層組成：

1. 應用層
2. 傳輸層
3. 網絡層
4. 網絡接口層

需要注意的是，我們並不能將 TCP/IP 四層模型 和 OSI 七層模型完全精確地匹配起來，不過可以簡單將兩者對應起來，如下圖所示：

![TCP/IP 四層模型](https://oss.javaguide.cn/github/javaguide/cs-basics/network/tcp-ip-4-model.png)

關於每一層作用的詳細介紹，請看 [OSI 和 TCP/IP 網絡分層模型詳解（基礎）](https://javaguide.cn/cs-basics/network/osi-and-tcp-ip-model.html) 這篇文章。

#### 爲什麼網絡要分層？

說到分層，我們先從我們平時使用框架開發一個後臺程序來說，我們往往會按照每一層做不同的事情的原則將系統分爲三層（複雜的系統分層會更多）:

1. Repository（數據庫操作）
2. Service（業務操作）
3. Controller（前後端數據交互）

**複雜的系統需要分層，因爲每一層都需要專注於一類事情。網絡分層的原因也是一樣，每一層只專注於做一類事情。**

好了，再來說回：“爲什麼網絡要分層？”。我覺得主要有 3 方面的原因：

1. **各層之間相互獨立**：各層之間相互獨立，各層之間不需要關心其他層是如何實現的，只需要知道自己如何調用下層提供好的功能就可以了（可以簡單理解爲接口調用）**。這個和我們對開發時系統進行分層是一個道理。**
2. **提高了靈活性和可替換性**：每一層都可以使用最適合的技術來實現，你只需要保證你提供的功能以及暴露的接口的規則沒有改變就行了。並且，每一層都可以根據需要進行修改或替換，而不會影響到整個網絡的結構。**這個和我們平時開發系統的時候要求的高內聚、低耦合的原則也是可以對應上的。**
3. **大問題化小**：分層可以將複雜的網絡問題分解爲許多比較小的、界線比較清晰簡單的小問題來處理和解決。這樣使得複雜的計算機網絡系統變得易於設計，實現和標準化。 **這個和我們平時開發的時候，一般會將系統功能分解，然後將複雜的問題分解爲容易理解的更小的問題是相對應的，這些較小的問題具有更好的邊界（目標和接口）定義。**

我想到了計算機世界非常非常有名的一句話，這裏分享一下：

> 計算機科學領域的任何問題都可以通過增加一個間接的中間層來解決，計算機整個體系從上到下都是按照嚴格的層次結構設計的。

### 常見網絡協議

#### ⭐️應用層有哪些常見的協議？

![應用層常見協議](https://oss.javaguide.cn/github/javaguide/cs-basics/network/application-layer-protocol.png)

- **HTTP（Hypertext Transfer Protocol，超文本傳輸協議）**：基於 TCP 協議，是一種用於傳輸超文本和多媒體內容的協議，主要是爲 Web 瀏覽器與 Web 服務器之間的通信而設計的。當我們使用瀏覽器瀏覽網頁的時候，我們網頁就是通過 HTTP 請求進行加載的。
- **SMTP（Simple Mail Transfer Protocol，簡單郵件發送協議）**：基於 TCP 協議，是一種用於發送電子郵件的協議。注意 ⚠️：SMTP 協議只負責郵件的發送，而不是接收。要從郵件服務器接收郵件，需要使用 POP3 或 IMAP 協議。
- **POP3/IMAP（郵件接收協議）**：基於 TCP 協議，兩者都是負責郵件接收的協議。IMAP 協議是比 POP3 更新的協議，它在功能和性能上都更加強大。IMAP 支持郵件搜索、標記、分類、歸檔等高級功能，而且可以在多個設備之間同步郵件狀態。幾乎所有現代電子郵件客戶端和服務器都支持 IMAP。
- **FTP（File Transfer Protocol，文件傳輸協議）** : 基於 TCP 協議，是一種用於在計算機之間傳輸文件的協議，可以屏蔽操作系統和文件存儲方式。注意 ⚠️：FTP 是一種不安全的協議，因爲它在傳輸過程中不會對數據進行加密。建議在傳輸敏感數據時使用更安全的協議，如 SFTP。
- **Telnet（遠程登陸協議）**：基於 TCP 協議，用於通過一個終端登陸到其他服務器。Telnet 協議的最大缺點之一是所有數據（包括用戶名和密碼）均以明文形式發送，這有潛在的安全風險。這就是爲什麼如今很少使用 Telnet，而是使用一種稱爲 SSH 的非常安全的網絡傳輸協議的主要原因。
- **SSH（Secure Shell Protocol，安全的網絡傳輸協議）**：基於 TCP 協議，通過加密和認證機制實現安全的訪問和文件傳輸等業務
- **RTP（Real-time Transport Protocol，實時傳輸協議）**：通常基於 UDP 協議，但也支持 TCP 協議。它提供了端到端的實時傳輸數據的功能，但不包含資源預留存、不保證實時傳輸質量，這些功能由 WebRTC 實現。
- **DNS（Domain Name System，域名管理系統）**: 基於 UDP 協議，用於解決域名和 IP 地址的映射問題。

關於這些協議的詳細介紹請看 [應用層常見協議總結（應用層）](./application-layer-protocol.md) 這篇文章。

#### 傳輸層有哪些常見的協議？

![傳輸層常見協議](https://oss.javaguide.cn/github/javaguide/cs-basics/network/transport-layer-protocol.png)

- **TCP（Transmission Control Protocol，傳輸控制協議 ）**：提供 **面向連接** 的，**可靠** 的數據傳輸服務。
- **UDP（User Datagram Protocol，用戶數據協議）**：提供 **無連接** 的，**盡最大努力** 的數據傳輸服務（不保證數據傳輸的可靠性），簡單高效。

#### 網絡層有哪些常見的協議？

![網絡層常見協議](images/network-model/nerwork-layer-protocol.png)

- **IP（Internet Protocol，網際協議）**：TCP/IP 協議中最重要的協議之一，屬於網絡層的協議，主要作用是定義數據包的格式、對數據包進行路由和尋址，以便它們可以跨網絡傳播併到達正確的目的地。目前 IP 協議主要分爲兩種，一種是過去的 IPv4，另一種是較新的 IPv6，目前這兩種協議都在使用，但後者已經被提議來取代前者。
- **ARP（Address Resolution Protocol，地址解析協議）**：ARP 協議解決的是網絡層地址和鏈路層地址之間的轉換問題。因爲一個 IP 數據報在物理上傳輸的過程中，總是需要知道下一跳（物理上的下一個目的地）該去往何處，但 IP 地址屬於邏輯地址，而 MAC 地址纔是物理地址，ARP 協議解決了 IP 地址轉 MAC 地址的一些問題。
- **ICMP（Internet Control Message Protocol，互聯網控制報文協議）**：一種用於傳輸網絡狀態和錯誤消息的協議，常用於網絡診斷和故障排除。例如，Ping 工具就使用了 ICMP 協議來測試網絡連通性。
- **NAT（Network Address Translation，網絡地址轉換協議）**：NAT 協議的應用場景如同它的名稱——網絡地址轉換，應用於內部網到外部網的地址轉換過程中。具體地說，在一個小的子網（局域網，LAN）內，各主機使用的是同一個 LAN 下的 IP 地址，但在該 LAN 以外，在廣域網（WAN）中，需要一個統一的 IP 地址來標識該 LAN 在整個 Internet 上的位置。
- **OSPF（Open Shortest Path First，開放式最短路徑優先）**：一種內部網關協議（Interior Gateway Protocol，IGP），也是廣泛使用的一種動態路由協議，基於鏈路狀態算法，考慮了鏈路的帶寬、延遲等因素來選擇最佳路徑。
- **RIP(Routing Information Protocol，路由信息協議）**：一種內部網關協議（Interior Gateway Protocol，IGP），也是一種動態路由協議，基於距離向量算法，使用固定的跳數作爲度量標準，選擇跳數最少的路徑作爲最佳路徑。
- **BGP（Border Gateway Protocol，邊界網關協議）**：一種用來在路由選擇域之間交換網絡層可達性信息（Network Layer Reachability Information，NLRI）的路由選擇協議，具有高度的靈活性和可擴展性。

## HTTP

### ⭐️從輸入 URL 到頁面展示到底發生了什麼？（非常重要）

> 類似的問題：打開一個網頁，整個過程會使用哪些協議？

先來看一張圖（來源於《圖解 HTTP》）：

<img src="https://oss.javaguide.cn/github/javaguide/url%E8%BE%93%E5%85%A5%E5%88%B0%E5%B1%95%E7%A4%BA%E5%87%BA%E6%9D%A5%E7%9A%84%E8%BF%87%E7%A8%8B.jpg" style="zoom:50%" />

上圖有一個錯誤需要注意：是 OSPF 不是 OPSF。 OSPF（Open Shortest Path First，ospf）開放最短路徑優先協議, 是由 Internet 工程任務組開發的路由選擇協議

總體來說分爲以下幾個步驟:

1. 在瀏覽器中輸入指定網頁的 URL。
2. 瀏覽器通過 DNS 協議，獲取域名對應的 IP 地址。
3. 瀏覽器根據 IP 地址和端口號，向目標服務器發起一個 TCP 連接請求。
4. 瀏覽器在 TCP 連接上，向服務器發送一個 HTTP 請求報文，請求獲取網頁的內容。
5. 服務器收到 HTTP 請求報文後，處理請求，並返回 HTTP 響應報文給瀏覽器。
6. 瀏覽器收到 HTTP 響應報文後，解析響應體中的 HTML 代碼，渲染網頁的結構和樣式，同時根據 HTML 中的其他資源的 URL（如圖片、CSS、JS 等），再次發起 HTTP 請求，獲取這些資源的內容，直到網頁完全加載顯示。
7. 瀏覽器在不需要和服務器通信時，可以主動關閉 TCP 連接，或者等待服務器的關閉請求。

詳細介紹可以查看這篇文章：[訪問網頁的全過程（知識串聯）](https://javaguide.cn/cs-basics/network/the-whole-process-of-accessing-web-pages.html)（強烈推薦）。

### ⭐️HTTP 狀態碼有哪些？

HTTP 狀態碼用於描述 HTTP 請求的結果，比如 2xx 就代表請求被成功處理。

![常見 HTTP 狀態碼](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http-status-code.png)

關於 HTTP 狀態碼更詳細的總結，可以看我寫的這篇文章：[HTTP 常見狀態碼總結（應用層）](https://javaguide.cn/cs-basics/network/http-status-codes.html)。

### HTTP Header 中常見的字段有哪些？

| 請求頭字段名        | 說明                                                                                                                                                                          | 示例                                                                             |
| :------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| Accept              | 能夠接受的回應內容類型（Content-Types）。                                                                                                                                     | Accept: text/plain                                                               |
| Accept-Charset      | 能夠接受的字符集                                                                                                                                                              | Accept-Charset: utf-8                                                            |
| Accept-Datetime     | 能夠接受的按照時間來表示的版本                                                                                                                                                | Accept-Datetime: Thu, 31 May 2007 20:35:00 GMT                                   |
| Accept-Encoding     | 能夠接受的編碼方式列表。參考 HTTP 壓縮。                                                                                                                                      | Accept-Encoding: gzip, deflate                                                   |
| Accept-Language     | 能夠接受的回應內容的自然語言列表。                                                                                                                                            | Accept-Language: en-US                                                           |
| Authorization       | 用於超文本傳輸協議的認證的認證信息                                                                                                                                            | Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==                                |
| Cache-Control       | 用來指定在這次的請求/響應鏈中的所有緩存機制 都必須 遵守的指令                                                                                                                 | Cache-Control: no-cache                                                          |
| Connection          | 該瀏覽器想要優先使用的連接類型                                                                                                                                                | Connection: keep-alive                                                           |
| Content-Length      | 以八位字節數組（8 位的字節）表示的請求體的長度                                                                                                                                | Content-Length: 348                                                              |
| Content-MD5         | 請求體的內容的二進制 MD5 散列值，以 Base64 編碼的結果                                                                                                                         | Content-MD5: Q2hlY2sgSW50ZWdyaXR5IQ==                                            |
| Content-Type        | 請求體的多媒體類型（用於 POST 和 PUT 請求中）                                                                                                                                 | Content-Type: application/x-www-form-urlencoded                                  |
| Cookie              | 之前由服務器通過 Set-Cookie（下文詳述）發送的一個超文本傳輸協議 Cookie                                                                                                        | Cookie: $Version=1; Skin=new;                                                    |
| Date                | 發送該消息的日期和時間(按照 RFC 7231 中定義的"超文本傳輸協議日期"格式來發送)                                                                                                  | Date: Tue, 15 Nov 1994 08:12:31 GMT                                              |
| Expect              | 表明客戶端要求服務器做出特定的行爲                                                                                                                                            | Expect: 100-continue                                                             |
| From                | 發起此請求的用戶的郵件地址                                                                                                                                                    | From: `user@example.com`                                                         |
| Host                | 服務器的域名(用於虛擬主機)，以及服務器所監聽的傳輸控制協議端口號。如果所請求的端口是對應的服務的標準端口，則端口號可被省略。                                                  | Host: en.wikipedia.org                                                           |
| If-Match            | 僅當客戶端提供的實體與服務器上對應的實體相匹配時，才進行對應的操作。主要作用是用於像 PUT 這樣的方法中，僅當從用戶上次更新某個資源以來，該資源未被修改的情況下，才更新該資源。 | If-Match: "737060cd8c284d8af7ad3082f209582d"                                     |
| If-Modified-Since   | 允許服務器在請求的資源自指定的日期以來未被修改的情況下返回 `304 Not Modified` 狀態碼                                                                                          | If-Modified-Since: Sat, 29 Oct 1994 19:43:31 GMT                                 |
| If-None-Match       | 允許服務器在請求的資源的 ETag 未發生變化的情況下返回 `304 Not Modified` 狀態碼                                                                                                | If-None-Match: "737060cd8c284d8af7ad3082f209582d"                                |
| If-Range            | 如果該實體未被修改過，則向我發送我所缺少的那一個或多個部分；否則，發送整個新的實體                                                                                            | If-Range: "737060cd8c284d8af7ad3082f209582d"                                     |
| If-Unmodified-Since | 僅當該實體自某個特定時間以來未被修改的情況下，才發送回應。                                                                                                                    | If-Unmodified-Since: Sat, 29 Oct 1994 19:43:31 GMT                               |
| Max-Forwards        | 限制該消息可被代理及網關轉發的次數。                                                                                                                                          | Max-Forwards: 10                                                                 |
| Origin              | 發起一個針對跨來源資源共享的請求。                                                                                                                                            | `Origin: http://www.example-social-network.com`                                  |
| Pragma              | 與具體的實現相關，這些字段可能在請求/回應鏈中的任何時候產生多種效果。                                                                                                         | Pragma: no-cache                                                                 |
| Proxy-Authorization | 用來向代理進行認證的認證信息。                                                                                                                                                | Proxy-Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==                          |
| Range               | 僅請求某個實體的一部分。字節偏移以 0 開始。參見字節服務。                                                                                                                     | Range: bytes=500-999                                                             |
| Referer             | 表示瀏覽器所訪問的前一個頁面，正是那個頁面上的某個鏈接將瀏覽器帶到了當前所請求的這個頁面。                                                                                    | `Referer: http://en.wikipedia.org/wiki/Main_Page`                                |
| TE                  | 瀏覽器預期接受的傳輸編碼方式：可使用回應協議頭 Transfer-Encoding 字段中的值；                                                                                                 | TE: trailers, deflate                                                            |
| Upgrade             | 要求服務器升級到另一個協議。                                                                                                                                                  | Upgrade: HTTP/2.0, SHTTP/1.3, IRC/6.9, RTA/x11                                   |
| User-Agent          | 瀏覽器的瀏覽器身份標識字符串                                                                                                                                                  | User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:12.0) Gecko/20100101 Firefox/21.0 |
| Via                 | 向服務器告知，這個請求是由哪些代理發出的。                                                                                                                                    | Via: 1.0 fred, 1.1 example.com (Apache/1.1)                                      |
| Warning             | 一個一般性的警告，告知，在實體內容體中可能存在錯誤。                                                                                                                          | Warning: 199 Miscellaneous warning                                               |

### ⭐️HTTP 和 HTTPS 有什麼區別？（重要）

![HTTP 和 HTTPS 對比](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http-vs-https.png)

- **端口號**：HTTP 默認是 80，HTTPS 默認是 443。
- **URL 前綴**：HTTP 的 URL 前綴是 `http://`，HTTPS 的 URL 前綴是 `https://`。
- **安全性和資源消耗**：HTTP 協議運行在 TCP 之上，所有傳輸的內容都是明文，客戶端和服務器端都無法驗證對方的身份。HTTPS 是運行在 SSL/TLS 之上的 HTTP 協議，SSL/TLS 運行在 TCP 之上。所有傳輸的內容都經過加密，加密採用對稱加密，但對稱加密的密鑰用服務器方的證書進行了非對稱加密。所以說，HTTP 安全性沒有 HTTPS 高，但是 HTTPS 比 HTTP 耗費更多服務器資源。
- **SEO（搜索引擎優化）**：搜索引擎通常會更青睞使用 HTTPS 協議的網站，因爲 HTTPS 能夠提供更高的安全性和用戶隱私保護。使用 HTTPS 協議的網站在搜索結果中可能會被優先顯示，從而對 SEO 產生影響。

關於 HTTP 和 HTTPS 更詳細的對比總結，可以看我寫的這篇文章：[HTTP vs HTTPS（應用層）](https://javaguide.cn/cs-basics/network/http-vs-https.html) 。

### HTTP/1.0 和 HTTP/1.1 有什麼區別？

![HTTP/1.0 和 HTTP/1.1 對比](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http1.0-vs-http1.1.png)

- **連接方式** : HTTP/1.0 爲短連接，HTTP/1.1 支持長連接。HTTP 協議的長連接和短連接，實質上是 TCP 協議的長連接和短連接。
- **狀態響應碼** : HTTP/1.1 中新加入了大量的狀態碼，光是錯誤響應狀態碼就新增了 24 種。比如說，`100 (Continue)`——在請求大資源前的預熱請求，`206 (Partial Content)`——範圍請求的標識碼，`409 (Conflict)`——請求與當前資源的規定衝突，`410 (Gone)`——資源已被永久轉移，而且沒有任何已知的轉發地址。
- **緩存機制** : 在 HTTP/1.0 中主要使用 Header 裏的 If-Modified-Since,Expires 來做爲緩存判斷的標準，HTTP/1.1 則引入了更多的緩存控制策略例如 Entity tag，If-Unmodified-Since, If-Match, If-None-Match 等更多可供選擇的緩存頭來控制緩存策略。
- **帶寬**：HTTP/1.0 中，存在一些浪費帶寬的現象，例如客戶端只是需要某個對象的一部分，而服務器卻將整個對象送過來了，並且不支持斷點續傳功能，HTTP/1.1 則在請求頭引入了 range 頭域，它允許只請求資源的某個部分，即返回碼是 206（Partial Content），這樣就方便了開發者自由的選擇以便於充分利用帶寬和連接。
- **Host 頭（Host Header）處理** :HTTP/1.1 引入了 Host 頭字段，允許在同一 IP 地址上託管多個域名，從而支持虛擬主機的功能。而 HTTP/1.0 沒有 Host 頭字段，無法實現虛擬主機。

關於 HTTP/1.0 和 HTTP/1.1 更詳細的對比總結，可以看我寫的這篇文章：[HTTP/1.0 vs HTTP/1.1（應用層）](https://javaguide.cn/cs-basics/network/http1.0-vs-http1.1.html) 。

### ⭐️HTTP/1.1 和 HTTP/2.0 有什麼區別？

![HTTP/1.0 和 HTTP/1.1 對比](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http1.1-vs-http2.0.png)

- **多路複用（Multiplexing）**：HTTP/2.0 在同一連接上可以同時傳輸多個請求和響應（可以看作是 HTTP/1.1 中長鏈接的升級版本），互不干擾。HTTP/1.1 則使用串行方式，每個請求和響應都需要獨立的連接，而瀏覽器爲了控制資源會有 6-8 個 TCP 連接的限制。這使得 HTTP/2.0 在處理多個請求時更加高效，減少了網絡延遲和提高了性能。
- **二進制幀（Binary Frames）**：HTTP/2.0 使用二進制幀進行數據傳輸，而 HTTP/1.1 則使用文本格式的報文。二進制幀更加緊湊和高效，減少了傳輸的數據量和帶寬消耗。
- **隊頭阻塞**：HTTP/2 引入了多路複用技術，允許多個請求和響應在單個 TCP 連接上並行交錯傳輸，解決了 HTTP/1.1 應用層的隊頭阻塞問題，但 HTTP/2 依然受到 TCP 層隊頭阻塞 的影響。
- **頭部壓縮（Header Compression）**：HTTP/1.1 支持`Body`壓縮，`Header`不支持壓縮。HTTP/2.0 支持對`Header`壓縮，使用了專門爲`Header`壓縮而設計的 HPACK 算法，減少了網絡開銷。
- **服務器推送（Server Push）**：HTTP/2.0 支持服務器推送，可以在客戶端請求一個資源時，將其他相關資源一併推送給客戶端，從而減少了客戶端的請求次數和延遲。而 HTTP/1.1 需要客戶端自己發送請求來獲取相關資源。

HTTP/2.0 多路複用效果圖（圖源： [HTTP/2 For Web Developers](https://blog.cloudflare.com/http-2-for-web-developers/)）：

![HTTP/2 Multiplexing](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http2.0-multiplexing.png)

可以看到，HTTP/2 的多路複用機制允許多個請求和響應共享一個 TCP 連接，從而避免了 HTTP/1.1 在應對併發請求時需要建立多個並行連接的情況，減少了重複連接建立和維護的額外開銷。而在 HTTP/1.1 中，儘管支持持久連接，但爲了緩解隊頭阻塞問題，瀏覽器通常會爲同一域名建立多個並行連接。

### HTTP/2.0 和 HTTP/3.0 有什麼區別？

![HTTP/2.0 和 HTTP/3.0 對比](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http2.0-vs-http3.0.png)

- **傳輸協議**：HTTP/2.0 是基於 TCP 協議實現的，HTTP/3.0 新增了 QUIC（Quick UDP Internet Connections） 協議來實現可靠的傳輸，提供與 TLS/SSL 相當的安全性，具有較低的連接和傳輸延遲。你可以將 QUIC 看作是 UDP 的升級版本，在其基礎上新增了很多功能比如加密、重傳等等。HTTP/3.0 之前名爲 HTTP-over-QUIC，從這個名字中我們也可以發現，HTTP/3 最大的改造就是使用了 QUIC。
- **連接建立**：HTTP/2.0 需要經過經典的 TCP 三次握手過程（由於安全的 HTTPS 連接建立還需要 TLS 握手，共需要大約 3 個 RTT）。由於 QUIC 協議的特性（TLS 1.3，TLS 1.3 除了支持 1 個 RTT 的握手，還支持 0 個 RTT 的握手）連接建立僅需 0-RTT 或者 1-RTT。這意味着 QUIC 在最佳情況下不需要任何的額外往返時間就可以建立新連接。
- **頭部壓縮**：HTTP/2.0 使用 HPACK 算法進行頭部壓縮，而 HTTP/3.0 使用更高效的 QPACK 頭壓縮算法。
- **隊頭阻塞**：HTTP/2.0 多請求複用一個 TCP 連接，一旦發生丟包，就會阻塞住所有的 HTTP 請求。由於 QUIC 協議的特性，HTTP/3.0 在一定程度上解決了隊頭阻塞（Head-of-Line blocking, 簡寫：HOL blocking）問題，一個連接建立多個不同的數據流，這些數據流之間獨立互不影響，某個數據流發生丟包了，其數據流不受影響（本質上是多路複用+輪詢）。
- **連接遷移**：HTTP/3.0 支持連接遷移，因爲 QUIC 使用 64 位 ID 標識連接，只要 ID 不變就不會中斷，網絡環境改變時（如從 Wi-Fi 切換到移動數據）也能保持連接。而 TCP 連接是由（源 IP，源端口，目的 IP，目的端口）組成，這個四元組中一旦有一項值發生改變，這個連接也就不能用了。
- **錯誤恢復**：HTTP/3.0 具有更好的錯誤恢復機制，當出現丟包、延遲等網絡問題時，可以更快地進行恢復和重傳。而 HTTP/2.0 則需要依賴於 TCP 的錯誤恢復機制。
- **安全性**：在 HTTP/2.0 中，TLS 用於加密和認證整個 HTTP 會話，包括所有的 HTTP 頭部和數據負載。TLS 的工作是在 TCP 層之上，它加密的是在 TCP 連接中傳輸的應用層的數據，並不會對 TCP 頭部以及 TLS 記錄層頭部進行加密，所以在傳輸的過程中 TCP 頭部可能會被攻擊者篡改來干擾通信。而 HTTP/3.0 的 QUIC 對整個數據包（包括報文頭和報文體）進行了加密與認證處理，保障安全性。

HTTP/1.0、HTTP/2.0 和 HTTP/3.0 的協議棧比較：

![http-3-implementation](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http-3-implementation.png)

下圖是一個更詳細的 HTTP/2.0 和 HTTP/3.0 對比圖：

![HTTP/2.0 和 HTTP/3.0 詳細對比圖](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http2-and-http3-stacks-comparison.png)

從上圖可以看出：

- **HTTP/2.0**：使用 TCP 作爲傳輸協議、使用 HPACK 進行頭部壓縮、依賴 TLS 進行加密。
- **HTTP/3.0**：使用基於 UDP 的 QUIC 協議、使用更高效的 QPACK 進行頭部壓縮、在 QUIC 中直接集成了 TLS。QUIC 協議具備連接遷移、擁塞控制與避免、流量控制等特性。

關於 HTTP/1.0 -> HTTP/3.0 更詳細的演進介紹，推薦閱讀[HTTP1 到 HTTP3 的工程優化](https://dbwu.tech/posts/http_evolution/)。

### HTTP/1.1 和 HTTP/2.0 的隊頭阻塞有什麼不同？

HTTP/1.1 隊頭阻塞的主要原因是無法多路複用：

- 在一個 TCP 連接中，資源的請求和響應是按順序處理的。如果一個大的資源（如一個大文件）正在傳輸，後續的小資源（如較小的 CSS 文件）需要等待前面的資源傳輸完成後才能被髮送。
- 如果瀏覽器需要同時加載多個資源（如多個 CSS、JS 文件等），它通常會開啓多個並行的 TCP 連接（一般限制爲 6 個）。但每個連接仍然受限於順序的請求-響應機制，因此仍然會發生 **應用層的隊頭阻塞**。

雖然 HTTP/2.0 引入了多路複用技術，允許多個請求和響應在單個 TCP 連接上並行交錯傳輸，解決了 **HTTP/1.1 應用層的隊頭阻塞問題**，但 HTTP/2.0 依然受到 **TCP 層隊頭阻塞** 的影響：

- HTTP/2.0 通過幀（frame）機制將每個資源分割成小塊，併爲每個資源分配唯一的流 ID，這樣多個資源的數據可以在同一 TCP 連接中交錯傳輸。
- TCP 作爲傳輸層協議，要求數據按順序交付。如果某個數據包在傳輸過程中丟失，即使後續的數據包已經到達，也必須等待丟失的數據包重傳後才能繼續處理。這種傳輸層的順序性導致了 **TCP 層的隊頭阻塞**。
- 舉例來說，如果 HTTP/2 的一個 TCP 數據包中攜帶了多個資源的數據（例如 JS 和 CSS），而該數據包丟失了，那麼後續數據包中的所有資源數據都需要等待丟失的數據包重傳回來，導致所有流（streams）都被阻塞。

最後，來一張表格總結補充一下：

| **方面**       | **HTTP/1.1 的隊頭阻塞**                  | **HTTP/2.0 的隊頭阻塞**                                          |
| -------------- | ---------------------------------------- | ---------------------------------------------------------------- |
| **層級**       | 應用層（HTTP 協議本身的限制）            | 傳輸層（TCP 協議的限制）                                         |
| **根本原因**   | 無法多路複用，請求和響應必須按順序傳輸   | TCP 要求數據包按順序交付，丟包時阻塞整個連接                     |
| **受影響範圍** | 單個 HTTP 請求/響應會阻塞後續請求/響應。 | 單個 TCP 包丟失會影響所有 HTTP/2.0 流(依賴於同一個底層 TCP 連接) |
| **緩解方法**   | 開啓多個並行的 TCP 連接                  | 減少網絡掉包或者使用基於 UDP 的 QUIC 協議                        |
| **影響場景**   | 每次都會發生，尤其是大文件阻塞小文件時。 | 丟包率較高的網絡環境下更容易發生。                               |

### ⭐️HTTP 是不保存狀態的協議, 如何保存用戶狀態?

HTTP 協議本身是 **無狀態的 (stateless)** 。這意味着服務器默認情況下無法區分兩個連續的請求是否來自同一個用戶，或者同一個用戶之前的操作是什麼。這就像一個“健忘”的服務員，每次你跟他說話，他都不知道你是誰，也不知道你之前點過什麼菜。

但在實際的 Web 應用中，比如網上購物、用戶登錄等場景，我們顯然需要記住用戶的狀態（例如購物車裏的商品、用戶的登錄信息）。爲了解決這個問題，主要有以下幾種常用機制：

**方案一：Session (會話) 配合 Cookie (主流方式)：**

![](https://oss.javaguide.cn/github/javaguide/system-design/security/session-cookie-authentication-process.png)

這可以說是最經典也是最常用的方法了。基本流程是這樣的：

1. 用戶向服務器發送用戶名、密碼、驗證碼用於登陸系統。
2. 服務器驗證通過後，會爲這個用戶創建一個專屬的 Session 對象（可以理解爲服務器上的一塊內存，存放該用戶的狀態數據，如購物車、登錄信息等）存儲起來，並給這個 Session 分配一個唯一的 `SessionID`。
3. 服務器通過 HTTP 響應頭中的 `Set-Cookie` 指令，把這個 `SessionID` 發送給用戶的瀏覽器。
4. 瀏覽器接收到 `SessionID` 後，會將其以 Cookie 的形式保存在本地。當用戶保持登錄狀態時，每次向該服務器發請求，瀏覽器都會自動帶上這個存有 `SessionID` 的 Cookie。
5. 服務器收到請求後，從 Cookie 中拿出 `SessionID`，就能找到之前保存的那個 Session 對象，從而知道這是哪個用戶以及他之前的狀態了。

使用 Session 的時候需要注意下面幾個點：

- **客戶端 Cookie 支持**：依賴 Session 的核心功能要確保用戶瀏覽器開啓了 Cookie。
- **Session 過期管理**：合理設置 Session 的過期時間，平衡安全性和用戶體驗。
- **Session ID 安全**：爲包含 `SessionID` 的 Cookie 設置 `HttpOnly` 標誌可以防止客戶端腳本（如 JavaScript）竊取，設置 Secure 標誌可以保證 `SessionID` 只在 HTTPS 連接下傳輸，增加安全性。

Session 數據本身存儲在服務器端。常見的存儲方式有：

- **服務器內存**:實現簡單，訪問速度快，但服務器重啓數據會丟失，且不利於多服務器間的負載均衡。這種方式適合簡單且用戶量不大的業務場景。
- **數據庫 (如 MySQL, PostgreSQL)**:數據持久化，但讀寫性能相對較低，一般不會使用這種方式。
- **分佈式緩存 (如 Redis)**:性能高，支持分佈式部署，是目前大規模應用中非常主流的方案。

**方案二：當 Cookie 被禁用時：URL 重寫 (URL Rewriting)**

如果用戶的瀏覽器禁用了 Cookie，或者某些情況下不便使用 Cookie，還有一種備選方案是 URL 重寫。這種方式會將 `SessionID` 直接附加到 URL 的末尾，作爲參數傳遞。例如：<http://www.example.com/page?sessionid=xxxxxx>。服務器端會解析 URL 中的 `sessionid` 參數來獲取 `SessionID`，進而找到對應的 Session 數據。

這種方法一般不會使用，存在以下缺點：

- URL 會變長且不美觀；
- `SessionID` 暴露在 URL 中，安全性較低（容易被複制、分享或記錄在日誌中）；
- 對搜索引擎優化 (SEO) 可能不友好。

**方案三：Token-based 認證 (如 JWT - JSON Web Tokens)**

這是一種越來越流行的無狀態認證方式，尤其適用於前後端分離的架構和微服務。

![ JWT 身份驗證示意圖](https://oss.javaguide.cn/github/javaguide/system-design/jwt/jwt-authentication%20process.png)

以 JWT 爲例（普通 Token 方案也可以），簡化後的步驟如下

1. 用戶向服務器發送用戶名、密碼以及驗證碼用於登陸系統；
2. 如果用戶用戶名、密碼以及驗證碼校驗正確的話，服務端會返回已經簽名的 Token，也就是 JWT；
3. 客戶端收到 Token 後自己保存起來（比如瀏覽器的 `localStorage` ）；
4. 用戶以後每次向後端發請求都在 Header 中帶上這個 JWT ；
5. 服務端檢查 JWT 並從中獲取用戶相關信息。

JWT 詳細介紹可以查看這兩篇文章：

- [JWT 基礎概念詳解](https://javaguide.cn/system-design/security/jwt-intro.html)
- [JWT 身份認證優缺點分析](https://javaguide.cn/system-design/security/advantages-and-disadvantages-of-jwt.html)

總結來說，雖然 HTTP 本身是無狀態的，但通過 Cookie + Session、URL 重寫或 Token 等機制，我們能夠有效地在 Web 應用中跟蹤和管理用戶狀態。其中，**Cookie + Session 是最傳統也最廣泛使用的方式，而 Token-based 認證則在現代 Web 應用中越來越受歡迎。**

### URI 和 URL 的區別是什麼?

- URI(Uniform Resource Identifier) 是統一資源標誌符，可以唯一標識一個資源。
- URL(Uniform Resource Locator) 是統一資源定位符，可以提供該資源的路徑。它是一種具體的 URI，即 URL 可以用來標識一個資源，而且還指明瞭如何 locate 這個資源。

URI 的作用像身份證號一樣，URL 的作用更像家庭住址一樣。URL 是一種具體的 URI，它不僅唯一標識資源，而且還提供了定位該資源的信息。

### Cookie 和 Session 有什麼區別？

準確點來說，這個問題屬於認證授權的範疇，你可以在 [認證授權基礎概念詳解](https://javaguide.cn/system-design/security/basis-of-authority-certification.html) 這篇文章中找到詳細的答案。

### ⭐️GET 和 POST 的區別

這個問題在知乎上被討論的挺火熱的，地址：<https://www.zhihu.com/question/28586791> 。

![](https://static001.geekbang.org/infoq/04/0454a5fff1437c32754f1dfcc3881148.png)

GET 和 POST 是 HTTP 協議中兩種常用的請求方法，它們在不同的場景和目的下有不同的特點和用法。一般來說，可以從以下幾個方面來區分二者（重點搞清兩者在語義上的區別即可）：

- 語義（主要區別）：GET 通常用於獲取或查詢資源，而 POST 通常用於創建或修改資源。
- 冪等：GET 請求是冪等的，即多次重複執行不會改變資源的狀態，而 POST 請求是不冪等的，即每次執行可能會產生不同的結果或影響資源的狀態。
- 格式：GET 請求的參數通常放在 URL 中，形成查詢字符串（querystring），而 POST 請求的參數通常放在請求體（body）中，可以有多種編碼格式，如 application/x-www-form-urlencoded、multipart/form-data、application/json 等。GET 請求的 URL 長度受到瀏覽器和服務器的限制，而 POST 請求的 body 大小則沒有明確的限制。不過，實際上 GET 請求也可以用 body 傳輸數據，只是並不推薦這樣做，因爲這樣可能會導致一些兼容性或者語義上的問題。
- 緩存：由於 GET 請求是冪等的，它可以被瀏覽器或其他中間節點（如代理、網關）緩存起來，以提高性能和效率。而 POST 請求則不適合被緩存，因爲它可能有副作用，每次執行可能需要實時的響應。
- 安全性：GET 請求和 POST 請求如果使用 HTTP 協議的話，那都不安全，因爲 HTTP 協議本身是明文傳輸的，必須使用 HTTPS 協議來加密傳輸數據。另外，GET 請求相比 POST 請求更容易泄露敏感數據，因爲 GET 請求的參數通常放在 URL 中。

再次提示，重點搞清兩者在語義上的區別即可，實際使用過程中，也是通過語義來區分使用 GET 還是 POST。不過，也有一些項目所有的請求都用 POST，這個並不是固定的，項目組達成共識即可。

## WebSocket

### 什麼是 WebSocket?

WebSocket 是一種基於 TCP 連接的全雙工通信協議，即客戶端和服務器可以同時發送和接收數據。

WebSocket 協議在 2008 年誕生，2011 年成爲國際標準，幾乎所有主流較新版本的瀏覽器都支持該協議。不過，WebSocket 不只能在基於瀏覽器的應用程序中使用，很多編程語言、框架和服務器都提供了 WebSocket 支持。

WebSocket 協議本質上是應用層的協議，用於彌補 HTTP 協議在持久通信能力上的不足。客戶端和服務器僅需一次握手，兩者之間就直接可以創建持久性的連接，並進行雙向數據傳輸。

![Websocket 示意圖](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192394.png)

下面是 WebSocket 的常見應用場景：

- 視頻彈幕
- 實時消息推送，詳見[Web 實時消息推送詳解](https://javaguide.cn/system-design/web-real-time-message-push.html)這篇文章
- 實時遊戲對戰
- 多用戶協同編輯
- 社交聊天
- ……

### ⭐️WebSocket 和 HTTP 有什麼區別？

WebSocket 和 HTTP 兩者都是基於 TCP 的應用層協議，都可以在網絡中傳輸數據。

下面是二者的主要區別：

- WebSocket 是一種雙向實時通信協議，而 HTTP 是一種單向通信協議。並且，HTTP 協議下的通信只能由客戶端發起，服務器無法主動通知客戶端。
- WebSocket 使用 ws:// 或 wss://（使用 SSL/TLS 加密後的協議，類似於 HTTP 和 HTTPS 的關係） 作爲協議前綴，HTTP 使用 http:// 或 https:// 作爲協議前綴。
- WebSocket 可以支持擴展，用戶可以擴展協議，實現部分自定義的子協議，如支持壓縮、加密等。
- WebSocket 通信數據格式比較輕量，用於協議控制的數據包頭部相對較小，網絡開銷小，而 HTTP 通信每次都要攜帶完整的頭部，網絡開銷較大（HTTP/2.0 使用二進制幀進行數據傳輸，還支持頭部壓縮，減少了網絡開銷）。

### WebSocket 的工作過程是什麼樣的？

WebSocket 的工作過程可以分爲以下幾個步驟：

1. 客戶端向服務器發送一個 HTTP 請求，請求頭中包含 `Upgrade: websocket` 和 `Sec-WebSocket-Key` 等字段，表示要求升級協議爲 WebSocket；
2. 服務器收到這個請求後，會進行升級協議的操作，如果支持 WebSocket，它將回復一個 HTTP 101 狀態碼，響應頭中包含 ，`Connection: Upgrade`和 `Sec-WebSocket-Accept: xxx` 等字段、表示成功升級到 WebSocket 協議。
3. 客戶端和服務器之間建立了一個 WebSocket 連接，可以進行雙向的數據傳輸。數據以幀（frames）的形式進行傳送，WebSocket 的每條消息可能會被切分成多個數據幀（最小單位）。發送端會將消息切割成多個幀發送給接收端，接收端接收消息幀，並將關聯的幀重新組裝成完整的消息。
4. 客戶端或服務器可以主動發送一個關閉幀，表示要斷開連接。另一方收到後，也會回覆一個關閉幀，然後雙方關閉 TCP 連接。

另外，建立 WebSocket 連接之後，通過心跳機制來保持 WebSocket 連接的穩定性和活躍性。

### ⭐️WebSocket 與短輪詢、長輪詢的區別

這三種方式，都是爲了解決“**客戶端如何及時獲取服務器最新數據，實現實時更新**”的問題。它們的實現方式和效率、實時性差異較大。

**1.短輪詢（Short Polling）**

- **原理**：客戶端每隔固定時間（如 5 秒）發起一次 HTTP 請求，詢問服務器是否有新數據。服務器收到請求後立即響應。
- **優點**：實現簡單，兼容性好，直接用常規 HTTP 請求即可。
- **缺點**：
  - **實時性一般**：消息可能在兩次輪詢間到達，用戶需等到下次請求才知曉。
  - **資源浪費大**：反覆建立/關閉連接，且大多數請求收到的都是“無新消息”，極大增加服務器和網絡壓力。

**2.長輪詢（Long Polling）**

- **原理**：客戶端發起請求後，若服務器暫時無新數據，則會保持連接，直到有新數據或超時才響應。客戶端收到響應後立即發起下一次請求，實現“僞實時”。
- **優點**：
  - **實時性較好**：一旦有新數據可立即推送，無需等待下次定時請求。
  - **空響應減少**：減少了無效的空響應，提升了效率。
- **缺點**：
  - **服務器資源佔用高**：需長時間維護大量連接，消耗服務器線程/連接數。
  - **資源浪費大**：每次響應後仍需重新建立連接，且依然基於 HTTP 單向請求-響應機制。

**3. WebSocket**

- **原理**：客戶端與服務器通過一次 HTTP Upgrade 握手後，建立一條持久的 TCP 連接。之後，雙方可以隨時、主動地發送數據，實現真正的全雙工、低延遲通信。
- **優點**：
  - **實時性強**：數據可即時雙向收發，延遲極低。
  - **資源效率高**：連接持續，無需反覆建立/關閉，減少資源消耗。
  - **功能強大**：支持服務端主動推送消息、客戶端主動發起通信。
- **缺點**：
  - **使用限制**：需要服務器和客戶端都支持 WebSocket 協議。對連接管理有一定要求（如心跳保活、斷線重連等）。
  - **實現麻煩**：實現起來比短輪詢和長輪詢要更麻煩一些。

![Websocket 示意圖](https://oss.javaguide.cn/github/javaguide/system-design/web-real-time-message-push/1460000042192394.png)

### ⭐️SSE 與 WebSocket 有什麼區別？

SSE (Server-Sent Events) 和 WebSocket 都是用來實現服務器向瀏覽器實時推送消息的技術，讓網頁內容能自動更新，而不需要用戶手動刷新。雖然目標相似，但它們在工作方式和適用場景上有幾個關鍵區別：

1. **通信方式:**
   - **SSE:** **單向通信**。只有服務器能向客戶端（瀏覽器）發送數據。客戶端不能通過同一個連接向服務器發送數據（需要發起新的 HTTP 請求）。
   - **WebSocket:** **雙向通信 (全雙工)**。客戶端和服務器可以隨時互相發送消息，實現真正的實時交互。
2. **底層協議:**
   - **SSE:** 基於**標準的 HTTP/HTTPS 協議**。它本質上是一個“長連接”的 HTTP 請求，服務器保持連接打開並持續發送事件流。不需要特殊的服務器或協議支持，現有的 HTTP 基礎設施就能用。
   - **WebSocket:** 使用**獨立的 ws:// 或 wss:// 協議**。它需要通過一個特定的 HTTP "Upgrade" 請求來建立連接，並且服務器需要明確支持 WebSocket 協議來處理連接和消息幀。
3. **實現複雜度和成本:**
   - **SSE:** **實現相對簡單**，主要在服務器端處理。瀏覽器端有標準的 EventSource API，使用方便。開發和維護成本較低。
   - **WebSocket:** **稍微複雜一些**。需要服務器端專門處理 WebSocket 連接和協議，客戶端也需要使用 WebSocket API。如果需要考慮兼容性、心跳、重連等，開發成本會更高。
4. **斷線重連:**
   - **SSE:** **瀏覽器原生支持**。EventSource API 提供了自動斷線重連的機制。
   - **WebSocket:** **需要手動實現**。開發者需要自己編寫邏輯來檢測斷線並進行重連嘗試。
5. **數據類型:**
   - **SSE:** **主要設計用來傳輸文本** (UTF-8 編碼)。如果需要傳輸二進制數據，需要先進行 Base64 等編碼轉換成文本。
   - **WebSocket:** **原生支持傳輸文本和二進制數據**，無需額外編碼。

爲了提供更好的用戶體驗和利用其簡單、高效、基於標準 HTTP 的特性，**Server-Sent Events (SSE) 是目前大型語言模型 API（如 OpenAI、DeepSeek 等）實現流式響應的常用甚至可以說是標準的技術選擇**。

這裏以 DeepSeek 爲例，我們發送一個請求並打開瀏覽器控制檯驗證一下：

![DeepSeek 響應標頭](https://oss.javaguide.cn/github/javaguide/cs-basics/network/deepseek-sse.png)

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/deepseek-sse-eventstream.png)

可以看到，響應頭應裏包含了 `text/event-stream`，說明使用的確實是 SSE。並且，響應數據也確實是持續分塊傳輸。

## PING

### PING 命令的作用是什麼？

PING 命令是一種常用的網絡診斷工具，經常用來測試網絡中主機之間的連通性和網絡延遲。

這裏簡單舉一個例子，我們來 PING 一下百度。

```bash
# 發送4個PING請求數據包到 www.baidu.com
❯ ping -c 4 www.baidu.com

PING www.a.shifen.com (14.119.104.189): 56 data bytes
64 bytes from 14.119.104.189: icmp_seq=0 ttl=54 time=27.867 ms
64 bytes from 14.119.104.189: icmp_seq=1 ttl=54 time=28.732 ms
64 bytes from 14.119.104.189: icmp_seq=2 ttl=54 time=27.571 ms
64 bytes from 14.119.104.189: icmp_seq=3 ttl=54 time=27.581 ms

--- www.a.shifen.com ping statistics ---
4 packets transmitted, 4 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 27.571/27.938/28.732/0.474 ms
```

PING 命令的輸出結果通常包括以下幾部分信息：

1. **ICMP Echo Request（請求報文）信息**：序列號、TTL（Time to Live）值。
2. **目標主機的域名或 IP 地址**：輸出結果的第一行。
3. **往返時間（RTT，Round-Trip Time）**：從發送 ICMP Echo Request（請求報文）到接收到 ICMP Echo Reply（響應報文）的總時間，用來衡量網絡連接的延遲。
4. **統計結果（Statistics）**：包括髮送的 ICMP 請求數據包數量、接收到的 ICMP 響應數據包數量、丟包率、往返時間（RTT）的最小、平均、最大和標準偏差值。

如果 PING 對應的目標主機無法得到正確的響應，則表明這兩個主機之間的連通性存在問題（有些主機或網絡管理員可能禁用了對 ICMP 請求的回覆，這樣也會導致無法得到正確的響應）。如果往返時間（RTT）過高，則表明網絡延遲過高。

### PING 命令的工作原理是什麼？

PING 基於網絡層的 **ICMP（Internet Control Message Protocol，互聯網控制報文協議）**，其主要原理就是通過在網絡上發送和接收 ICMP 報文實現的。

ICMP 報文中包含了類型字段，用於標識 ICMP 報文類型。ICMP 報文的類型有很多種，但大致可以分爲兩類：

- **查詢報文類型**：向目標主機發送請求並期望得到響應。
- **差錯報文類型**：向源主機發送錯誤信息，用於報告網絡中的錯誤情況。

PING 用到的 ICMP Echo Request（類型爲 8 ） 和 ICMP Echo Reply（類型爲 0） 屬於查詢報文類型 。

- PING 命令會向目標主機發送 ICMP Echo Request。
- 如果兩個主機的連通性正常，目標主機會返回一個對應的 ICMP Echo Reply。

## DNS

### DNS 的作用是什麼？

DNS（Domain Name System）域名管理系統，是當用戶使用瀏覽器訪問網址之後，使用的第一個重要協議。DNS 要解決的是**域名和 IP 地址的映射問題**。

![DNS:域名系統](https://oss.javaguide.cn/github/javaguide/cs-basics/network/dns-overview.png)

在一臺電腦上，可能存在瀏覽器 DNS 緩存，操作系統 DNS 緩存，路由器 DNS 緩存。如果以上緩存都查詢不到，那麼 DNS 就閃亮登場了。

目前 DNS 的設計採用的是分佈式、層次數據庫結構，**DNS 是應用層協議，它可以在 UDP 或 TCP 協議之上運行，端口爲 53** 。

### DNS 服務器有哪些？根服務器有多少個？

DNS 服務器自底向上可以依次分爲以下幾個層級(所有 DNS 服務器都屬於以下四個類別之一):

- 根 DNS 服務器。根 DNS 服務器提供 TLD 服務器的 IP 地址。目前世界上只有 13 組根服務器，我國境內目前仍沒有根服務器。
- 頂級域 DNS 服務器（TLD 服務器）。頂級域是指域名的後綴，如`com`、`org`、`net`和`edu`等。國家也有自己的頂級域，如`uk`、`fr`和`ca`。TLD 服務器提供了權威 DNS 服務器的 IP 地址。
- 權威 DNS 服務器。在因特網上具有公共可訪問主機的每個組織機構必須提供公共可訪問的 DNS 記錄，這些記錄將這些主機的名字映射爲 IP 地址。
- 本地 DNS 服務器。每個 ISP（互聯網服務提供商）都有一個自己的本地 DNS 服務器。當主機發出 DNS 請求時，該請求被髮往本地 DNS 服務器，它起着代理的作用，並將該請求轉發到 DNS 層次結構中。嚴格說來，不屬於 DNS 層級結構

世界上並不是只有 13 臺根服務器，這是很多人普遍的誤解，網上很多文章也是這麼寫的。實際上，現在根服務器數量遠遠超過這個數量。最初確實是爲 DNS 根服務器分配了 13 個 IP 地址，每個 IP 地址對應一個不同的根 DNS 服務器。然而，由於互聯網的快速發展和增長，這個原始的架構變得不太適應當前的需求。爲了提高 DNS 的可靠性、安全性和性能，目前這 13 個 IP 地址中的每一個都有多個服務器，截止到 2023 年底，所有根服務器之和達到了 1700 多臺，未來還會繼續增加。

### ⭐️DNS 解析的過程是什麼樣的？

整個過程的步驟比較多，我單獨寫了一篇文章詳細介紹：[DNS 域名系統詳解（應用層）](https://javaguide.cn/cs-basics/network/dns.html) 。

### DNS 劫持瞭解嗎？如何應對？

DNS 劫持是一種網絡攻擊，它通過修改 DNS 服務器的解析結果，使用戶訪問的域名指向錯誤的 IP 地址，從而導致用戶無法訪問正常的網站，或者被引導到惡意的網站。DNS 劫持有時也被稱爲 DNS 重定向、DNS 欺騙或 DNS 污染。

## 參考

- 《圖解 HTTP》
- 《計算機網絡自頂向下方法》（第七版）
- 詳解 HTTP/2.0 及 HTTPS 協議：<https://juejin.cn/post/7034668672262242318>
- HTTP 請求頭字段大全| HTTP Request Headers：<https://www.flysnow.org/tools/table/http-request-headers/>
- HTTP1、HTTP2、HTTP3：<https://juejin.cn/post/6855470356657307662>
- 如何看待 HTTP/3 ？ - 車小胖的回答 - 知乎: <https://www.zhihu.com/question/302412059/answer/533223530>

<!-- @include: @article-footer.snippet.md -->

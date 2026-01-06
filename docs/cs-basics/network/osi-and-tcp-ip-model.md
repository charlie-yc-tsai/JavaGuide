---
title: OSI 和 TCP/IP 網絡分層模型詳解（基礎）
category: 計算機基礎
tag:
  - 計算機網絡
head:
  - - meta
    - name: keywords
      content: OSI 七層,TCP/IP 四層,分層模型,職責劃分,協議棧,對比
  - - meta
    - name: description
      content: 詳解 OSI 與 TCP/IP 的分層模型與職責劃分，結合歷史與實踐對比兩者差異與工程取捨。
---

## OSI 七層模型

**OSI 七層模型** 是國際標準化組織提出一個網絡分層模型，其大體結構以及每一層提供的功能如下圖所示：

![OSI 七層模型](https://oss.javaguide.cn/github/javaguide/cs-basics/network/osi-7-model.png)

每一層都專注做一件事情，並且每一層都需要使用下一層提供的功能比如傳輸層需要使用網絡層提供的路由和尋址功能，這樣傳輸層才知道把數據傳輸到哪裏去。

**OSI 的七層體系結構概念清楚，理論也很完整，但是它比較複雜而且不實用，而且有些功能在多個層中重複出現。**

上面這種圖可能比較抽象，再來一個比較生動的圖片。下面這個圖片是我在國外的一個網站上看到的，非常贊！

![osi七層模型2](https://oss.javaguide.cn/github/javaguide/osi七層模型2.png)

**既然 OSI 七層模型這麼厲害，爲什麼幹不過 TCP/IP 四 層模型呢？**

的確，OSI 七層模型當時一直被一些大公司甚至一些國家政府支持。這樣的背景下，爲什麼會失敗呢？我覺得主要有下面幾方面原因：

1. OSI 的專家缺乏實際經驗，他們在完成 OSI 標準時缺乏商業驅動力
2. OSI 的協議實現起來過分複雜，而且運行效率很低
3. OSI 制定標準的週期太長，因而使得按 OSI 標準生產的設備無法及時進入市場（20 世紀 90 年代初期，雖然整套的 OSI 國際標準都已經制定出來，但基於 TCP/IP 的互聯網已經搶先在全球相當大的範圍成功運行了）
4. OSI 的層次劃分不太合理，有些功能在多個層次中重複出現。

OSI 七層模型雖然失敗了，但是卻提供了很多不錯的理論基礎。爲了更好地去了解網絡分層，OSI 七層模型還是非常有必要學習的。

最後再分享一個關於 OSI 七層模型非常不錯的總結圖片！

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/osi-model-detail.png)

## TCP/IP 四層模型

**TCP/IP 四層模型** 是目前被廣泛採用的一種模型,我們可以將 TCP / IP 模型看作是 OSI 七層模型的精簡版本，由以下 4 層組成：

1. 應用層
2. 傳輸層
3. 網絡層
4. 網絡接口層

需要注意的是，我們並不能將 TCP/IP 四層模型 和 OSI 七層模型完全精確地匹配起來，不過可以簡單將兩者對應起來，如下圖所示：

![TCP/IP 四層模型](https://oss.javaguide.cn/github/javaguide/cs-basics/network/tcp-ip-4-model.png)

### 應用層（Application layer）

**應用層位於傳輸層之上，主要提供兩個終端設備上的應用程序之間信息交換的服務，它定義了信息交換的格式，消息會交給下一層傳輸層來傳輸。** 我們把應用層交互的數據單元稱爲報文。

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/network-five-layer-sample-diagram.png)

應用層協議定義了網絡通信規則，對於不同的網絡應用需要不同的應用層協議。在互聯網中應用層協議很多，如支持 Web 應用的 HTTP 協議，支持電子郵件的 SMTP 協議等等。

**應用層常見協議**：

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

### 傳輸層（Transport layer）

**傳輸層的主要任務就是負責向兩臺終端設備進程之間的通信提供通用的數據傳輸服務。** 應用進程利用該服務傳送應用層報文。“通用的”是指並不針對某一個特定的網絡應用，而是多種應用可以使用同一個運輸層服務。

**傳輸層常見協議**：

![傳輸層常見協議](https://oss.javaguide.cn/github/javaguide/cs-basics/network/transport-layer-protocol.png)

- **TCP（Transmission Control Protocol，傳輸控制協議 ）**：提供 **面向連接** 的，**可靠** 的數據傳輸服務。
- **UDP（User Datagram Protocol，用戶數據協議）**：提供 **無連接** 的，**盡最大努力** 的數據傳輸服務（不保證數據傳輸的可靠性），簡單高效。

### 網絡層（Network layer）

**網絡層負責爲分組交換網上的不同主機提供通信服務。** 在發送數據時，網絡層把運輸層產生的報文段或用戶數據報封裝成分組和包進行傳送。在 TCP/IP 體系結構中，由於網絡層使用 IP 協議，因此分組也叫 IP 數據報，簡稱數據報。

⚠️ 注意：**不要把運輸層的“用戶數據報 UDP”和網絡層的“IP 數據報”弄混**。

**網絡層的還有一個任務就是選擇合適的路由，使源主機運輸層所傳下來的分組，能通過網絡層中的路由器找到目的主機。**

這裏強調指出，網絡層中的“網絡”二字已經不是我們通常談到的具體網絡，而是指計算機網絡體系結構模型中第三層的名稱。

互聯網是由大量的異構（heterogeneous）網絡通過路由器（router）相互連接起來的。互聯網使用的網絡層協議是無連接的網際協議（Internet Protocol）和許多路由選擇協議，因此互聯網的網絡層也叫做 **網際層** 或 **IP 層**。

**網絡層常見協議**：

![網絡層常見協議](images/network-model/nerwork-layer-protocol.png)

- **IP（Internet Protocol，網際協議）**：TCP/IP 協議中最重要的協議之一，主要作用是定義數據包的格式、對數據包進行路由和尋址，以便它們可以跨網絡傳播併到達正確的目的地。目前 IP 協議主要分爲兩種，一種是過去的 IPv4，另一種是較新的 IPv6，目前這兩種協議都在使用，但後者已經被提議來取代前者。
- **ARP（Address Resolution Protocol，地址解析協議）**：ARP 協議解決的是網絡層地址和鏈路層地址之間的轉換問題。因爲一個 IP 數據報在物理上傳輸的過程中，總是需要知道下一跳（物理上的下一個目的地）該去往何處，但 IP 地址屬於邏輯地址，而 MAC 地址纔是物理地址，ARP 協議解決了 IP 地址轉 MAC 地址的一些問題。
- **ICMP（Internet Control Message Protocol，互聯網控制報文協議）**：一種用於傳輸網絡狀態和錯誤消息的協議，常用於網絡診斷和故障排除。例如，Ping 工具就使用了 ICMP 協議來測試網絡連通性。
- **NAT（Network Address Translation，網絡地址轉換協議）**：NAT 協議的應用場景如同它的名稱——網絡地址轉換，應用於內部網到外部網的地址轉換過程中。具體地說，在一個小的子網（局域網，LAN）內，各主機使用的是同一個 LAN 下的 IP 地址，但在該 LAN 以外，在廣域網（WAN）中，需要一個統一的 IP 地址來標識該 LAN 在整個 Internet 上的位置。
- **OSPF（Open Shortest Path First，開放式最短路徑優先）** ）：一種內部網關協議（Interior Gateway Protocol，IGP），也是廣泛使用的一種動態路由協議，基於鏈路狀態算法，考慮了鏈路的帶寬、延遲等因素來選擇最佳路徑。
- **RIP(Routing Information Protocol，路由信息協議）**：一種內部網關協議（Interior Gateway Protocol，IGP），也是一種動態路由協議，基於距離向量算法，使用固定的跳數作爲度量標準，選擇跳數最少的路徑作爲最佳路徑。
- **BGP（Border Gateway Protocol，邊界網關協議）**：一種用來在路由選擇域之間交換網絡層可達性信息（Network Layer Reachability Information，NLRI）的路由選擇協議，具有高度的靈活性和可擴展性。

### 網絡接口層（Network interface layer）

我們可以把網絡接口層看作是數據鏈路層和物理層的合體。

1. 數據鏈路層(data link layer)通常簡稱爲鏈路層（ 兩臺主機之間的數據傳輸，總是在一段一段的鏈路上傳送的）。**數據鏈路層的作用是將網絡層交下來的 IP 數據報組裝成幀，在兩個相鄰節點間的鏈路上傳送幀。每一幀包括數據和必要的控制信息（如同步信息，地址信息，差錯控制等）。**
2. **物理層的作用是實現相鄰計算機節點之間比特流的透明傳送，儘可能屏蔽掉具體傳輸介質和物理設備的差異**

網絡接口層重要功能和協議如下圖所示：

![網絡接口層重要功能和協議](https://oss.javaguide.cn/github/javaguide/cs-basics/network/network-interface-layer-protocol.png)

### 總結

簡單總結一下每一層包含的協議和核心技術:

![TCP/IP 各層協議概覽](https://oss.javaguide.cn/github/javaguide/cs-basics/network/network-protocol-overview.png)

**應用層協議** :

- HTTP（Hypertext Transfer Protocol，超文本傳輸協議）
- SMTP（Simple Mail Transfer Protocol，簡單郵件發送協議）
- POP3/IMAP（郵件接收協議）
- FTP（File Transfer Protocol，文件傳輸協議）
- Telnet（遠程登陸協議）
- SSH（Secure Shell Protocol，安全的網絡傳輸協議）
- RTP（Real-time Transport Protocol，實時傳輸協議）
- DNS（Domain Name System，域名管理系統）
- ……

**傳輸層協議** :

- TCP 協議
  - 報文段結構
  - 可靠數據傳輸
  - 流量控制
  - 擁塞控制
- UDP 協議
  - 報文段結構
  - RDT（可靠數據傳輸協議）

**網絡層協議** :

- IP（Internet Protocol，網際協議）
- ARP（Address Resolution Protocol，地址解析協議）
- ICMP 協議（控制報文協議，用於發送控制消息）
- NAT（Network Address Translation，網絡地址轉換協議）
- OSPF（Open Shortest Path First，開放式最短路徑優先）
- RIP(Routing Information Protocol，路由信息協議）
- BGP（Border Gateway Protocol，邊界網關協議）
- ……

**網絡接口層** :

- 差錯檢測技術
- 多路訪問協議（信道複用技術）
- CSMA/CD 協議
- MAC 協議
- 以太網技術
- ……

## 網絡分層的原因

在這篇文章的最後，我想聊聊：“爲什麼網絡要分層？”。

說到分層，我們先從我們平時使用框架開發一個後臺程序來說，我們往往會按照每一層做不同的事情的原則將系統分爲三層（複雜的系統分層會更多）:

1. Repository（數據庫操作）
2. Service（業務操作）
3. Controller（前後端數據交互）

**複雜的系統需要分層，因爲每一層都需要專注於一類事情。網絡分層的原因也是一樣，每一層只專注於做一類事情。**

好了，再來說回：“爲什麼網絡要分層？”。我覺得主要有 3 方面的原因：

1. **各層之間相互獨立**：各層之間相互獨立，各層之間不需要關心其他層是如何實現的，只需要知道自己如何調用下層提供好的功能就可以了（可以簡單理解爲接口調用）**。這個和我們對開發時系統進行分層是一個道理。**
2. **提高了整體靈活性**：每一層都可以使用最適合的技術來實現，你只需要保證你提供的功能以及暴露的接口的規則沒有改變就行了。**這個和我們平時開發系統的時候要求的高內聚、低耦合的原則也是可以對應上的。**
3. **大問題化小**：分層可以將複雜的網絡問題分解爲許多比較小的、界線比較清晰簡單的小問題來處理和解決。這樣使得複雜的計算機網絡系統變得易於設計，實現和標準化。 **這個和我們平時開發的時候，一般會將系統功能分解，然後將複雜的問題分解爲容易理解的更小的問題是相對應的，這些較小的問題具有更好的邊界（目標和接口）定義。**

我想到了計算機世界非常非常有名的一句話，這裏分享一下：

> 計算機科學領域的任何問題都可以通過增加一個間接的中間層來解決，計算機整個體系從上到下都是按照嚴格的層次結構設計的。

## 參考

- TCP/IP model vs OSI model：<https://fiberbit.com.tw/tcpip-model-vs-osi-model/>
- Data Encapsulation and the TCP/IP Protocol Stack：<https://docs.oracle.com/cd/E19683-01/806-4075/ipov-32/index.html>

<!-- @include: @article-footer.snippet.md -->

---
title: 應用層常見協議總結（應用層）
category: 計算機基礎
tag:
  - 計算機網絡
head:
  - - meta
    - name: keywords
      content: 應用層協議,HTTP,WebSocket,DNS,SMTP,FTP,特性,場景
  - - meta
    - name: description
      content: 彙總應用層常見協議的核心概念與典型場景，重點對比 HTTP 與 WebSocket 的通信模型與能力邊界。
---

## HTTP:超文本傳輸協議

**超文本傳輸協議（HTTP，HyperText Transfer Protocol)** 是一種用於傳輸超文本和多媒體內容的協議，主要是爲 Web 瀏覽器與 Web 服務器之間的通信而設計的。當我們使用瀏覽器瀏覽網頁的時候，我們網頁就是通過 HTTP 請求進行加載的。

HTTP 使用客戶端-服務器模型，客戶端向服務器發送 HTTP Request（請求），服務器響應請求並返回 HTTP Response（響應），整個過程如下圖所示。

![](https://oss.javaguide.cn/github/javaguide/450px-HTTP-Header.png)

HTTP 協議基於 TCP 協議，發送 HTTP 請求之前首先要建立 TCP 連接也就是要經歷 3 次握手。目前使用的 HTTP 協議大部分都是 1.1。在 1.1 的協議裏面，默認是開啓了 Keep-Alive 的，這樣的話建立的連接就可以在多次請求中被複用了。

另外， HTTP 協議是“無狀態”的協議，它無法記錄客戶端用戶的狀態，一般我們都是通過 Session 來記錄客戶端用戶的狀態。

## Websocket：全雙工通信協議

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

WebSocket 的工作過程可以分爲以下幾個步驟：

1. 客戶端向服務器發送一個 HTTP 請求，請求頭中包含 `Upgrade: websocket` 和 `Sec-WebSocket-Key` 等字段，表示要求升級協議爲 WebSocket；
2. 服務器收到這個請求後，會進行升級協議的操作，如果支持 WebSocket，它將回復一個 HTTP 101 狀態碼，響應頭中包含 ，`Connection: Upgrade`和 `Sec-WebSocket-Accept: xxx` 等字段、表示成功升級到 WebSocket 協議。
3. 客戶端和服務器之間建立了一個 WebSocket 連接，可以進行雙向的數據傳輸。數據以幀（frames）的形式進行傳送，WebSocket 的每條消息可能會被切分成多個數據幀（最小單位）。發送端會將消息切割成多個幀發送給接收端，接收端接收消息幀，並將關聯的幀重新組裝成完整的消息。
4. 客戶端或服務器可以主動發送一個關閉幀，表示要斷開連接。另一方收到後，也會回覆一個關閉幀，然後雙方關閉 TCP 連接。

另外，建立 WebSocket 連接之後，通過心跳機制來保持 WebSocket 連接的穩定性和活躍性。

## SMTP:簡單郵件傳輸(發送)協議

**簡單郵件傳輸(發送)協議（SMTP，Simple Mail Transfer Protocol）** 基於 TCP 協議，是一種用於發送電子郵件的協議

![SMTP 協議](https://oss.javaguide.cn/github/javaguide/cs-basics/network/what-is-smtp.png)

注意 ⚠️：**接受郵件的協議不是 SMTP 而是 POP3 協議。**

SMTP 協議這塊涉及的內容比較多，下面這兩個問題比較重要：

1. 電子郵件的發送過程
2. 如何判斷郵箱是真正存在的？

**電子郵件的發送過程？**

比如我的郵箱是“<dabai@cszhinan.com>”，我要向“<xiaoma@qq.com>”發送郵件，整個過程可以簡單分爲下面幾步：

1. 通過 **SMTP** 協議，我將我寫好的郵件交給 163 郵箱服務器（郵局）。
2. 163 郵箱服務器發現我發送的郵箱是 qq 郵箱，然後它使用 SMTP 協議將我的郵件轉發到 qq 郵箱服務器。
3. qq 郵箱服務器接收郵件之後就通知郵箱爲“<xiaoma@qq.com>”的用戶來收郵件，然後用戶就通過 **POP3/IMAP** 協議將郵件取出。

**如何判斷郵箱是真正存在的？**

很多場景(比如郵件營銷)下面我們需要判斷我們要發送的郵箱地址是否真的存在，這個時候我們可以利用 SMTP 協議來檢測：

1. 查找郵箱域名對應的 SMTP 服務器地址
2. 嘗試與服務器建立連接
3. 連接成功後嘗試向需要驗證的郵箱發送郵件
4. 根據返回結果判定郵箱地址的真實性

推薦幾個在線郵箱是否有效檢測工具：

1. <https://verify-email.org/>
2. <http://tool.chacuo.net/mailverify>
3. <https://www.emailcamel.com/>

## POP3/IMAP:郵件接收的協議

這兩個協議沒必要多做闡述，只需要瞭解 **POP3 和 IMAP 兩者都是負責郵件接收的協議** 即可（二者也是基於 TCP 協議）。另外，需要注意不要將這兩者和 SMTP 協議搞混淆了。**SMTP 協議只負責郵件的發送，真正負責接收的協議是 POP3/IMAP。**

IMAP 協議是比 POP3 更新的協議，它在功能和性能上都更加強大。IMAP 支持郵件搜索、標記、分類、歸檔等高級功能，而且可以在多個設備之間同步郵件狀態。幾乎所有現代電子郵件客戶端和服務器都支持 IMAP。

## FTP:文件傳輸協議

**FTP 協議** 基於 TCP 協議，是一種用於在計算機之間傳輸文件的協議，可以屏蔽操作系統和文件存儲方式。

FTP 是基於客戶—服務器（C/S）模型而設計的，在客戶端與 FTP 服務器之間建立兩個連接。如果我們要基於 FTP 協議開發一個文件傳輸的軟件的話，首先需要搞清楚 FTP 的原理。關於 FTP 的原理，很多書籍上已經描述的非常詳細了：

> FTP 的獨特的優勢同時也是與其它客戶服務器程序最大的不同點就在於它在兩臺通信的主機之間使用了兩條 TCP 連接（其它客戶服務器應用程序一般只有一條 TCP 連接）：
>
> 1. 控制連接：用於傳送控制信息（命令和響應）
> 2. 數據連接：用於數據傳送；
>
> 這種將命令和數據分開傳送的思想大大提高了 FTP 的效率。

![FTP工作過程](https://oss.javaguide.cn/github/javaguide/cs-basics/network/ftp.png)

注意 ⚠️：FTP 是一種不安全的協議，因爲它在傳輸過程中不會對數據進行加密。因此，FTP 傳輸的文件可能會被竊聽或篡改。建議在傳輸敏感數據時使用更安全的協議，如 SFTP（SSH File Transfer Protocol，一種基於 SSH 協議的安全文件傳輸協議，用於在網絡上安全地傳輸文件）。

## Telnet:遠程登陸協議

**Telnet 協議** 基於 TCP 協議，用於通過一個終端登陸到其他服務器。Telnet 協議的最大缺點之一是所有數據（包括用戶名和密碼）均以明文形式發送，這有潛在的安全風險。這就是爲什麼如今很少使用 Telnet，而是使用一種稱爲 SSH 的非常安全的網絡傳輸協議的主要原因。

![Telnet:遠程登陸協議](https://oss.javaguide.cn/github/javaguide/cs-basics/network/Telnet_is_vulnerable_to_eavesdropping-2.png)

## SSH:安全的網絡傳輸協議

**SSH（Secure Shell）** 基於 TCP 協議，通過加密和認證機制實現安全的訪問和文件傳輸等業務。

SSH 的經典用途是登錄到遠程電腦中執行命令。除此之外，SSH 也支持隧道協議、端口映射和 X11 連接（允許用戶在本地運行遠程服務器上的圖形應用程序）。藉助 SFTP（SSH File Transfer Protocol） 或 SCP（Secure Copy Protocol） 協議，SSH 還可以安全傳輸文件。

SSH 使用客戶端-服務器模型，默認端口是 22。SSH 是一個守護進程，負責實時監聽客戶端請求，並進行處理。大多數現代操作系統都提供了 SSH。

如下圖所示，SSH Client（SSH 客戶端）和 SSH Server（SSH 服務器）通過公鑰交換生成共享的對稱加密密鑰，用於後續的加密通信。

![SSH:安全的網絡傳輸協議](https://oss.javaguide.cn/github/javaguide/cs-basics/network/ssh-client-server.png)

## RTP:實時傳輸協議

RTP（Real-time Transport Protocol，實時傳輸協議）通常基於 UDP 協議，但也支持 TCP 協議。它提供了端到端的實時傳輸數據的功能，但不包含資源預留存、不保證實時傳輸質量，這些功能由 WebRTC 實現。

RTP 協議分爲兩種子協議：

- **RTP（Real-time Transport Protocol，實時傳輸協議）**：傳輸具有實時特性的數據。
- **RTCP（RTP Control Protocol，RTP 控制協議）**：提供實時傳輸過程中的統計信息（如網絡延遲、丟包率等），WebRTC 正是根據這些信息處理丟包

## DNS:域名系統

DNS（Domain Name System，域名管理系統）基於 UDP 協議，用於解決域名和 IP 地址的映射問題。

![DNS:域名系統](https://oss.javaguide.cn/github/javaguide/cs-basics/network/dns-overview.png)

## 參考

- 《計算機網絡自頂向下方法》（第七版）
- RTP 協議介紹:<https://mthli.xyz/rtp-introduction/>

<!-- @include: @article-footer.snippet.md -->

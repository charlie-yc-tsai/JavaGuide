---
title: DNS 域名系統詳解（應用層）
category: 計算機基礎
tag:
  - 計算機網絡
head:
  - - meta
    - name: keywords
      content: DNS,域名解析,遞歸查詢,迭代查詢,緩存,權威DNS,端口53,UDP
  - - meta
    - name: description
      content: 詳解 DNS 的層次結構與解析流程，覆蓋遞歸/迭代、緩存與權威服務器，明確應用層端口與性能優化要點。
---

DNS（Domain Name System）域名管理系統，是當用戶使用瀏覽器訪問網址之後，使用的第一個重要協議。DNS 要解決的是**域名和 IP 地址的映射問題**。

![DNS:域名系統](https://oss.javaguide.cn/github/javaguide/cs-basics/network/dns-overview.png)

在實際使用中，有一種情況下，瀏覽器是可以不必動用 DNS 就可以獲知域名和 IP 地址的映射的。瀏覽器在本地會維護一個`hosts`列表，一般來說瀏覽器要先查看要訪問的域名是否在`hosts`列表中，如果有的話，直接提取對應的 IP 地址記錄，就好了。如果本地`hosts`列表內沒有域名-IP 對應記錄的話，那麼 DNS 就閃亮登場了。

目前 DNS 的設計採用的是分佈式、層次數據庫結構，**DNS 是應用層協議，基於 UDP 協議之上，端口爲 53** 。

![TCP/IP 各層協議概覽](https://oss.javaguide.cn/github/javaguide/cs-basics/network/network-protocol-overview.png)

## DNS 服務器

DNS 服務器自底向上可以依次分爲以下幾個層級(所有 DNS 服務器都屬於以下四個類別之一):

- 根 DNS 服務器。根 DNS 服務器提供 TLD 服務器的 IP 地址。目前世界上只有 13 組根服務器，我國境內目前仍沒有根服務器。
- 頂級域 DNS 服務器（TLD 服務器）。頂級域是指域名的後綴，如`com`、`org`、`net`和`edu`等。國家也有自己的頂級域，如`uk`、`fr`和`ca`。TLD 服務器提供了權威 DNS 服務器的 IP 地址。
- 權威 DNS 服務器。在因特網上具有公共可訪問主機的每個組織機構必須提供公共可訪問的 DNS 記錄，這些記錄將這些主機的名字映射爲 IP 地址。
- 本地 DNS 服務器。每個 ISP（互聯網服務提供商）都有一個自己的本地 DNS 服務器。當主機發出 DNS 請求時，該請求被髮往本地 DNS 服務器，它起着代理的作用，並將該請求轉發到 DNS 層次結構中。嚴格說來，不屬於 DNS 層級結構。

世界上並不是隻有 13 臺根服務器，這是很多人普遍的誤解，網上很多文章也是這麼寫的。實際上，現在根服務器數量遠遠超過這個數量。最初確實是爲 DNS 根服務器分配了 13 個 IP 地址，每個 IP 地址對應一個不同的根 DNS 服務器。然而，由於互聯網的快速發展和增長，這個原始的架構變得不太適應當前的需求。爲了提高 DNS 的可靠性、安全性和性能，目前這 13 個 IP 地址中的每一個都有多個服務器，截止到 2023 年底，所有根服務器之和達到了 600 多臺，未來還會繼續增加。

## DNS 工作流程

以下圖爲例，介紹 DNS 的查詢解析過程。DNS 的查詢解析過程分爲兩種模式：

- **迭代**
- **遞歸**

下圖是實踐中常採用的方式，從請求主機到本地 DNS 服務器的查詢是遞歸的，其餘的查詢時迭代的。

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/DNS-process.png)

現在，主機`cis.poly.edu`想知道`gaia.cs.umass.edu`的 IP 地址。假設主機`cis.poly.edu`的本地 DNS 服務器爲`dns.poly.edu`，並且`gaia.cs.umass.edu`的權威 DNS 服務器爲`dns.cs.umass.edu`。

1. 首先，主機`cis.poly.edu`向本地 DNS 服務器`dns.poly.edu`發送一個 DNS 請求，該查詢報文包含被轉換的域名`gaia.cs.umass.edu`。
2. 本地 DNS 服務器`dns.poly.edu`檢查本機緩存，發現並無記錄，也不知道`gaia.cs.umass.edu`的 IP 地址該在何處，不得不向根服務器發送請求。
3. 根服務器注意到請求報文中含有`edu`頂級域，因此告訴本地 DNS，你可以向`edu`的 TLD DNS 發送請求，因爲目標域名的 IP 地址很可能在那裏。
4. 本地 DNS 獲取到了`edu`的 TLD DNS 服務器地址，向其發送請求，詢問`gaia.cs.umass.edu`的 IP 地址。
5. `edu`的 TLD DNS 服務器仍不清楚請求域名的 IP 地址，但是它注意到該域名有`umass.edu`前綴，因此返回告知本地 DNS，`umass.edu`的權威服務器可能記錄了目標域名的 IP 地址。
6. 這一次，本地 DNS 將請求發送給權威 DNS 服務器`dns.cs.umass.edu`。
7. 終於，由於`gaia.cs.umass.edu`向權威 DNS 服務器備案過，在這裏有它的 IP 地址記錄，權威 DNS 成功地將 IP 地址返回給本地 DNS。
8. 最後，本地 DNS 獲取到了目標域名的 IP 地址，將其返回給請求主機。

除了迭代式查詢，還有一種遞歸式查詢如下圖，具體過程和上述類似，只是順序有所不同。

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/DNS-process2.png)

另外，DNS 的緩存位於本地 DNS 服務器。由於全世界的根服務器甚少，只有 600 多臺，分爲 13 組，且頂級域的數量也在一個可數的範圍內，因此本地 DNS 通常已經緩存了很多 TLD DNS 服務器，所以在實際查找過程中，無需訪問根服務器。根服務器通常是被跳過的，不請求的。這樣可以提高 DNS 查詢的效率和速度，減少對根服務器和 TLD 服務器的負擔。

## DNS 報文格式

DNS 的報文格式如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/DNS-packet.png)

DNS 報文分爲查詢和回答報文，兩種形式的報文結構相同。

- 標識符。16 比特，用於標識該查詢。這個標識符會被複制到對查詢的回答報文中，以便讓客戶用它來匹配發送的請求和接收到的回答。
- 標誌。1 比特的”查詢/回答“標識位，`0`表示查詢報文，`1`表示回答報文；1 比特的”權威的“標誌位（當某 DNS 服務器是所請求名字的權威 DNS 服務器時，且是回答報文，使用”權威的“標誌）；1 比特的”希望遞歸“標誌位，顯式地要求執行遞歸查詢；1 比特的”遞歸可用“標誌位，用於回答報文中，表示 DNS 服務器支持遞歸查詢。
- 問題數、回答 RR 數、權威 RR 數、附加 RR 數。分別指示了後面 4 類數據區域出現的數量。
- 問題區域。包含正在被查詢的主機名字，以及正被詢問的問題類型。
- 回答區域。包含了對最初請求的名字的資源記錄。**在回答報文的回答區域中可以包含多條 RR，因此一個主機名能夠有多個 IP 地址。**
- 權威區域。包含了其他權威服務器的記錄。
- 附加區域。包含了其他有幫助的記錄。

## DNS 記錄

DNS 服務器在響應查詢時，需要查詢自己的數據庫，數據庫中的條目被稱爲 **資源記錄(Resource Record，RR)** 。RR 提供了主機名到 IP 地址的映射。RR 是一個包含了`Name`, `Value`, `Type`, `TTL`四個字段的四元組。

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/20210506174303797.png)

`TTL`是該記錄的生存時間，它決定了資源記錄應當從緩存中刪除的時間。

`Name`和`Value`字段的取值取決於`Type`：

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/20210506170307897.png)

- 如果`Type=A`，則`Name`是主機名信息，`Value` 是該主機名對應的 IP 地址。這樣的 RR 記錄了一條主機名到 IP 地址的映射。
- 如果 `Type=AAAA` （與 `A` 記錄非常相似），唯一的區別是 A 記錄使用的是 IPv4，而 `AAAA` 記錄使用的是 IPv6。
- 如果`Type=CNAME` (Canonical Name Record,真實名稱記錄) ，則`Value`是別名爲`Name`的主機對應的規範主機名。`Value`值纔是規範主機名。`CNAME` 記錄將一個主機名映射到另一個主機名。`CNAME` 記錄用於爲現有的 `A` 記錄創建別名。下文有示例。
- 如果`Type=NS`，則`Name`是個域，而`Value`是個知道如何獲得該域中主機 IP 地址的權威 DNS 服務器的主機名。通常這樣的 RR 是由 TLD 服務器發佈的。
- 如果`Type=MX` ，則`Value`是個別名爲`Name`的郵件服務器的規範主機名。既然有了 `MX` 記錄，那麼郵件服務器可以和其他服務器使用相同的別名。爲了獲得郵件服務器的規範主機名，需要請求 `MX` 記錄；爲了獲得其他服務器的規範主機名，需要請求 `CNAME` 記錄。

`CNAME`記錄總是指向另一則域名，而非 IP 地址。假設有下述 DNS zone：

```plain
NAME                    TYPE   VALUE
--------------------------------------------------
bar.example.com.        CNAME  foo.example.com.
foo.example.com.        A      192.0.2.23
```

當用戶查詢 `bar.example.com` 的時候，DNS Server 實際返回的是 `foo.example.com` 的 IP 地址。

## 參考

- DNS 服務器類型：<https://www.cloudflare.com/zh-cn/learning/dns/dns-server-types/>
- DNS Message Resource Record Field Formats：<http://www.tcpipguide.com/free/t_DNSMessageResourceRecordFieldFormats-2.htm>
- Understanding Different Types of Record in DNS Server：<https://www.mustbegeek.com/understanding-different-types-of-record-in-dns-server/>

<!-- @include: @article-footer.snippet.md -->

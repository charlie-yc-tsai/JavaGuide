---
title: HTTP 1.0 vs HTTP 1.1（應用層）
category: 計算機基礎
tag:
  - 計算機網絡
head:
  - - meta
    - name: keywords
      content: HTTP/1.0,HTTP/1.1,長連接,管道化,緩存,狀態碼,Host,帶寬優化
  - - meta
    - name: description
      content: 細緻對比 HTTP/1.0 與 HTTP/1.1 的協議差異，涵蓋長連接、管道化、緩存與狀態碼增強等關鍵變更與實踐影響。
---

這篇文章會從下面幾個維度來對比 HTTP 1.0 和 HTTP 1.1：

- 響應狀態碼
- 緩存處理
- 連接方式
- Host 頭處理
- 帶寬優化

## 響應狀態碼

HTTP/1.0 僅定義了 16 種狀態碼。HTTP/1.1 中新加入了大量的狀態碼，光是錯誤響應狀態碼就新增了 24 種。比如說，`100 (Continue)`——在請求大資源前的預熱請求，`206 (Partial Content)`——範圍請求的標識碼，`409 (Conflict)`——請求與當前資源的規定衝突，`410 (Gone)`——資源已被永久轉移，而且沒有任何已知的轉發地址。

## 緩存處理

緩存技術通過避免用戶與源服務器的頻繁交互，節約了大量的網絡帶寬，降低了用戶接收信息的延遲。

### HTTP/1.0

HTTP/1.0 提供的緩存機制非常簡單。服務器端使用`Expires`標籤來標誌（時間）一個響應體，在`Expires`標誌時間內的請求，都會獲得該響應體緩存。服務器端在初次返回給客戶端的響應體中，有一個`Last-Modified`標籤，該標籤標記了被請求資源在服務器端的最後一次修改。在請求頭中，使用`If-Modified-Since`標籤，該標籤標誌一個時間，意爲客戶端向服務器進行問詢：“該時間之後，我要請求的資源是否有被修改過？”通常情況下，請求頭中的`If-Modified-Since`的值即爲上一次獲得該資源時，響應體中的`Last-Modified`的值。

如果服務器接收到了請求頭，並判斷`If-Modified-Since`時間後，資源確實沒有修改過，則返回給客戶端一個`304 not modified`響應頭，表示”緩衝可用，你從瀏覽器裏拿吧！”。

如果服務器判斷`If-Modified-Since`時間後，資源被修改過，則返回給客戶端一個`200 OK`的響應體，並附帶全新的資源內容，表示”你要的我已經改過的，給你一份新的”。

![HTTP1.0cache1](./images/http-vs-https/HTTP1.0cache1.png)

![HTTP1.0cache2](./images/http-vs-https/HTTP1.0cache2.png)

### HTTP/1.1

HTTP/1.1 的緩存機制在 HTTP/1.0 的基礎上，大大增加了靈活性和擴展性。基本工作原理和 HTTP/1.0 保持不變，而是增加了更多細緻的特性。其中，請求頭中最常見的特性就是`Cache-Control`，詳見 MDN Web 文檔 [Cache-Control](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Headers/Cache-Control).

## 連接方式

**HTTP/1.0 默認使用短連接** ，也就是說，客戶端和服務器每進行一次 HTTP 操作，就建立一次連接，任務結束就中斷連接。當客戶端瀏覽器訪問的某個 HTML 或其他類型的 Web 頁中包含有其他的 Web 資源（如 JavaScript 文件、圖像文件、CSS 文件等），每遇到這樣一個 Web 資源，瀏覽器就會重新建立一個 TCP 連接，這樣就會導致有大量的“握手報文”和“揮手報文”佔用了帶寬。

**爲了解決 HTTP/1.0 存在的資源浪費的問題， HTTP/1.1 優化爲默認長連接模式 。** 採用長連接模式的請求報文會通知服務端：“我向你請求連接，並且連接成功建立後，請不要關閉”。因此，該 TCP 連接將持續打開，爲後續的客戶端-服務端的數據交互服務。也就是說在使用長連接的情況下，當一個網頁打開完成後，客戶端和服務器之間用於傳輸 HTTP 數據的 TCP 連接不會關閉，客戶端再次訪問這個服務器時，會繼續使用這一條已經建立的連接。

如果 TCP 連接一直保持的話也是對資源的浪費，因此，一些服務器軟件（如 Apache）還會支持超時時間的時間。在超時時間之內沒有新的請求達到，TCP 連接纔會被關閉。

有必要說明的是，HTTP/1.0 仍提供了長連接選項，即在請求頭中加入`Connection: Keep-alive`。同樣的，在 HTTP/1.1 中，如果不希望使用長連接選項，也可以在請求頭中加入`Connection: close`，這樣會通知服務器端：“我不需要長連接，連接成功後即可關閉”。

**HTTP 協議的長連接和短連接，實質上是 TCP 協議的長連接和短連接。**

**實現長連接需要客戶端和服務端都支持長連接。**

## Host 頭處理

域名系統（DNS）允許多個主機名綁定到同一個 IP 地址上，但是 HTTP/1.0 並沒有考慮這個問題，假設我們有一個資源 URL 是<http://example1.org/home.html，HTTP/1.0> 的請求報文中，將會請求的是`GET /home.html HTTP/1.0`.也就是不會加入主機名。這樣的報文送到服務器端，服務器是理解不了客戶端想請求的真正網址。

因此，HTTP/1.1 在請求頭中加入了`Host`字段。加入`Host`字段的報文頭部將會是:

```plain
GET /home.html HTTP/1.1
Host: example1.org
```

這樣，服務器端就可以確定客戶端想要請求的真正的網址了。

## 帶寬優化

### 範圍請求

HTTP/1.1 引入了範圍請求（range request）機制，以避免帶寬的浪費。當客戶端想請求一個文件的一部分，或者需要繼續下載一個已經下載了部分但被終止的文件，HTTP/1.1 可以在請求中加入`Range`頭部，以請求（並只能請求字節型數據）數據的一部分。服務器端可以忽略`Range`頭部，也可以返回若干`Range`響應。

`206 (Partial Content)` 狀態碼的主要作用是確保客戶端和代理服務器能正確識別部分內容響應，避免將其誤認爲完整資源並錯誤地緩存。這對於正確處理範圍請求和緩存管理非常重要。

一個典型的 HTTP/1.1 範圍請求示例：

```bash
# 獲取一個文件的前 1024 個字節
GET /z4d4kWk.jpg HTTP/1.1
Host: i.imgur.com
Range: bytes=0-1023
```

`206 Partial Content` 響應：

```bash

HTTP/1.1 206 Partial Content
Content-Range: bytes 0-1023/146515
Content-Length: 1024
…
（二進制內容）
```

簡單解釋一下 HTTP 範圍響應頭部中的字段：

- **`Content-Range` 頭部**：指示返回數據在整個資源中的位置，包括起始和結束字節以及資源的總長度。例如，`Content-Range: bytes 0-1023/146515` 表示服務器端返回了第 0 到 1023 字節的數據（共 1024 字節），而整個資源的總長度是 146,515 字節。
- **`Content-Length` 頭部**：指示此次響應中實際傳輸的字節數。例如，`Content-Length: 1024` 表示服務器端傳輸了 1024 字節的數據。

`Range` 請求頭不僅可以請求單個字節範圍，還可以一次性請求多個範圍。這種方式被稱爲“多重範圍請求”（multiple range requests）。

客戶端想要獲取資源的第 0 到 499 字節以及第 1000 到 1499 字節：

```bash
GET /path/to/resource HTTP/1.1
Host: example.com
Range: bytes=0-499,1000-1499
```

服務器端返回多個字節範圍，每個範圍的內容以分隔符分開：

```bash
HTTP/1.1 206 Partial Content
Content-Type: multipart/byteranges; boundary=3d6b6a416f9b5
Content-Length: 376

--3d6b6a416f9b5
Content-Type: application/octet-stream
Content-Range: bytes 0-99/2000

(第 0 到 99 字節的數據塊)

--3d6b6a416f9b5
Content-Type: application/octet-stream
Content-Range: bytes 500-599/2000

(第 500 到 599 字節的數據塊)

--3d6b6a416f9b5
Content-Type: application/octet-stream
Content-Range: bytes 1000-1099/2000

(第 1000 到 1099 字節的數據塊)

--3d6b6a416f9b5--
```

### 狀態碼 100

HTTP/1.1 中新加入了狀態碼`100`。該狀態碼的使用場景爲，存在某些較大的文件請求，服務器可能不願意響應這種請求，此時狀態碼`100`可以作爲指示請求是否會被正常響應，過程如下圖：

![HTTP1.1continue1](./images/http-vs-https/HTTP1.1continue1.png)

![HTTP1.1continue2](./images/http-vs-https/HTTP1.1continue2.png)

然而在 HTTP/1.0 中，並沒有`100 (Continue)`狀態碼，要想觸發這一機制，可以發送一個`Expect`頭部，其中包含一個`100-continue`的值。

### 壓縮

許多格式的數據在傳輸時都會做預壓縮處理。數據的壓縮可以大幅優化帶寬的利用。然而，HTTP/1.0 對數據壓縮的選項提供的不多，不支持壓縮細節的選擇，也無法區分端到端（end-to-end）壓縮或者是逐跳（hop-by-hop）壓縮。

HTTP/1.1 則對內容編碼（content-codings）和傳輸編碼（transfer-codings）做了區分。內容編碼總是端到端的，傳輸編碼總是逐跳的。

HTTP/1.0 包含了`Content-Encoding`頭部，對消息進行端到端編碼。HTTP/1.1 加入了`Transfer-Encoding`頭部，可以對消息進行逐跳傳輸編碼。HTTP/1.1 還加入了`Accept-Encoding`頭部，是客戶端用來指示他能處理什麼樣的內容編碼。

## 總結

1. **連接方式** : HTTP 1.0 爲短連接，HTTP 1.1 支持長連接。
1. **狀態響應碼** : HTTP/1.1 中新加入了大量的狀態碼，光是錯誤響應狀態碼就新增了 24 種。比如說，`100 (Continue)`——在請求大資源前的預熱請求，`206 (Partial Content)`——範圍請求的標識碼，`409 (Conflict)`——請求與當前資源的規定衝突，`410 (Gone)`——資源已被永久轉移，而且沒有任何已知的轉發地址。
1. **緩存處理** : 在 HTTP1.0 中主要使用 header 裏的 If-Modified-Since,Expires 來做爲緩存判斷的標準，HTTP1.1 則引入了更多的緩存控制策略例如 Entity tag，If-Unmodified-Since, If-Match, If-None-Match 等更多可供選擇的緩存頭來控制緩存策略。
1. **帶寬優化及網絡連接的使用** :HTTP1.0 中，存在一些浪費帶寬的現象，例如客戶端只是需要某個對象的一部分，而服務器卻將整個對象送過來了，並且不支持斷點續傳功能，HTTP1.1 則在請求頭引入了 range 頭域，它允許只請求資源的某個部分，即返回碼是 206（Partial Content），這樣就方便了開發者自由的選擇以便於充分利用帶寬和連接。
1. **Host 頭處理** : HTTP/1.1 在請求頭中加入了`Host`字段。

## 參考資料

[Key differences between HTTP/1.0 and HTTP/1.1](http://www.ra.ethz.ch/cdstore/www8/data/2136/pdf/pd1.pdf)

<!-- @include: @article-footer.snippet.md -->

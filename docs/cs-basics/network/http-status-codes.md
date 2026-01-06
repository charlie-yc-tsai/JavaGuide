---
title: HTTP 常見狀態碼總結（應用層）
category: 計算機基礎
tag:
  - 計算機網絡
head:
  - - meta
    - name: keywords
      content: HTTP 狀態碼,2xx,3xx,4xx,5xx,重定向,錯誤碼,201 Created,204 No Content
  - - meta
    - name: description
      content: 彙總常見 HTTP 狀態碼含義與使用場景，強調 201/204 等易混淆點，提升接口設計與調試效率。
---

HTTP 狀態碼用於描述 HTTP 請求的結果，比如 2xx 就代表請求被成功處理。

![常見 HTTP 狀態碼](https://oss.javaguide.cn/github/javaguide/cs-basics/network/http-status-code.png)

### 1xx Informational（信息性狀態碼）

相比於其他類別狀態碼來說，1xx 你平時你大概率不會碰到，所以這裏直接跳過。

### 2xx Success（成功狀態碼）

- **200 OK**：請求被成功處理。例如，發送一個查詢用戶數據的 HTTP 請求到服務端，服務端正確返回了用戶數據。這個是我們平時最常見的一個 HTTP 狀態碼。
- **201 Created**：請求被成功處理並且在服務端創建了~~一個新的資源~~。例如，通過 POST 請求創建一個新的用戶。
- **202 Accepted**：服務端已經接收到了請求，但是還未處理。例如，發送一個需要服務端花費較長時間處理的請求（如報告生成、Excel 導出），服務端接收了請求但尚未處理完畢。
- **204 No Content**：服務端已經成功處理了請求，但是沒有返回任何內容。例如，發送請求刪除一個用戶，服務器成功處理了刪除操作但沒有返回任何內容。

🐛 修正（參見：[issue#2458](https://github.com/Snailclimb/JavaGuide/issues/2458)）：201 Created 狀態碼更準確點來說是創建一個或多個新的資源，可以參考：<https://httpwg.org/specs/rfc9110.html#status.201>。

![](https://oss.javaguide.cn/github/javaguide/cs-basics/network/rfc9110-201-created.png)

這裏格外提一下 204 狀態碼，平時學習/工作中見到的次數並不多。

[HTTP RFC 2616 對 204 狀態碼的描述](https://tools.ietf.org/html/rfc2616#section-10.2.5)如下：

> The server has fulfilled the request but does not need to return an
> entity-body, and might want to return updated metainformation. The
> response MAY include new or updated metainformation in the form of
> entity-headers, which if present SHOULD be associated with the
> requested variant.
>
> If the client is a user agent, it SHOULD NOT change its document view
> from that which caused the request to be sent. This response is
> primarily intended to allow input for actions to take place without
> causing a change to the user agent's active document view, although
> any new or updated metainformation SHOULD be applied to the document
> currently in the user agent's active view.
>
> The 204 response MUST NOT include a message-body, and thus is always
> terminated by the first empty line after the header fields.

簡單來說，204 狀態碼描述的是我們向服務端發送 HTTP 請求之後，只關注處理結果是否成功的場景。也就是說我們需要的就是一個結果：true/false。

舉個例子：你要追一個女孩子，你問女孩子：“我能追你嗎？”，女孩子回答：“好！”。我們把這個女孩子當做是服務端就很好理解 204 狀態碼了。

### 3xx Redirection（重定向狀態碼）

- **301 Moved Permanently**：資源被永久重定向了。比如你的網站的網址更換了。
- **302 Found**：資源被臨時重定向了。比如你的網站的某些資源被暫時轉移到另外一個網址。

### 4xx Client Error（客戶端錯誤狀態碼）

- **400 Bad Request**：發送的 HTTP 請求存在問題。比如請求參數不合法、請求方法錯誤。
- **401 Unauthorized**：未認證卻請求需要認證之後才能訪問的資源。
- **403 Forbidden**：直接拒絕 HTTP 請求，不處理。一般用來針對非法請求。
- **404 Not Found**：你請求的資源未在服務端找到。比如你請求某個用戶的信息，服務端並沒有找到指定的用戶。
- **409 Conflict**：表示請求的資源與服務端當前的狀態存在衝突，請求無法被處理。

### 5xx Server Error（服務端錯誤狀態碼）

- **500 Internal Server Error**：服務端出問題了（通常是服務端出 Bug 了）。比如你服務端處理請求的時候突然拋出異常，但是異常並未在服務端被正確處理。
- **502 Bad Gateway**：我們的網關將請求轉發到服務端，但是服務端返回的卻是一個錯誤的響應。

### 參考

- <https://www.restapitutorial.com/httpstatuscodes.html>
- <https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status>
- <https://en.wikipedia.org/wiki/List_of_HTTP_status_codes>
- <https://segmentfault.com/a/1190000018264501>

<!-- @include: @article-footer.snippet.md -->

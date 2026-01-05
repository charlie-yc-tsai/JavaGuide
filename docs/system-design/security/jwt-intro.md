---
title: JWT 基礎概念詳解
category: 系統設計
tag:
  - 安全
---

<!-- @include: @article-header.snippet.md -->

## 什麼是 JWT?

JWT （JSON Web Token） 是目前最流行的跨域認證解決方案，是一種基於 Token 的認證授權機制。 從 JWT 的全稱可以看出，JWT 本身也是 Token，一種規範化之後的 JSON 結構的 Token。

JWT 自身包含了身份驗證所需要的所有信息，因此，我們的服務器不需要存儲 Session 信息。這顯然增加了系統的可用性和伸縮性，大大減輕了服務端的壓力。

可以看出，**JWT 更符合設計 RESTful API 時的「Stateless（無狀態）」原則** 。

並且， 使用 JWT 認證可以有效避免 CSRF 攻擊，因爲 JWT 一般是存在在 localStorage 中，使用 JWT 進行身份驗證的過程中是不會涉及到 Cookie 的。

我在 [JWT 優缺點分析](./advantages-and-disadvantages-of-jwt.md)這篇文章中有詳細介紹到使用 JWT 做身份認證的優勢和劣勢。

下面是 [RFC 7519](https://tools.ietf.org/html/rfc7519) 對 JWT 做的較爲正式的定義。

> JSON Web Token (JWT) is a compact, URL-safe means of representing claims to be transferred between two parties. The claims in a JWT are encoded as a JSON object that is used as the payload of a JSON Web Signature (JWS) structure or as the plaintext of a JSON Web Encryption (JWE) structure, enabling the claims to be digitally signed or integrity protected with a Message Authentication Code (MAC) and/or encrypted. ——[JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519)

## JWT 由哪些部分組成？

![JWT 組成](https://oss.javaguide.cn/javaguide/system-design/jwt/jwt-composition.png)

JWT 本質上就是一組字串，通過（`.`）切分成三個爲 Base64 編碼的部分：

- **Header（頭部）** : 描述 JWT 的元數據，定義了生成簽名的算法以及 `Token` 的類型。Header 被 Base64Url 編碼後成爲 JWT 的第一部分。
- **Payload（載荷）** : 用來存放實際需要傳遞的數據，包含聲明（Claims），如`sub`（subject，主題）、`jti`（JWT ID）。Payload 被 Base64Url 編碼後成爲 JWT 的第二部分。
- **Signature（簽名）**：服務器通過 Payload、Header 和一個密鑰(Secret)使用 Header 裏面指定的簽名算法（默認是 HMAC SHA256）生成。生成的簽名會成爲 JWT 的第三部分。

JWT 通常是這樣的：`xxxxx.yyyyy.zzzzz`。

示例：

```plain
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

你可以在 [jwt.io](https://jwt.io/) 這個網站上對其 JWT 進行解碼，解碼之後得到的就是 Header、Payload、Signature 這三部分。

Header 和 Payload 都是 JSON 格式的數據，Signature 由 Payload、Header 和 Secret(密鑰)通過特定的計算公式和加密算法得到。

![](https://oss.javaguide.cn/javaguide/system-design/jwt/jwt.io.png)

### Header

Header 通常由兩部分組成：

- `typ`（Type）：令牌類型，也就是 JWT。
- `alg`（Algorithm）：簽名算法，比如 HS256。

示例：

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

JSON 形式的 Header 被轉換成 Base64 編碼，成爲 JWT 的第一部分。

### Payload

Payload 也是 JSON 格式數據，其中包含了 Claims(聲明，包含 JWT 的相關信息)。

Claims 分爲三種類型：

- **Registered Claims（註冊聲明）**：預定義的一些聲明，建議使用，但不是強制性的。
- **Public Claims（公有聲明）**：JWT 簽發方可以自定義的聲明，但是爲了避免衝突，應該在 [IANA JSON Web Token Registry](https://www.iana.org/assignments/jwt/jwt.xhtml) 中定義它們。
- **Private Claims（私有聲明）**：JWT 簽發方因爲項目需要而自定義的聲明，更符合實際項目場景使用。

下面是一些常見的註冊聲明：

- `iss`（issuer）：JWT 簽發方。
- `iat`（issued at time）：JWT 簽發時間。
- `sub`（subject）：JWT 主題。
- `aud`（audience）：JWT 接收方。
- `exp`（expiration time）：JWT 的過期時間。
- `nbf`（not before time）：JWT 生效時間，早於該定義的時間的 JWT 不能被接受處理。
- `jti`（JWT ID）：JWT 唯一標識。

示例：

```json
{
  "uid": "ff1212f5-d8d1-4496-bf41-d2dda73de19a",
  "sub": "1234567890",
  "name": "John Doe",
  "exp": 15323232,
  "iat": 1516239022,
  "scope": ["admin", "user"]
}
```

Payload 部分默認是不加密的，**一定不要將隱私信息存放在 Payload 當中！！！**

JSON 形式的 Payload 被轉換成 Base64 編碼，成爲 JWT 的第二部分。

### Signature

Signature 部分是對前兩部分的簽名，作用是防止 JWT（主要是 payload） 被篡改。

這個簽名的生成需要用到：

- Header + Payload。
- 存放在服務端的密鑰(一定不要泄露出去)。
- 簽名算法。

簽名的計算公式如下：

```plain
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```

算出簽名以後，把 Header、Payload、Signature 三個部分拼成一個字符串，每個部分之間用"點"（`.`）分隔，這個字符串就是 JWT 。

## 如何基於 JWT 進行身份驗證？

在基於 JWT 進行身份驗證的應用程序中，服務器通過 Payload、Header 和 Secret(密鑰)創建 JWT 並將 JWT 發送給客戶端。客戶端接收到 JWT 之後，會將其保存在 Cookie 或者 localStorage 裏面，以後客戶端發出的所有請求都會攜帶這個令牌。

![ JWT 身份驗證示意圖](https://oss.javaguide.cn/github/javaguide/system-design/jwt/jwt-authentication%20process.png)

簡化後的步驟如下：

1. 用戶向服務器發送用戶名、密碼以及驗證碼用於登陸系統；
2. 如果用戶用戶名、密碼以及驗證碼校驗正確的話，服務端會返回已經簽名的 Token，也就是 JWT；
3. 客戶端收到 Token 後自己保存起來（比如瀏覽器的 `localStorage` ）；
4. 用戶以後每次向後端發請求都在 Header 中帶上這個 JWT ；
5. 服務端檢查 JWT 並從中獲取用戶相關信息。

兩點建議：

1. 建議將 JWT 存放在 localStorage 中，放在 Cookie 中會有 CSRF 風險。
2. 請求服務端並攜帶 JWT 的常見做法是將其放在 HTTP Header 的 `Authorization` 字段中（`Authorization: Bearer Token`）。

**[spring-security-jwt-guide](https://github.com/Snailclimb/spring-security-jwt-guide)** 就是一個基於 JWT 來做身份認證的簡單案例，感興趣的可以看看。

## 如何防止 JWT 被篡改？

有了簽名之後，即使 JWT 被泄露或者截獲，黑客也沒辦法同時篡改 Signature、Header、Payload。

這是爲什麼呢？因爲服務端拿到 JWT 之後，會解析出其中包含的 Header、Payload 以及 Signature 。服務端會根據 Header、Payload、密鑰再次生成一個 Signature。拿新生成的 Signature 和 JWT 中的 Signature 作對比，如果一樣就說明 Header 和 Payload 沒有被修改。

不過，如果服務端的祕鑰也被泄露的話，黑客就可以同時篡改 Signature、Header、Payload 了。黑客直接修改了 Header 和 Payload 之後，再重新生成一個 Signature 就可以了。

**密鑰一定保管好，一定不要泄露出去。JWT 安全的核心在於簽名，簽名安全的核心在密鑰。**

## 如何加強 JWT 的安全性？

1. 使用安全係數高的加密算法。
2. 使用成熟的開源庫，沒必要造輪子。
3. JWT 存放在 localStorage 中而不是 Cookie 中，避免 CSRF 風險。
4. 一定不要將隱私信息存放在 Payload 當中。
5. 密鑰一定保管好，一定不要泄露出去。JWT 安全的核心在於簽名，簽名安全的核心在密鑰。
6. Payload 要加入 `exp` （JWT 的過期時間），永久有效的 JWT 不合理。並且，JWT 的過期時間不宜過長。
7. ……

<!-- @include: @article-footer.snippet.md -->

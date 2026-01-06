---
title: 認證授權基礎概念詳解
category: 系統設計
tag:
  - 安全
---

## 認證 (Authentication) 和授權 (Authorization)的區別是什麼？

這是一個絕大多數人都會混淆的問題。首先先從讀音上來認識這兩個名詞，很多人都會把它倆的讀音搞混，所以我建議你先先去查一查這兩個單詞到底該怎麼讀，他們的具體含義是什麼。

說簡單點就是：

- **認證 (Authentication)：** 你是誰。
- **授權 (Authorization)：** 你有權限幹什麼。

稍微正式點（囉嗦點）的說法就是：

- **Authentication（認證）** 是驗證您的身份的憑據（例如用戶名/用戶 ID 和密碼），通過這個憑據，系統得以知道你就是你，也就是說系統存在你這個用戶。所以，Authentication 被稱爲身份/用戶驗證。
- **Authorization（授權）** 發生在 **Authentication（認證）** 之後。授權嘛，光看意思大家應該就明白，它主要掌管我們訪問系統的權限。比如有些特定資源只能具有特定權限的人才能訪問比如 admin，有些對系統資源操作比如刪除、添加、更新只能特定人才具有。

認證：

![認證登錄](https://oss.javaguide.cn/github/javaguide/system-design/security/authentication-login.png)

授權：

![沒有權限](https://oss.javaguide.cn/github/javaguide/system-design/security/20210604161032412.png)

這兩個一般在我們的系統中被結合在一起使用，目的就是爲了保護我們系統的安全性。

## RBAC 模型瞭解嗎？

系統權限控制最常採用的訪問控制模型就是 **RBAC 模型** 。

**什麼是 RBAC 呢？** RBAC 即基於角色的權限訪問控制（Role-Based Access Control）。這是一種通過角色關聯權限，角色同時又關聯用戶的授權的方式。

簡單地說：一個用戶可以擁有若干角色，每一個角色又可以被分配若干權限，這樣就構造成“用戶-角色-權限” 的授權模型。在這種模型中，用戶與角色、角色與權限之間構成了多對多的關係。

![RBAC 權限模型示意圖](https://oss.javaguide.cn/github/javaguide/system-design/security/design-of-authority-system/rbac.png)

在 RBAC 權限模型中，權限與角色相關聯，用戶通過成爲包含特定角色的成員而得到這些角色的權限，這就極大地簡化了權限的管理。

爲了實現 RBAC 權限模型，數據庫表的常見設計如下（一共 5 張表，2 張用戶建立表之間的聯繫）：

![](https://oss.javaguide.cn/2020-11/%E6%95%B0%E6%8D%AE%E5%BA%93%E8%AE%BE%E8%AE%A1-%E6%9D%83%E9%99%90.png)

通過這個權限模型，我們可以創建不同的角色併爲不同的角色分配不同的權限範圍（菜單）。

![](https://oss.javaguide.cn/github/javaguide/books%E6%9D%83%E9%99%90%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9D%97.png)

通常來說，如果系統對於權限控制要求比較嚴格的話，一般都會選擇使用 RBAC 模型來做權限控制。

## 什麼是 Cookie ? Cookie 的作用是什麼?

![](https://oss.javaguide.cn/github/javaguide/system-design/security/cookie-sessionId.png)

`Cookie` 和 `Session` 都是用來跟蹤瀏覽器用戶身份的會話方式，但是兩者的應用場景不太一樣。

維基百科是這樣定義 `Cookie` 的：

> `Cookies` 是某些網站爲了辨別用戶身份而儲存在用戶本地終端上的數據（通常經過加密）。

簡單來說：**`Cookie` 存放在客戶端，一般用來保存用戶信息**。

下面是 `Cookie` 的一些應用案例：

1. 我們在 `Cookie` 中保存已經登錄過的用戶信息，下次訪問網站的時候頁面可以自動幫你登錄的一些基本信息給填了。除此之外，`Cookie` 還能保存用戶首選項，主題和其他設置信息。
2. 使用 `Cookie` 保存 `SessionId` 或者 `Token` ，向後端發送請求的時候帶上 `Cookie`，這樣後端就能取到 `Session` 或者 `Token` 了。這樣就能記錄用戶當前的狀態了，因爲 HTTP 協議是無狀態的。
3. `Cookie` 還可以用來記錄和分析用戶行爲。舉個簡單的例子你在網上購物的時候，因爲 HTTP 協議是沒有狀態的，如果服務器想要獲取你在某個頁面的停留狀態或者看了哪些商品，一種常用的實現方式就是將這些信息存放在 `Cookie`
4. ……

## 如何在項目中使用 Cookie 呢？

我這裏以 Spring Boot 項目爲例。

**1)設置 `Cookie` 返回給客戶端**

```java
@GetMapping("/change-username")
public String setCookie(HttpServletResponse response) {
    // 創建一個 cookie
    Cookie cookie = new Cookie("username", "Jovan");
    //設置 cookie過期時間
    cookie.setMaxAge(7 * 24 * 60 * 60); // expires in 7 days
    //添加到 response 中
    response.addCookie(cookie);

    return "Username is changed!";
}
```

**2) 使用 Spring 框架提供的 `@CookieValue` 註解獲取特定的 cookie 的值**

```java
@GetMapping("/")
public String readCookie(@CookieValue(value = "username", defaultValue = "Atta") String username) {
    return "Hey! My username is " + username;
}
```

**3) 讀取所有的 `Cookie` 值**

```java
@GetMapping("/all-cookies")
public String readAllCookies(HttpServletRequest request) {

    Cookie[] cookies = request.getCookies();
    if (cookies != null) {
        return Arrays.stream(cookies)
                .map(c -> c.getName() + "=" + c.getValue()).collect(Collectors.joining(", "));
    }

    return "No cookies";
}
```

更多關於如何在 Spring Boot 中使用 `Cookie` 的內容可以查看這篇文章：[How to use cookies in Spring Boot](https://attacomsian.com/blog/cookies-spring-boot) 。

## Cookie 和 Session 有什麼區別？

**`Session` 的主要作用就是通過服務端記錄用戶的狀態。** 典型的場景是購物車，當你要添加商品到購物車的時候，系統不知道是哪個用戶操作的，因爲 HTTP 協議是無狀態的。服務端給特定的用戶創建特定的 `Session` 之後就可以標識這個用戶並且跟蹤這個用戶了。

`Cookie` 數據保存在客戶端(瀏覽器端)，`Session` 數據保存在服務器端。相對來說 `Session` 安全性更高。如果使用 `Cookie` 的一些敏感信息不要寫入 `Cookie` 中，最好能將 `Cookie` 信息加密然後使用到的時候再去服務器端解密。

**那麼，如何使用 `Session` 進行身份驗證？**

## 如何使用 Session-Cookie 方案進行身份驗證？

很多時候我們都是通過 `SessionID` 來實現特定的用戶，`SessionID` 一般會選擇存放在 Redis 中。舉個例子：

1. 用戶成功登陸系統，然後返回給客戶端具有 `SessionID` 的 `Cookie` 。
2. 當用戶向後端發起請求的時候會把 `SessionID` 帶上，這樣後端就知道你的身份狀態了。

關於這種認證方式更詳細的過程如下：

![](https://oss.javaguide.cn/github/javaguide/system-design/security/session-cookie-authentication-process.png)

1. 用戶向服務器發送用戶名、密碼、驗證碼用於登陸系統。
2. 服務器驗證通過後，會爲這個用戶創建一個專屬的 Session 對象（可以理解爲服務器上的一塊內存，存放該用戶的狀態數據，如購物車、登錄信息等）存儲起來，並給這個 Session 分配一個唯一的 `SessionID`。
3. 服務器通過 HTTP 響應頭中的 `Set-Cookie` 指令，把這個 `SessionID` 發送給用戶的瀏覽器。
4. 瀏覽器接收到 `SessionID` 後，會將其以 Cookie 的形式保存在本地。當用戶保持登錄狀態時，每次向該服務器發請求，瀏覽器都會自動帶上這個存有 `SessionID` 的 Cookie。
5. 服務器收到請求後，從 Cookie 中拿出 `SessionID`，就能找到之前保存的那個 Session 對象，從而知道這是哪個用戶以及他之前的狀態了。

使用 Session 的時候需要注意下面幾個點：

- **客戶端 Cookie 支持**：依賴 Session 的核心功能要確保用戶瀏覽器開啓了 Cookie。
- **Session 過期管理**：合理設置 Session 的過期時間，平衡安全性和用戶體驗。
- **Session ID 安全**：爲包含 `SessionID` 的 Cookie 設置 `HttpOnly` 標誌可以防止客戶端腳本（如 JavaScript）竊取，設置 Secure 標誌可以保證 `SessionID` 只在 HTTPS 連接下傳輸，增加安全性。

另外，Spring Session 提供了一種跨多個應用程序或實例管理用戶會話信息的機制。如果想詳細瞭解可以查看下面幾篇很不錯的文章：

- [Getting Started with Spring Session](https://codeboje.de/spring-Session-tutorial/)
- [Guide to Spring Session](https://www.baeldung.com/spring-Session)
- [Sticky Sessions with Spring Session & Redis](https://medium.com/@gvnix/sticky-Sessions-with-spring-Session-redis-bdc6f7438cc3)

## 多服務器節點下 Session-Cookie 方案如何做？

Session-Cookie 方案在單體環境是一個非常好的身份認證方案。但是，當服務器水平拓展成多節點時，Session-Cookie 方案就要面臨挑戰了。

舉個例子：假如我們部署了兩份相同的服務 A，B，用戶第一次登陸的時候 ，Nginx 通過負載均衡機制將用戶請求轉發到 A 服務器，此時用戶的 Session 信息保存在 A 服務器。結果，用戶第二次訪問的時候 Nginx 將請求路由到 B 服務器，由於 B 服務器沒有保存 用戶的 Session 信息，導致用戶需要重新進行登陸。

**我們應該如何避免上面這種情況的出現呢？**

有幾個方案可供大家參考：

1. 某個用戶的所有請求都通過特性的哈希策略分配給同一個服務器處理。這樣的話，每個服務器都保存了一部分用戶的 Session 信息。服務器宕機，其保存的所有 Session 信息就完全丟失了。
2. 每一個服務器保存的 Session 信息都是互相同步的，也就是說每一個服務器都保存了全量的 Session 信息。每當一個服務器的 Session 信息發生變化，我們就將其同步到其他服務器。這種方案成本太大，並且，節點越多時，同步成本也越高。
3. 單獨使用一個所有服務器都能訪問到的數據節點（比如緩存）來存放 Session 信息。爲了保證高可用，數據節點儘量要避免是單點。
4. Spring Session 是一個用於在多個服務器之間管理會話的項目。它可以與多種後端存儲（如 Redis、MongoDB 等）集成，從而實現分佈式會話管理。通過 Spring Session，可以將會話數據存儲在共享的外部存儲中，以實現跨服務器的會話同步和共享。

## 如果沒有 Cookie 的話 Session 還能用嗎？

這是一道經典的面試題！

一般是通過 `Cookie` 來保存 `SessionID` ，假如你使用了 `Cookie` 保存 `SessionID` 的方案的話， 如果客戶端禁用了 `Cookie`，那麼 `Session` 就無法正常工作。

但是，並不是沒有 `Cookie` 之後就不能用 `Session` 了，比如你可以將 `SessionID` 放在請求的 `url` 裏面`https://javaguide.cn/?Session_id=xxx` 。這種方案的話可行，但是安全性和用戶體驗感降低。當然，爲了安全你也可以對 `SessionID` 進行一次加密之後再傳入後端。

## 爲什麼 Cookie 無法防止 CSRF 攻擊，而 Token 可以？

**CSRF(Cross Site Request Forgery)** 一般被翻譯爲 **跨站請求僞造** 。那麼什麼是 **跨站請求僞造** 呢？說簡單點，就是用你的身份去發送一些對你不友好的請求。舉個簡單的例子：

小壯登錄了某網上銀行，他來到了網上銀行的帖子區，看到一個帖子下面有一個鏈接寫着“科學理財，年盈利率過萬”，小壯好奇的點開了這個鏈接，結果發現自己的賬戶少了 10000 元。這是這麼回事呢？原來黑客在鏈接中藏了一個請求，這個請求直接利用小壯的身份給銀行發送了一個轉賬請求,也就是通過你的 Cookie 向銀行發出請求。

```html
<a src=http://www.mybank.com/Transfer?bankId=11&money=10000>科學理財，年盈利率過萬</>
```

上面也提到過，進行 `Session` 認證的時候，我們一般使用 `Cookie` 來存儲 `SessionId`,當我們登陸後後端生成一個 `SessionId` 放在 Cookie 中返回給客戶端，服務端通過 Redis 或者其他存儲工具記錄保存着這個 `SessionId`，客戶端登錄以後每次請求都會帶上這個 `SessionId`，服務端通過這個 `SessionId` 來標示你這個人。如果別人通過 `Cookie` 拿到了 `SessionId` 後就可以代替你的身份訪問系統了。

`Session` 認證中 `Cookie` 中的 `SessionId` 是由瀏覽器發送到服務端的，藉助這個特性，攻擊者就可以通過讓用戶誤點攻擊鏈接，達到攻擊效果。

但是，我們使用 `Token` 的話就不會存在這個問題，在我們登錄成功獲得 `Token` 之後，一般會選擇存放在 `localStorage` （瀏覽器本地存儲）中。然後我們在前端通過某些方式會給每個發到後端的請求加上這個 `Token`,這樣就不會出現 CSRF 漏洞的問題。因爲，即使你點擊了非法鏈接發送了請求到服務端，這個非法請求是不會攜帶 `Token` 的，所以這個請求將是非法的。

![](https://oss.javaguide.cn/github/javaguide/system-design/security/20210615161108272.png)

需要注意的是：不論是 `Cookie` 還是 `Token` 都無法避免 **跨站腳本攻擊（Cross Site Scripting）XSS** 。

> 跨站腳本攻擊（Cross Site Scripting）縮寫爲 CSS 但這會與層疊樣式表（Cascading Style Sheets，CSS）的縮寫混淆。因此，有人將跨站腳本攻擊縮寫爲 XSS。

XSS 中攻擊者會用各種方式將惡意代碼注入到其他用戶的頁面中。就可以通過腳本盜用信息比如 `Cookie` 。

推薦閱讀：[如何防止 CSRF 攻擊？—美團技術團隊](https://tech.meituan.com/2018/10/11/fe-security-csrf.html)

## 什麼是 JWT?JWT 由哪些部分組成？

[JWT 基礎概念詳解](./jwt-intro.md)

## 如何基於 JWT 進行身份驗證？ 如何防止 JWT 被篡改？

[JWT 基礎概念詳解](./jwt-intro.md)

## 什麼是 SSO?

SSO(Single Sign On)即單點登錄說的是用戶登陸多個子系統的其中一個就有權訪問與其相關的其他系統。舉個例子我們在登陸了京東金融之後，我們同時也成功登陸京東的京東超市、京東國際、京東生鮮等子系統。

![SSO 示意圖](https://oss.javaguide.cn/github/javaguide/system-design/security/sso.png)

## SSO 有什麼好處？

- **用戶角度** :用戶能夠做到一次登錄多次使用，無需記錄多套用戶名和密碼，省心。
- **系統管理員角度** : 管理員只需維護好一個統一的賬號中心就可以了，方便。
- **新系統開發角度:** 新系統開發時只需直接對接統一的賬號中心即可，簡化開發流程，省時。

## 如何設計實現一個 SSO 系統?

[SSO 單點登錄詳解](./sso-intro.md)

## 什麼是 OAuth 2.0？

OAuth 是一個行業的標準授權協議，主要用來授權第三方應用獲取有限的權限。而 OAuth 2.0 是對 OAuth 1.0 的完全重新設計，OAuth 2.0 更快，更容易實現，OAuth 1.0 已經被廢棄。詳情請見：[rfc6749](https://tools.ietf.org/html/rfc6749)。

實際上它就是一種授權機制，它的最終目的是爲第三方應用頒發一個有時效性的令牌 Token，使得第三方應用能夠通過該令牌獲取相關的資源。

OAuth 2.0 比較常用的場景就是第三方登錄，當你的網站接入了第三方登錄的時候一般就是使用的 OAuth 2.0 協議。

另外，現在 OAuth 2.0 也常見於支付場景（微信支付、支付寶支付）和開發平臺（微信開放平臺、阿里開放平臺等等）。

下圖是 [Slack OAuth 2.0 第三方登錄](https://api.slack.com/legacy/oauth)的示意圖：

![](https://oss.javaguide.cn/github/javaguide/system-design/security/20210615151716340.png)

**推薦閱讀：**

- [OAuth 2.0 的一個簡單解釋](http://www.ruanyifeng.com/blog/2019/04/oauth_design.html)
- [10 分鐘理解什麼是 OAuth 2.0 協議](https://deepzz.com/post/what-is-oauth2-protocol.html)
- [OAuth 2.0 的四種方式](http://www.ruanyifeng.com/blog/2019/04/oauth-grant-types.html)
- [GitHub OAuth 第三方登錄示例教程](http://www.ruanyifeng.com/blog/2019/04/github-oauth.html)

## 參考

- 不要用 JWT 替代 session 管理（上）：全面瞭解 Token,JWT,OAuth,SAML,SSO：<https://zhuanlan.zhihu.com/p/38942172>
- Introduction to JSON Web Tokens：<https://jwt.io/introduction>
- JSON Web Token Claims：<https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-token-claims>

<!-- @include: @article-footer.snippet.md -->

---
title: SSO 單點登錄詳解
category: 系統設計
tag:
  - 安全
---

> 本文授權轉載自：<https://ken.io/note/sso-design-implement> 作者：ken.io

## SSO 介紹

### 什麼是 SSO？

SSO 英文全稱 Single Sign On，單點登錄。SSO 是在多個應用系統中，用戶只需要登錄一次就可以訪問所有相互信任的應用系統。

例如你登錄網易賬號中心（<https://reg.163.com/> ）之後訪問以下站點都是登錄狀態。

- 網易直播 [https://v.163.com](https://v.163.com/)
- 網易博客 [https://blog.163.com](https://blog.163.com/)
- 網易花田 [https://love.163.com](https://love.163.com/)
- 網易考拉 [https://www.kaola.com](https://www.kaola.com/)
- 網易 Lofter [http://www.lofter.com](http://www.lofter.com/)

### SSO 有什麼好處？

1. **用戶角度** :用戶能夠做到一次登錄多次使用，無需記錄多套用戶名和密碼，省心。
2. **系統管理員角度** : 管理員只需維護好一個統一的賬號中心就可以了，方便。
3. **新系統開發角度:** 新系統開發時只需直接對接統一的賬號中心即可，簡化開發流程，省時。

## SSO 設計與實現

本篇文章也主要是爲了探討如何設計&實現一個 SSO 系統

以下爲需要實現的核心功能：

- 單點登錄
- 單點登出
- 支持跨域單點登錄
- 支持跨域單點登出

### 核心應用與依賴

![單點登錄（SSO）設計](https://oss.javaguide.cn/github/javaguide/system-design/security/sso/sso-system.png-kblb.png)

| 應用/模塊/對象    | 說明                                |
| ----------------- | ----------------------------------- |
| 前臺站點          | 需要登錄的站點                      |
| SSO 站點-登錄     | 提供登錄的頁面                      |
| SSO 站點-登出     | 提供註銷登錄的入口                  |
| SSO 服務-登錄     | 提供登錄服務                        |
| SSO 服務-登錄狀態 | 提供登錄狀態校驗/登錄信息查詢的服務 |
| SSO 服務-登出     | 提供用戶註銷登錄的服務              |
| 數據庫            | 存儲用戶賬戶信息                    |
| 緩存              | 存儲用戶的登錄信息，通常使用 Redis  |

### 用戶登錄狀態的存儲與校驗

常見的 Web 框架對於 Session 的實現都是生成一個 SessionId 存儲在瀏覽器 Cookie 中。然後將 Session 內容存儲在服務器端內存中，這個 [ken.io](https://ken.io/) 在之前[Session 工作原理](https://ken.io/note/session-principle-skill)中也提到過。整體也是借鑑這個思路。

用戶登錄成功之後，生成 AuthToken 交給客戶端保存。如果是瀏覽器，就保存在 Cookie 中。如果是手機 App 就保存在 App 本地緩存中。本篇主要探討基於 Web 站點的 SSO。

用戶在瀏覽需要登錄的頁面時，客戶端將 AuthToken 提交給 SSO 服務校驗登錄狀態/獲取用戶登錄信息

對於登錄信息的存儲，建議採用 Redis，使用 Redis 集羣來存儲登錄信息，既可以保證高可用，又可以線性擴充。同時也可以讓 SSO 服務滿足負載均衡/可伸縮的需求。

| 對象      | 說明                                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------------------------ |
| AuthToken | 直接使用 UUID/GUID 即可，如果有驗證 AuthToken 合法性需求，可以將 UserName+時間戳加密生成，服務端解密之後驗證合法性 |
| 登錄信息  | 通常是將 UserId，UserName 緩存起來                                                                                 |

### 用戶登錄/登錄校驗

**登錄時序圖**

![SSO系統設計-登錄時序圖](https://oss.javaguide.cn/github/javaguide/system-design/security/sso/sso-login-sequence.png-kbrb.png)

按照上圖，用戶登錄後 AuthToken 保存在 Cookie 中。 domain=test.com
瀏覽器會將 domain 設置成 .test.com，

這樣訪問所有 \*.test.com 的 web 站點，都會將 AuthToken 攜帶到服務器端。
然後通過 SSO 服務，完成對用戶狀態的校驗/用戶登錄信息的獲取

**登錄信息獲取/登錄狀態校驗**

![SSO系統設計-登錄信息獲取/登錄狀態校驗](https://oss.javaguide.cn/github/javaguide/system-design/security/sso/sso-logincheck-sequence.png-kbrb.png)

### 用戶登出

用戶登出時要做的事情很簡單：

1. 服務端清除緩存（Redis）中的登錄狀態
2. 客戶端清除存儲的 AuthToken

**登出時序圖**

![SSO系統設計-用戶登出](https://oss.javaguide.cn/github/javaguide/system-design/security/sso/sso-logout-sequence.png-kbrb.png)

### 跨域登錄、登出

前面提到過，核心思路是客戶端存儲 AuthToken，服務器端通過 Redis 存儲登錄信息。由於客戶端是將 AuthToken 存儲在 Cookie 中的。所以跨域要解決的問題，就是如何解決 Cookie 的跨域讀寫問題。

解決跨域的核心思路就是：

- 登錄完成之後通過回調的方式，將 AuthToken 傳遞給主域名之外的站點，該站點自行將 AuthToken 保存在當前域下的 Cookie 中。
- 登出完成之後通過回調的方式，調用非主域名站點的登出頁面，完成設置 Cookie 中的 AuthToken 過期的操作。

**跨域登錄（主域名已登錄）**

![SSO系統設計-跨域登錄（主域名已登錄）](https://oss.javaguide.cn/github/javaguide/system-design/security/sso/sso-crossdomain-login-loggedin-sequence.png-kbrb.png)

**跨域登錄（主域名未登錄）**

![SSO系統設計-跨域登錄（主域名未登錄）](https://oss.javaguide.cn/github/javaguide/system-design/security/sso/sso-crossdomain-login-unlogin-sequence.png-kbrb.png)

**跨域登出**

![SSO系統設計-跨域登出](https://oss.javaguide.cn/github/javaguide/system-design/security/sso/sso-crossdomain-logout-sequence.png-kbrb.png)

## 說明

- 關於方案：這次設計方案更多是提供實現思路。如果涉及到 APP 用戶登錄等情況，在訪問 SSO 服務時，增加對 APP 的簽名驗證就好了。當然，如果有無線網關，驗證簽名不是問題。
- 關於時序圖：時序圖中並沒有包含所有場景，只列舉了核心/主要場景，另外對於一些不影響理解思路的消息能省就省了。

<!-- @include: @article-footer.snippet.md -->

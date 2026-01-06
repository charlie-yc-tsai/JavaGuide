---
title: 爲什麼前後端都要做數據校驗
category: 系統設計
tag:
  - 安全
---

> 相關面試題：
>
> - 前端做了校驗，後端還還需要做校驗嗎？
> - 前端已經做了數據校驗，爲什麼後端還需要再做一遍同樣（甚至更嚴格）的校驗呢？
> - 前端/後端需要對哪些內容進行校驗？

咱們平時做 Web 開發，不管是寫前端頁面還是後端接口，都離不開跟數據打交道。那怎麼保證這些傳來傳去的數據是靠譜的、安全的呢？這就得靠**數據校驗**了。而且，這活兒，前端得幹，後端**更得幹**，還得加上**權限校驗**這道重要的“鎖”，缺一不可！

爲啥這麼說？你想啊，前端校驗主要是爲了用戶體驗和擋掉一些明顯的“瞎填”數據，但懂點技術的人繞過前端校驗簡直不要太輕鬆（比如直接用 Postman 之類的工具發請求）。所以，**後端校驗纔是咱們系統安全和數據準確性的最後一道，也是最硬核的防線**。它得確保進到系統裏的數據不僅格式對，還得符合業務規矩，最重要的是，執行這個操作的人得有**權限**！

![](https://oss.javaguide.cn/github/javaguide/system-design/security/user-input-validation.png)

## 前端校驗

前端校驗就像個貼心的門衛，主要目的是在用戶填數據的時候，就趕緊告訴他哪兒不對，讓他改，省得提交了半天，結果後端說不行，還得重來。這樣做的好處顯而易見：

1. **用戶體驗好：** 輸入時就有提示，錯了馬上知道，改起來方便，用戶感覺流暢不鬧心。
2. **減輕後端壓力：** 把一些明顯格式錯誤、必填項沒填的數據在前端就攔下來，減少了發往後端的無效請求，省了服務器資源和網絡流量。需要注意的是，後端同樣還是要校驗，只是加上前端校驗可以減少很多無效請求。

那前端一般都得校驗點啥呢？

- **必填項校驗:** 最基本的，該填的地兒可不能空着。
- **格式校驗:** 比如郵箱得像個郵箱樣兒 (xxx@xx.com)，手機號得是 11 位數字等。正則表達式這時候就派上用場了。
- **重複輸入校驗：** 確保兩次輸入的內容一致，例如註冊時的“確認密碼”字段。
- **範圍/長度校驗:** 年齡不能是負數吧？密碼長度得在 6 到 20 位之間吧？這種都得看着。
- **合法性/業務校驗:** 比如用戶名是不是已經被註冊了？選的商品還有沒有庫存？這得根據具體業務來，需要配合後端來做。
- **文件上傳校驗：**限制文件類型（如僅支持 `.jpg`、`.png` 格式）和文件大小。
- **安全性校驗:** 防範像 XSS（跨站腳本攻擊）這種壞心思，對用戶輸入的東西做點處理，別讓人家寫的腳本在咱們頁面上跑起來。
- ...等等，根據業務需求來。

總之，前端校驗的核心是 **引導用戶正確輸入** 和 **提升交互體驗**。

## 後端校驗

前端校驗只是第一道防線，雖然提升了用戶體驗，但畢竟可以被繞過，真正起決定性作用的是後端校驗。後端需要對所有前端傳來的數據都抱着“可能有問題”的態度，進行全面審查。後端校驗不僅要覆蓋前端的基本檢查（如格式、範圍、長度等），還需要更嚴格、更深入的驗證，確保系統的安全性和數據的一致性。以下是後端校驗的重點內容：

1. **完整性校驗:** 接口文檔中明確要求的字段必須存在，例如 `userId` 和 `orderId`。如果缺失任何必需字段，後端應立即返回錯誤，拒絕處理請求。
2. **合法性/存在性校驗:** 驗證傳入的數據是否真實有效。例如，傳過來的 `productId` 是否存在於數據庫中？`couponId` 是否已經過期或被使用？這通常需要通過查庫或調用其他服務來確認。
3. **一致性校驗:** 針對涉及多個數據對象的操作，驗證它們是否符合業務邏輯。例如，更新訂單狀態前，需要確保訂單的當前狀態允許修改，不能直接從“未支付”跳到“已完成”。一致性校驗是保證數據流轉正確性的關鍵。
4. **安全性校驗:** 後端必須防範各種惡意攻擊，包括但不限於 XSS、SQL 注入等。所有外部輸入都應進行嚴格的過濾和驗證，例如使用參數化查詢防止 SQL 注入，或對返回的 HTML 數據進行轉義，避免跨站腳本攻擊。
5. ...基本上，前端能做的校驗，後端爲了安全都得再來一遍。

在 Java 後端，每次都手寫 if-else 來做這些基礎校驗太累了。好在 Java 社區給我們提供了 **Bean Validation** 這套標準規範。它允許我們用**註解**的方式，直接在 JavaBean（比如我們的 DTO 對象）的屬性上聲明校驗規則，非常方便。

- **JSR 303 (1.0):** 打下了基礎，引入了 `@NotNull`, `@Size`, `@Min`, `@Max` 這些老朋友。
- **JSR 349 (1.1):** 增加了對方法參數和返回值的校驗，還有分組校驗等增強。
- **JSR 380 (2.0):** 擁抱 Java 8，支持了新的日期時間 API，還加了 `@NotEmpty`, `@NotBlank`, `@Email` 等更實用的註解。

早期的 Spring Boot (大概 2.3.x 之前): spring-boot-starter-web 裏自帶了 `hibernate-validator`，你啥都不用加。

Spring Boot 2.3.x 及之後: 爲了更靈活，校驗相關的依賴被單獨拎出來了。你需要手動添加 `spring-boot-starter-validation` 依賴：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

Bean Validation 規範及其實現（如 Hibernate Validator）提供了豐富的註解，用於聲明式地定義校驗規則。以下是一些常用的註解及其說明：

- `@NotNull`: 檢查被註解的元素（任意類型）不能爲 `null`。
- `@NotEmpty`: 檢查被註解的元素（如 `CharSequence`、`Collection`、`Map`、`Array`）不能爲 `null` 且其大小/長度不能爲 0。注意：對於字符串，`@NotEmpty` 允許包含空白字符的字符串，如 `" "`。
- `@NotBlank`: 檢查被註解的 `CharSequence`（如 `String`）不能爲 `null`，並且去除首尾空格後的長度必須大於 0。（即，不能爲空白字符串）。
- `@Null`: 檢查被註解的元素必須爲 `null`。
- `@AssertTrue` / `@AssertFalse`: 檢查被註解的 `boolean` 或 `Boolean` 類型元素必須爲 `true` / `false`。
- `@Min(value)` / `@Max(value)`: 檢查被註解的數字類型（或其字符串表示）的值必須大於等於 / 小於等於指定的 `value`。適用於整數類型（`byte`、`short`、`int`、`long`、`BigInteger` 等）。
- `@DecimalMin(value)` / `@DecimalMax(value)`: 功能類似 `@Min` / `@Max`，但適用於包含小數的數字類型（`BigDecimal`、`BigInteger`、`CharSequence`、`byte`、`short`、`int`、`long`及其包裝類）。 `value` 必須是數字的字符串表示。
- `@Size(min=, max=)`: 檢查被註解的元素（如 `CharSequence`、`Collection`、`Map`、`Array`）的大小/長度必須在指定的 `min` 和 `max` 範圍之內（包含邊界）。
- `@Digits(integer=, fraction=)`: 檢查被註解的數字類型（或其字符串表示）的值，其整數部分的位數必須 ≤ `integer`，小數部分的位數必須 ≤ `fraction`。
- `@Pattern(regexp=, flags=)`: 檢查被註解的 `CharSequence`（如 `String`）是否匹配指定的正則表達式 (`regexp`)。`flags` 可以指定匹配模式（如不區分大小寫）。
- `@Email`: 檢查被註解的 `CharSequence`（如 `String`）是否符合 Email 格式（內置了一個相對寬鬆的正則表達式）。
- `@Past` / `@Future`: 檢查被註解的日期或時間類型（`java.util.Date`、`java.util.Calendar`、JSR 310 `java.time` 包下的類型）是否在當前時間之前 / 之後。
- `@PastOrPresent` / `@FutureOrPresent`: 類似 `@Past` / `@Future`，但允許等於當前時間。
- ……

當 Controller 方法使用 `@RequestBody` 註解來接收請求體並將其綁定到一個對象時，可以在該參數前添加 `@Valid` 註解來觸發對該對象的校驗。如果驗證失敗，它將拋出`MethodArgumentNotValidException`。

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Person {
    @NotNull(message = "classId 不能爲空")
    private String classId;

    @Size(max = 33)
    @NotNull(message = "name 不能爲空")
    private String name;

    @Pattern(regexp = "((^Man$|^Woman$|^UGM$))", message = "sex 值不在可選範圍")
    @NotNull(message = "sex 不能爲空")
    private String sex;

    @Email(message = "email 格式不正確")
    @NotNull(message = "email 不能爲空")
    private String email;
}


@RestController
@RequestMapping("/api")
public class PersonController {
    @PostMapping("/person")
    public ResponseEntity<Person> getPerson(@RequestBody @Valid Person person) {
        return ResponseEntity.ok().body(person);
    }
}
```

對於直接映射到方法參數的簡單類型數據（如路徑變量 `@PathVariable` 或請求參數 `@RequestParam`），校驗方式略有不同：

1. **在 Controller 類上添加 `@Validated` 註解**：這個註解是 Spring 提供的（非 JSR 標準），它使得 Spring 能夠處理方法級別的參數校驗註解。**這是必需步驟。**
2. **將校驗註解直接放在方法參數上**：將 `@Min`, `@Max`, `@Size`, `@Pattern` 等校驗註解直接應用於對應的 `@PathVariable` 或 `@RequestParam` 參數。

一定一定不要忘記在類上加上 `@Validated` 註解了，這個參數可以告訴 Spring 去校驗方法參數。

```java
@RestController
@RequestMapping("/api")
@Validated // 關鍵步驟 1: 必須在類上添加 @Validated
public class PersonController {

    @GetMapping("/person/{id}")
    public ResponseEntity<Integer> getPersonByID(
            @PathVariable("id")
            @Max(value = 5, message = "ID 不能超過 5") // 關鍵步驟 2: 校驗註解直接放在參數上
            Integer id
    ) {
        // 如果傳入的 id > 5，Spring 會在進入方法體前拋出 ConstraintViolationException 異常。
        // 全局異常處理器同樣需要處理此異常。
        return ResponseEntity.ok().body(id);
    }

    @GetMapping("/person")
    public ResponseEntity<String> findPersonByName(
            @RequestParam("name")
            @NotBlank(message = "姓名不能爲空") // 同樣適用於 @RequestParam
            @Size(max = 10, message = "姓名長度不能超過 10")
            String name
    ) {
        return ResponseEntity.ok().body("Found person: " + name);
    }
}
```

Bean Validation 主要解決的是**數據格式、語法層面**的校驗。但光有這個還不夠。

## 權限校驗

數據格式都驗過了，沒問題。但是，**這個操作，當前登錄的這個用戶，他有權做嗎？** 這就是**權限校驗**要解決的問題。比如：

- 普通用戶能修改別人的訂單嗎？（不行）
- 遊客能訪問管理員後臺接口嗎？（不行）
- 遊客能管理其他用戶的信息嗎？（不行）
- VIP 用戶能使用專屬的優惠券嗎？（可以）
- ……

權限校驗發生在**數據校驗之後**，它關心的是“**誰 (Who)** 能對 **什麼資源 (What)** 執行 **什麼操作 (Action)**”。

**爲啥權限校驗這麼重要？**

- **安全基石：** 防止未經授權的訪問和操作，保護用戶數據和系統安全。
- **業務隔離：** 確保不同角色（管理員、普通用戶、VIP 用戶等）只能訪問和操作其權限範圍內的功能。
- **合規要求：** 很多行業法規對數據訪問權限有嚴格要求。

目前 Java 後端主流的方式是使用成熟的安全框架來實現權限校驗，而不是自己手寫（容易出錯且難以維護）。

1. **Spring Security (業界標準，推薦):** 基於過濾器鏈（Filter Chain）攔截請求，進行認證（Authentication - 你是誰？）和授權（Authorization - 你能幹啥？）。Spring Security 功能強大、社區活躍、與 Spring 生態無縫集成。不過，配置相對複雜，學習曲線較陡峭。
2. **Apache Shiro:** 另一個流行的安全框架，相對 Spring Security 更輕量級，API 更直觀易懂。同樣提供認證、授權、會話管理、加密等功能。對於不熟悉 Spring 或覺得 Spring Security 太重的項目，是一個不錯的選擇。
3. **Sa-Token:** 國產的輕量級 Java 權限認證框架。支持認證授權、單點登錄、踢人下線、自動續簽等功能。相比於 Spring Security 和 Shiro 來說，Sa-Token 內置的開箱即用的功能更多，使用也更簡單。
4. **手動檢查 (不推薦用於複雜場景):** 在 Service 層或 Controller 層代碼裏，手動獲取當前用戶信息（例如從 SecurityContextHolder 或 Session 中），然後 if-else 判斷用戶角色或權限。權限邏輯與業務邏輯耦合、代碼重複、難以維護、容易遺漏。只適用於非常簡單的權限場景。

**權限模型簡介:**

- **RBAC (Role-Based Access Control):** 基於角色的訪問控制。給用戶分配角色，給角色分配權限。用戶擁有其所有角色的權限總和。這是最常見的模型。
- **ABAC (Attribute-Based Access Control):** 基於屬性的訪問控制。決策基於用戶屬性、資源屬性、操作屬性和環境屬性。更靈活但也更復雜。

一般情況下，絕大部分系統都使用的是 RBAC 權限模型或者其簡化版本。用一個圖來描述如下：

![RBAC 權限模型示意圖](https://oss.javaguide.cn/github/javaguide/system-design/security/design-of-authority-system/rbac.png)

關於權限系統設計的詳細介紹，可以看這篇文章：[權限系統設計詳解](https://javaguide.cn/system-design/security/design-of-authority-system.html)。

## 總結

總而言之，要想構建一個安全、穩定、用戶體驗好的 Web 應用，前後端數據校驗和後端權限校驗這三道關卡，都得設好，而且各有側重：

- **前端數據校驗：** 提升用戶體驗，減少無效請求，是第一道“友好”的防線。
- **後端數據校驗：** 保證數據格式正確、符合業務規則，是防止“髒數據”入庫的“技術”防線。 Bean Validation 允許我們用註解的方式，直接在 JavaBean（比如我們的 DTO 對象）的屬性上聲明校驗規則，非常方便。
- **後端權限校驗：** 確保“對的人”做“對的事”，是防止越權操作的“安全”防線。Spring Security、Shiro、Sa-Token 等框架可以幫助我們實現權限校驗。

## 參考

- 爲什麼前後端都需要進行數據校驗？: <https://juejin.cn/post/7306045519099658240>
- 權限系統設計詳解：<https://javaguide.cn/system-design/security/design-of-authority-system.html>

---
title: RestFul API 簡明教程
category: 代碼質量
---

這篇文章簡單聊聊後端程序員必備的 RESTful API 相關的知識。

開始正式介紹 RESTful API 之前，我們需要首先搞清：**API 到底是什麼？**

## 何爲 API？

**API（Application Programming Interface）** 翻譯過來是應用程序編程接口的意思。

我們在進行後端開發的時候，主要的工作就是爲前端或者其他後端服務提供 API 比如查詢用戶數據的 API 。

![](https://oss.javaguide.cn/github/javaguide/system-design/basis/20210507130629538.png)

但是， API 不僅僅代表後端系統暴露的接口，像框架中提供的方法也屬於 API 的範疇。

爲了方便大家理解，我再列舉幾個例子 🌰：

1. 你通過某電商網站搜索某某商品，電商網站的前端就調用了後端提供了搜索商品相關的 API。
2. 你使用 JDK 開發 Java 程序，想要讀取用戶的輸入的話，你就需要使用 JDK 提供的 IO 相關的 API。
3. ……

你可以把 API 理解爲程序與程序之間通信的橋樑，其本質就是一個函數而已。另外，API 的使用也不是沒有章法的，它的規則由（比如數據輸入和輸出的格式）API 提供方制定。

## 何爲 RESTful API？

**RESTful API** 經常也被叫做 **REST API**，它是基於 REST 構建的 API。這個 REST 到底是什麼，我們後文在講，涉及到的概念比較多。

如果你看 RESTful API 相關的文章的話一般都比較晦澀難懂，主要是因爲 REST 涉及到的一些概念比較難以理解。但是，實際上，我們平時開發用到的 RESTful API 的知識非常簡單也很容易概括！

舉個例子，如果我給你下面兩個 API 你是不是立馬能知道它們是幹什麼用的！這就是 RESTful API 的強大之處！

```plain
GET    /classes：列出所有班級
POST   /classes：新建一個班級
```

**RESTful API 可以讓你看到 URL+Http Method 就知道這個 URL 是幹什麼的，讓你看到了 HTTP 狀態碼（status code）就知道請求結果如何。**

像咱們在開發過程中設計 API 的時候也應該至少要滿足 RESTful API 的最基本的要求（比如接口中儘量使用名詞，使用 `POST` 請求創建資源，`DELETE` 請求刪除資源等等，示例：`GET /notes/id`：獲取某個指定 id 的筆記的信息）。

## 解讀 REST

**REST** 是 `REpresentational State Transfer` 的縮寫。這個詞組的翻譯過來就是“**表現層狀態轉化**”。

這樣理解起來甚是晦澀，實際上 REST 的全稱是 **Resource Representational State Transfer** ，直白地翻譯過來就是 **“資源”在網絡傳輸中以某種“表現形式”進行“狀態轉移”** 。如果還是不能繼續理解，請繼續往下看，相信下面的講解一定能讓你理解到底啥是 REST 。

我們分別對上面涉及到的概念進行解讀，以便加深理解，實際上你不需要搞懂下面這些概念，也能看懂我下一部分要介紹到的內容。不過，爲了更好地能跟別人扯扯 “RESTful API”我建議你還是要好好理解一下！

- **資源（Resource）**：我們可以把真實的對象數據稱爲資源。一個資源既可以是一個集合，也可以是單個個體。比如我們的班級 classes 是代表一個集合形式的資源，而特定的 class 代表單個個體資源。每一種資源都有特定的 URI（統一資源標識符）與之對應，如果我們需要獲取這個資源，訪問這個 URI 就可以了，比如獲取特定的班級：`/class/12`。另外，資源也可以包含子資源，比如 `/classes/classId/teachers`：列出某個指定班級的所有老師的信息
- **表現形式（Representational）**："資源"是一種信息實體，它可以有多種外在表現形式。我們把"資源"具體呈現出來的形式比如 `json`，`xml`，`image`,`txt` 等等叫做它的"表現層/表現形式"。
- **狀態轉移（State Transfer）**：大家第一眼看到這個詞語一定會很懵逼？內心 BB：這尼瑪是啥啊？ 大白話來說 REST 中的狀態轉移更多地描述的服務器端資源的狀態，比如你通過增刪改查（通過 HTTP 動詞實現）引起資源狀態的改變。ps:互聯網通信協議 HTTP 協議，是一個無狀態協議，所有的資源狀態都保存在服務器端。

綜合上面的解釋，我們總結一下什麼是 RESTful 架構：

1. 每一個 URI 代表一種資源；
2. 客戶端和服務器之間，傳遞這種資源的某種表現形式比如 `json`，`xml`，`image`,`txt` 等等；
3. 客戶端通過特定的 HTTP 動詞，對服務器端資源進行操作，實現"表現層狀態轉化"。

## RESTful API 規範

![](https://oss.javaguide.cn/github/javaguide/system-design/basis/20210507154007779.png)

### 動作

- `GET`：請求從服務器獲取特定資源。舉個例子：`GET /classes`（獲取所有班級）
- `POST`：在服務器上創建一個新的資源。舉個例子：`POST /classes`（創建班級）
- `PUT`：更新服務器上的資源（客戶端提供更新後的整個資源）。舉個例子：`PUT /classes/12`（更新編號爲 12 的班級）
- `DELETE`：從服務器刪除特定的資源。舉個例子：`DELETE /classes/12`（刪除編號爲 12 的班級）
- `PATCH`：更新服務器上的資源（客戶端提供更改的屬性，可以看做作是部分更新），使用的比較少，這裏就不舉例子了。

### 路徑（接口命名）

路徑又稱"終點"（endpoint），表示 API 的具體網址。實際開發中常見的規範如下：

1. **網址中不能有動詞，只能有名詞，API 中的名詞也應該使用複數。** 因爲 REST 中的資源往往和數據庫中的表對應，而數據庫中的表都是同種記錄的"集合"（collection）。如果 API 調用並不涉及資源（如計算，翻譯等操作）的話，可以用動詞。比如：`GET /calculate?param1=11&param2=33` 。
2. **不用大寫字母，建議用中槓 - 不用下槓 \_** 。比如邀請碼寫成 `invitation-code`而不是 ~~invitation_code~~ 。
3. **善用版本化 API**。當我們的 API 發生了重大改變而不兼容前期版本的時候，我們可以通過 URL 來實現版本化，比如 `http://api.example.com/v1`、`http://apiv1.example.com` 。版本不必非要是數字，只是數字用的最多，日期、季節都可以作爲版本標識符，項目團隊達成共識就可。
4. **接口儘量使用名詞，避免使用動詞。** RESTful API 操作（HTTP Method）的是資源（名詞）而不是動作（動詞）。

Talk is cheap！來舉個實際的例子來說明一下吧！現在有這樣一個 API 提供班級（class）的信息，還包括班級中的學生和教師的信息，則它的路徑應該設計成下面這樣。

```plain
GET    /classes：列出所有班級
POST   /classes：新建一個班級
GET    /classes/{classId}：獲取某個指定班級的信息
PUT    /classes/{classId}：更新某個指定班級的信息（一般傾向整體更新）
PATCH  /classes/{classId}：更新某個指定班級的信息（一般傾向部分更新）
DELETE /classes/{classId}：刪除某個班級
GET    /classes/{classId}/teachers：列出某個指定班級的所有老師的信息
GET    /classes/{classId}/students：列出某個指定班級的所有學生的信息
DELETE /classes/{classId}/teachers/{ID}：刪除某個指定班級下的指定的老師的信息
```

反例：

```plain
/getAllclasses
/createNewclass
/deleteAllActiveclasses
```

理清資源的層次結構，比如業務針對的範圍是學校，那麼學校會是一級資源:`/schools`，老師: `/schools/teachers`，學生: `/schools/students` 就是二級資源。

### 過濾信息（Filtering）

如果我們在查詢的時候需要添加特定條件的話，建議使用 url 參數的形式。比如我們要查詢 state 狀態爲 active 並且 name 爲 guidegege 的班級：

```plain
GET    /classes?state=active&name=guidegege
```

比如我們要實現分頁查詢：

```plain
GET    /classes?page=1&size=10 //指定第1頁，每頁10個數據
```

### 狀態碼（Status Codes）

**狀態碼範圍：**

| 2xx：成功 | 3xx：重定向    | 4xx：客戶端錯誤  | 5xx：服務器錯誤 |
| --------- | -------------- | ---------------- | --------------- |
| 200 成功  | 301 永久重定向 | 400 錯誤請求     | 500 服務器錯誤  |
| 201 創建  | 304 資源未修改 | 401 未授權       | 502 網關錯誤    |
|           |                | 403 禁止訪問     | 504 網關超時    |
|           |                | 404 未找到       |                 |
|           |                | 405 請求方法不對 |                 |

## RESTful 的極致 HATEOAS

> **RESTful 的極致是 hateoas ，但是這個基本不會在實際項目中用到。**

上面是 RESTful API 最基本的東西，也是我們平時開發過程中最容易實踐到的。實際上，RESTful API 最好做到 Hypermedia，即返回結果中提供鏈接，連向其他 API 方法，使得用戶不查文檔，也知道下一步應該做什麼。

比如，當用戶向 `api.example.com` 的根目錄發出請求，會得到這樣一個返回結果

```javascript
{"link": {
  "rel":   "collection https://www.example.com/classes",
  "href":  "https://api.example.com/classes",
  "title": "List of classes",
  "type":  "application/vnd.yourformat+json"
}}
```

上面代碼表示，文檔中有一個 `link` 屬性，用戶讀取這個屬性就知道下一步該調用什麼 API 了。`rel` 表示這個 API 與當前網址的關係（collection 關係，並給出該 collection 的網址），`href` 表示 API 的路徑，title 表示 API 的標題，`type` 表示返回類型 `Hypermedia API` 的設計被稱爲[HATEOAS](http://en.wikipedia.org/wiki/HATEOAS)。

在 Spring 中有一個叫做 HATEOAS 的 API 庫，通過它我們可以更輕鬆的創建出符合 HATEOAS 設計的 API。相關文章：

- [在 Spring Boot 中使用 HATEOAS](https://blog.aisensiy.me/2017/06/04/spring-boot-and-hateoas/)
- [Building REST services with Spring](https://spring.io/guides/tutorials/rest/) (Spring 官網 )
- [An Intro to Spring HATEOAS](https://www.baeldung.com/spring-hateoas-tutorial)
- [spring-hateoas-examples](https://github.com/spring-projects/spring-hateoas-examples/tree/master/hypermedia)
- [Spring HATEOAS](https://spring.io/projects/spring-hateoas#learn) (Spring 官網 )

## 參考

- <https://RESTfulapi.net/>

- <https://www.ruanyifeng.com/blog/2014/05/restful_api.html>

- <https://juejin.im/entry/59e460c951882542f578f2f0>

- <https://phauer.com/2016/testing-RESTful-services-java-best-practices/>

- <https://www.seobility.net/en/wiki/REST_API>

- <https://dev.to/duomly/rest-api-vs-graphql-comparison-3j6g>

<!-- @include: @article-footer.snippet.md -->

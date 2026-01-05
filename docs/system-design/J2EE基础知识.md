# Servlet 總結

在 Java Web 程序中，**Servlet**主要負責接收用戶請求 `HttpServletRequest`,在`doGet()`,`doPost()`中做相應的處理，並將回應`HttpServletResponse`反饋給用戶。**Servlet** 可以設置初始化參數，供 Servlet 內部使用。一個 Servlet 類只會有一個實例，在它初始化時調用`init()`方法，銷燬時調用`destroy()`方法**。**Servlet 需要在 web.xml 中配置（MyEclipse 中創建 Servlet 會自動配置），**一個 Servlet 可以設置多個 URL 訪問**。**Servlet 不是線程安全**，因此要謹慎使用類變量。

## 闡述 Servlet 和 CGI 的區別?

### CGI 的不足之處

1，需要爲每個請求啓動一個操作 CGI 程序的系統進程。如果請求頻繁，這將會帶來很大的開銷。

2，需要爲每個請求加載和運行一個 CGI 程序，這將帶來很大的開銷

3，需要重複編寫處理網絡協議的代碼以及編碼，這些工作都是非常耗時的。

### Servlet 的優點

1，只需要啓動一個操作系統進程以及加載一個 JVM，大大降低了系統的開銷

2，如果多個請求需要做同樣處理的時候，這時候只需要加載一個類，這也大大降低了開銷

3，所有動態加載的類可以實現對網絡協議以及請求解碼的共享，大大降低了工作量。

4，Servlet 能直接和 Web 服務器交互，而普通的 CGI 程序不能。Servlet 還能在各個程序之間共享數據，使數據庫連接池之類的功能很容易實現。

補充：Sun Microsystems 公司在 1996 年發佈 Servlet 技術就是爲了和 CGI 進行競爭，Servlet 是一個特殊的 Java 程序，一個基於 Java 的 Web 應用通常包含一個或多個 Servlet 類。Servlet 不能夠自行創建並執行，它是在 Servlet 容器中運行的，容器將用戶的請求傳遞給 Servlet 程序，並將 Servlet 的響應回傳給用戶。通常一個 Servlet 會關聯一個或多個 JSP 頁面。以前 CGI 經常因爲性能開銷上的問題被詬病，然而 Fast CGI 早就已經解決了 CGI 效率上的問題，所以面試的時候大可不必信口開河的詬病 CGI，事實上有很多你熟悉的網站都使用了 CGI 技術。

參考：《javaweb 整合開發王者歸來》P7

## Servlet 接口中有哪些方法及 Servlet 生命週期探祕

Servlet 接口定義了 5 個方法，其中**前三個方法與 Servlet 生命週期相關**：

- `void init(ServletConfig config) throws ServletException`
- `void service(ServletRequest req, ServletResponse resp) throws ServletException, java.io.IOException`
- `void destroy()`
- `java.lang.String getServletInfo()`
- `ServletConfig getServletConfig()`

**生命週期：** **Web 容器加載 Servlet 並將其實例化後，Servlet 生命週期開始**，容器運行其**init()方法**進行 Servlet 的初始化；請求到達時調用 Servlet 的**service()方法**，service()方法會根據需要調用與請求對應的**doGet 或 doPost**等方法；當服務器關閉或項目被卸載時服務器會將 Servlet 實例銷燬，此時會調用 Servlet 的**destroy()方法**。**init 方法和 destroy 方法只會執行一次，service 方法客戶端每次請求 Servlet 都會執行**。Servlet 中有時會用到一些需要初始化與銷燬的資源，因此可以把初始化資源的代碼放入 init 方法中，銷燬資源的代碼放入 destroy 方法中，這樣就不需要每次處理客戶端的請求都要初始化與銷燬資源。

參考：《javaweb 整合開發王者歸來》P81

## GET 和 POST 的區別

這個問題在知乎上被討論的挺火熱的，地址：<https://www.zhihu.com/question/28586791> 。

![](https://static001.geekbang.org/infoq/04/0454a5fff1437c32754f1dfcc3881148.png)

GET 和 POST 是 HTTP 協議中兩種常用的請求方法，它們在不同的場景和目的下有不同的特點和用法。一般來說，可以從以下幾個方面來區分它們：

- 語義上的區別：GET 通常用於獲取或查詢資源，而 POST 通常用於創建或修改資源。GET 請求應該是冪等的，即多次重複執行不會改變資源的狀態，而 POST 請求則可能有副作用，即每次執行可能會產生不同的結果或影響資源的狀態。
- 格式上的區別：GET 請求的參數通常放在 URL 中，形成查詢字符串（querystring），而 POST 請求的參數通常放在請求體（body）中，可以有多種編碼格式，如 application/x-www-form-urlencoded、multipart/form-data、application/json 等。GET 請求的 URL 長度受到瀏覽器和服務器的限制，而 POST 請求的 body 大小則沒有明確的限制。
- 緩存上的區別：由於 GET 請求是冪等的，它可以被瀏覽器或其他中間節點（如代理、網關）緩存起來，以提高性能和效率。而 POST 請求則不適合被緩存，因爲它可能有副作用，每次執行可能需要實時的響應。
- 安全性上的區別：GET 請求和 POST 請求都不是絕對安全的，因爲 HTTP 協議本身是明文傳輸的，無論是 URL、header 還是 body 都可能被竊取或篡改。爲了保證安全性，必須使用 HTTPS 協議來加密傳輸數據。不過，在一些場景下，GET 請求相比 POST 請求更容易泄露敏感數據，因爲 GET 請求的參數會出現在 URL 中，而 URL 可能會被記錄在瀏覽器歷史、服務器日誌、代理日誌等地方。因此，一般情況下，私密數據傳輸應該使用 POST + body。

重點搞清了，兩者在語義上的區別即可。不過，也有一些項目所有的請求都用 POST，這個並不是固定的，項目組達成共識即可。

## 什麼情況下調用 doGet()和 doPost()

Form 標籤裏的 method 的屬性爲 get 時調用 doGet()，爲 post 時調用 doPost()。

## 轉發(Forward)和重定向(Redirect)的區別

**轉發是服務器行爲，重定向是客戶端行爲。**

**轉發（Forward）**
通過 RequestDispatcher 對象的 forward（HttpServletRequest request,HttpServletResponse response）方法實現的。RequestDispatcher 可以通過 HttpServletRequest 的 getRequestDispatcher()方法獲得。例如下面的代碼就是跳轉到 login_success.jsp 頁面。

```java
     request.getRequestDispatcher("login_success.jsp").forward(request, response);
```

**重定向（Redirect）** 是利用服務器返回的狀態碼來實現的。客戶端瀏覽器請求服務器的時候，服務器會返回一個狀態碼。服務器通過 `HttpServletResponse` 的 `setStatus(int status)` 方法設置狀態碼。如果服務器返回 301 或者 302，則瀏覽器會到新的網址重新請求該資源。

1. **從地址欄顯示來說**

   forward 是服務器請求資源,服務器直接訪問目標地址的 URL,把那個 URL 的響應內容讀取過來,然後把這些內容再發給瀏覽器.瀏覽器根本不知道服務器發送的內容從哪裏來的,所以它的地址欄還是原來的地址.
   redirect 是服務端根據邏輯,發送一個狀態碼,告訴瀏覽器重新去請求那個地址.所以地址欄顯示的是新的 URL.

2. **從數據共享來說**

   forward:轉發頁面和轉發到的頁面可以共享 request 裏面的數據.
   redirect:不能共享數據.

3. **從運用地方來說**

   forward:一般用於用戶登陸的時候,根據角色轉發到相應的模塊.
   redirect:一般用於用戶註銷登陸時返回主頁面和跳轉到其它的網站等

4. 從效率來說

   forward:高.
   redirect:低.

## 自動刷新(Refresh)

自動刷新不僅可以實現一段時間之後自動跳轉到另一個頁面，還可以實現一段時間之後自動刷新本頁面。Servlet 中通過 HttpServletResponse 對象設置 Header 屬性實現自動刷新例如：

```java
Response.setHeader("Refresh","5;URL=http://localhost:8080/servlet/example.htm");
```

其中 5 爲時間，單位爲秒。URL 指定就是要跳轉的頁面（如果設置自己的路徑，就會實現每過 5 秒自動刷新本頁面一次）

## Servlet 與線程安全

**Servlet 不是線程安全的，多線程併發的讀寫會導致數據不同步的問題。** 解決的辦法是儘量不要定義 name 屬性，而是要把 name 變量分別定義在 doGet()和 doPost()方法內。雖然使用 synchronized(name){}語句塊可以解決問題，但是會造成線程的等待，不是很科學的辦法。
注意：多線程的併發的讀寫 Servlet 類屬性會導致數據不同步。但是如果只是併發地讀取屬性而不寫入，則不存在數據不同步的問題。因此 Servlet 裏的只讀屬性最好定義爲 final 類型的。

參考：《javaweb 整合開發王者歸來》P92

## JSP 和 Servlet 是什麼關係

其實這個問題在上面已經闡述過了，Servlet 是一個特殊的 Java 程序，它運行於服務器的 JVM 中，能夠依靠服務器的支持向瀏覽器提供顯示內容。JSP 本質上是 Servlet 的一種簡易形式，JSP 會被服務器處理成一個類似於 Servlet 的 Java 程序，可以簡化頁面內容的生成。Servlet 和 JSP 最主要的不同點在於，Servlet 的應用邏輯是在 Java 文件中，並且完全從表示層中的 HTML 分離開來。而 JSP 的情況是 Java 和 HTML 可以組合成一個擴展名爲.jsp 的文件。有人說，Servlet 就是在 Java 中寫 HTML，而 JSP 就是在 HTML 中寫 Java 代碼，當然這個說法是很片面且不夠準確的。JSP 側重於視圖，Servlet 更側重於控制邏輯，在 MVC 架構模式中，JSP 適合充當視圖（view）而 Servlet 適合充當控制器（controller）。

## JSP 工作原理

JSP 是一種 Servlet，但是與 HttpServlet 的工作方式不太一樣。HttpServlet 是先由源代碼編譯爲 class 文件後部署到服務器下，爲先編譯後部署。而 JSP 則是先部署後編譯。JSP 會在客戶端第一次請求 JSP 文件時被編譯爲 HttpJspPage 類（接口 Servlet 的一個子類）。該類會被服務器臨時存放在服務器工作目錄裏面。下面通過實例給大家介紹。
工程 JspLoginDemo 下有一個名爲 login.jsp 的 Jsp 文件，把工程第一次部署到服務器上後訪問這個 Jsp 文件，我們發現這個目錄下多了下圖這兩個東東。
.class 文件便是 JSP 對應的 Servlet。編譯完畢後再運行 class 文件來響應客戶端請求。以後客戶端訪問 login.jsp 的時候，Tomcat 將不再重新編譯 JSP 文件，而是直接調用 class 文件來響應客戶端請求。

![JSP工作原理](https://oss.javaguide.cn/github/javaguide/1.jpeg)

由於 JSP 只會在客戶端第一次請求的時候被編譯 ，因此第一次請求 JSP 時會感覺比較慢，之後就會感覺快很多。如果把服務器保存的 class 文件刪除，服務器也會重新編譯 JSP。

開發 Web 程序時經常需要修改 JSP。Tomcat 能夠自動檢測到 JSP 程序的改動。如果檢測到 JSP 源代碼發生了改動。Tomcat 會在下次客戶端請求 JSP 時重新編譯 JSP，而不需要重啓 Tomcat。這種自動檢測功能是默認開啓的，檢測改動會消耗少量的時間，在部署 Web 應用的時候可以在 web.xml 中將它關掉。

參考：《javaweb 整合開發王者歸來》P97

## JSP 有哪些內置對象、作用分別是什麼

[JSP 內置對象 - CSDN 博客](http://blog.csdn.net/qq_34337272/article/details/64310849)

JSP 有 9 個內置對象：

- request：封裝客戶端的請求，其中包含來自 GET 或 POST 請求的參數；
- response：封裝服務器對客戶端的響應；
- pageContext：通過該對象可以獲取其他對象；
- session：封裝用戶會話的對象；
- application：封裝服務器運行環境的對象；
- out：輸出服務器響應的輸出流對象；
- config：Web 應用的配置對象；
- page：JSP 頁面本身（相當於 Java 程序中的 this）；
- exception：封裝頁面拋出異常的對象。

## Request 對象的主要方法有哪些

- `setAttribute(String name,Object)`：設置名字爲 name 的 request 的參數值
- `getAttribute(String name)`：返回由 name 指定的屬性值
- `getAttributeNames()`：返回 request 對象所有屬性的名字集合，結果是一個枚舉的實例
- `getCookies()`：返回客戶端的所有 Cookie 對象，結果是一個 Cookie 數組
- `getCharacterEncoding()`：返回請求中的字符編碼方式 = getContentLength()`：返回請求的 Body 的長度
- `getHeader(String name)`：獲得 HTTP 協議定義的文件頭信息
- `getHeaders(String name)`：返回指定名字的 request Header 的所有值，結果是一個枚舉的實例
- `getHeaderNames()`：返回所以 request Header 的名字，結果是一個枚舉的實例
- `getInputStream()`：返回請求的輸入流，用於獲得請求中的數據
- `getMethod()`：獲得客戶端向服務器端傳送數據的方法
- `getParameter(String name)`：獲得客戶端傳送給服務器端的有 name 指定的參數值
- `getParameterNames()`：獲得客戶端傳送給服務器端的所有參數的名字，結果是一個枚舉的實例
- `getParameterValues(String name)`：獲得有 name 指定的參數的所有值
- `getProtocol()`：獲取客戶端向服務器端傳送數據所依據的協議名稱
- `getQueryString()`：獲得查詢字符串
- `getRequestURI()`：獲取發出請求字符串的客戶端地址
- `getRemoteAddr()`：獲取客戶端的 IP 地址
- `getRemoteHost()`：獲取客戶端的名字
- `getSession([Boolean create])`：返回和請求相關 Session
- `getServerName()`：獲取服務器的名字
- `getServletPath()`：獲取客戶端所請求的腳本文件的路徑
- `getServerPort()`：獲取服務器的端口號
- `removeAttribute(String name)`：刪除請求中的一個屬性

## request.getAttribute()和 request.getParameter()有何區別

**從獲取方向來看：**

`getParameter()`是獲取 POST/GET 傳遞的參數值；

`getAttribute()`是獲取對象容器中的數據值；

**從用途來看：**

`getParameter()`用於客戶端重定向時，即點擊了鏈接或提交按扭時傳值用，即用於在用表單或 url 重定向傳值時接收數據用。

`getAttribute()` 用於服務器端重定向時，即在 sevlet 中使用了 forward 函數,或 struts 中使用了
mapping.findForward。 getAttribute 只能收到程序用 setAttribute 傳過來的值。

另外，可以用 `setAttribute()`,`getAttribute()` 發送接收對象.而 `getParameter()` 顯然只能傳字符串。
`setAttribute()` 是應用服務器把這個對象放在該頁面所對應的一塊內存中去，當你的頁面服務器重定向到另一個頁面時，應用服務器會把這塊內存拷貝另一個頁面所對應的內存中。這樣`getAttribute()`就能取得你所設下的值，當然這種方法可以傳對象。session 也一樣，只是對象在內存中的生命週期不一樣而已。`getParameter()`只是應用服務器在分析你送上來的 request 頁面的文本時，取得你設在表單或 url 重定向時的值。

**總結：**

`getParameter()`返回的是 String,用於讀取提交的表單中的值;（獲取之後會根據實際需要轉換爲自己需要的相應類型，比如整型，日期類型啊等等）

`getAttribute()`返回的是 Object，需進行轉換,可用`setAttribute()`設置成任意對象，使用很靈活，可隨時用

## include 指令 include 的行爲的區別

**include 指令：** JSP 可以通過 include 指令來包含其他文件。被包含的文件可以是 JSP 文件、HTML 文件或文本文件。包含的文件就好像是該 JSP 文件的一部分，會被同時編譯執行。 語法格式如下：
<%@ include file="文件相對 url 地址" %>

i**nclude 動作：** `<jsp:include>`動作元素用來包含靜態和動態的文件。該動作把指定文件插入正在生成的頁面。語法格式如下：
<jsp:include page="相對 URL 地址" flush="true" />

## JSP 九大內置對象，七大動作，三大指令

[JSP 九大內置對象，七大動作，三大指令總結](http://blog.csdn.net/qq_34337272/article/details/64310849)

## 講解 JSP 中的四種作用域

JSP 中的四種作用域包括 page、request、session 和 application，具體來說：

- **page**代表與一個頁面相關的對象和屬性。
- **request**代表與 Web 客戶機發出的一個請求相關的對象和屬性。一個請求可能跨越多個頁面，涉及多個 Web 組件；需要在頁面顯示的臨時數據可以置於此作用域。
- **session**代表與某個用戶與服務器建立的一次會話相關的對象和屬性。跟某個用戶相關的數據應該放在用戶自己的 session 中。
- **application**代表與整個 Web 應用程序相關的對象和屬性，它實質上是跨越整個 Web 應用程序，包括多個頁面、請求和會話的一個全局作用域。

## 如何實現 JSP 或 Servlet 的單線程模式

對於 JSP 頁面，可以通過 page 指令進行設置。
`<%@page isThreadSafe="false"%>`

對於 Servlet，可以讓自定義的 Servlet 實現 SingleThreadModel 標識接口。

說明：如果將 JSP 或 Servlet 設置成單線程工作模式，會導致每個請求創建一個 Servlet 實例，這種實踐將導致嚴重的性能問題（服務器的內存壓力很大，還會導致頻繁的垃圾回收），所以通常情況下並不會這麼做。

## 實現會話跟蹤的技術有哪些

1. **使用 Cookie**

   向客戶端發送 Cookie

   ```java
   Cookie c =new Cookie("name","value"); //創建Cookie
   c.setMaxAge(60*60*24); //設置最大時效，此處設置的最大時效爲一天
   response.addCookie(c); //把Cookie放入到HTTP響應中
   ```

   從客戶端讀取 Cookie

   ```java
   String name ="name";
   Cookie[]cookies =request.getCookies();
   if(cookies !=null){
      for(int i= 0;i<cookies.length;i++){
       Cookie cookie =cookies[i];
       if(name.equals(cookis.getName()))
       //something is here.
       //you can get the value
       cookie.getValue();

      }
    }

   ```

   **優點:** 數據可以持久保存，不需要服務器資源，簡單，基於文本的 Key-Value

   **缺點:** 大小受到限制，用戶可以禁用 Cookie 功能，由於保存在本地，有一定的安全風險。

2. URL 重寫

   在 URL 中添加用戶會話的信息作爲請求的參數，或者將唯一的會話 ID 添加到 URL 結尾以標識一個會話。

   **優點：** 在 Cookie 被禁用的時候依然可以使用

   **缺點：** 必須對網站的 URL 進行編碼，所有頁面必須動態生成，不能用預先記錄下來的 URL 進行訪問。

3. 隱藏的表單域

   ```html
   <input type="hidden" name="session" value="..." />
   ```

   **優點：** Cookie 被禁時可以使用

   **缺點：** 所有頁面必須是表單提交之後的結果。

4. HttpSession

   在所有會話跟蹤技術中，HttpSession 對象是最強大也是功能最多的。當一個用戶第一次訪問某個網站時會自動創建 HttpSession，每個用戶可以訪問他自己的 HttpSession。可以通過 HttpServletRequest 對象的 getSession 方 法獲得 HttpSession，通過 HttpSession 的 setAttribute 方法可以將一個值放在 HttpSession 中，通過調用 HttpSession 對象的 getAttribute 方法，同時傳入屬性名就可以獲取保存在 HttpSession 中的對象。與上面三種方式不同的 是，HttpSession 放在服務器的內存中，因此不要將過大的對象放在裏面，即使目前的 Servlet 容器可以在內存將滿時將 HttpSession 中的對象移到其他存儲設備中，但是這樣勢必影響性能。添加到 HttpSession 中的值可以是任意 Java 對象，這個對象最好實現了 Serializable 接口，這樣 Servlet 容器在必要的時候可以將其序列化到文件中，否則在序列化時就會出現異常。

## Cookie 和 Session 的區別

Cookie 和 Session 都是用來跟蹤瀏覽器用戶身份的會話方式，但是兩者的應用場景不太一樣。

**Cookie 一般用來保存用戶信息** 比如 ① 我們在 Cookie 中保存已經登錄過得用戶信息，下次訪問網站的時候頁面可以自動幫你登錄的一些基本信息給填了；② 一般的網站都會有保持登錄也就是說下次你再訪問網站的時候就不需要重新登錄了，這是因爲用戶登錄的時候我們可以存放了一個 Token 在 Cookie 中，下次登錄的時候只需要根據 Token 值來查找用戶即可(爲了安全考慮，重新登錄一般要將 Token 重寫)；③ 登錄一次網站後訪問網站其他頁面不需要重新登錄。**Session 的主要作用就是通過服務端記錄用戶的狀態。** 典型的場景是購物車，當你要添加商品到購物車的時候，系統不知道是哪個用戶操作的，因爲 HTTP 協議是無狀態的。服務端給特定的用戶創建特定的 Session 之後就可以標識這個用戶並且跟蹤這個用戶了。

Cookie 數據保存在客戶端(瀏覽器端)，Session 數據保存在服務器端。

Cookie 存儲在客戶端中，而 Session 存儲在服務器上，相對來說 Session 安全性更高。如果使用 Cookie 的一些敏感信息不要寫入 Cookie 中，最好能將 Cookie 信息加密然後使用到的時候再去服務器端解密。

<!-- @include: @article-footer.snippet.md -->

---
title: 代碼命名指南
category: 代碼質量
---

我還記得我剛工作那一段時間， 項目 Code Review 的時候，我經常因爲變量命名不規範而被 “diss”!

究其原因還是自己那會經驗不足，而且，大學那會寫項目的時候不太注意這些問題，想着只要把功能實現出來就行了。

但是，工作中就不一樣，爲了代碼的可讀性、可維護性，項目組對於代碼質量的要求還是很高的！

前段時間，項目組新來的一個實習生也經常在 Code Review 因爲變量命名不規範而被 “diss”，這讓我想到自己剛到公司寫代碼那會的日子。

於是，我就簡單寫了這篇關於變量命名規範的文章，希望能對同樣有此困擾的小夥伴提供一些幫助。

確實，編程過程中，有太多太多讓我們頭疼的事情了，比如命名、維護其他人的代碼、寫測試、與其他人溝通交流等等。

據說之前在 Quora 網站，由接近 5000 名程序員票選出來的最難的事情就是“命名”。

大名鼎鼎的《重構》的作者老馬（Martin Fowler）曾經在[TwoHardThings](https://martinfowler.com/bliki/TwoHardThings.html)這篇文章中提到過 CS 領域有兩大最難的事情：一是 **緩存失效** ，一是 **程序命名** 。

![](https://oss.javaguide.cn/java-guide-blog/marting-naming.png)

這個句話實際上也是老馬引用別人的，類似的表達還有很多。比如分佈式系統領域有兩大最難的事情：一是 **保證消息順序** ，一是 **嚴格一次傳遞** 。

![](https://oss.javaguide.cn/java-guide-blog/20210629104844645.png)

今天咱們就單獨拎出 “**命名**” 來聊聊！

這篇文章配合我之前發的 [《編碼 5 分鐘，命名 2 小時？史上最全的 Java 命名規範參考！》](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247486449&idx=1&sn=c3b502529ff991c7180281bcc22877af&chksm=cea2443af9d5cd2c1c87049ed15ccf6f88275419c7dbe542406166a703b27d0f3ecf2af901f8&token=999884676&lang=zh_CN#rd) 這篇文章閱讀效果更佳哦！

## 爲什麼需要重視命名？

咱們需要先搞懂爲什麼要重視編程中的命名這一行爲，它對於我們的編碼工作有着什麼意義。

**爲什麼命名很重要呢？** 這是因爲 **好的命名即是註釋，別人一看到你的命名就知道你的變量、方法或者類是做什麼的！**

簡單來說就是 **別人根據你的命名就能知道你的代碼要表達的意思** （不過，前提這個人也要有基本的英語知識，對於一些編程中常見的單詞比較熟悉）。

簡單舉個例子說明一下命名的重要性。

《Clean Code》這本書明確指出：

> **好的代碼本身就是註釋，我們要儘量規範和美化自己的代碼來減少不必要的註釋。**
>
> **若編程語言足夠有表達力，就不需要註釋，儘量通過代碼來闡述。**
>
> 舉個例子：
>
> 去掉下面複雜的註釋，只需要創建一個與註釋所言同一事物的函數即可
>
> ```java
> // check to see if the employee is eligible for full benefits
> if ((employee.flags & HOURLY_FLAG) && (employee.age > 65))
> ```
>
> 應替換爲
>
> ```java
> if (employee.isEligibleForFullBenefits())
> ```

## 常見命名規則以及適用場景

這裏只介紹 3 種最常見的命名規範。

### 駝峯命名法（CamelCase）

駝峯命名法應該我們最常見的一個，這種命名方式使用大小寫混合的格式來區別各個單詞，並且單詞之間不使用空格隔開或者連接字符連接的命名方式

#### 大駝峯命名法（UpperCamelCase）

**類名需要使用大駝峯命名法（UpperCamelCase）**

正例：

```java
ServiceDiscovery、ServiceInstance、LruCacheFactory
```

反例：

```java
serviceDiscovery、Serviceinstance、LRUCacheFactory
```

#### 小駝峯命名法（lowerCamelCase）

**方法名、參數名、成員變量、局部變量需要使用小駝峯命名法（lowerCamelCase）。**

正例：

```java
getUserInfo()
createCustomThreadPool()
setNameFormat(String nameFormat)
Uservice userService;
```

反例：

```java
GetUserInfo()、CreateCustomThreadPool()、setNameFormat(String NameFormat)
Uservice user_service
```

### 蛇形命名法（snake_case）

**測試方法名、常量、枚舉名稱需要使用蛇形命名法（snake_case）**

在蛇形命名法中，各個單詞之間通過下劃線“\_”連接，比如`should_get_200_status_code_when_request_is_valid`、`CLIENT_CONNECT_SERVER_FAILURE`。

蛇形命名法的優勢是命名所需要的單詞比較多的時候，比如我把上面的命名通過小駝峯命名法給大家看一下：“shouldGet200StatusCodeWhenRequestIsValid”。

感覺如何？ 相比於使用蛇形命名法（snake_case）來說是不是不那麼易讀？

正例：

```java
@Test
void should_get_200_status_code_when_request_is_valid() {
  ......
}
```

反例：

```java
@Test
void shouldGet200StatusCodeWhenRequestIsValid() {
  ......
}
```

### 串式命名法（kebab-case）

在串式命名法中，各個單詞之間通過連接符“-”連接，比如`dubbo-registry`。

建議項目文件夾名稱使用串式命名法（kebab-case），比如 dubbo 項目的各個模塊的命名是下面這樣的。

![](https://oss.javaguide.cn/java-guide-blog/dubbo-naming.png)

## 常見命名規範

### Java 語言基本命名規範

**1、類名需要使用大駝峯命名法（UpperCamelCase）風格。方法名、參數名、成員變量、局部變量需要使用小駝峯命名法（lowerCamelCase）。**

**2、測試方法名、常量、枚舉名稱需要使用蛇形命名法（snake_case）**，比如`should_get_200_status_code_when_request_is_valid`、`CLIENT_CONNECT_SERVER_FAILURE`。並且，**測試方法名稱要求全部小寫，常量以及枚舉名稱需要全部大寫。**

**3、項目文件夾名稱使用串式命名法（kebab-case），比如`dubbo-registry`。**

**4、包名統一使用小寫，儘量使用單個名詞作爲包名，各個單詞通過 "." 分隔符連接，並且各個單詞必須爲單數。**

正例：`org.apache.dubbo.common.threadlocal`

反例：~~`org.apache_dubbo.Common.threadLocals`~~

**5、抽象類命名使用 Abstract 開頭**。

```java
//爲遠程傳輸部分抽象出來的一個抽象類（出處：Dubbo源碼）
public abstract class AbstractClient extends AbstractEndpoint implements Client {

}
```

**6、異常類命名使用 Exception 結尾。**

```java
//自定義的 NoSuchMethodException（出處：Dubbo源碼）
public class NoSuchMethodException extends RuntimeException {
    private static final long serialVersionUID = -2725364246023268766L;

    public NoSuchMethodException() {
        super();
    }

    public NoSuchMethodException(String msg) {
        super(msg);
    }
}
```

**7、測試類命名以它要測試的類的名稱開始，以 Test 結尾。**

```java
//爲 AnnotationUtils 類寫的測試類（出處：Dubbo源碼）
public class AnnotationUtilsTest {
  ......
}
```

POJO 類中布爾類型的變量，都不要加 is 前綴，否則部分框架解析會引起序列化錯誤。

如果模塊、接口、類、方法使用了設計模式，在命名時需體現出具體模式。

### 命名易讀性規範

**1、爲了能讓命名更加易懂和易讀，儘量不要縮寫/簡寫單詞，除非這些單詞已經被公認可以被這樣縮寫/簡寫。比如 `CustomThreadFactory` 不可以被寫成 ~~`CustomTF` 。**

**2、命名不像函數一樣要儘量追求短，可讀性強的名字優先於簡短的名字，雖然可讀性強的名字會比較長一點。** 這個對應我們上面說的第 1 點。

**3、避免無意義的命名，你起的每一個名字都要能表明意思。**

正例：`UserService userService;` `int userCount`;

反例: ~~`UserService service`~~ ~~`int count`~~

**4、避免命名過長（50 個字符以內最好），過長的命名難以閱讀並且醜陋。**

**5、不要使用拼音，更不要使用中文。** 不過像 alibaba、wuhan、taobao 這種國際通用名詞可以當做英文來看待。

正例：discount

反例：~~dazhe~~

## Codelf:變量命名神器?

這是一個由國人開發的網站，網上有很多人稱其爲變量命名神器， 我在實際使用了幾天之後感覺沒那麼好用。小夥伴們可以自行體驗一下，然後再給出自己的判斷。

Codelf 提供了在線網站版本，網址：[https://unbug.github.io/codelf/](https://unbug.github.io/codelf/)，具體使用情況如下：

我選擇了 Java 編程語言，然後搜索了“序列化”這個關鍵詞，然後它就返回了很多關於序列化的命名。

![](./pictures/Codelf.png)

並且，Codelf 還提供了 VS code 插件，看這個評價，看來大家還是很喜歡這款命名工具的。

![](./pictures/vscode-codelf.png)

## 相關閱讀推薦

1. 《阿里巴巴 Java 開發手冊》
2. 《Clean Code》
3. Google Java 代碼指南：<https://google.github.io/styleguide/javaguide.html>
4. 告別編碼 5 分鐘，命名 2 小時！史上最全的 Java 命名規範參考：<https://www.cnblogs.com/liqiangchn/p/12000361.html>

## 總結

作爲一個合格的程序員，小夥伴們應該都知道代碼表義的重要性。想要寫出高質量代碼，好的命名就是第一步！

好的命名對於其他人（包括你自己）理解你的代碼有着很大的幫助！你的代碼越容易被理解，可維護性就越強，側面也就說明你的代碼設計的也就越好！

在日常編碼過程中，我們需要謹記常見命名規範比如類名需要使用大駝峯命名法、不要使用拼音，更不要使用中文……。

另外，國人開發的一個叫做 Codelf 的網站被很多人稱爲“變量命名神器”，當你爲命名而頭疼的時候，你可以去參考一下上面提供的一些命名示例。

最後，祝願大家都不用再爲命名而困擾!

<!-- @include: @article-footer.snippet.md -->

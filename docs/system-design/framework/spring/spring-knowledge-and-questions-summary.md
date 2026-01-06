---
title: Spring常見面試題總結
category: 框架
tag:
  - Spring
---

<!-- @include: @small-advertisement.snippet.md -->

這篇文章主要是想通過一些問題，加深大家對於 Spring 的理解，所以不會涉及太多的代碼！

下面的很多問題我自己在使用 Spring 的過程中也並沒有注意，自己也是臨時查閱了很多資料和書籍補上的。網上也有一些很多關於 Spring 常見問題/面試題整理的文章，我感覺大部分都是互相 copy，而且很多問題也不是很好，有些回答也存在問題。所以，自己花了一週的業餘時間整理了一下，希望對大家有幫助。

## Spring 基礎

### 什麼是 Spring 框架?

Spring 是一款開源的輕量級 Java 開發框架，旨在提高開發人員的開發效率以及系統的可維護性。

我們一般說 Spring 框架指的都是 Spring Framework，它是很多模塊的集合，使用這些模塊可以很方便地協助我們進行開發，比如說 Spring 支持 IoC（Inversion of Control:控制反轉） 和 AOP(Aspect-Oriented Programming:面向切面編程)、可以很方便地對數據庫進行訪問、可以很方便地集成第三方組件（電子郵件，任務，調度，緩存等等）、對單元測試支持比較好、支持 RESTful Java 應用程序的開發。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/38ef122122de4375abcd27c3de8f60b4.png)

Spring 最核心的思想就是不重新造輪子，開箱即用，提高開發效率。

Spring 翻譯過來就是春天的意思，可見其目標和使命就是爲 Java 程序員帶來春天啊！感動！

🤐 多提一嘴：**語言的流行通常需要一個殺手級的應用，Spring 就是 Java 生態的一個殺手級的應用框架。**

Spring 提供的核心功能主要是 IoC 和 AOP。學習 Spring ，一定要把 IoC 和 AOP 的核心思想搞懂！

- Spring 官網：<https://spring.io/>
- GitHub 地址： <https://github.com/spring-projects/spring-framework>

### Spring 包含的模塊有哪些？

**Spring4.x 版本**：

![Spring4.x主要模塊](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/jvme0c60b4606711fc4a0b6faf03230247a.png)

**Spring5.x 版本**：

![Spring5.x主要模塊](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/20200831175708.png)

Spring5.x 版本中 Web 模塊的 Portlet 組件已經被廢棄掉，同時增加了用於異步響應式處理的 WebFlux 組件。

Spring 各個模塊的依賴關係如下：

![Spring 各個模塊的依賴關係](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/20200902100038.png)

#### Core Container

Spring 框架的核心模塊，也可以說是基礎模塊，主要提供 IoC 依賴注入功能的支持。Spring 其他所有的功能基本都需要依賴於該模塊，我們從上面那張 Spring 各個模塊的依賴關係圖就可以看出來。

- **spring-core**：Spring 框架基本的核心工具類。
- **spring-beans**：提供對 bean 的創建、配置和管理等功能的支持。
- **spring-context**：提供對國際化、事件傳播、資源加載等功能的支持。
- **spring-expression**：提供對表達式語言（Spring Expression Language） SpEL 的支持，只依賴於 core 模塊，不依賴於其他模塊，可以單獨使用。

#### AOP

- **spring-aspects**：該模塊爲與 AspectJ 的集成提供支持。
- **spring-aop**：提供了面向切面的編程實現。
- **spring-instrument**：提供了爲 JVM 添加代理（agent）的功能。 具體來講，它爲 Tomcat 提供了一個織入代理，能夠爲 Tomcat 傳遞類文 件，就像這些文件是被類加載器加載的一樣。沒有理解也沒關係，這個模塊的使用場景非常有限。

#### Data Access/Integration

- **spring-jdbc**：提供了對數據庫訪問的抽象 JDBC。不同的數據庫都有自己獨立的 API 用於操作數據庫，而 Java 程序只需要和 JDBC API 交互，這樣就屏蔽了數據庫的影響。
- **spring-tx**：提供對事務的支持。
- **spring-orm**：提供對 Hibernate、JPA、iBatis 等 ORM 框架的支持。
- **spring-oxm**：提供一個抽象層支撐 OXM(Object-to-XML-Mapping)，例如：JAXB、Castor、XMLBeans、JiBX 和 XStream 等。
- **spring-jms** : 消息服務。自 Spring Framework 4.1 以後，它還提供了對 spring-messaging 模塊的繼承。

#### Spring Web

- **spring-web**：對 Web 功能的實現提供一些最基礎的支持。
- **spring-webmvc**：提供對 Spring MVC 的實現。
- **spring-websocket**：提供了對 WebSocket 的支持，WebSocket 可以讓客戶端和服務端進行雙向通信。
- **spring-webflux**：提供對 WebFlux 的支持。WebFlux 是 Spring Framework 5.0 中引入的新的響應式框架。與 Spring MVC 不同，它不需要 Servlet API，是完全異步。

#### Messaging

**spring-messaging** 是從 Spring4.0 開始新加入的一個模塊，主要職責是爲 Spring 框架集成一些基礎的報文傳送應用。

#### Spring Test

Spring 團隊提倡測試驅動開發（TDD）。有了控制反轉 (IoC)的幫助，單元測試和集成測試變得更簡單。

Spring 的測試模塊對 JUnit（單元測試框架）、TestNG（類似 JUnit）、Mockito（主要用來 Mock 對象）、PowerMock（解決 Mockito 的問題比如無法模擬 final, static， private 方法）等等常用的測試框架支持的都比較好。

### ⭐️Spring,Spring MVC,Spring Boot 之間什麼關係?

很多人對 Spring,Spring MVC,Spring Boot 這三者傻傻分不清楚！這裏簡單介紹一下這三者，其實很簡單，沒有什麼高深的東西。

Spring 包含了多個功能模塊（上面剛剛提到過），其中最重要的是 Spring-Core（主要提供 IoC 依賴注入功能的支持） 模塊， Spring 中的其他模塊（比如 Spring MVC）的功能實現基本都需要依賴於該模塊。

下圖對應的是 Spring4.x 版本。目前最新的 5.x 版本中 Web 模塊的 Portlet 組件已經被廢棄掉，同時增加了用於異步響應式處理的 WebFlux 組件。

![Spring主要模塊](https://oss.javaguide.cn/github/javaguide/jvme0c60b4606711fc4a0b6faf03230247a.png)

Spring MVC 是 Spring 中的一個很重要的模塊，主要賦予 Spring 快速構建 MVC 架構的 Web 程序的能力。MVC 是模型(Model)、視圖(View)、控制器(Controller)的簡寫，其核心思想是通過將業務邏輯、數據、顯示分離來組織代碼。

![](https://oss.javaguide.cn/java-guide-blog/image-20210809181452421.png)

使用 Spring 進行開發各種配置過於麻煩比如開啓某些 Spring 特性時，需要用 XML 或 Java 進行顯式配置。於是，Spring Boot 誕生了！

Spring 旨在簡化 J2EE 企業應用程序開發。Spring Boot 旨在簡化 Spring 開發（減少配置文件，開箱即用！）。

Spring Boot 只是簡化了配置，如果你需要構建 MVC 架構的 Web 程序，你還是需要使用 Spring MVC 作爲 MVC 框架，只是說 Spring Boot 幫你簡化了 Spring MVC 的很多配置，真正做到開箱即用！

## Spring IoC

### ⭐️什麼是 IoC?

IoC （Inversion of Control ）即控制反轉/反轉控制。它是一種思想不是一個技術實現。描述的是：Java 開發領域對象的創建以及管理的問題。

例如：現有類 A 依賴於類 B

- **傳統的開發方式** ：往往是在類 A 中手動通過 new 關鍵字來 new 一個 B 的對象出來
- **使用 IoC 思想的開發方式** ：不通過 new 關鍵字來創建對象，而是通過 IoC 容器(Spring 框架) 來幫助我們實例化對象。我們需要哪個對象，直接從 IoC 容器裏面去取即可。

從以上兩種開發方式的對比來看：我們 “喪失了一個權力” (創建、管理對象的權力)，從而也得到了一個好處（不用再考慮對象的創建、管理等一系列的事情）

**爲什麼叫控制反轉?**

- **控制** ：指的是對象創建（實例化、管理）的權力
- **反轉** ：控制權交給外部環境（IoC 容器）

![IoC 圖解](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/IoC&Aop-ioc-illustration.png)

### ⭐️IoC 解決了什麼問題?

IoC 的思想就是兩方之間不互相依賴，由第三方容器來管理相關資源。這樣有什麼好處呢？

1. 對象之間的耦合度或者說依賴程度降低；
2. 資源變的容易管理；比如你用 Spring 容器提供的話很容易就可以實現一個單例。

例如：現有一個針對 User 的操作，利用 Service 和 Dao 兩層結構進行開發

在沒有使用 IoC 思想的情況下，Service 層想要使用 Dao 層的具體實現的話，需要通過 new 關鍵字在`UserServiceImpl` 中手動 new 出 `IUserDao` 的具體實現類 `UserDaoImpl`（不能直接 new 接口類）。

很完美，這種方式也是可以實現的，但是我們想象一下如下場景：

開發過程中突然接到一個新的需求，針對`IUserDao` 接口開發出另一個具體實現類。因爲 Server 層依賴了`IUserDao`的具體實現，所以我們需要修改`UserServiceImpl`中 new 的對象。如果只有一個類引用了`IUserDao`的具體實現，可能覺得還好，修改起來也不是很費力氣，但是如果有許許多多的地方都引用了`IUserDao`的具體實現的話，一旦需要更換`IUserDao` 的實現方式，那修改起來將會非常的頭疼。

![IoC&Aop-ioc-illustration-dao-service](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/IoC&Aop-ioc-illustration-dao-service.png)

使用 IoC 的思想，我們將對象的控制權（創建、管理）交由 IoC 容器去管理，我們在使用的時候直接向 IoC 容器 “要” 就可以了

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/IoC&Aop-ioc-illustration-dao.png)

### 什麼是 Spring Bean？

簡單來說，Bean 代指的就是那些被 IoC 容器所管理的對象。

我們需要告訴 IoC 容器幫助我們管理哪些對象，這個是通過配置元數據來定義的。配置元數據可以是 XML 文件、註解或者 Java 配置類。

```xml
<!-- Constructor-arg with 'value' attribute -->
<bean id="..." class="...">
   <constructor-arg value="..."/>
</bean>
```

下圖簡單地展示了 IoC 容器如何使用配置元數據來管理對象。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/062b422bd7ac4d53afd28fb74b2bc94d.png)

`org.springframework.beans`和 `org.springframework.context` 這兩個包是 IoC 實現的基礎，如果想要研究 IoC 相關的源碼的話，可以去看看

### 將一個類聲明爲 Bean 的註解有哪些?

- `@Component`：通用的註解，可標註任意類爲 `Spring` 組件。如果一個 Bean 不知道屬於哪個層，可以使用`@Component` 註解標註。
- `@Repository` : 對應持久層即 Dao 層，主要用於數據庫相關操作。
- `@Service` : 對應服務層，主要涉及一些複雜的邏輯，需要用到 Dao 層。
- `@Controller` : 對應 Spring MVC 控制層，主要用於接受用戶請求並調用 `Service` 層返回數據給前端頁面。

### @Component 和 @Bean 的區別是什麼？

- `@Component` 註解作用於類，而`@Bean`註解作用於方法。
- `@Component`通常是通過類路徑掃描來自動偵測以及自動裝配到 Spring 容器中（我們可以使用 `@ComponentScan` 註解定義要掃描的路徑從中找出標識了需要裝配的類自動裝配到 Spring 的 bean 容器中）。`@Bean` 註解通常是我們在標有該註解的方法中定義產生這個 bean,`@Bean`告訴了 Spring 這是某個類的實例，當我需要用它的時候還給我。
- `@Bean` 註解比 `@Component` 註解的自定義性更強，而且很多地方我們只能通過 `@Bean` 註解來註冊 bean。比如當我們引用第三方庫中的類需要裝配到 `Spring`容器時，則只能通過 `@Bean`來實現。

`@Bean`註解使用示例：

```java
@Configuration
public class AppConfig {
    @Bean
    public TransferService transferService() {
        return new TransferServiceImpl();
    }

}
```

上面的代碼相當於下面的 xml 配置

```xml
<beans>
    <bean id="transferService" class="com.acme.TransferServiceImpl"/>
</beans>
```

下面這個例子是通過 `@Component` 無法實現的。

```java
@Bean
public OneService getService(status) {
    case (status)  {
        when 1:
                return new serviceImpl1();
        when 2:
                return new serviceImpl2();
        when 3:
                return new serviceImpl3();
    }
}
```

### 注入 Bean 的註解有哪些？

Spring 內置的 `@Autowired` 以及 JDK 內置的 `@Resource` 和 `@Inject` 都可以用於注入 Bean。

| Annotation   | Package                            | Source       |
| ------------ | ---------------------------------- | ------------ |
| `@Autowired` | `org.springframework.bean.factory` | Spring 2.5+  |
| `@Resource`  | `javax.annotation`                 | Java JSR-250 |
| `@Inject`    | `javax.inject`                     | Java JSR-330 |

`@Autowired` 和`@Resource`使用的比較多一些。

### ⭐️@Autowired 和 @Resource 的區別是什麼？

`@Autowired` 是 Spring 內置的註解，默認注入邏輯爲**先按類型（byType）匹配，若存在多個同類型 Bean，則再嘗試按名稱（byName）篩選**。

具體來說：

1. 優先根據接口 / 類的類型在 Spring 容器中查找匹配的 Bean。若只找到一個符合類型的 Bean，直接注入，無需考慮名稱；
2. 若找到多個同類型的 Bean（例如一個接口有多個實現類），則會嘗試通過**屬性名或參數名**與 Bean 的名稱進行匹配（默認 Bean 名稱爲類名首字母小寫，除非通過 `@Bean(name = "...")` 或 `@Component("...")` 顯式指定）。

當一個接口存在多個實現類時：

- 若屬性名與某個 Bean 的名稱一致，則注入該 Bean；
- 若屬性名與所有 Bean 名稱都不匹配，會拋出 `NoUniqueBeanDefinitionException`，此時需要通過 `@Qualifier` 顯式指定要注入的 Bean 名稱。

舉例說明：

```java
// SmsService 接口有兩個實現類：SmsServiceImpl1、SmsServiceImpl2（均被 Spring 管理）

// 報錯：byType 匹配到多個 Bean，且屬性名 "smsService" 與兩個實現類的默認名稱（smsServiceImpl1、smsServiceImpl2）都不匹配
@Autowired
private SmsService smsService;

// 正確：屬性名 "smsServiceImpl1" 與實現類 SmsServiceImpl1 的默認名稱匹配
@Autowired
private SmsService smsServiceImpl1;

// 正確：通過 @Qualifier 顯式指定 Bean 名稱 "smsServiceImpl1"
@Autowired
@Qualifier(value = "smsServiceImpl1")
private SmsService smsService;
```

實際開發實踐中，我們還是建議通過 `@Qualifier` 註解來顯式指定名稱而不是依賴變量的名稱。

`@Resource` 源自 **JSR-250** 規範（標準 Java 規範），在 JDK 6 到 JDK 10 中，它確實存在於 JDK 提供的包中。不過，從 JDK 11 開始，它不再默認存在於 JDK 內部，你需要引入額外的依賴 `javax.annotation-api`才能使用。

Spring 對 `@Resource`（無參數情況）的處理邏輯如下：

1. **按名稱（byName）匹配：**默認取字段名（Field Name）作爲 bean 的名稱去容器中查找。如果找到了該名稱的 Bean，則直接注入。
2. **回退到按類型（byType）匹配：**如果**沒有**找到同名的 Bean，Spring 會退而求其次，嘗試根據字段的**類型**去查找。**按類型匹配的結果判定**
   - **找到 1 個 Bean**：注入成功。
   - **找到 0 個 Bean**：拋出異常 (`NoSuchBeanDefinitionException`)。
   - **找到 >1 個 Bean**：拋出異常 (`NoUniqueBeanDefinitionException`)。

`@Resource` 有兩個比較重要且日常開發常用的屬性：`name`（名稱）、`type`（類型）。

```java
public @interface Resource {
    String name() default "";
    Class<?> type() default Object.class;
}
```

如果僅指定 `name` 屬性則注入方式爲`byName`，如果僅指定`type`屬性則注入方式爲`byType`，如果同時指定`name` 和`type`屬性（不建議這麼做）則注入方式爲`byType`+`byName`。

```java
// 報錯，byName 和 byType 都無法匹配到 bean
@Resource
private SmsService smsService;
// 正確注入 SmsServiceImpl1 對象對應的 bean
@Resource
private SmsService smsServiceImpl1;
// 正確注入 SmsServiceImpl1 對象對應的 bean（比較推薦這種方式）
@Resource(name = "smsServiceImpl1")
private SmsService smsService;
```

**簡單總結一下**：

- `@Autowired` 是 Spring 提供的註解，`@Resource` 是 JDK 提供的註解。
- `Autowired` 默認的注入方式爲`byType`（根據類型進行匹配），`@Resource`默認注入方式爲 `byName`（根據名稱進行匹配）。
- 當一個接口存在多個實現類的情況下，`@Autowired` 和`@Resource`都需要通過名稱才能正確匹配到對應的 Bean。`Autowired` 可以通過 `@Qualifier` 註解來顯式指定名稱，`@Resource`可以通過 `name` 屬性來顯式指定名稱。
- `@Autowired` 支持在構造函數、方法、字段和參數上使用。`@Resource` 主要用於字段和方法上的注入，不支持在構造函數或參數上使用。

考慮到 `@Resource` 的語義更清晰（名稱優先），並且是 Java 標準，能減少對 Spring 框架的強耦合，我們通常**更推薦使用 `@Resource`**，尤其是在需要按名稱注入的場景下。而 `@Autowired` 配合構造器注入，在實現依賴注入的不可變性和強制性方面有優勢，也是一種非常好的實踐。

### 注入 Bean 的方式有哪些？

依賴注入 (Dependency Injection, DI) 的常見方式：

1. 構造函數注入：通過類的構造函數來注入依賴項。
1. Setter 注入：通過類的 Setter 方法來注入依賴項。
1. Field（字段） 注入：直接在類的字段上使用註解（如 `@Autowired` 或 `@Resource`）來注入依賴項。

構造函數注入示例：

```java
@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    //...
}
```

Setter 注入示例：

```java
@Service
public class UserService {

    private UserRepository userRepository;

    // 在 Spring 4.3 及以後的版本，特定情況下 @Autowired 可以省略不寫
    @Autowired
    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    //...
}
```

Field 注入示例：

```java
@Service
public class UserService {

    @Autowired
    private UserRepository userRepository;

    //...
}
```

### ⭐️構造函數注入還是 Setter 注入？

Spring 官方有對這個問題的回答：<https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html#beans-setter-injection>。

我這裏主要提取總結完善一下 Spring 官方的建議。

**Spring 官方推薦構造函數注入**，這種注入方式的優勢如下：

1. 依賴完整性：確保所有必需依賴在對象創建時就被注入，避免了空指針異常的風險。
2. 不可變性：有助於創建不可變對象，提高了線程安全性。
3. 初始化保證：組件在使用前已完全初始化，減少了潛在的錯誤。
4. 測試便利性：在單元測試中，可以直接通過構造函數傳入模擬的依賴項，而不必依賴 Spring 容器進行注入。

構造函數注入適合處理**必需的依賴項**，而 **Setter 注入** 則更適合**可選的依賴項**，這些依賴項可以有默認值或在對象生命週期中動態設置。雖然 `@Autowired` 可以用於 Setter 方法來處理必需的依賴項，但構造函數注入仍然是更好的選擇。

在某些情況下（例如第三方類不提供 Setter 方法），構造函數注入可能是**唯一的選擇**。

### ⭐️Bean 的作用域有哪些?

Spring 中 Bean 的作用域通常有下面幾種：

- **singleton** : IoC 容器中只有唯一的 bean 實例。Spring 中的 bean 默認都是單例的，是對單例設計模式的應用。
- **prototype** : 每次獲取都會創建一個新的 bean 實例。也就是說，連續 `getBean()` 兩次，得到的是不同的 Bean 實例。
- **request** （僅 Web 應用可用）: 每一次 HTTP 請求都會產生一個新的 bean（請求 bean），該 bean 僅在當前 HTTP request 內有效。
- **session** （僅 Web 應用可用） : 每一次來自新 session 的 HTTP 請求都會產生一個新的 bean（會話 bean），該 bean 僅在當前 HTTP session 內有效。
- **application/global-session** （僅 Web 應用可用）：每個 Web 應用在啓動時創建一個 Bean（應用 Bean），該 bean 僅在當前應用啓動時間內有效。
- **websocket** （僅 Web 應用可用）：每一次 WebSocket 會話產生一個新的 bean。

**如何配置 bean 的作用域呢？**

xml 方式：

```xml
<bean id="..." class="..." scope="singleton"></bean>
```

註解方式：

```java
@Bean
@Scope(value = ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public Person personPrototype() {
    return new Person();
}
```

### ⭐️Bean 是線程安全的嗎？

Spring 框架中的 Bean 是否線程安全，取決於其作用域和狀態。

我們這裏以最常用的兩種作用域 prototype 和 singleton 爲例介紹。幾乎所有場景的 Bean 作用域都是使用默認的 singleton ，重點關注 singleton 作用域即可。

prototype 作用域下，每次獲取都會創建一個新的 bean 實例，不存在資源競爭問題，所以不存在線程安全問題。singleton 作用域下，IoC 容器中只有唯一的 bean 實例，可能會存在資源競爭問題（取決於 Bean 是否有狀態）。如果這個 bean 是有狀態的話，那就存在線程安全問題（有狀態 Bean 是指包含可變的成員變量的對象）。

有狀態 Bean 示例：

```java
// 定義了一個購物車類，其中包含一個保存用戶的購物車裏商品的 List
@Component
public class ShoppingCart {
    private List<String> items = new ArrayList<>();

    public void addItem(String item) {
        items.add(item);
    }

    public List<String> getItems() {
        return items;
    }
}
```

不過，大部分 Bean 實際都是無狀態（沒有定義可變的成員變量）的（比如 Dao、Service），這種情況下， Bean 是線程安全的。

無狀態 Bean 示例：

```java
// 定義了一個用戶服務，它僅包含業務邏輯而不保存任何狀態。
@Component
public class UserService {

    public User findUserById(Long id) {
        //...
    }
    //...
}
```

對於有狀態單例 Bean 的線程安全問題，常見的三種解決辦法是：

1. **避免可變成員變量**: 儘量設計 Bean 爲無狀態。
2. **使用`ThreadLocal`**: 將可變成員變量保存在 `ThreadLocal` 中，確保線程獨立。
3. **使用同步機制**: 利用 `synchronized` 或 `ReentrantLock` 來進行同步控制，確保線程安全。

這裏以 `ThreadLocal`爲例，演示一下`ThreadLocal` 保存用戶登錄信息的場景：

```java
public class UserThreadLocal {

    private UserThreadLocal() {}

    private static final ThreadLocal<SysUser> LOCAL = ThreadLocal.withInitial(() -> null);

    public static void put(SysUser sysUser) {
        LOCAL.set(sysUser);
    }

    public static SysUser get() {
        return LOCAL.get();
    }

    public static void remove() {
        LOCAL.remove();
    }
}
```

### ⭐️Bean 的生命週期瞭解麼?

1. **創建 Bean 的實例**：Bean 容器首先會找到配置文件中的 Bean 定義，然後使用 Java 反射 API 來創建 Bean 的實例。
2. **Bean 屬性賦值/填充**：爲 Bean 設置相關屬性和依賴，例如`@Autowired` 等註解注入的對象、`@Value` 注入的值、`setter`方法或構造函數注入依賴和值、`@Resource`注入的各種資源。
3. **Bean 初始化**：
   - 如果 Bean 實現了 `BeanNameAware` 接口，調用 `setBeanName()`方法，傳入 Bean 的名字。
   - 如果 Bean 實現了 `BeanClassLoaderAware` 接口，調用 `setBeanClassLoader()`方法，傳入 `ClassLoader`對象的實例。
   - 如果 Bean 實現了 `BeanFactoryAware` 接口，調用 `setBeanFactory()`方法，傳入 `BeanFactory`對象的實例。
   - 與上面的類似，如果實現了其他 `*.Aware`接口，就調用相應的方法。
   - 如果有和加載這個 Bean 的 Spring 容器相關的 `BeanPostProcessor` 對象，執行`postProcessBeforeInitialization()` 方法
   - 如果 Bean 實現了`InitializingBean`接口，執行`afterPropertiesSet()`方法。
   - 如果 Bean 在配置文件中的定義包含 `init-method` 屬性，執行指定的方法。
   - 如果有和加載這個 Bean 的 Spring 容器相關的 `BeanPostProcessor` 對象，執行`postProcessAfterInitialization()` 方法。
4. **銷燬 Bean**：銷燬並不是說要立馬把 Bean 給銷燬掉，而是把 Bean 的銷燬方法先記錄下來，將來需要銷燬 Bean 或者銷燬容器的時候，就調用這些方法去釋放 Bean 所持有的資源。
   - 如果 Bean 實現了 `DisposableBean` 接口，執行 `destroy()` 方法。
   - 如果 Bean 在配置文件中的定義包含 `destroy-method` 屬性，執行指定的 Bean 銷燬方法。或者，也可以直接通過`@PreDestroy` 註解標記 Bean 銷燬之前執行的方法。

`AbstractAutowireCapableBeanFactory` 的 `doCreateBean()` 方法中能看到依次執行了這 4 個階段：

```java
protected Object doCreateBean(final String beanName, final RootBeanDefinition mbd, final @Nullable Object[] args)
    throws BeanCreationException {

    // 1. 創建 Bean 的實例
    BeanWrapper instanceWrapper = null;
    if (instanceWrapper == null) {
        instanceWrapper = createBeanInstance(beanName, mbd, args);
    }

    Object exposedObject = bean;
    try {
        // 2. Bean 屬性賦值/填充
        populateBean(beanName, mbd, instanceWrapper);
        // 3. Bean 初始化
        exposedObject = initializeBean(beanName, exposedObject, mbd);
    }

    // 4. 銷燬 Bean-註冊回調接口
    try {
        registerDisposableBeanIfNecessary(beanName, bean, mbd);
    }

    return exposedObject;
}
```

`Aware` 接口能讓 Bean 能拿到 Spring 容器資源。

Spring 中提供的 `Aware` 接口主要有：

1. `BeanNameAware`：注入當前 bean 對應 beanName；
2. `BeanClassLoaderAware`：注入加載當前 bean 的 ClassLoader；
3. `BeanFactoryAware`：注入當前 `BeanFactory` 容器的引用。

`BeanPostProcessor` 接口是 Spring 爲修改 Bean 提供的強大擴展點。

```java
public interface BeanPostProcessor {

	// 初始化前置處理
	default Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
		return bean;
	}

	// 初始化後置處理
	default Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
		return bean;
	}

}
```

- `postProcessBeforeInitialization`：Bean 實例化、屬性注入完成後，`InitializingBean#afterPropertiesSet`方法以及自定義的 `init-method` 方法之前執行；
- `postProcessAfterInitialization`：類似於上面，不過是在 `InitializingBean#afterPropertiesSet`方法以及自定義的 `init-method` 方法之後執行。

`InitializingBean` 和 `init-method` 是 Spring 爲 Bean 初始化提供的擴展點。

```java
public interface InitializingBean {
 // 初始化邏輯
	void afterPropertiesSet() throws Exception;
}
```

指定 `init-method` 方法，指定初始化方法：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="demo" class="com.chaycao.Demo" init-method="init()"/>

</beans>
```

**如何記憶呢？**

1. 整體上可以簡單分爲四步：實例化 —> 屬性賦值 —> 初始化 —> 銷燬。
2. 初始化這一步涉及到的步驟比較多，包含 `Aware` 接口的依賴注入、`BeanPostProcessor` 在初始化前後的處理以及 `InitializingBean` 和 `init-method` 的初始化操作。
3. 銷燬這一步會註冊相關銷燬回調接口，最後通過`DisposableBean` 和 `destory-method` 進行銷燬。

最後，再分享一張清晰的圖解（圖源：[如何記憶 Spring Bean 的生命週期](https://chaycao.github.io/2020/02/15/如何記憶Spring-Bean的生命週期.html)）。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/spring-bean-lifestyle.png)

## Spring AOP

### ⭐️談談自己對於 AOP 的瞭解

AOP(Aspect-Oriented Programming:面向切面編程)能夠將那些與業務無關，卻爲業務模塊所共同調用的邏輯或責任（例如事務處理、日誌管理、權限控制等）封裝起來，便於減少系統的重複代碼，降低模塊間的耦合度，並有利於未來的可拓展性和可維護性。

Spring AOP 就是基於動態代理的，如果要代理的對象，實現了某個接口，那麼 Spring AOP 會使用 **JDK Proxy**，去創建代理對象，而對於沒有實現接口的對象，就無法使用 JDK Proxy 去進行代理了，這時候 Spring AOP 會使用 **Cglib** 生成一個被代理對象的子類來作爲代理，如下圖所示：

![SpringAOPProcess](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/230ae587a322d6e4d09510161987d346.jpeg)

當然你也可以使用 **AspectJ** ！Spring AOP 已經集成了 AspectJ ，AspectJ 應該算的上是 Java 生態系統中最完整的 AOP 框架了。

AOP 切面編程涉及到的一些專業術語：

| 術語              |                                 含義                                  |
| :---------------- | :-------------------------------------------------------------------: |
| 目標(Target)      |                             被通知的對象                              |
| 代理(Proxy)       |                 向目標對象應用通知之後創建的代理對象                  |
| 連接點(JoinPoint) |             目標對象的所屬類中，定義的所有方法均爲連接點              |
| 切入點(Pointcut)  | 被切面攔截 / 增強的連接點（切入點一定是連接點，連接點不一定是切入點） |
| 通知(Advice)      |      增強的邏輯 / 代碼，也即攔截到目標對象的連接點之後要做的事情      |
| 切面(Aspect)      |                     切入點(Pointcut)+通知(Advice)                     |
| Weaving(織入)     |           將通知應用到目標對象，進而生成代理對象的過程動作            |

### ⭐️Spring AOP 和 AspectJ AOP 有什麼區別？

| 特性           | Spring AOP                                               | AspectJ                                    |
| -------------- | -------------------------------------------------------- | ------------------------------------------ |
| **增強方式**   | 運行時增強（基於動態代理）                               | 編譯時增強、類加載時增強（直接操作字節碼） |
| **切入點支持** | 方法級（Spring Bean 範圍內，不支持 final 和 staic 方法） | 方法級、字段、構造器、靜態方法等           |
| **性能**       | 運行時依賴代理，有一定開銷，切面多時性能較低             | 運行時無代理開銷，性能更高                 |
| **複雜性**     | 簡單，易用，適合大多數場景                               | 功能強大，但相對複雜                       |
| **使用場景**   | Spring 應用下比較簡單的 AOP 需求                         | 高性能、高複雜度的 AOP 需求                |

**如何選擇？**

- **功能考量**：AspectJ 支持更復雜的 AOP 場景，Spring AOP 更簡單易用。如果你需要增強 `final` 方法、靜態方法、字段訪問、構造器調用等，或者需要在非 Spring 管理的對象上應用增強邏輯，AspectJ 是唯一的選擇。
- **性能考量**：切面數量較少時兩者性能差異不大，但切面較多時 AspectJ 性能更優。

**一句話總結**：簡單場景優先使用 Spring AOP；複雜場景或高性能需求時，選擇 AspectJ。

### ⭐️AOP 常見的通知類型有哪些？

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/aspectj-advice-types.jpg)

- **Before**（前置通知）：目標對象的方法調用之前觸發
- **After** （後置通知）：目標對象的方法調用之後觸發
- **AfterReturning**（返回通知）：目標對象的方法調用完成，在返回結果值之後觸發
- **AfterThrowing**（異常通知）：目標對象的方法運行中拋出 / 觸發異常後觸發。AfterReturning 和 AfterThrowing 兩者互斥。如果方法調用成功無異常，則會有返回值；如果方法拋出了異常，則不會有返回值。
- **Around** （環繞通知）：編程式控制目標對象的方法調用。環繞通知是所有通知類型中可操作範圍最大的一種，因爲它可以直接拿到目標對象，以及要執行的方法，所以環繞通知可以任意的在目標對象的方法調用前後搞事，甚至不調用目標對象的方法

### 多個切面的執行順序如何控制？

1、通常使用`@Order` 註解直接定義切面順序

```java
// 值越小優先級越高
@Order(3)
@Component
@Aspect
public class LoggingAspect implements Ordered {
```

**2、實現`Ordered` 接口重寫 `getOrder` 方法。**

```java
@Component
@Aspect
public class LoggingAspect implements Ordered {

    // ....

    @Override
    public int getOrder() {
        // 返回值越小優先級越高
        return 1;
    }
}
```

## Spring MVC

### 說說自己對於 Spring MVC 瞭解?

MVC 是模型(Model)、視圖(View)、控制器(Controller)的簡寫，其核心思想是通過將業務邏輯、數據、顯示分離來組織代碼。

![](https://oss.javaguide.cn/java-guide-blog/image-20210809181452421.png)

網上有很多人說 MVC 不是設計模式，只是軟件設計規範，我個人更傾向於 MVC 同樣是衆多設計模式中的一種。**[java-design-patterns](https://github.com/iluwatar/java-design-patterns)** 項目中就有關於 MVC 的相關介紹。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/159b3d3e70dd45e6afa81bf06d09264e.png)

想要真正理解 Spring MVC，我們先來看看 Model 1 和 Model 2 這兩個沒有 Spring MVC 的時代。

**Model 1 時代**

很多學 Java 後端比較晚的朋友可能並沒有接觸過 Model 1 時代下的 JavaWeb 應用開發。在 Model1 模式下，整個 Web 應用幾乎全部用 JSP 頁面組成，只用少量的 JavaBean 來處理數據庫連接、訪問等操作。

這個模式下 JSP 即是控制層（Controller）又是表現層（View）。顯而易見，這種模式存在很多問題。比如控制邏輯和表現邏輯混雜在一起，導致代碼重用率極低；再比如前端和後端相互依賴，難以進行測試維護並且開發效率極低。

![mvc-mode1](https://oss.javaguide.cn/java-guide-blog/mvc-mode1.png)

**Model 2 時代**

學過 Servlet 並做過相關 Demo 的朋友應該瞭解“Java Bean(Model)+ JSP（View）+Servlet（Controller） ”這種開發模式，這就是早期的 JavaWeb MVC 開發模式。

- Model:系統涉及的數據，也就是 dao 和 bean。
- View：展示模型中的數據，只是用來展示。
- Controller：接受用戶請求，並將請求發送至 Model，最後返回數據給 JSP 並展示給用戶

![](https://oss.javaguide.cn/java-guide-blog/mvc-model2.png)

Model2 模式下還存在很多問題，Model2 的抽象和封裝程度還遠遠不夠，使用 Model2 進行開發時不可避免地會重複造輪子，這就大大降低了程序的可維護性和複用性。

於是，很多 JavaWeb 開發相關的 MVC 框架應運而生比如 Struts2，但是 Struts2 比較笨重。

**Spring MVC 時代**

隨着 Spring 輕量級開發框架的流行，Spring 生態圈出現了 Spring MVC 框架， Spring MVC 是當前最優秀的 MVC 框架。相比於 Struts2 ， Spring MVC 使用更加簡單和方便，開發效率更高，並且 Spring MVC 運行速度更快。

MVC 是一種設計模式，Spring MVC 是一款很優秀的 MVC 框架。Spring MVC 可以幫助我們進行更簡潔的 Web 層的開發，並且它天生與 Spring 框架集成。Spring MVC 下我們一般把後端項目分爲 Service 層（處理業務）、Dao 層（數據庫操作）、Entity 層（實體類）、Controller 層(控制層，返回數據給前臺頁面)。

### Spring MVC 的核心組件有哪些？

記住了下面這些組件，也就記住了 SpringMVC 的工作原理。

- **`DispatcherServlet`**：**核心的中央處理器**，負責接收請求、分發，並給予客戶端響應。
- **`HandlerMapping`**：**處理器映射器**，根據 URL 去匹配查找能處理的 `Handler` ，並會將請求涉及到的攔截器和 `Handler` 一起封裝。
- **`HandlerAdapter`**：**處理器適配器**，根據 `HandlerMapping` 找到的 `Handler` ，適配執行對應的 `Handler`；
- **`Handler`**：**請求處理器**，處理實際請求的處理器。
- **`ViewResolver`**：**視圖解析器**，根據 `Handler` 返回的邏輯視圖 / 視圖，解析並渲染真正的視圖，並傳遞給 `DispatcherServlet` 響應客戶端

### ⭐️SpringMVC 工作原理了解嗎?

**Spring MVC 原理如下圖所示：**

> SpringMVC 工作原理的圖解我沒有自己畫，直接圖省事在網上找了一個非常清晰直觀的，原出處不明。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/de6d2b213f112297298f3e223bf08f28.png)

**流程說明（重要）：**

1. 客戶端（瀏覽器）發送請求， `DispatcherServlet`攔截請求。
2. `DispatcherServlet` 根據請求信息調用 `HandlerMapping` 。`HandlerMapping` 根據 URL 去匹配查找能處理的 `Handler`（也就是我們平常說的 `Controller` 控制器） ，並會將請求涉及到的攔截器和 `Handler` 一起封裝。
3. `DispatcherServlet` 調用 `HandlerAdapter`適配器執行 `Handler` 。
4. `Handler` 完成對用戶請求的處理後，會返回一個 `ModelAndView` 對象給`DispatcherServlet`，`ModelAndView` 顧名思義，包含了數據模型以及相應的視圖的信息。`Model` 是返回的數據對象，`View` 是個邏輯上的 `View`。
5. `ViewResolver` 會根據邏輯 `View` 查找實際的 `View`。
6. `DispaterServlet` 把返回的 `Model` 傳給 `View`（視圖渲染）。
7. 把 `View` 返回給請求者（瀏覽器）

上述流程是傳統開發模式（JSP，Thymeleaf 等）的工作原理。然而現在主流的開發方式是前後端分離，這種情況下 Spring MVC 的 `View` 概念發生了一些變化。由於 `View` 通常由前端框架（Vue, React 等）來處理，後端不再負責渲染頁面，而是隻負責提供數據，因此：

- 前後端分離時，後端通常不再返回具體的視圖，而是返回**純數據**（通常是 JSON 格式），由前端負責渲染和展示。
- `View` 的部分在前後端分離的場景下往往不需要設置，Spring MVC 的控制器方法只需要返回數據，不再返回 `ModelAndView`，而是直接返回數據，Spring 會自動將其轉換爲 JSON 格式。相應的，`ViewResolver` 也將不再被使用。

怎麼做到呢？

- 使用 `@RestController` 註解代替傳統的 `@Controller` 註解，這樣所有方法默認會返回 JSON 格式的數據，而不是試圖解析視圖。
- 如果你使用的是 `@Controller`，可以結合 `@ResponseBody` 註解來返回 JSON。

### 統一異常處理怎麼做？

推薦使用註解的方式統一異常處理，具體會使用到 `@ControllerAdvice` + `@ExceptionHandler` 這兩個註解 。

```java
@ControllerAdvice
@ResponseBody
public class GlobalExceptionHandler {

    @ExceptionHandler(BaseException.class)
    public ResponseEntity<?> handleAppException(BaseException ex, HttpServletRequest request) {
      //......
    }

    @ExceptionHandler(value = ResourceNotFoundException.class)
    public ResponseEntity<ErrorReponse> handleResourceNotFoundException(ResourceNotFoundException ex, HttpServletRequest request) {
      //......
    }
}
```

這種異常處理方式下，會給所有或者指定的 `Controller` 織入異常處理的邏輯（AOP），當 `Controller` 中的方法拋出異常的時候，由被`@ExceptionHandler` 註解修飾的方法進行處理。

`ExceptionHandlerMethodResolver` 中 `getMappedMethod` 方法決定了異常具體被哪個被 `@ExceptionHandler` 註解修飾的方法處理異常。

```java
@Nullable
  private Method getMappedMethod(Class<? extends Throwable> exceptionType) {
    List<Class<? extends Throwable>> matches = new ArrayList<>();
    //找到可以處理的所有異常信息。mappedMethods 中存放了異常和處理異常的方法的對應關係
    for (Class<? extends Throwable> mappedException : this.mappedMethods.keySet()) {
      if (mappedException.isAssignableFrom(exceptionType)) {
        matches.add(mappedException);
      }
    }
    // 不爲空說明有方法處理異常
    if (!matches.isEmpty()) {
      // 按照匹配程度從小到大排序
      matches.sort(new ExceptionDepthComparator(exceptionType));
      // 返回處理異常的方法
      return this.mappedMethods.get(matches.get(0));
    }
    else {
      return null;
    }
  }
```

從源代碼看出：**`getMappedMethod()`會首先找到可以匹配處理異常的所有方法信息，然後對其進行從小到大的排序，最後取最小的那一個匹配的方法(即匹配度最高的那個)。**

## Spring 框架中用到了哪些設計模式？

> 關於下面這些設計模式的詳細介紹，可以看我寫的 [Spring 中的設計模式詳解](https://javaguide.cn/system-design/framework/spring/spring-design-patterns-summary.html) 這篇文章。

- **工廠設計模式** : Spring 使用工廠模式通過 `BeanFactory`、`ApplicationContext` 創建 bean 對象。
- **代理設計模式** : Spring AOP 功能的實現。
- **單例設計模式** : Spring 中的 Bean 默認都是單例的。
- **模板方法模式** : Spring 中 `jdbcTemplate`、`hibernateTemplate` 等以 Template 結尾的對數據庫操作的類，它們就使用到了模板模式。
- **包裝器設計模式** : 我們的項目需要連接多個數據庫，而且不同的客戶在每次訪問中根據需要會去訪問不同的數據庫。這種模式讓我們可以根據客戶的需求能夠動態切換不同的數據源。
- **觀察者模式:** Spring 事件驅動模型就是觀察者模式很經典的一個應用。
- **適配器模式** : Spring AOP 的增強或通知(Advice)使用到了適配器模式、spring MVC 中也是用到了適配器模式適配`Controller`。
- ……

## ⭐️Spring 的循環依賴

### Spring 循環依賴瞭解嗎，怎麼解決？

循環依賴是指 Bean 對象循環引用，是兩個或多個 Bean 之間相互持有對方的引用，例如 CircularDependencyA → CircularDependencyB → CircularDependencyA。

```java
@Component
public class CircularDependencyA {
    @Autowired
    private CircularDependencyB circB;
}

@Component
public class CircularDependencyB {
    @Autowired
    private CircularDependencyA circA;
}
```

單個對象的自我依賴也會出現循環依賴，但這種概率極低，屬於是代碼編寫錯誤。

```java
@Component
public class CircularDependencyA {
    @Autowired
    private CircularDependencyA circA;
}
```

Spring 框架通過使用三級緩存來解決這個問題，確保即使在循環依賴的情況下也能正確創建 Bean。

Spring 中的三級緩存其實就是三個 Map，如下：

```java
// 一級緩存
/** Cache of singleton objects: bean name to bean instance. */
private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);

// 二級緩存
/** Cache of early singleton objects: bean name to bean instance. */
private final Map<String, Object> earlySingletonObjects = new HashMap<>(16);

// 三級緩存
/** Cache of singleton factories: bean name to ObjectFactory. */
private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>(16);
```

簡單來說，Spring 的三級緩存包括：

1. **一級緩存（singletonObjects）**：存放最終形態的 Bean（已經實例化、屬性填充、初始化），單例池，爲“Spring 的單例屬性”⽽⽣。一般情況我們獲取 Bean 都是從這裏獲取的，但是並不是所有的 Bean 都在單例池裏面，例如原型 Bean 就不在裏面。
2. **二級緩存（earlySingletonObjects）**：存放過渡 Bean（半成品，尚未屬性填充），也就是三級緩存中`ObjectFactory`產生的對象，與三級緩存配合使用的，可以防止 AOP 的情況下，每次調用`ObjectFactory#getObject()`都是會產生新的代理對象的。
3. **三級緩存（singletonFactories）**：存放`ObjectFactory`，`ObjectFactory`的`getObject()`方法（最終調用的是`getEarlyBeanReference()`方法）可以生成原始 Bean 對象或者代理對象（如果 Bean 被 AOP 切面代理）。三級緩存只會對單例 Bean 生效。

接下來說一下 Spring 創建 Bean 的流程：

1. 先去 **一級緩存 `singletonObjects`** 中獲取，存在就返回；
2. 如果不存在或者對象正在創建中，於是去 **二級緩存 `earlySingletonObjects`** 中獲取；
3. 如果還沒有獲取到，就去 **三級緩存 `singletonFactories`** 中獲取，通過執行 `ObjectFacotry` 的 `getObject()` 就可以獲取該對象，獲取成功之後，從三級緩存移除，並將該對象加入到二級緩存中。

在三級緩存中存儲的是 `ObjectFacoty` ：

```java
public interface ObjectFactory<T> {
    T getObject() throws BeansException;
}
```

Spring 在創建 Bean 的時候，如果允許循環依賴的話，Spring 就會將剛剛實例化完成，但是屬性還沒有初始化完的 Bean 對象給提前暴露出去，這裏通過 `addSingletonFactory` 方法，向三級緩存中添加一個 `ObjectFactory` 對象：

```java
// AbstractAutowireCapableBeanFactory # doCreateBean #
public abstract class AbstractAutowireCapableBeanFactory ... {
	protected Object doCreateBean(...) {
        //...

        // 支撐循環依賴：將 ()->getEarlyBeanReference 作爲一個 ObjectFactory 對象的 getObject() 方法加入到三級緩存中
		addSingletonFactory(beanName, () -> getEarlyBeanReference(beanName, mbd, bean));
    }
}
```

那麼上邊在說 Spring 創建 Bean 的流程時說了，如果一級緩存、二級緩存都取不到對象時，會去三級緩存中通過 `ObjectFactory` 的 `getObject` 方法獲取對象。

```java
class A {
    // 使用了 B
    private B b;
}
class B {
    // 使用了 A
    private A a;
}
```

以上面的循環依賴代碼爲例，整個解決循環依賴的流程如下：

- 當 Spring 創建 A 之後，發現 A 依賴了 B ，又去創建 B，B 依賴了 A ，又去創建 A；
- 在 B 創建 A 的時候，那麼此時 A 就發生了循環依賴，由於 A 此時還沒有初始化完成，因此在 **一二級緩存** 中肯定沒有 A；
- 那麼此時就去三級緩存中調用 `getObject()` 方法去獲取 A 的 **前期暴露的對象** ，也就是調用上邊加入的 `getEarlyBeanReference()` 方法，生成一個 A 的 **前期暴露對象**；
- 然後就將這個 `ObjectFactory` 從三級緩存中移除，並且將前期暴露對象放入到二級緩存中，那麼 B 就將這個前期暴露對象注入到依賴，來支持循環依賴。

**只用兩級緩存夠嗎？** 在沒有 AOP 的情況下，確實可以只使用一級和二級緩存來解決循環依賴問題。但是，當涉及到 AOP 時，三級緩存就顯得非常重要了，因爲它確保了即使在 Bean 的創建過程中有多次對早期引用的請求，也始終只返回同一個代理對象，從而避免了同一個 Bean 有多個代理對象的問題。

**最後總結一下 Spring 如何解決三級緩存**：

在三級緩存這一塊，主要記一下 Spring 是如何支持循環依賴的即可，也就是如果發生循環依賴的話，就去 **三級緩存 `singletonFactories`** 中拿到三級緩存中存儲的 `ObjectFactory` 並調用它的 `getObject()` 方法來獲取這個循環依賴對象的前期暴露對象（雖然還沒初始化完成，但是可以拿到該對象在堆中的存儲地址了），並且將這個前期暴露對象放到二級緩存中，這樣在循環依賴時，就不會重複初始化了！

不過，這種機制也有一些缺點，比如增加了內存開銷（需要維護三級緩存，也就是三個 Map），降低了性能（需要進行多次檢查和轉換）。並且，還有少部分情況是不支持循環依賴的，比如非單例的 bean 和`@Async`註解的 bean 無法支持循環依賴。

### @Lazy 能解決循環依賴嗎？

`@Lazy` 用來標識類是否需要懶加載/延遲加載，可以作用在類上、方法上、構造器上、方法參數上、成員變量中。

Spring Boot 2.2 新增了**全局懶加載屬性**，開啓後全局 bean 被設置爲懶加載，需要時再去創建。

配置文件配置全局懶加載：

```properties
#默認false
spring.main.lazy-initialization=true
```

編碼的方式設置全局懶加載：

```java
SpringApplication springApplication=new SpringApplication(Start.class);
springApplication.setLazyInitialization(false);
springApplication.run(args);
```

如非必要，儘量不要用全局懶加載。全局懶加載會讓 Bean 第一次使用的時候加載會變慢，並且它會延遲應用程序問題的發現（當 Bean 被初始化時，問題纔會出現）。

如果一個 Bean 沒有被標記爲懶加載，那麼它會在 Spring IoC 容器啓動的過程中被創建和初始化。如果一個 Bean 被標記爲懶加載，那麼它不會在 Spring IoC 容器啓動時立即實例化，而是在第一次被請求時才創建。這可以幫助減少應用啓動時的初始化時間，也可以用來解決循環依賴問題。

循環依賴問題是如何通過`@Lazy` 解決的呢？這裏舉一個例子，比如說有兩個 Bean，A 和 B，他們之間發生了循環依賴，那麼 A 的構造器上添加 `@Lazy` 註解之後（延遲 Bean B 的實例化），加載的流程如下：

- 首先 Spring 會去創建 A 的 Bean，創建時需要注入 B 的屬性；
- 由於在 A 上標註了 `@Lazy` 註解，因此 Spring 會去創建一個 B 的代理對象，將這個代理對象注入到 A 中的 B 屬性；
- 之後開始執行 B 的實例化、初始化，在注入 B 中的 A 屬性時，此時 A 已經創建完畢了，就可以將 A 給注入進去。

從上面的加載流程可以看出： `@Lazy` 解決循環依賴的關鍵點在於代理對象的使用。

- **沒有 `@Lazy` 的情況下**：在 Spring 容器初始化 `A` 時會立即嘗試創建 `B`，而在創建 `B` 的過程中又會嘗試創建 `A`，最終導致循環依賴（即無限遞歸，最終拋出異常）。
- **使用 `@Lazy` 的情況下**：Spring 不會立即創建 `B`，而是會注入一個 `B` 的代理對象。由於此時 `B` 仍未被真正初始化，`A` 的初始化可以順利完成。等到 `A` 實例實際調用 `B` 的方法時，代理對象纔會觸發 `B` 的真正初始化。

`@Lazy` 能夠在一定程度上打破循環依賴鏈，允許 Spring 容器順利地完成 Bean 的創建和注入。但這並不是一個根本性的解決方案，尤其是在構造函數注入、複雜的多級依賴等場景中，`@Lazy` 無法有效地解決問題。因此，最佳實踐仍然是儘量避免設計上的循環依賴。

### SpringBoot 允許循環依賴發生麼？

SpringBoot 2.6.x 以前是默認允許循環依賴的，也就是說你的代碼出現了循環依賴問題，一般情況下也不會報錯。SpringBoot 2.6.x 以後官方不再推薦編寫存在循環依賴的代碼，建議開發者自己寫代碼的時候去減少不必要的互相依賴。這其實也是我們最應該去做的，循環依賴本身就是一種設計缺陷，我們不應該過度依賴 Spring 而忽視了編碼的規範和質量，說不定未來某個 SpringBoot 版本就徹底禁止循環依賴的代碼了。

SpringBoot 2.6.x 以後，如果你不想重構循環依賴的代碼的話，也可以採用下面這些方法：

- 在全局配置文件中設置允許循環依賴存在：`spring.main.allow-circular-references=true`。最簡單粗暴的方式，不太推薦。
- 在導致循環依賴的 Bean 上添加 `@Lazy` 註解，這是一種比較推薦的方式。`@Lazy` 用來標識類是否需要懶加載/延遲加載，可以作用在類上、方法上、構造器上、方法參數上、成員變量中。
- ……

## ⭐️Spring 事務

關於 Spring 事務的詳細介紹，可以看我寫的 [Spring 事務詳解](https://javaguide.cn/system-design/framework/spring/spring-transaction.html) 這篇文章。

### Spring 管理事務的方式有幾種？

- **編程式事務**：在代碼中硬編碼(在分佈式系統中推薦使用) : 通過 `TransactionTemplate`或者 `TransactionManager` 手動管理事務，事務範圍過大會出現事務未提交導致超時，因此事務要比鎖的粒度更小。
- **聲明式事務**：在 XML 配置文件中配置或者直接基於註解（單體應用或者簡單業務系統推薦使用） : 實際是通過 AOP 實現（基於`@Transactional` 的全註解方式使用最多）

### Spring 事務中哪幾種事務傳播行爲?

**事務傳播行爲是爲了解決業務層方法之間互相調用的事務問題**。

當事務方法被另一個事務方法調用時，必須指定事務應該如何傳播。例如：方法可能繼續在現有事務中運行，也可能開啓一個新事務，並在自己的事務中運行。

正確的事務傳播行爲可能的值如下:

**1.`TransactionDefinition.PROPAGATION_REQUIRED`**

使用的最多的一個事務傳播行爲，我們平時經常使用的`@Transactional`註解默認使用就是這個事務傳播行爲。如果當前存在事務，則加入該事務；如果當前沒有事務，則創建一個新的事務。

**`2.TransactionDefinition.PROPAGATION_REQUIRES_NEW`**

創建一個新的事務，如果當前存在事務，則把當前事務掛起。也就是說不管外部方法是否開啓事務，`Propagation.REQUIRES_NEW`修飾的內部方法會新開啓自己的事務，且開啓的事務相互獨立，互不幹擾。

**3.`TransactionDefinition.PROPAGATION_NESTED`**

如果當前存在事務，則創建一個事務作爲當前事務的嵌套事務來運行；如果當前沒有事務，則該取值等價於`TransactionDefinition.PROPAGATION_REQUIRED`。

**4.`TransactionDefinition.PROPAGATION_MANDATORY`**

如果當前存在事務，則加入該事務；如果當前沒有事務，則拋出異常。（mandatory：強制性）

這個使用的很少。

若是錯誤的配置以下 3 種事務傳播行爲，事務將不會發生回滾：

- **`TransactionDefinition.PROPAGATION_SUPPORTS`**: 如果當前存在事務，則加入該事務；如果當前沒有事務，則以非事務的方式繼續運行。
- **`TransactionDefinition.PROPAGATION_NOT_SUPPORTED`**: 以非事務方式運行，如果當前存在事務，則把當前事務掛起。
- **`TransactionDefinition.PROPAGATION_NEVER`**: 以非事務方式運行，如果當前存在事務，則拋出異常。

### Spring 事務中的隔離級別有哪幾種?

和事務傳播行爲這塊一樣，爲了方便使用，Spring 也相應地定義了一個枚舉類：`Isolation`

```java
public enum Isolation {

    DEFAULT(TransactionDefinition.ISOLATION_DEFAULT),
    READ_UNCOMMITTED(TransactionDefinition.ISOLATION_READ_UNCOMMITTED),
    READ_COMMITTED(TransactionDefinition.ISOLATION_READ_COMMITTED),
    REPEATABLE_READ(TransactionDefinition.ISOLATION_REPEATABLE_READ),
    SERIALIZABLE(TransactionDefinition.ISOLATION_SERIALIZABLE);

    private final int value;

    Isolation(int value) {
        this.value = value;
    }

    public int value() {
        return this.value;
    }

}
```

下面我依次對每一種事務隔離級別進行介紹：

- **`TransactionDefinition.ISOLATION_DEFAULT`** :使用後端數據庫默認的隔離級別，MySQL 默認採用的 `REPEATABLE_READ` 隔離級別 Oracle 默認採用的 `READ_COMMITTED` 隔離級別.
- **`TransactionDefinition.ISOLATION_READ_UNCOMMITTED`** :最低的隔離級別，使用這個隔離級別很少，因爲它允許讀取尚未提交的數據變更，**可能會導致髒讀、幻讀或不可重複讀**
- **`TransactionDefinition.ISOLATION_READ_COMMITTED`** : 允許讀取併發事務已經提交的數據，**可以阻止髒讀，但是幻讀或不可重複讀仍有可能發生**
- **`TransactionDefinition.ISOLATION_REPEATABLE_READ`** : 對同一字段的多次讀取結果都是一致的，除非數據是被本身事務自己所修改，**可以阻止髒讀和不可重複讀，但幻讀仍有可能發生。**
- **`TransactionDefinition.ISOLATION_SERIALIZABLE`** : 最高的隔離級別，完全服從 ACID 的隔離級別。所有的事務依次逐個執行，這樣事務之間就完全不可能產生幹擾，也就是說，**該級別可以防止髒讀、不可重複讀以及幻讀**。但是這將嚴重影響程序的性能。通常情況下也不會用到該級別。

### @Transactional(rollbackFor = Exception.class)註解瞭解嗎？

`Exception` 分爲運行時異常 `RuntimeException` 和非運行時異常。事務管理對於企業應用來說是至關重要的，即使出現異常情況，它也可以保證數據的一致性。

當 `@Transactional` 註解作用於類上時，該類的所有 public 方法將都具有該類型的事務屬性，同時，我們也可以在方法級別使用該標註來覆蓋類級別的定義。

`@Transactional` 註解默認回滾策略是只有在遇到`RuntimeException`(運行時異常) 或者 `Error` 時纔會回滾事務，而不會回滾 `Checked Exception`（受檢查異常）。這是因爲 Spring 認爲`RuntimeException`和 Error 是不可預期的錯誤，而受檢異常是可預期的錯誤，可以通過業務邏輯來處理。

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/spring-transactional-rollbackfor.png)

如果想要修改默認的回滾策略，可以使用 `@Transactional` 註解的 `rollbackFor` 和 `noRollbackFor` 屬性來指定哪些異常需要回滾，哪些異常不需要回滾。例如，如果想要讓所有的異常都回滾事務，可以使用如下的註解：

```java
@Transactional(rollbackFor = Exception.class)
public void someMethod() {
// some business logic
}
```

如果想要讓某些特定的異常不回滾事務，可以使用如下的註解：

```java
@Transactional(noRollbackFor = CustomException.class)
public void someMethod() {
// some business logic
}
```

## Spring Data JPA

JPA 重要的是實戰，這裏僅對小部分知識點進行總結。

### 如何使用 JPA 在數據庫中非持久化一個字段？

假如我們有下面一個類：

```java
@Entity(name="USER")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    @Column(name = "ID")
    private Long id;

    @Column(name="USER_NAME")
    private String userName;

    @Column(name="PASSWORD")
    private String password;

    private String secrect;

}
```

如果我們想讓`secrect` 這個字段不被持久化，也就是不被數據庫存儲怎麼辦？我們可以採用下面幾種方法：

```java
static String transient1; // not persistent because of static
final String transient2 = "Satish"; // not persistent because of final
transient String transient3; // not persistent because of transient
@Transient
String transient4; // not persistent because of @Transient
```

一般使用後面兩種方式比較多，我個人使用註解的方式比較多。

### JPA 的審計功能是做什麼的？有什麼用？

審計功能主要是幫助我們記錄數據庫操作的具體行爲比如某條記錄是誰創建的、什麼時間創建的、最後修改人是誰、最後修改時間是什麼時候。

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
@MappedSuperclass
@EntityListeners(value = AuditingEntityListener.class)
public abstract class AbstractAuditBase {

    @CreatedDate
    @Column(updatable = false)
    @JsonIgnore
    private Instant createdAt;

    @LastModifiedDate
    @JsonIgnore
    private Instant updatedAt;

    @CreatedBy
    @Column(updatable = false)
    @JsonIgnore
    private String createdBy;

    @LastModifiedBy
    @JsonIgnore
    private String updatedBy;
}
```

- `@CreatedDate`: 表示該字段爲創建時間字段，在這個實體被 insert 的時候，會設置值

- `@CreatedBy` :表示該字段爲創建人，在這個實體被 insert 的時候，會設置值

  `@LastModifiedDate`、`@LastModifiedBy`同理。

### 實體之間的關聯關係註解有哪些？

- `@OneToOne` : 一對一。
- `@ManyToMany`：多對多。
- `@OneToMany` : 一對多。
- `@ManyToOne`：多對一。

利用 `@ManyToOne` 和 `@OneToMany` 也可以表達多對多的關聯關係。

## Spring Security

Spring Security 重要的是實戰，這裏僅對小部分知識點進行總結。

### 有哪些控制請求訪問權限的方法？

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/image-20220728201854641.png)

- `permitAll()`：無條件允許任何形式訪問，不管你登錄還是沒有登錄。
- `anonymous()`：允許匿名訪問，也就是沒有登錄纔可以訪問。
- `denyAll()`：無條件決絕任何形式的訪問。
- `authenticated()`：只允許已認證的用戶訪問。
- `fullyAuthenticated()`：只允許已經登錄或者通過 remember-me 登錄的用戶訪問。
- `hasRole(String)` : 只允許指定的角色訪問。
- `hasAnyRole(String)` : 指定一個或者多個角色，滿足其一的用戶即可訪問。
- `hasAuthority(String)`：只允許具有指定權限的用戶訪問
- `hasAnyAuthority(String)`：指定一個或者多個權限，滿足其一的用戶即可訪問。
- `hasIpAddress(String)` : 只允許指定 ip 的用戶訪問。

### hasRole 和 hasAuthority 有區別嗎？

可以看看松哥的這篇文章：[Spring Security 中的 hasRole 和 hasAuthority 有區別嗎？](https://mp.weixin.qq.com/s/GTNOa2k9_n_H0w24upClRw)，介紹的比較詳細。

### ⭐️如何對密碼進行加密？

如果我們需要保存密碼這類敏感數據到數據庫的話，需要先加密再保存。

Spring Security 提供了多種加密算法的實現，開箱即用，非常方便。這些加密算法實現類的接口是 `PasswordEncoder` ，如果你想要自己實現一個加密算法的話，也需要實現 `PasswordEncoder` 接口。

`PasswordEncoder` 接口一共也就 3 個必須實現的方法。

```java
public interface PasswordEncoder {
    // 加密也就是對原始密碼進行編碼
    String encode(CharSequence var1);
    // 比對原始密碼和數據庫中保存的密碼
    boolean matches(CharSequence var1, String var2);
    // 判斷加密密碼是否需要再次進行加密，默認返回 false
    default boolean upgradeEncoding(String encodedPassword) {
        return false;
    }
}
```

![](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/image-20220728183540954.png)

官方推薦使用基於 bcrypt 強哈希函數的加密算法實現類。

### 如何優雅更換系統使用的加密算法？

如果我們在開發過程中，突然發現現有的加密算法無法滿足我們的需求，需要更換成另外一個加密算法，這個時候應該怎麼辦呢？

推薦的做法是通過 `DelegatingPasswordEncoder` 兼容多種不同的密碼加密方案，以適應不同的業務需求。

從名字也能看出來，`DelegatingPasswordEncoder` 其實就是一個代理類，並非是一種全新的加密算法，它做的事情就是代理上面提到的加密算法實現類。在 Spring Security 5.0 之後，默認就是基於 `DelegatingPasswordEncoder` 進行密碼加密的。

## 參考

- 《Spring 技術內幕》
- 《從零開始深入學習 Spring》：<https://juejin.cn/book/6857911863016390663>
- <http://www.cnblogs.com/wmyskxz/p/8820371.html>
- <https://www.journaldev.com/2696/spring-interview-questions-and-answers>
- <https://www.edureka.co/blog/interview-questions/spring-interview-questions/>
- <https://www.cnblogs.com/clwydjgs/p/9317849.html>
- <https://howtodoinjava.com/interview-questions/top-spring-interview-questions-with-answers/>
- <http://www.tomaszezula.com/2014/02/09/spring-series-part-5-component-vs-bean/>
- <https://stackoverflow.com/questions/34172888/difference-between-bean-and-autowired>

<!-- @include: @article-footer.snippet.md -->

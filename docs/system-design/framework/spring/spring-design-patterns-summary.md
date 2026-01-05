---
title: Spring 中的設計模式詳解
category: 框架
tag:
  - Spring
---

“JDK 中用到了哪些設計模式? Spring 中用到了哪些設計模式? ”這兩個問題，在面試中比較常見。

我在網上搜索了一下關於 Spring 中設計模式的講解幾乎都是千篇一律，而且大部分都年代久遠。所以，花了幾天時間自己總結了一下。

由於我的個人能力有限，文中如有任何錯誤各位都可以指出。另外，文章篇幅有限，對於設計模式以及一些源碼的解讀我只是一筆帶過，這篇文章的主要目的是回顧一下 Spring 中的設計模式。

## 控制反轉(IoC)和依賴注入(DI)

**IoC(Inversion of Control,控制反轉)** 是 Spring 中一個非常非常重要的概念，它不是什麼技術，而是一種解耦的設計思想。IoC 的主要目的是藉助於“第三方”(Spring 中的 IoC 容器) 實現具有依賴關係的對象之間的解耦(IOC 容器管理對象，你只管使用即可)，從而降低代碼之間的耦合度。

**IoC 是一個原則，而不是一個模式，以下模式（但不限於）實現了 IoC 原則。**

![ioc-patterns](https://oss.javaguide.cn/github/javaguide/ioc-patterns.png)

**Spring IoC 容器就像是一個工廠一樣，當我們需要創建一個對象的時候，只需要配置好配置文件/註解即可，完全不用考慮對象是如何被創建出來的。** IoC 容器負責創建對象，將對象連接在一起，配置這些對象，並從創建中處理這些對象的整個生命週期，直到它們被完全銷燬。

在實際項目中一個 Service 類如果有幾百甚至上千個類作爲它的底層，我們需要實例化這個 Service，你可能要每次都要搞清這個 Service 所有底層類的構造函數，這可能會把人逼瘋。如果利用 IOC 的話，你只需要配置好，然後在需要的地方引用就行了，這大大增加了項目的可維護性且降低了開發難度。

> 關於 Spring IOC 的理解，推薦看這一下知乎的一個回答：<https://www.zhihu.com/question/23277575/answer/169698662> ，非常不錯。

**控制反轉怎麼理解呢?** 舉個例子："對象 a 依賴了對象 b，當對象 a 需要使用 對象 b 的時候必須自己去創建。但是當系統引入了 IOC 容器後， 對象 a 和對象 b 之間就失去了直接的聯繫。這個時候，當對象 a 需要使用 對象 b 的時候， 我們可以指定 IOC 容器去創建一個對象 b 注入到對象 a 中"。 對象 a 獲得依賴對象 b 的過程,由主動行爲變爲了被動行爲，控制權反轉，這就是控制反轉名字的由來。

**DI(Dependency Inject,依賴注入)是實現控制反轉的一種設計模式，依賴注入就是將實例變量傳入到一個對象中去。**

## 工廠設計模式

Spring 使用工廠模式可以通過 `BeanFactory` 或 `ApplicationContext` 創建 bean 對象。

**兩者對比：**

- `BeanFactory`：延遲注入(使用到某個 bean 的時候纔會注入),相比於`ApplicationContext` 來說會佔用更少的內存，程序啓動速度更快。
- `ApplicationContext`：容器啓動的時候，不管你用沒用到，一次性創建所有 bean 。`BeanFactory` 僅提供了最基本的依賴注入支持，`ApplicationContext` 擴展了 `BeanFactory` ,除了有`BeanFactory`的功能還有額外更多功能，所以一般開發人員使用`ApplicationContext`會更多。

`ApplicationContext` 的三個實現類：

1. `ClassPathXmlApplication`：把上下文文件當成類路徑資源。
2. `FileSystemXmlApplication`：從文件系統中的 XML 文件載入上下文定義信息。
3. `XmlWebApplicationContext`：從 Web 系統中的 XML 文件載入上下文定義信息。

Example:

```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.FileSystemXmlApplicationContext;

public class App {
  public static void main(String[] args) {
    ApplicationContext context = new FileSystemXmlApplicationContext(
        "C:/work/IOC Containers/springframework.applicationcontext/src/main/resources/bean-factory-config.xml");

    HelloApplicationContext obj = (HelloApplicationContext) context.getBean("helloApplicationContext");
    obj.getMsg();
  }
}
```

## 單例設計模式

在我們的系統中，有一些對象其實我們只需要一個，比如說：線程池、緩存、對話框、註冊表、日誌對象、充當打印機、顯卡等設備驅動程序的對象。事實上，這一類對象只能有一個實例，如果製造出多個實例就可能會導致一些問題的產生，比如：程序的行爲異常、資源使用過量、或者不一致性的結果。

**使用單例模式的好處** :

- 對於頻繁使用的對象，可以省略創建對象所花費的時間，這對於那些重量級對象而言，是非常可觀的一筆系統開銷；
- 由於 new 操作的次數減少，因而對系統內存的使用頻率也會降低，這將減輕 GC 壓力，縮短 GC 停頓時間。

**Spring 中 bean 的默認作用域就是 singleton(單例)的。** 除了 singleton 作用域，Spring 中 bean 還有下面幾種作用域：

- **prototype** : 每次獲取都會創建一個新的 bean 實例。也就是說，連續 `getBean()` 兩次，得到的是不同的 Bean 實例。
- **request** （僅 Web 應用可用）: 每一次 HTTP 請求都會產生一個新的 bean（請求 bean），該 bean 僅在當前 HTTP request 內有效。
- **session** （僅 Web 應用可用） : 每一次來自新 session 的 HTTP 請求都會產生一個新的 bean（會話 bean），該 bean 僅在當前 HTTP session 內有效。
- **application/global-session** （僅 Web 應用可用）：每個 Web 應用在啓動時創建一個 Bean（應用 Bean），，該 bean 僅在當前應用啓動時間內有效。
- **websocket** （僅 Web 應用可用）：每一次 WebSocket 會話產生一個新的 bean。

Spring 通過 `ConcurrentHashMap` 實現單例註冊表的特殊方式實現單例模式。

Spring 實現單例的核心代碼如下：

```java
// 通過 ConcurrentHashMap（線程安全） 實現單例註冊表
private final Map<String, Object> singletonObjects = new ConcurrentHashMap<String, Object>(64);

public Object getSingleton(String beanName, ObjectFactory<?> singletonFactory) {
        Assert.notNull(beanName, "'beanName' must not be null");
        synchronized (this.singletonObjects) {
            // 檢查緩存中是否存在實例
            Object singletonObject = this.singletonObjects.get(beanName);
            if (singletonObject == null) {
                //...省略了很多代碼
                try {
                    singletonObject = singletonFactory.getObject();
                }
                //...省略了很多代碼
                // 如果實例對象在不存在，我們註冊到單例註冊表中。
                addSingleton(beanName, singletonObject);
            }
            return (singletonObject != NULL_OBJECT ? singletonObject : null);
        }
    }
    //將對象添加到單例註冊表
    protected void addSingleton(String beanName, Object singletonObject) {
            synchronized (this.singletonObjects) {
                this.singletonObjects.put(beanName, (singletonObject != null ? singletonObject : NULL_OBJECT));

            }
        }
}
```

**單例 Bean 存在線程安全問題嗎？**

大部分時候我們並沒有在項目中使用多線程，所以很少有人會關注這個問題。單例 Bean 存在線程問題，主要是因爲當多個線程操作同一個對象的時候是存在資源競爭的。

常見的有兩種解決辦法：

1. 在 Bean 中儘量避免定義可變的成員變量。
2. 在類中定義一個 `ThreadLocal` 成員變量，將需要的可變成員變量保存在 `ThreadLocal` 中（推薦的一種方式）。

不過，大部分 Bean 實際都是無狀態（沒有實例變量）的（比如 Dao、Service），這種情況下， Bean 是線程安全的。

## 代理設計模式

### 代理模式在 AOP 中的應用

**AOP(Aspect-Oriented Programming，面向切面編程)** 能夠將那些與業務無關，卻爲業務模塊所共同調用的邏輯或責任（例如事務處理、日誌管理、權限控制等）封裝起來，便於減少系統的重複代碼，降低模塊間的耦合度，並有利於未來的可拓展性和可維護性。

Spring AOP 就是基於動態代理的，如果要代理的對象，實現了某個接口，那麼 Spring AOP 會使用 **JDK Proxy**，去創建代理對象，而對於沒有實現接口的對象，就無法使用 JDK Proxy 去進行代理了，這時候 Spring AOP 會使用 **Cglib** 生成一個被代理對象的子類來作爲代理，如下圖所示：

![SpringAOPProcess](https://oss.javaguide.cn/github/javaguide/SpringAOPProcess.jpg)

當然，你也可以使用 AspectJ ,Spring AOP 已經集成了 AspectJ ，AspectJ 應該算的上是 Java 生態系統中最完整的 AOP 框架了。

使用 AOP 之後我們可以把一些通用功能抽象出來，在需要用到的地方直接使用即可，這樣大大簡化了代碼量。我們需要增加新功能時也方便，這樣也提高了系統擴展性。日誌功能、事務管理等等場景都用到了 AOP 。

### Spring AOP 和 AspectJ AOP 有什麼區別?

**Spring AOP 屬於運行時增強，而 AspectJ 是編譯時增強。** Spring AOP 基於代理(Proxying)，而 AspectJ 基於字節碼操作(Bytecode Manipulation)。

Spring AOP 已經集成了 AspectJ ，AspectJ 應該算的上是 Java 生態系統中最完整的 AOP 框架了。AspectJ 相比於 Spring AOP 功能更加強大，但是 Spring AOP 相對來說更簡單。

如果我們的切面比較少，那麼兩者性能差異不大。但是，當切面太多的話，最好選擇 AspectJ ，它比 Spring AOP 快很多。

## 模板方法

模板方法模式是一種行爲設計模式，它定義一個操作中的算法的骨架，而將一些步驟延遲到子類中。 模板方法使得子類可以不改變一個算法的結構即可重定義該算法的某些特定步驟的實現方式。

```java
public abstract class Template {
    //這是我們的模板方法
    public final void TemplateMethod(){
        PrimitiveOperation1();
        PrimitiveOperation2();
        PrimitiveOperation3();
    }

    protected void  PrimitiveOperation1(){
        //當前類實現
    }

    //被子類實現的方法
    protected abstract void PrimitiveOperation2();
    protected abstract void PrimitiveOperation3();

}
public class TemplateImpl extends Template {

    @Override
    public void PrimitiveOperation2() {
        //當前類實現
    }

    @Override
    public void PrimitiveOperation3() {
        //當前類實現
    }
}

```

Spring 中 `JdbcTemplate`、`HibernateTemplate` 等以 Template 結尾的對數據庫操作的類，它們就使用到了模板模式。一般情況下，我們都是使用繼承的方式來實現模板模式，但是 Spring 並沒有使用這種方式，而是使用 Callback 模式與模板方法模式配合，既達到了代碼複用的效果，同時增加了靈活性。

## 觀察者模式

觀察者模式是一種對象行爲型模式。它表示的是一種對象與對象之間具有依賴關係，當一個對象發生改變的時候，依賴這個對象的所有對象也會做出反應。Spring 事件驅動模型就是觀察者模式很經典的一個應用。Spring 事件驅動模型非常有用，在很多場景都可以解耦我們的代碼。比如我們每次添加商品的時候都需要重新更新商品索引，這個時候就可以利用觀察者模式來解決這個問題。

### Spring 事件驅動模型中的三種角色

#### 事件角色

`ApplicationEvent` (`org.springframework.context`包下)充當事件的角色,這是一個抽象類，它繼承了`java.util.EventObject`並實現了 `java.io.Serializable`接口。

Spring 中默認存在以下事件，他們都是對 `ApplicationContextEvent` 的實現(繼承自`ApplicationContextEvent`)：

- `ContextStartedEvent`：`ApplicationContext` 啓動後觸發的事件;
- `ContextStoppedEvent`：`ApplicationContext` 停止後觸發的事件;
- `ContextRefreshedEvent`：`ApplicationContext` 初始化或刷新完成後觸發的事件;
- `ContextClosedEvent`：`ApplicationContext` 關閉後觸發的事件。

![ApplicationEvent-Subclass](https://oss.javaguide.cn/github/javaguide/ApplicationEvent-Subclass.png)

#### 事件監聽者角色

`ApplicationListener` 充當了事件監聽者角色，它是一個接口，裏面只定義了一個 `onApplicationEvent()`方法來處理`ApplicationEvent`。`ApplicationListener`接口類源碼如下，可以看出接口定義看出接口中的事件只要實現了 `ApplicationEvent`就可以了。所以，在 Spring 中我們只要實現 `ApplicationListener` 接口的 `onApplicationEvent()` 方法即可完成監聽事件

```java
package org.springframework.context;
import java.util.EventListener;
@FunctionalInterface
public interface ApplicationListener<E extends ApplicationEvent> extends EventListener {
    void onApplicationEvent(E var1);
}
```

#### 事件發佈者角色

`ApplicationEventPublisher` 充當了事件的發佈者，它也是一個接口。

```java
@FunctionalInterface
public interface ApplicationEventPublisher {
    default void publishEvent(ApplicationEvent event) {
        this.publishEvent((Object)event);
    }

    void publishEvent(Object var1);
}

```

`ApplicationEventPublisher` 接口的`publishEvent()`這個方法在`AbstractApplicationContext`類中被實現，閱讀這個方法的實現，你會發現實際上事件真正是通過`ApplicationEventMulticaster`來廣播出去的。具體內容過多，就不在這裏分析了，後面可能會單獨寫一篇文章提到。

### Spring 的事件流程總結

1. 定義一個事件: 實現一個繼承自 `ApplicationEvent`，並且寫相應的構造函數；
2. 定義一個事件監聽者：實現 `ApplicationListener` 接口，重寫 `onApplicationEvent()` 方法；
3. 使用事件發佈者發佈消息: 可以通過 `ApplicationEventPublisher` 的 `publishEvent()` 方法發佈消息。

Example:

```java
// 定義一個事件,繼承自ApplicationEvent並且寫相應的構造函數
public class DemoEvent extends ApplicationEvent{
    private static final long serialVersionUID = 1L;

    private String message;

    public DemoEvent(Object source,String message){
        super(source);
        this.message = message;
    }

    public String getMessage() {
         return message;
          }


// 定義一個事件監聽者,實現ApplicationListener接口，重寫 onApplicationEvent() 方法；
@Component
public class DemoListener implements ApplicationListener<DemoEvent>{

    //使用onApplicationEvent接收消息
    @Override
    public void onApplicationEvent(DemoEvent event) {
        String msg = event.getMessage();
        System.out.println("接收到的信息是："+msg);
    }

}
// 發佈事件，可以通過ApplicationEventPublisher  的 publishEvent() 方法發佈消息。
@Component
public class DemoPublisher {

    @Autowired
    ApplicationContext applicationContext;

    public void publish(String message){
        //發佈事件
        applicationContext.publishEvent(new DemoEvent(this, message));
    }
}

```

當調用 `DemoPublisher` 的 `publish()` 方法的時候，比如 `demoPublisher.publish("你好")` ，控制檯就會打印出:`接收到的信息是：你好` 。

## 適配器模式

適配器模式(Adapter Pattern) 將一個接口轉換成客戶希望的另一個接口，適配器模式使接口不兼容的那些類可以一起工作。

### Spring AOP 中的適配器模式

我們知道 Spring AOP 的實現是基於代理模式，但是 Spring AOP 的增強或通知(Advice)使用到了適配器模式，與之相關的接口是`AdvisorAdapter` 。

Advice 常用的類型有：`BeforeAdvice`（目標方法調用前,前置通知）、`AfterAdvice`（目標方法調用後,後置通知）、`AfterReturningAdvice`(目標方法執行結束後，return 之前)等等。每個類型 Advice（通知）都有對應的攔截器:`MethodBeforeAdviceInterceptor`、`AfterReturningAdviceInterceptor`、`ThrowsAdviceInterceptor` 等等。

Spring 預定義的通知要通過對應的適配器，適配成 `MethodInterceptor` 接口(方法攔截器)類型的對象（如：`MethodBeforeAdviceAdapter` 通過調用 `getInterceptor` 方法，將 `MethodBeforeAdvice` 適配成 `MethodBeforeAdviceInterceptor` ）。

### Spring MVC 中的適配器模式

在 Spring MVC 中，`DispatcherServlet` 根據請求信息調用 `HandlerMapping`，解析請求對應的 `Handler`。解析到對應的 `Handler`（也就是我們平常說的 `Controller` 控制器）後，開始由`HandlerAdapter` 適配器處理。`HandlerAdapter` 作爲期望接口，具體的適配器實現類用於對目標類進行適配，`Controller` 作爲需要適配的類。

**爲什麼要在 Spring MVC 中使用適配器模式？**

Spring MVC 中的 `Controller` 種類衆多，不同類型的 `Controller` 通過不同的方法來對請求進行處理。如果不利用適配器模式的話，`DispatcherServlet` 直接獲取對應類型的 `Controller`，需要的自行來判斷，像下面這段代碼一樣：

```java
if(mappedHandler.getHandler() instanceof MultiActionController){
   ((MultiActionController)mappedHandler.getHandler()).xxx
}else if(mappedHandler.getHandler() instanceof XXX){
    ...
}else if(...){
   ...
}
```

假如我們再增加一個 `Controller`類型就要在上面代碼中再加入一行 判斷語句，這種形式就使得程序難以維護，也違反了設計模式中的開閉原則 – 對擴展開放，對修改關閉。

## 裝飾者模式

裝飾者模式可以動態地給對象添加一些額外的屬性或行爲。相比於使用繼承，裝飾者模式更加靈活。簡單點兒說就是當我們需要修改原有的功能，但我們又不願直接去修改原有的代碼時，設計一個 Decorator 套在原有代碼外面。其實在 JDK 中就有很多地方用到了裝飾者模式，比如 `InputStream`家族，`InputStream` 類下有 `FileInputStream` (讀取文件)、`BufferedInputStream` (增加緩存,使讀取文件速度大大提升)等子類都在不修改`InputStream` 代碼的情況下擴展了它的功能。

![裝飾者模式示意圖](https://oss.javaguide.cn/github/javaguide/Decorator.jpg)

Spring 中配置 DataSource 的時候，DataSource 可能是不同的數據庫和數據源。我們能否根據客戶的需求在少修改原有類的代碼下動態切換不同的數據源？這個時候就要用到裝飾者模式(這一點我自己還沒太理解具體原理)。Spring 中用到的包裝器模式在類名上含有 `Wrapper`或者 `Decorator`。這些類基本上都是動態地給一個對象添加一些額外的職責

## 總結

Spring 框架中用到了哪些設計模式？

- **工廠設計模式** : Spring 使用工廠模式通過 `BeanFactory`、`ApplicationContext` 創建 bean 對象。
- **代理設計模式** : Spring AOP 功能的實現。
- **單例設計模式** : Spring 中的 Bean 默認都是單例的。
- **模板方法模式** : Spring 中 `jdbcTemplate`、`hibernateTemplate` 等以 Template 結尾的對數據庫操作的類，它們就使用到了模板模式。
- **包裝器設計模式** : 我們的項目需要連接多個數據庫，而且不同的客戶在每次訪問中根據需要會去訪問不同的數據庫。這種模式讓我們可以根據客戶的需求能夠動態切換不同的數據源。
- **觀察者模式:** Spring 事件驅動模型就是觀察者模式很經典的一個應用。
- **適配器模式** :Spring AOP 的增強或通知(Advice)使用到了適配器模式、spring MVC 中也是用到了適配器模式適配`Controller`。
- ……

## 參考

- 《Spring 技術內幕》
- <https://blog.eduonix.com/java-programming-2/learn-design-patterns-used-spring-framework/>
- <https://www.tutorialsteacher.com/ioc/inversion-of-control>
- <https://design-patterns.readthedocs.io/zh_CN/latest/behavioral_patterns/observer.html>
- <https://juejin.im/post/5a8eb261f265da4e9e307230>
- <https://juejin.im/post/5ba28986f265da0abc2b6084>

<!-- @include: @article-footer.snippet.md -->

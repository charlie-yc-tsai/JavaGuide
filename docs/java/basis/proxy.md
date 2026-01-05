---
title: Java 代理模式詳解
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: 代理模式,靜態代理,動態代理,JDK 動態代理,CGLIB,橫切增強,設計模式
  - - meta
    - name: description
      content: 詳解 Java 代理模式的靜態與動態實現，理解 JDK/CGLIB 動態代理的原理與應用場景。
---

## 1. 代理模式

代理模式是一種比較好理解的設計模式。簡單來說就是 **我們使用代理對象來代替對真實對象(real object)的訪問，這樣就可以在不修改原目標對象的前提下，提供額外的功能操作，擴展目標對象的功能。**

**代理模式的主要作用是擴展目標對象的功能，比如說在目標對象的某個方法執行前後你可以增加一些自定義的操作。**

舉個例子：新娘找來了自己的姨媽來代替自己處理新郎的提問，新娘收到的提問都是經過姨媽處理過濾之後的。姨媽在這裏就可以看作是代理你的代理對象，代理的行爲（方法）是接收和回覆新郎的提問。

![Understanding the Proxy Design Pattern | by Mithun Sasidharan | Medium](https://oss.javaguide.cn/2020-8/1*DjWCgTFm-xqbhbNQVsaWQw.png)

<p style="text-align:right;font-size:13px;color:gray">https://medium.com/@mithunsasidharan/understanding-the-proxy-design-pattern-5e63fe38052a</p>

代理模式有靜態代理和動態代理兩種實現方式，我們 先來看一下靜態代理模式的實現。

## 2. 靜態代理

靜態代理中，我們對目標對象的每個方法的增強都是手動完成的（後面會具體演示代碼），非常不靈活（比如接口一旦新增加方法，目標對象和代理對象都要進行修改）且麻煩(需要對每個目標類都單獨寫一個代理類）。 實際應用場景非常非常少，日常開發幾乎看不到使用靜態代理的場景。

上面我們是從實現和應用角度來說的靜態代理，從 JVM 層面來說， **靜態代理在編譯時就將接口、實現類、代理類這些都變成了一個個實際的 class 文件。**

靜態代理實現步驟:

1. 定義一個接口及其實現類；
2. 創建一個代理類同樣實現這個接口
3. 將目標對象注入進代理類，然後在代理類的對應方法調用目標類中的對應方法。這樣的話，我們就可以通過代理類屏蔽對目標對象的訪問，並且可以在目標方法執行前後做一些自己想做的事情。

下面通過代碼展示！

**1.定義發送短信的接口**

```java
public interface SmsService {
    String send(String message);
}
```

**2.實現發送短信的接口**

```java
public class SmsServiceImpl implements SmsService {
    public String send(String message) {
        System.out.println("send message:" + message);
        return message;
    }
}
```

**3.創建代理類並同樣實現發送短信的接口**

```java
public class SmsProxy implements SmsService {

    private final SmsService smsService;

    public SmsProxy(SmsService smsService) {
        this.smsService = smsService;
    }

    @Override
    public String send(String message) {
        //調用方法之前，我們可以添加自己的操作
        System.out.println("before method send()");
        smsService.send(message);
        //調用方法之後，我們同樣可以添加自己的操作
        System.out.println("after method send()");
        return null;
    }
}
```

**4.實際使用**

```java
public class Main {
    public static void main(String[] args) {
        SmsService smsService = new SmsServiceImpl();
        SmsProxy smsProxy = new SmsProxy(smsService);
        smsProxy.send("java");
    }
}
```

運行上述代碼之後，控制檯打印出：

```bash
before method send()
send message:java
after method send()
```

可以輸出結果看出，我們已經增加了 `SmsServiceImpl` 的`send()`方法。

## 3. 動態代理

相比於靜態代理來說，動態代理更加靈活。我們不需要針對每個目標類都單獨創建一個代理類，並且也不需要我們必須實現接口，我們可以直接代理實現類( CGLIB 動態代理機制)。

**從 JVM 角度來說，動態代理是在運行時動態生成類字節碼，並加載到 JVM 中的。**

說到動態代理，Spring AOP、RPC 框架應該是兩個不得不提的，它們的實現都依賴了動態代理。

**動態代理在我們日常開發中使用的相對較少，但是在框架中的幾乎是必用的一門技術。學會了動態代理之後，對於我們理解和學習各種框架的原理也非常有幫助。**

就 Java 來說，動態代理的實現方式有很多種，比如 **JDK 動態代理**、**CGLIB 動態代理**等等。

[guide-rpc-framework](https://github.com/Snailclimb/guide-rpc-framework) 使用的是 JDK 動態代理，我們先來看看 JDK 動態代理的使用。

另外，雖然 [guide-rpc-framework](https://github.com/Snailclimb/guide-rpc-framework) 沒有用到 **CGLIB 動態代理** ，我們這裏還是簡單介紹一下其使用以及和**JDK 動態代理**的對比。

### 3.1. JDK 動態代理機制

#### 3.1.1. 介紹

**在 Java 動態代理機制中 `InvocationHandler` 接口和 `Proxy` 類是核心。**

`Proxy` 類中使用頻率最高的方法是：`newProxyInstance()` ，這個方法主要用來生成一個代理對象。

```java
    public static Object newProxyInstance(ClassLoader loader,
                                          Class<?>[] interfaces,
                                          InvocationHandler h)
        throws IllegalArgumentException
    {
        ......
    }
```

這個方法一共有 3 個參數：

1. **loader** :類加載器，用於加載代理對象。
2. **interfaces** : 被代理類實現的一些接口；
3. **h** : 實現了 `InvocationHandler` 接口的對象；

要實現動態代理的話，還必須需要實現`InvocationHandler` 來自定義處理邏輯。 當我們的動態代理對象調用一個方法時，這個方法的調用就會被轉發到實現`InvocationHandler` 接口類的 `invoke` 方法來調用。

```java
public interface InvocationHandler {

    /**
     * 當你使用代理對象調用方法的時候實際會調用到這個方法
     */
    public Object invoke(Object proxy, Method method, Object[] args)
        throws Throwable;
}
```

`invoke()` 方法有下面三個參數：

1. **proxy** :動態生成的代理類
2. **method** : 與代理類對象調用的方法相對應
3. **args** : 當前 method 方法的參數

也就是說：**你通過`Proxy` 類的 `newProxyInstance()` 創建的代理對象在調用方法的時候，實際會調用到實現`InvocationHandler` 接口的類的 `invoke()`方法。** 你可以在 `invoke()` 方法中自定義處理邏輯，比如在方法執行前後做什麼事情。

#### 3.1.2. JDK 動態代理類使用步驟

1. 定義一個接口及其實現類；
2. 自定義 `InvocationHandler` 並重寫`invoke`方法，在 `invoke` 方法中我們會調用原生方法（被代理類的方法）並自定義一些處理邏輯；
3. 通過 `Proxy.newProxyInstance(ClassLoader loader,Class<?>[] interfaces,InvocationHandler h)` 方法創建代理對象；

#### 3.1.3. 代碼示例

這樣說可能會有點空洞和難以理解，我上個例子，大家感受一下吧！

**1.定義發送短信的接口**

```java
public interface SmsService {
    String send(String message);
}
```

**2.實現發送短信的接口**

```java
public class SmsServiceImpl implements SmsService {
    public String send(String message) {
        System.out.println("send message:" + message);
        return message;
    }
}
```

**3.定義一個 JDK 動態代理類**

```java
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

/**
 * @author shuang.kou
 * @createTime 2020年05月11日 11:23:00
 */
public class DebugInvocationHandler implements InvocationHandler {
    /**
     * 代理類中的真實對象
     */
    private final Object target;

    public DebugInvocationHandler(Object target) {
        this.target = target;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws InvocationTargetException, IllegalAccessException {
        //調用方法之前，我們可以添加自己的操作
        System.out.println("before method " + method.getName());
        Object result = method.invoke(target, args);
        //調用方法之後，我們同樣可以添加自己的操作
        System.out.println("after method " + method.getName());
        return result;
    }
}

```

`invoke()` 方法: 當我們的動態代理對象調用原生方法的時候，最終實際上調用到的是 `invoke()` 方法，然後 `invoke()` 方法代替我們去調用了被代理對象的原生方法。

**4.獲取代理對象的工廠類**

```java
public class JdkProxyFactory {
    public static Object getProxy(Object target) {
        return Proxy.newProxyInstance(
                target.getClass().getClassLoader(), // 目標類的類加載器
                target.getClass().getInterfaces(),  // 代理需要實現的接口，可指定多個
                new DebugInvocationHandler(target)   // 代理對象對應的自定義 InvocationHandler
        );
    }
}
```

`getProxy()`：主要通過`Proxy.newProxyInstance（）`方法獲取某個類的代理對象

**5.實際使用**

```java
SmsService smsService = (SmsService) JdkProxyFactory.getProxy(new SmsServiceImpl());
smsService.send("java");
```

運行上述代碼之後，控制檯打印出：

```plain
before method send
send message:java
after method send
```

### 3.2. CGLIB 動態代理機制

#### 3.2.1. 介紹

**JDK 動態代理有一個最致命的問題是其只能代理實現了接口的類。**

**爲了解決這個問題，我們可以用 CGLIB 動態代理機制來避免。**

[CGLIB](https://github.com/cglib/cglib)(_Code Generation Library_)是一個基於[ASM](http://www.baeldung.com/java-asm)的字節碼生成庫，它允許我們在運行時對字節碼進行修改和動態生成。CGLIB 通過繼承方式實現代理。很多知名的開源框架都使用到了[CGLIB](https://github.com/cglib/cglib)， 例如 Spring 中的 AOP 模塊中：如果目標對象實現了接口，則默認採用 JDK 動態代理，否則採用 CGLIB 動態代理。

**在 CGLIB 動態代理機制中 `MethodInterceptor` 接口和 `Enhancer` 類是核心。**

你需要自定義 `MethodInterceptor` 並重寫 `intercept` 方法，`intercept` 用於攔截增強被代理類的方法。

```java
public interface MethodInterceptor
extends Callback{
    // 攔截被代理類中的方法
    public Object intercept(Object obj, java.lang.reflect.Method method, Object[] args,MethodProxy proxy) throws Throwable;
}

```

1. **obj** : 被代理的對象（需要增強的對象）
2. **method** : 被攔截的方法（需要增強的方法）
3. **args** : 方法入參
4. **proxy** : 用於調用原始方法

你可以通過 `Enhancer`類來動態獲取被代理類，當代理類調用方法的時候，實際調用的是 `MethodInterceptor` 中的 `intercept` 方法。

#### 3.2.2. CGLIB 動態代理類使用步驟

1. 定義一個類；
2. 自定義 `MethodInterceptor` 並重寫 `intercept` 方法，`intercept` 用於攔截增強被代理類的方法，和 JDK 動態代理中的 `invoke` 方法類似；
3. 通過 `Enhancer` 類的 `create()`創建代理類；

#### 3.2.3. 代碼示例

不同於 JDK 動態代理不需要額外的依賴。[CGLIB](https://github.com/cglib/cglib)(_Code Generation Library_) 實際是屬於一個開源項目，如果你要使用它的話，需要手動添加相關依賴。

```xml
<dependency>
  <groupId>cglib</groupId>
  <artifactId>cglib</artifactId>
  <version>3.3.0</version>
</dependency>
```

**1.實現一個使用阿里雲發送短信的類**

```java
package github.javaguide.dynamicProxy.cglibDynamicProxy;

public class AliSmsService {
    public String send(String message) {
        System.out.println("send message:" + message);
        return message;
    }
}
```

**2.自定義 `MethodInterceptor`（方法攔截器）**

```java
import net.sf.cglib.proxy.MethodInterceptor;
import net.sf.cglib.proxy.MethodProxy;

import java.lang.reflect.Method;

/**
 * 自定義MethodInterceptor
 */
public class DebugMethodInterceptor implements MethodInterceptor {


    /**
     * @param o           代理對象本身（注意不是原始對象，如果使用method.invoke(o, args)會導致循環調用）
     * @param method      被攔截的方法（需要增強的方法）
     * @param args        方法入參
     * @param methodProxy 高性能的方法調用機制，避免反射開銷
     */
    @Override
    public Object intercept(Object o, Method method, Object[] args, MethodProxy methodProxy) throws Throwable {
        //調用方法之前，我們可以添加自己的操作
        System.out.println("before method " + method.getName());
        Object object = methodProxy.invokeSuper(o, args);
        //調用方法之後，我們同樣可以添加自己的操作
        System.out.println("after method " + method.getName());
        return object;
    }

}
```

**3.獲取代理類**

```java
import net.sf.cglib.proxy.Enhancer;

public class CglibProxyFactory {

    public static Object getProxy(Class<?> clazz) {
        // 創建動態代理增強類
        Enhancer enhancer = new Enhancer();
        // 設置類加載器
        enhancer.setClassLoader(clazz.getClassLoader());
        // 設置被代理類
        enhancer.setSuperclass(clazz);
        // 設置方法攔截器
        enhancer.setCallback(new DebugMethodInterceptor());
        // 創建代理類
        return enhancer.create();
    }
}
```

**4.實際使用**

```java
AliSmsService aliSmsService = (AliSmsService) CglibProxyFactory.getProxy(AliSmsService.class);
aliSmsService.send("java");
```

運行上述代碼之後，控制檯打印出：

```bash
before method send
send message:java
after method send
```

### 3.3. JDK 動態代理和 CGLIB 動態代理對比

1. JDK 動態代理是官方的，它要求被代理的類必須實現接口。它的原理是動態生成一個接口的實現類來作爲代理。CGLIB 是第三方的，它不需要接口。它的原理是動態生成一個被代理類的子類來作爲代理。但也正因爲是繼承，所以它不能代理 `final` 的類，被代理的方法也不能是 `final` 或 `private` 。
2. 就二者的效率來說，大部分情況都是 JDK 動態代理更優秀，隨着 JDK 版本的升級，這個優勢更加明顯。

## 4. 靜態代理和動態代理的對比

靜態代理和動態代理的核心差異在於 **代理關係的確定時機、實現靈活性及維護成本** 。

| 對比維度         | 靜態代理 (Static Proxy)                                                                  | 動態代理 (Dynamic Proxy)                                                       |
| ---------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 代理關係確定時機 | 編譯期（編譯後生成固定的 `.class` 字節碼文件）                                           | 運行時（動態生成代理類字節碼並加載到 JVM）                                     |
| 實現方式         | 手動編寫代理類，需與目標類實現同一接口，一對一綁定                                       | 無需手動編寫代理類，通過 `Handler`/`Interceptor` 封裝增強邏輯，一對多複用      |
| 接口依賴         | 必須實現接口（代理類與目標類遵循同一接口規範）                                           | 支持代理接口或直接代理實現類                                                   |
| 代碼量與維護性   | 代碼量大（目標類越多，代理類越多），維護成本高；接口新增方法時，目標類與代理類需同步修改 | 代碼量極少（通用增強邏輯可複用），維護性好；與接口解耦，接口變更不影響代理邏輯 |
| 核心優勢         | 實現簡單、邏輯直觀，無額外框架依賴                                                       | 靈活性強、複用性高，降低重複編碼，適配複雜場景                                 |
| 典型應用場景     | 簡單的裝飾器模式、少量固定類的增強需求                                                   | Spring AOP、RPC 框架（如 Dubbo）、ORM 框架                                     |

## 5. 總結

這篇文章中主要介紹了代理模式的兩種實現：靜態代理以及動態代理。涵蓋了靜態代理和動態代理實戰、靜態代理和動態代理的區別、JDK 動態代理和 Cglib 動態代理區別等內容。

文中涉及到的所有源碼，你可以在這裏找到：[https://github.com/Snailclimb/guide-rpc-framework-learning/tree/master/src/main/java/github/javaguide/proxy](https://github.com/Snailclimb/guide-rpc-framework-learning/tree/master/src/main/java/github/javaguide/proxy) 。

<!-- @include: @article-footer.snippet.md -->

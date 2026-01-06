---
title: Java SPI 機制詳解
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: Java SPI機制
  - - meta
    - name: description
      content: SPI 即 Service Provider Interface ，字面意思就是：“服務提供者的接口”，我的理解是：專門提供給服務提供者或者擴展框架功能的開發者去使用的一個接口。SPI 將服務接口和具體的服務實現分離開來，將服務調用方和服務實現者解耦，能夠提升程序的擴展性、可維護性。修改或者替換服務實現並不需要修改調用方。
---

> 本文來自 [Kingshion](https://github.com/jjx0708) 投稿。歡迎更多朋友參與到 JavaGuide 的維護工作，這是一件非常有意義的事情。詳細信息請看：[JavaGuide 貢獻指南](https://javaguide.cn/javaguide/contribution-guideline.html) 。

面向對象設計鼓勵模塊間基於接口而非具體實現編程，以降低模塊間的耦合，遵循依賴倒置原則，並支持開閉原則（對擴展開放，對修改封閉）。然而，直接依賴具體實現會導致在替換實現時需要修改代碼，違背了開閉原則。爲了解決這個問題，SPI 應運而生，它提供了一種服務發現機制，允許在程序外部動態指定具體實現。這與控制反轉（IoC）的思想相似，將組件裝配的控制權移交給了程序之外。

SPI 機制也解決了 Java 類加載體系中雙親委派模型帶來的限制。[雙親委派模型](https://javaguide.cn/java/jvm/classloader.html)雖然保證了核心庫的安全性和一致性，但也限制了核心庫或擴展庫加載應用程序類路徑上的類（通常由第三方實現）。SPI 允許核心或擴展庫定義服務接口，第三方開發者提供並部署實現，SPI 服務加載機制則在運行時動態發現並加載這些實現。例如，JDBC 4.0 及之後版本利用 SPI 自動發現和加載數據庫驅動，開發者只需將驅動 JAR 包放置在類路徑下即可，無需使用`Class.forName()`顯式加載驅動類。

## SPI 介紹

### 何謂 SPI?

SPI 即 Service Provider Interface ，字面意思就是：“服務提供者的接口”，我的理解是：專門提供給服務提供者或者擴展框架功能的開發者去使用的一個接口。

SPI 將服務接口和具體的服務實現分離開來，將服務調用方和服務實現者解耦，能夠提升程序的擴展性、可維護性。修改或者替換服務實現並不需要修改調用方。

很多框架都使用了 Java 的 SPI 機制，比如：Spring 框架、數據庫加載驅動、日誌接口、以及 Dubbo 的擴展實現等等。

<img src="https://oss.javaguide.cn/github/javaguide/java/basis/spi/22e1830e0b0e4115a882751f6c417857tplv-k3u1fbpfcp-zoom-1.jpeg" style="zoom:50%;" />

### SPI 和 API 有什麼區別？

**那 SPI 和 API 有啥區別？**

說到 SPI 就不得不說一下 API（Application Programming Interface） 了，從廣義上來說它們都屬於接口，而且很容易混淆。下面先用一張圖說明一下：

![SPI VS API](https://oss.javaguide.cn/github/javaguide/java/basis/spi-vs-api.png)

一般模塊之間都是通過接口進行通訊，因此我們在服務調用方和服務實現方（也稱服務提供者）之間引入一個“接口”。

- 當實現方提供了接口和實現，我們可以通過調用實現方的接口從而擁有實現方給我們提供的能力，這就是 **API**。這種情況下，接口和實現都是放在實現方的包中。調用方通過接口調用實現方的功能，而不需要關心具體的實現細節。
- 當接口存在於調用方這邊時，這就是 **SPI** 。由接口調用方確定接口規則，然後由不同的廠商根據這個規則對這個接口進行實現，從而提供服務。

舉個通俗易懂的例子：公司 H 是一家科技公司，新設計了一款芯片，然後現在需要量產了，而市面上有好幾家芯片製造業公司，這個時候，只要 H 公司指定好了這芯片生產的標準（定義好了接口標準），那麼這些合作的芯片公司（服務提供者）就按照標準交付自家特色的芯片（提供不同方案的實現，但是給出來的結果是一樣的）。

## 實戰演示

SLF4J （Simple Logging Facade for Java）是 Java 的一個日誌門面（接口），其具體實現有幾種，比如：Logback、Log4j、Log4j2 等等，而且還可以切換，在切換日誌具體實現的時候我們是不需要更改項目代碼的，只需要在 Maven 依賴裏面修改一些 pom 依賴就好了。

![](https://oss.javaguide.cn/github/javaguide/java/basis/spi/image-20220723213306039-165858318917813.png)

這就是依賴 SPI 機制實現的，那我們接下來就實現一個簡易版本的日誌框架。

### Service Provider Interface

新建一個 Java 項目 `service-provider-interface` 目錄結構如下：（注意直接新建 Java 項目就好了，不用新建 Maven 項目，Maven 項目會涉及到一些編譯配置，如果有私服的話，直接 deploy 會比較方便，但是沒有的話，在過程中可能會遇到一些奇怪的問題。）

```plain
│  service-provider-interface.iml
│
├─.idea
│  │  .gitignore
│  │  misc.xml
│  │  modules.xml
│  └─ workspace.xml
│
└─src
    └─edu
        └─jiangxuan
            └─up
                └─spi
                        Logger.java
                        LoggerService.java
                        Main.class
```

新建 `Logger` 接口，這個就是 SPI ， 服務提供者接口，後面的服務提供者就要針對這個接口進行實現。

```java
package edu.jiangxuan.up.spi;

public interface Logger {
    void info(String msg);
    void debug(String msg);
}
```

接下來就是 `LoggerService` 類，這個主要是爲服務使用者（調用方）提供特定功能的。這個類也是實現 Java SPI 機制的關鍵所在，如果存在疑惑的話可以先往後面繼續看。

```java
package edu.jiangxuan.up.spi;

import java.util.ArrayList;
import java.util.List;
import java.util.ServiceLoader;

public class LoggerService {
    private static final LoggerService SERVICE = new LoggerService();

    private final Logger logger;

    private final List<Logger> loggerList;

    private LoggerService() {
        ServiceLoader<Logger> loader = ServiceLoader.load(Logger.class);
        List<Logger> list = new ArrayList<>();
        for (Logger log : loader) {
            list.add(log);
        }
        // LoggerList 是所有 ServiceProvider
        loggerList = list;
        if (!list.isEmpty()) {
            // Logger 只取一個
            logger = list.get(0);
        } else {
            logger = null;
        }
    }

    public static LoggerService getService() {
        return SERVICE;
    }

    public void info(String msg) {
        if (logger == null) {
            System.out.println("info 中沒有發現 Logger 服務提供者");
        } else {
            logger.info(msg);
        }
    }

    public void debug(String msg) {
        if (loggerList.isEmpty()) {
            System.out.println("debug 中沒有發現 Logger 服務提供者");
        }
        loggerList.forEach(log -> log.debug(msg));
    }
}
```

新建 `Main` 類（服務使用者，調用方），啓動程序查看結果。

```java
package org.spi.service;

public class Main {
    public static void main(String[] args) {
        LoggerService service = LoggerService.getService();

        service.info("Hello SPI");
        service.debug("Hello SPI");
    }
}
```

程序結果：

> info 中沒有發現 Logger 服務提供者
> debug 中沒有發現 Logger 服務提供者

此時我們只是空有接口，並沒有爲 `Logger` 接口提供任何的實現，所以輸出結果中沒有按照預期打印相應的結果。

你可以使用命令或者直接使用 IDEA 將整個程序直接打包成 jar 包。

### Service Provider

接下來新建一個項目用來實現 `Logger` 接口

新建項目 `service-provider` 目錄結構如下：

```plain
│  service-provider.iml
│
├─.idea
│  │  .gitignore
│  │  misc.xml
│  │  modules.xml
│  └─ workspace.xml
│
├─lib
│      service-provider-interface.jar
|
└─src
    ├─edu
    │  └─jiangxuan
    │      └─up
    │          └─spi
    │              └─service
    │                      Logback.java
    │
    └─META-INF
        └─services
                edu.jiangxuan.up.spi.Logger

```

新建 `Logback` 類

```java
package edu.jiangxuan.up.spi.service;

import edu.jiangxuan.up.spi.Logger;

public class Logback implements Logger {
    @Override
    public void info(String s) {
        System.out.println("Logback info 打印日誌：" + s);
    }

    @Override
    public void debug(String s) {
        System.out.println("Logback debug 打印日誌：" + s);
    }
}

```

將 `service-provider-interface` 的 jar 導入項目中。

新建 lib 目錄，然後將 jar 包拷貝過來，再添加到項目中。

![](https://oss.javaguide.cn/github/javaguide/java/basis/spi/523d5e25198444d3b112baf68ce49daetplv-k3u1fbpfcp-watermark.png)

再點擊 OK 。

![](https://oss.javaguide.cn/github/javaguide/java/basis/spi/f4ba0aa71e9b4d509b9159892a220850tplv-k3u1fbpfcp-watermark.png)

接下來就可以在項目中導入 jar 包裏面的一些類和方法了，就像 JDK 工具類導包一樣的。

實現 `Logger` 接口，在 `src` 目錄下新建 `META-INF/services` 文件夾，然後新建文件 `edu.jiangxuan.up.spi.Logger` （SPI 的全類名），文件裏面的內容是：`edu.jiangxuan.up.spi.service.Logback` （Logback 的全類名，即 SPI 的實現類的包名 + 類名）。

**這是 JDK SPI 機制 ServiceLoader 約定好的標準。**

這裏先大概解釋一下：Java 中的 SPI 機制就是在每次類加載的時候會先去找到 class 相對目錄下的 `META-INF` 文件夾下的 services 文件夾下的文件，將這個文件夾下面的所有文件先加載到內存中，然後根據這些文件的文件名和裏面的文件內容找到相應接口的具體實現類，找到實現類後就可以通過反射去生成對應的對象，保存在一個 list 列表裏面，所以可以通過迭代或者遍歷的方式拿到對應的實例對象，生成不同的實現。

所以會提出一些規範要求：文件名一定要是接口的全類名，然後裏面的內容一定要是實現類的全類名，實現類可以有多個，直接換行就好了，多個實現類的時候，會一個一個的迭代加載。

接下來同樣將 `service-provider` 項目打包成 jar 包，這個 jar 包就是服務提供方的實現。通常我們導入 maven 的 pom 依賴就有點類似這種，只不過我們現在沒有將這個 jar 包發佈到 maven 公共倉庫中，所以在需要使用的地方只能手動的添加到項目中。

### 效果展示

爲了更直觀的展示效果，我這裏再新建一個專門用來測試的工程項目：`java-spi-test`

然後先導入 `Logger` 的接口 jar 包，再導入具體的實現類的 jar 包。

![](https://oss.javaguide.cn/github/javaguide/java/basis/spi/image-20220723215812708-165858469599214.png)

新建 Main 方法測試：

```java
package edu.jiangxuan.up.service;

import edu.jiangxuan.up.spi.LoggerService;

public class TestJavaSPI {
    public static void main(String[] args) {
        LoggerService loggerService = LoggerService.getService();
        loggerService.info("你好");
        loggerService.debug("測試Java SPI 機制");
    }
}
```

運行結果如下：

> Logback info 打印日誌：你好
> Logback debug 打印日誌：測試 Java SPI 機制

說明導入 jar 包中的實現類生效了。

如果我們不導入具體的實現類的 jar 包，那麼此時程序運行的結果就會是：

> info 中沒有發現 Logger 服務提供者
> debug 中沒有發現 Logger 服務提供者

通過使用 SPI 機制，可以看出服務（`LoggerService`）和 服務提供者兩者之間的耦合度非常低，如果說我們想要換一種實現，那麼其實只需要修改 `service-provider` 項目中針對 `Logger` 接口的具體實現就可以了，只需要換一個 jar 包即可，也可以有在一個項目裏面有多個實現，這不就是 SLF4J 原理嗎？

如果某一天需求變更了，此時需要將日誌輸出到消息隊列，或者做一些別的操作，這個時候完全不需要更改 Logback 的實現，只需要新增一個服務實現（service-provider）可以通過在本項目裏面新增實現也可以從外部引入新的服務實現 jar 包。我們可以在服務(LoggerService)中選擇一個具體的 服務實現(service-provider) 來完成我們需要的操作。

那麼接下來我們具體來說說 Java SPI 工作的重點原理—— **ServiceLoader** 。

## ServiceLoader

### ServiceLoader 具體實現

想要使用 Java 的 SPI 機制是需要依賴 `ServiceLoader` 來實現的，那麼我們接下來看看 `ServiceLoader` 具體是怎麼做的：

`ServiceLoader` 是 JDK 提供的一個工具類， 位於`package java.util;`包下。

```plain
A facility to load implementations of a service.
```

這是 JDK 官方給的註釋：**一種加載服務實現的工具。**

再往下看，我們發現這個類是一個 `final` 類型的，所以是不可被繼承修改，同時它實現了 `Iterable` 接口。之所以實現了迭代器，是爲了方便後續我們能夠通過迭代的方式得到對應的服務實現。

```java
public final class ServiceLoader<S> implements Iterable<S>{ xxx...}
```

可以看到一個熟悉的常量定義：

`private static final String PREFIX = "META-INF/services/";`

下面是 `load` 方法：可以發現 `load` 方法支持兩種重載後的入參；

```java
public static <S> ServiceLoader<S> load(Class<S> service) {
    ClassLoader cl = Thread.currentThread().getContextClassLoader();
    return ServiceLoader.load(service, cl);
}

public static <S> ServiceLoader<S> load(Class<S> service,
                                        ClassLoader loader) {
    return new ServiceLoader<>(service, loader);
}

private ServiceLoader(Class<S> svc, ClassLoader cl) {
    service = Objects.requireNonNull(svc, "Service interface cannot be null");
    loader = (cl == null) ? ClassLoader.getSystemClassLoader() : cl;
    acc = (System.getSecurityManager() != null) ? AccessController.getContext() : null;
    reload();
}

public void reload() {
    providers.clear();
    lookupIterator = new LazyIterator(service, loader);
}
```

其解決第三方類加載的機制其實就蘊含在 `ClassLoader cl = Thread.currentThread().getContextClassLoader();` 中，`cl` 就是**線程上下文類加載器**（Thread Context ClassLoader）。這是每個線程持有的類加載器，JDK 的設計允許應用程序或容器（如 Web 應用服務器）設置這個類加載器，以便核心類庫能夠通過它來加載應用程序類。

線程上下文類加載器默認情況下是應用程序類加載器（Application ClassLoader），它負責加載 classpath 上的類。當核心庫需要加載應用程序提供的類時，它可以使用線程上下文類加載器來完成。這樣，即使是由引導類加載器加載的核心庫代碼，也能夠加載並使用由應用程序類加載器加載的類。

根據代碼的調用順序，在 `reload()` 方法中是通過一個內部類 `LazyIterator` 實現的。先繼續往下面看。

`ServiceLoader` 實現了 `Iterable` 接口的方法後，具有了迭代的能力，在這個 `iterator` 方法被調用時，首先會在 `ServiceLoader` 的 `Provider` 緩存中進行查找，如果緩存中沒有命中那麼則在 `LazyIterator` 中進行查找。

```java

public Iterator<S> iterator() {
    return new Iterator<S>() {

        Iterator<Map.Entry<String, S>> knownProviders
                = providers.entrySet().iterator();

        public boolean hasNext() {
            if (knownProviders.hasNext())
                return true;
            return lookupIterator.hasNext(); // 調用 LazyIterator
        }

        public S next() {
            if (knownProviders.hasNext())
                return knownProviders.next().getValue();
            return lookupIterator.next(); // 調用 LazyIterator
        }

        public void remove() {
            throw new UnsupportedOperationException();
        }

    };
}
```

在調用 `LazyIterator` 時，具體實現如下：

```java

public boolean hasNext() {
    if (acc == null) {
        return hasNextService();
    } else {
        PrivilegedAction<Boolean> action = new PrivilegedAction<Boolean>() {
            public Boolean run() {
                return hasNextService();
            }
        };
        return AccessController.doPrivileged(action, acc);
    }
}

private boolean hasNextService() {
    if (nextName != null) {
        return true;
    }
    if (configs == null) {
        try {
            //通過PREFIX（META-INF/services/）和類名 獲取對應的配置文件，得到具體的實現類
            String fullName = PREFIX + service.getName();
            if (loader == null)
                configs = ClassLoader.getSystemResources(fullName);
            else
                configs = loader.getResources(fullName);
        } catch (IOException x) {
            fail(service, "Error locating configuration files", x);
        }
    }
    while ((pending == null) || !pending.hasNext()) {
        if (!configs.hasMoreElements()) {
            return false;
        }
        pending = parse(service, configs.nextElement());
    }
    nextName = pending.next();
    return true;
}


public S next() {
    if (acc == null) {
        return nextService();
    } else {
        PrivilegedAction<S> action = new PrivilegedAction<S>() {
            public S run() {
                return nextService();
            }
        };
        return AccessController.doPrivileged(action, acc);
    }
}

private S nextService() {
    if (!hasNextService())
        throw new NoSuchElementException();
    String cn = nextName;
    nextName = null;
    Class<?> c = null;
    try {
        c = Class.forName(cn, false, loader);
    } catch (ClassNotFoundException x) {
        fail(service,
                "Provider " + cn + " not found");
    }
    if (!service.isAssignableFrom(c)) {
        fail(service,
                "Provider " + cn + " not a subtype");
    }
    try {
        S p = service.cast(c.newInstance());
        providers.put(cn, p);
        return p;
    } catch (Throwable x) {
        fail(service,
                "Provider " + cn + " could not be instantiated",
                x);
    }
    throw new Error();          // This cannot happen
}
```

可能很多人看這個會覺得有點複雜，沒關係，我這邊實現了一個簡單的 `ServiceLoader` 的小模型，流程和原理都是保持一致的，可以先從自己實現一個簡易版本的開始學：

### 自己實現一個 ServiceLoader

我先把代碼貼出來：

```java
package edu.jiangxuan.up.service;

import java.io.BufferedReader;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.lang.reflect.Constructor;
import java.net.URL;
import java.net.URLConnection;
import java.util.ArrayList;
import java.util.Enumeration;
import java.util.List;

public class MyServiceLoader<S> {

    // 對應的接口 Class 模板
    private final Class<S> service;

    // 對應實現類的 可以有多個，用 List 進行封裝
    private final List<S> providers = new ArrayList<>();

    // 類加載器
    private final ClassLoader classLoader;

    // 暴露給外部使用的方法，通過調用這個方法可以開始加載自己定製的實現流程。
    public static <S> MyServiceLoader<S> load(Class<S> service) {
        return new MyServiceLoader<>(service);
    }

    // 構造方法私有化
    private MyServiceLoader(Class<S> service) {
        this.service = service;
        this.classLoader = Thread.currentThread().getContextClassLoader();
        doLoad();
    }

    // 關鍵方法，加載具體實現類的邏輯
    private void doLoad() {
        try {
            // 讀取所有 jar 包裏面 META-INF/services 包下面的文件，這個文件名就是接口名，然後文件裏面的內容就是具體的實現類的路徑加全類名
            Enumeration<URL> urls = classLoader.getResources("META-INF/services/" + service.getName());
            // 挨個遍歷取到的文件
            while (urls.hasMoreElements()) {
                // 取出當前的文件
                URL url = urls.nextElement();
                System.out.println("File = " + url.getPath());
                // 建立鏈接
                URLConnection urlConnection = url.openConnection();
                urlConnection.setUseCaches(false);
                // 獲取文件輸入流
                InputStream inputStream = urlConnection.getInputStream();
                // 從文件輸入流獲取緩存
                BufferedReader bufferedReader = new BufferedReader(new InputStreamReader(inputStream));
                // 從文件內容裏面得到實現類的全類名
                String className = bufferedReader.readLine();

                while (className != null) {
                    // 通過反射拿到實現類的實例
                    Class<?> clazz = Class.forName(className, false, classLoader);
                    // 如果聲明的接口跟這個具體的實現類是屬於同一類型，（可以理解爲Java的一種多態，接口跟實現類、父類和子類等等這種關係。）則構造實例
                    if (service.isAssignableFrom(clazz)) {
                        Constructor<? extends S> constructor = (Constructor<? extends S>) clazz.getConstructor();
                        S instance = constructor.newInstance();
                        // 把當前構造的實例對象添加到 Provider的列表裏面
                        providers.add(instance);
                    }
                    // 繼續讀取下一行的實現類，可以有多個實現類，只需要換行就可以了。
                    className = bufferedReader.readLine();
                }
            }
        } catch (Exception e) {
            System.out.println("讀取文件異常。。。");
        }
    }

    // 返回spi接口對應的具體實現類列表
    public List<S> getProviders() {
        return providers;
    }
}
```

關鍵信息基本已經通過代碼註釋描述出來了，

主要的流程就是：

1. 通過 URL 工具類從 jar 包的 `/META-INF/services` 目錄下面找到對應的文件，
2. 讀取這個文件的名稱找到對應的 spi 接口，
3. 通過 `InputStream` 流將文件裏面的具體實現類的全類名讀取出來，
4. 根據獲取到的全類名，先判斷跟 spi 接口是否爲同一類型，如果是的，那麼就通過反射的機制構造對應的實例對象，
5. 將構造出來的實例對象添加到 `Providers` 的列表中。

## 總結

其實不難發現，SPI 機制的具體實現本質上還是通過反射完成的。即：**我們按照規定將要暴露對外使用的具體實現類在 `META-INF/services/` 文件下聲明。**

另外，SPI 機制在很多框架中都有應用：Spring 框架的基本原理也是類似的方式。還有 Dubbo 框架提供同樣的 SPI 擴展機制，只不過 Dubbo 和 spring 框架中的 SPI 機制具體實現方式跟咱們今天學得這個有些細微的區別，不過整體的原理都是一致的，相信大家通過對 JDK 中 SPI 機制的學習，能夠一通百通，加深對其他高深框架的理解。

通過 SPI 機制能夠大大地提高接口設計的靈活性，但是 SPI 機制也存在一些缺點，比如：

1. 遍歷加載所有的實現類，這樣效率還是相對較低的；
2. 當多個 `ServiceLoader` 同時 `load` 時，會有併發問題。

<!-- @include: @article-footer.snippet.md -->

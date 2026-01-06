---
title: 類加載器詳解（重點）
category: Java
tag:
  - JVM
head:
  - - meta
    - name: keywords
      content: 類加載器,雙親委派,加載鏈接初始化,自定義 ClassLoader,ClassPath
  - - meta
    - name: description
      content: 深入講解 JVM 類加載機制與雙親委派模型，包含加載流程與常見實踐。
---

## 回顧一下類加載過程

開始介紹類加載器和雙親委派模型之前，簡單回顧一下類加載過程。

- 類加載過程：**加載->連接->初始化**。
- 連接過程又可分爲三步：**驗證->準備->解析**。

![類加載過程](https://oss.javaguide.cn/github/javaguide/java/jvm/class-loading-procedure.png)

加載是類加載過程的第一步，主要完成下面 3 件事情：

1. 通過全類名獲取定義此類的二進制字節流
2. 將字節流所代表的靜態存儲結構轉換爲方法區的運行時數據結構
3. 在內存中生成一個代表該類的 `Class` 對象，作爲方法區這些數據的訪問入口

## 類加載器

### 類加載器介紹

類加載器從 JDK 1.0 就出現了，最初只是爲了滿足 Java Applet（已經被淘汰） 的需要。後來，慢慢成爲 Java 程序中的一個重要組成部分，賦予了 Java 類可以被動態加載到 JVM 中並執行的能力。

根據官方 API 文檔的介紹：

> A class loader is an object that is responsible for loading classes. The class ClassLoader is an abstract class. Given the binary name of a class, a class loader should attempt to locate or generate data that constitutes a definition for the class. A typical strategy is to transform the name into a file name and then read a "class file" of that name from a file system.
>
> Every Class object contains a reference to the ClassLoader that defined it.
>
> Class objects for array classes are not created by class loaders, but are created automatically as required by the Java runtime. The class loader for an array class, as returned by Class.getClassLoader() is the same as the class loader for its element type; if the element type is a primitive type, then the array class has no class loader.

翻譯過來大概的意思是：

> 類加載器是一個負責加載類的對象。`ClassLoader` 是一個抽象類。給定類的二進制名稱，類加載器應嘗試定位或生成構成類定義的數據。典型的策略是將名稱轉換爲文件名，然後從文件系統中讀取該名稱的“類文件”。
>
> 每個 Java 類都有一個引用指向加載它的 `ClassLoader`。不過，數組類不是通過 `ClassLoader` 創建的，而是 JVM 在需要的時候自動創建的，數組類通過`getClassLoader()`方法獲取 `ClassLoader` 的時候和該數組的元素類型的 `ClassLoader` 是一致的。

從上面的介紹可以看出:

- 類加載器是一個負責加載類的對象，用於實現類加載過程中的加載這一步。
- 每個 Java 類都有一個引用指向加載它的 `ClassLoader`。
- 數組類不是通過 `ClassLoader` 創建的（數組類沒有對應的二進制字節流），是由 JVM 直接生成的。

```java
class Class<T> {
  ...
  private final ClassLoader classLoader;
  @CallerSensitive
  public ClassLoader getClassLoader() {
     //...
  }
  ...
}
```

簡單來說，**類加載器的主要作用就是動態加載 Java 類的字節碼（ `.class` 文件）到 JVM 中（在內存中生成一個代表該類的 `Class` 對象）。** 字節碼可以是 Java 源程序（`.java`文件）經過 `javac` 編譯得來，也可以是通過工具動態生成或者通過網絡下載得來。

其實除了加載類之外，類加載器還可以加載 Java 應用所需的資源如文本、圖像、配置文件、視頻等等文件資源。本文只討論其核心功能：加載類。

### 類加載器加載規則

JVM 啓動的時候，並不會一次性加載所有的類，而是根據需要去動態加載。也就是說，大部分類在具體用到的時候纔會去加載，這樣對內存更加友好。

對於已經加載的類會被放在 `ClassLoader` 中。在類加載的時候，系統會首先判斷當前類是否被加載過。已經被加載的類會直接返回，否則纔會嘗試加載。也就是說，對於一個類加載器來說，相同二進制名稱的類只會被加載一次。

```java
public abstract class ClassLoader {
  ...
  private final ClassLoader parent;
  // 由這個類加載器加載的類。
  private final Vector<Class<?>> classes = new Vector<>();
  // 由VM調用，用此類加載器記錄每個已加載類。
  void addClass(Class<?> c) {
        classes.addElement(c);
   }
  ...
}
```

### 類加載器總結

JVM 中內置了三個重要的 `ClassLoader`：

1. **`BootstrapClassLoader`(啓動類加載器)**：最頂層的加載類，由 C++實現，通常表示爲 null，並且沒有父級，主要用來加載 JDK 內部的核心類庫（ `%JAVA_HOME%/lib`目錄下的 `rt.jar`、`resources.jar`、`charsets.jar`等 jar 包和類）以及被 `-Xbootclasspath`參數指定的路徑下的所有類。
2. **`ExtensionClassLoader`(擴展類加載器)**：主要負責加載 `%JRE_HOME%/lib/ext` 目錄下的 jar 包和類以及被 `java.ext.dirs` 系統變量所指定的路徑下的所有類。
3. **`AppClassLoader`(應用程序類加載器)**：面向我們用戶的加載器，負責加載當前應用 classpath 下的所有 jar 包和類。

> 🌈 拓展一下：
>
> - **`rt.jar`**：rt 代表“RunTime”，`rt.jar`是 Java 基礎類庫，包含 Java doc 裏面看到的所有的類的類文件。也就是說，我們常用內置庫 `java.xxx.*`都在裏面，比如`java.util.*`、`java.io.*`、`java.nio.*`、`java.lang.*`、`java.sql.*`、`java.math.*`。
> - Java 9 引入了模塊系統，並且略微更改了上述的類加載器。擴展類加載器被改名爲平臺類加載器（platform class loader）。Java SE 中除了少數幾個關鍵模塊，比如說 `java.base` 是由啓動類加載器加載之外，其他的模塊均由平臺類加載器所加載。

除了這三種類加載器之外，用戶還可以加入自定義的類加載器來進行拓展，以滿足自己的特殊需求。就比如說，我們可以對 Java 類的字節碼（ `.class` 文件）進行加密，加載時再利用自定義的類加載器對其解密。

![類加載器層次關係圖](https://oss.javaguide.cn/github/javaguide/java/jvm/class-loader-parents-delegation-model.png)

除了 `BootstrapClassLoader` 是 JVM 自身的一部分之外，其他所有的類加載器都是在 JVM 外部實現的，並且全都繼承自 `ClassLoader`抽象類。這樣做的好處是用戶可以自定義類加載器，以便讓應用程序自己決定如何去獲取所需的類。

每個 `ClassLoader` 可以通過`getParent()`獲取其父 `ClassLoader`，如果獲取到 `ClassLoader` 爲`null`的話，那麼該類加載器的父類加載器是 `BootstrapClassLoader` 。

```java
public abstract class ClassLoader {
  ...
  // 父加載器
  private final ClassLoader parent;
  @CallerSensitive
  public final ClassLoader getParent() {
     //...
  }
  ...
}
```

**爲什麼 獲取到 `ClassLoader` 爲`null`就是 `BootstrapClassLoader` 加載的呢？** 這是因爲`BootstrapClassLoader` 由 C++ 實現，由於這個 C++ 實現的類加載器在 Java 中是沒有與之對應的類的，所以拿到的結果是 null。

下面我們來看一個獲取 `ClassLoader` 的小案例：

```java
public class PrintClassLoaderTree {

    public static void main(String[] args) {

        ClassLoader classLoader = PrintClassLoaderTree.class.getClassLoader();

        StringBuilder split = new StringBuilder("|--");
        boolean needContinue = true;
        while (needContinue){
            System.out.println(split.toString() + classLoader);
            if(classLoader == null){
                needContinue = false;
            }else{
                classLoader = classLoader.getParent();
                split.insert(0, "\t");
            }
        }
    }

}
```

輸出結果(JDK 8 )：

```plain
|--sun.misc.Launcher$AppClassLoader@18b4aac2
    |--sun.misc.Launcher$ExtClassLoader@53bd815b
        |--null
```

從輸出結果可以看出：

- 我們編寫的 Java 類 `PrintClassLoaderTree` 的 `ClassLoader` 是`AppClassLoader`；
- `AppClassLoader`的父 `ClassLoader` 是`ExtClassLoader`；
- `ExtClassLoader`的父`ClassLoader`是`Bootstrap ClassLoader`，因此輸出結果爲 null。

### 自定義類加載器

我們前面也說說了，除了 `BootstrapClassLoader` 其他類加載器均由 Java 實現且全部繼承自`java.lang.ClassLoader`。如果我們要自定義自己的類加載器，很明顯需要繼承 `ClassLoader`抽象類。

`ClassLoader` 類有兩個關鍵的方法：

- `protected Class loadClass(String name, boolean resolve)`：加載指定二進制名稱的類，實現了雙親委派機制 。`name` 爲類的二進制名稱，`resolve` 如果爲 true，在加載時調用 `resolveClass(Class<?> c)` 方法解析該類。
- `protected Class findClass(String name)`：根據類的二進制名稱來查找類，默認實現是空方法。

官方 API 文檔中寫到：

> Subclasses of `ClassLoader` are encouraged to override `findClass(String name)`, rather than this method.
>
> 建議 `ClassLoader`的子類重寫 `findClass(String name)`方法而不是`loadClass(String name, boolean resolve)` 方法。

如果我們不想打破雙親委派模型，就重寫 `ClassLoader` 類中的 `findClass()` 方法即可，無法被父類加載器加載的類最終會通過這個方法被加載。但是，如果想打破雙親委派模型則需要重寫 `loadClass()` 方法。

## 雙親委派模型

### 雙親委派模型介紹

類加載器有很多種，當我們想要加載一個類的時候，具體是哪個類加載器加載呢？這就需要提到雙親委派模型了。

根據官網介紹：

> The ClassLoader class uses a delegation model to search for classes and resources. Each instance of ClassLoader has an associated parent class loader. When requested to find a class or resource, a ClassLoader instance will delegate the search for the class or resource to its parent class loader before attempting to find the class or resource itself. The virtual machine's built-in class loader, called the "bootstrap class loader", does not itself have a parent but may serve as the parent of a ClassLoader instance.

翻譯過來大概的意思是：

> `ClassLoader` 類使用委託模型來搜索類和資源。每個 `ClassLoader` 實例都有一個相關的父類加載器。需要查找類或資源時，`ClassLoader` 實例會在試圖親自查找類或資源之前，將搜索類或資源的任務委託給其父類加載器。
> 虛擬機中被稱爲 "bootstrap class loader"的內置類加載器本身沒有父類加載器，但是可以作爲 `ClassLoader` 實例的父類加載器。

從上面的介紹可以看出：

- `ClassLoader` 類使用委託模型來搜索類和資源。
- 雙親委派模型要求除了頂層的啓動類加載器外，其餘的類加載器都應有自己的父類加載器。
- `ClassLoader` 實例會在試圖親自查找類或資源之前，將搜索類或資源的任務委託給其父類加載器。

下圖展示的各種類加載器之間的層次關係被稱爲類加載器的“**雙親委派模型(Parents Delegation Model)**”。

![類加載器層次關係圖](https://oss.javaguide.cn/github/javaguide/java/jvm/class-loader-parents-delegation-model.png)

注意 ⚠️：雙親委派模型並不是一種強制性的約束，只是 JDK 官方推薦的一種方式。如果我們因爲某些特殊需求想要打破雙親委派模型，也是可以的，後文會介紹具體的方法。

其實這個雙親翻譯的容易讓別人誤解，我們一般理解的雙親都是父母，這裏的雙親更多地表達的是“父母這一輩”的人而已，並不是說真的有一個 `MotherClassLoader` 和一個`FatherClassLoader` 。個人覺得翻譯成單親委派模型更好一些，不過，國內既然翻譯成了雙親委派模型並流傳了，按照這個來也沒問題，不要被誤解了就好。

另外，類加載器之間的父子關係一般不是以繼承的關係來實現的，而是通常使用組合關係來複用父加載器的代碼。

```java
public abstract class ClassLoader {
  ...
  // 組合
  private final ClassLoader parent;
  protected ClassLoader(ClassLoader parent) {
       this(checkCreateClassLoader(), parent);
  }
  ...
}
```

在面向對象編程中，有一條非常經典的設計原則：**組合優於繼承，多用組合少用繼承。**

### 雙親委派模型的執行流程

雙親委派模型的實現代碼非常簡單，邏輯非常清晰，都集中在 `java.lang.ClassLoader` 的 `loadClass()` 中，相關代碼如下所示。

```java
protected Class<?> loadClass(String name, boolean resolve)
    throws ClassNotFoundException
{
    synchronized (getClassLoadingLock(name)) {
        //首先，檢查該類是否已經加載過
        Class c = findLoadedClass(name);
        if (c == null) {
            //如果 c 爲 null，則說明該類沒有被加載過
            long t0 = System.nanoTime();
            try {
                if (parent != null) {
                    //當父類的加載器不爲空，則通過父類的loadClass來加載該類
                    c = parent.loadClass(name, false);
                } else {
                    //當父類的加載器爲空，則調用啓動類加載器來加載該類
                    c = findBootstrapClassOrNull(name);
                }
            } catch (ClassNotFoundException e) {
                //非空父類的類加載器無法找到相應的類，則拋出異常
            }

            if (c == null) {
                //當父類加載器無法加載時，則調用findClass方法來加載該類
                //用戶可通過覆寫該方法，來自定義類加載器
                long t1 = System.nanoTime();
                c = findClass(name);

                //用於統計類加載器相關的信息
                sun.misc.PerfCounter.getParentDelegationTime().addTime(t1 - t0);
                sun.misc.PerfCounter.getFindClassTime().addElapsedTimeFrom(t1);
                sun.misc.PerfCounter.getFindClasses().increment();
            }
        }
        if (resolve) {
            //對類進行link操作
            resolveClass(c);
        }
        return c;
    }
}
```

每當一個類加載器接收到加載請求時，它會先將請求轉發給父類加載器。在父類加載器沒有找到所請求的類的情況下，該類加載器纔會嘗試去加載。

結合上面的源碼，簡單總結一下雙親委派模型的執行流程：

- 在類加載的時候，系統會首先判斷當前類是否被加載過。已經被加載的類會直接返回，否則纔會嘗試加載（每個父類加載器都會走一遍這個流程）。
- 類加載器在進行類加載的時候，它首先不會自己去嘗試加載這個類，而是把這個請求委派給父類加載器去完成（調用父加載器 `loadClass()`方法來加載類）。這樣的話，所有的請求最終都會傳送到頂層的啓動類加載器 `BootstrapClassLoader` 中。
- 只有當父加載器反饋自己無法完成這個加載請求（它的搜索範圍中沒有找到所需的類）時，子加載器纔會嘗試自己去加載（調用自己的 `findClass()` 方法來加載類）。
- 如果子類加載器也無法加載這個類，那麼它會拋出一個 `ClassNotFoundException` 異常。

🌈 拓展一下：

**JVM 判定兩個 Java 類是否相同的具體規則**：JVM 不僅要看類的全名是否相同，還要看加載此類的類加載器是否一樣。只有兩者都相同的情況，才認爲兩個類是相同的。即使兩個類來源於同一個 `Class` 文件，被同一個虛擬機加載，只要加載它們的類加載器不同，那這兩個類就必定不相同。

### 雙親委派模型的好處

雙親委派模型是 Java 類加載機制的重要組成部分，它通過委派父加載器優先加載類的方式，實現了兩個關鍵的安全目標：避免類的重複加載和防止核心 API 被篡改。

JVM 區分不同類的依據是類名加上加載該類的類加載器，即使類名相同，如果由不同的類加載器加載，也會被視爲不同的類。 雙親委派模型確保核心類總是由 `BootstrapClassLoader` 加載，保證了核心類的唯一性。

例如，當應用程序嘗試加載 `java.lang.Object` 時，`AppClassLoader` 會首先將請求委派給 `ExtClassLoader`，`ExtClassLoader` 再委派給 `BootstrapClassLoader`。`BootstrapClassLoader` 會在 JRE 核心類庫中找到並加載 `java.lang.Object`，從而保證應用程序使用的是 JRE 提供的標準版本。

有很多小夥伴就要說了：“那我繞過雙親委派模型不就可以了麼？”。

然而，即使攻擊者繞過了雙親委派模型，Java 仍然具備更底層的安全機制來保護核心類庫。`ClassLoader` 的 `preDefineClass` 方法會在定義類之前進行類名校驗。任何以 `"java."` 開頭的類名都會觸發 `SecurityException`，阻止惡意代碼定義或加載僞造的核心類。

JDK 8 中`ClassLoader#preDefineClass` 方法源碼如下：

```java
private ProtectionDomain preDefineClass(String name,
                                            ProtectionDomain pd)
    {
        // 檢查類名是否合法
        if (!checkName(name)) {
            throw new NoClassDefFoundError("IllegalName: " + name);
        }

        // 防止在 "java.*" 包中定義類。
        // 此檢查對於安全性至關重要，因爲它可以防止惡意代碼替換核心 Java 類。
        // JDK 9 利用平臺類加載器增強了 preDefineClass 方法的安全性
        if ((name != null) && name.startsWith("java.")) {
            throw new SecurityException
                ("禁止的包名: " +
                 name.substring(0, name.lastIndexOf('.')));
        }

         // 如果未指定 ProtectionDomain，則使用默認域（defaultDomain）。
        if (pd == null) {
            pd = defaultDomain;
        }

        if (name != null) {
            checkCerts(name, pd.getCodeSource());
        }

        return pd;
    }
```

JDK 9 中這部分邏輯有所改變，多了平臺類加載器（`getPlatformClassLoader()` 方法獲取），增強了 `preDefineClass` 方法的安全性。這裏就不貼源碼了，感興趣的話，可以自己去看看。

### 打破雙親委派模型方法

~~爲了避免雙親委託機制，我們可以自己定義一個類加載器，然後重寫 `loadClass()` 即可。~~

**🐛 修正（參見：[issue871](https://github.com/Snailclimb/JavaGuide/issues/871) ）**：自定義加載器的話，需要繼承 `ClassLoader` 。如果我們不想打破雙親委派模型，就重寫 `ClassLoader` 類中的 `findClass()` 方法即可，無法被父類加載器加載的類最終會通過這個方法被加載。但是，如果想打破雙親委派模型則需要重寫 `loadClass()` 方法。

爲什麼是重寫 `loadClass()` 方法打破雙親委派模型呢？雙親委派模型的執行流程已經解釋了：

> 類加載器在進行類加載的時候，它首先不會自己去嘗試加載這個類，而是把這個請求委派給父類加載器去完成（調用父加載器 `loadClass()`方法來加載類）。

重寫 `loadClass()`方法之後，我們就可以改變傳統雙親委派模型的執行流程。例如，子類加載器可以在委派給父類加載器之前，先自己嘗試加載這個類，或者在父類加載器返回之後，再嘗試從其他地方加載這個類。具體的規則由我們自己實現，根據項目需求定製化。

我們比較熟悉的 Tomcat 服務器爲了能夠優先加載 Web 應用目錄下的類，然後再加載其他目錄下的類，就自定義了類加載器 `WebAppClassLoader` 來打破雙親委託機制。這也是 Tomcat 下 Web 應用之間的類實現隔離的具體原理。

Tomcat 的類加載器的層次結構如下：

![Tomcat 的類加載器的層次結構](https://oss.javaguide.cn/github/javaguide/java/jvm/tomcat-class-loader-parents-delegation-model.png)

Tomcat 這四個自定義的類加載器對應的目錄如下：

- `CommonClassLoader`對應`<Tomcat>/common/*`
- `CatalinaClassLoader`對應`<Tomcat >/server/*`
- `SharedClassLoader`對應 `<Tomcat >/shared/*`
- `WebAppClassloader`對應 `<Tomcat >/webapps/<app>/WEB-INF/*`

從圖中的委派關係中可以看出：

- `CommonClassLoader`作爲 `CatalinaClassLoader` 和 `SharedClassLoader` 的父加載器。`CommonClassLoader` 能加載的類都可以被 `CatalinaClassLoader` 和 `SharedClassLoader` 使用。因此，`CommonClassLoader` 是爲了實現公共類庫（可以被所有 Web 應用和 Tomcat 內部組件使用的類庫）的共享和隔離。
- `CatalinaClassLoader` 和 `SharedClassLoader` 能加載的類則與對方相互隔離。`CatalinaClassLoader` 用於加載 Tomcat 自身的類，爲了隔離 Tomcat 本身的類和 Web 應用的類。`SharedClassLoader` 作爲 `WebAppClassLoader` 的父加載器，專門來加載 Web 應用之間共享的類，但是在Tomcat的默認配置下`catalina.properties`配置文件的`shared.loader= `值爲空，所以`SharedClassLoader` 並不生效，`SharedClassLoader` 實際上會退化爲 `CommonClassLoader`，`SharedClassLoader`比較合適用來加載多個web應用間共享的類庫，比如整個公司級別的監控、日誌等。
- 每個 Web 應用都會創建一個單獨的 `WebAppClassLoader`，並在啓動 Web 應用的線程裏設置線程線程上下文類加載器爲 `WebAppClassLoader`。各個 `WebAppClassLoader` 實例之間相互隔離，進而實現 Web 應用之間的類隔。

單純依靠自定義類加載器沒辦法滿足某些場景的要求，例如，有些情況下，高層的類加載器需要加載低層的加載器才能加載的類。

比如，SPI 中，SPI 的接口（如 `java.sql.Driver`）是由 Java 核心庫提供的，由`BootstrapClassLoader` 加載。而 SPI 的實現（如`com.mysql.cj.jdbc.Driver`）是由第三方供應商提供的，它們是由應用程序類加載器或者自定義類加載器來加載的。默認情況下，一個類及其依賴類由同一個類加載器加載。所以，加載 SPI 的接口的類加載器（`BootstrapClassLoader`）也會用來加載 SPI 的實現。按照雙親委派模型，`BootstrapClassLoader` 是無法找到 SPI 的實現類的，因爲它無法委託給子類加載器去嘗試加載。

這裏需要注意：JDK 9+ 之後引入模塊化，JDBC API 被拆分到 `java.sql` 模塊中，不再是 `BootstrapClassLoader` 直接加載，而是由 `PlatformClassLoader` 加載。

```java
public class ClassLoaderTest {
    public static void main(String[] args) throws ClassNotFoundException {
        Class<?> clazz = Class.forName("java.sql.Driver");
        ClassLoader loader = clazz.getClassLoader();
        System.out.println("Loader for java.sql.Driver: " + loader);

        // .jdks/corretto-1.8.0_442/bin/java 環境下爲 Loader for java.sql.Driver: null

        // .jdks/jbr-17.0.12/bin/java 環境下爲 Loader for java.sql.Driver: jdk.internal.loader.ClassLoaders$PlatformClassLoader@30f39991
    }
}
```

再比如，假設我們的項目中有 Spring 的 jar 包，由於其是 Web 應用之間共享的，因此會由 `SharedClassLoader` 加載（Web 服務器是 Tomcat）。我們項目中有一些用到了 Spring 的業務類，比如實現了 Spring 提供的接口、用到了 Spring 提供的註解。所以，加載 Spring 的類加載器（也就是 `SharedClassLoader`）也會用來加載這些業務類。但是業務類在 Web 應用目錄下，不在 `SharedClassLoader` 的加載路徑下，所以 `SharedClassLoader` 無法找到業務類，也就無法加載它們。

如何解決這個問題呢？ 這個時候就需要用到 **線程上下文類加載器（`ThreadContextClassLoader`）** 了。

拿 Spring 這個例子來說，當 Spring 需要加載業務類的時候，它不是用自己的類加載器，而是用當前線程的上下文類加載器。還記得我上面說的嗎？每個 Web 應用都會創建一個單獨的 `WebAppClassLoader`，並在啓動 Web 應用的線程裏設置線程線程上下文類加載器爲 `WebAppClassLoader`。這樣就可以讓高層的類加載器（`SharedClassLoader`）藉助子類加載器（ `WebAppClassLoader`）來加載業務類，破壞了 Java 的類加載委託機制，讓應用逆向使用類加載器。

線程上下文類加載器的原理是將一個類加載器保存在線程私有數據裏，跟線程綁定，然後在需要的時候取出來使用。這個類加載器通常是由應用程序或者容器（如 Tomcat）設置的。

`Java.lang.Thread` 中的`getContextClassLoader()`和 `setContextClassLoader(ClassLoader cl)`分別用來獲取和設置線程的上下文類加載器。如果沒有通過`setContextClassLoader(ClassLoader cl)`進行設置的話，線程將繼承其父線程的上下文類加載器。

Spring 獲取線程線程上下文類加載器的代碼如下：

```java
cl = Thread.currentThread().getContextClassLoader();
```

感興趣的小夥伴可以自行深入研究一下 Tomcat 打破雙親委派模型的原理，推薦資料：[《深入拆解 Tomcat & Jetty》](http://gk.link/a/10Egr)。

## 推薦閱讀

- 《深入拆解 Java 虛擬機》
- 深入分析 Java ClassLoader 原理：<https://blog.csdn.net/xyang81/article/details/7292380>
- Java 類加載器(ClassLoader)：<http://gityuan.com/2016/01/24/java-classloader/>
- Class Loaders in Java：<https://www.baeldung.com/java-classloaders>
- Class ClassLoader - Oracle 官方文檔：<https://docs.oracle.com/javase/8/docs/api/java/lang/ClassLoader.html>
- 老大難的 Java ClassLoader 再不理解就老了：<https://zhuanlan.zhihu.com/p/51374915>

<!-- @include: @article-footer.snippet.md -->

---
title: Java基礎常見面試題總結(下)
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: Java異常處理, Java泛型, Java反射, Java註解, Java SPI機制, Java序列化, Java反序列化, Java IO流, Java語法糖, Java基礎面試題, Checked Exception, Unchecked Exception, try-with-resources, 反射應用場景, 序列化協議, BIO, NIO, AIO, IO模型
  - - meta
    - name: description
      content: 全網質量最高的Java基礎常見知識點和麪試題總結，希望對你有幫助！
---

<!-- @include: @article-header.snippet.md -->

## 異常

**Java 異常類層次結構圖概覽**：

![Java 異常類層次結構圖](https://oss.javaguide.cn/github/javaguide/java/basis/types-of-exceptions-in-java.png)

### Exception 和 Error 有什麼區別？

在 Java 中，所有的異常都有一個共同的祖先 `java.lang` 包中的 `Throwable` 類。`Throwable` 類有兩個重要的子類:

- **`Exception`** :程序本身可以處理的異常，可以通過 `catch` 來進行捕獲。`Exception` 又可以分爲 Checked Exception (受檢查異常，必須處理) 和 Unchecked Exception (不受檢查異常，可以不處理)。
- **`Error`** ：`Error` 屬於程序無法處理的錯誤 ，~~我們沒辦法通過 `catch` 來進行捕獲~~不建議通過`catch`捕獲 。例如 Java 虛擬機運行錯誤（`Virtual MachineError`）、虛擬機內存不夠錯誤(`OutOfMemoryError`)、類定義錯誤（`NoClassDefFoundError`）等 。這些異常發生時，Java 虛擬機（JVM）一般會選擇線程終止。

### ClassNotFoundException 和 NoClassDefFoundError 的區別

- `ClassNotFoundException` 是Exception，發生在使用反射等動態加載時找不到類，是可預期的，可以捕獲處理。
- `NoClassDefFoundError` 是Error，是編譯時存在的類，在運行時鏈接不到了（比如 jar 包缺失），是環境問題，導致 JVM 無法繼續。

### ⭐️Checked Exception 和 Unchecked Exception 有什麼區別？

**Checked Exception** 即 受檢查異常 ，Java 代碼在編譯過程中，如果受檢查異常沒有被 `catch`或者`throws` 關鍵字處理的話，就沒辦法通過編譯。

比如下面這段 IO 操作的代碼：

![](https://oss.javaguide.cn/github/javaguide/java/basis/checked-exception.png)

除了`RuntimeException`及其子類以外，其他的`Exception`類及其子類都屬於受檢查異常 。常見的受檢查異常有：IO 相關的異常、`ClassNotFoundException`、`SQLException`...。

**Unchecked Exception** 即 **不受檢查異常** ，Java 代碼在編譯過程中 ，我們即使不處理不受檢查異常也可以正常通過編譯。

`RuntimeException` 及其子類都統稱爲非受檢查異常，常見的有（建議記下來，日常開發中會經常用到）：

- `NullPointerException`(空指針錯誤)
- `IllegalArgumentException`(參數錯誤比如方法入參類型錯誤)
- `NumberFormatException`（字符串轉換爲數字格式錯誤，`IllegalArgumentException`的子類）
- `ArrayIndexOutOfBoundsException`（數組越界錯誤）
- `ClassCastException`（類型轉換錯誤）
- `ArithmeticException`（算術錯誤）
- `SecurityException` （安全錯誤比如權限不夠）
- `UnsupportedOperationException`(不支持的操作錯誤比如重複創建同一用戶)
- ……

![](https://oss.javaguide.cn/github/javaguide/java/basis/unchecked-exception.png)

### 你更傾向於使用 Checked Exception 還是 Unchecked Exception？

默認使用 Unchecked Exception，只在必要時才用 Checked Exception。

我們可以把 Unchecked Exception（比如 `NullPointerException`）看作是代碼 Bug。對待 Bug，最好的方式是讓它暴露出來然後去修復代碼，而不是用 `try-catch` 去掩蓋它。

一般來說，只在一種情況下使用 Checked Exception：當這個異常是業務邏輯的一部分，並且調用方必須處理它時。比如說，一個餘額不足異常。這不是 bug，而是一個正常的業務分支，我需要用 Checked Exception 來強制調用者去處理這種情況，比如提示用戶去充值。這樣就能在保證關鍵業務邏輯完整性的同時，讓代碼儘可能保持簡潔。

### Throwable 類常用方法有哪些？

- `String getMessage()`: 返回異常發生時的詳細信息
- `String toString()`: 返回異常發生時的簡要描述
- `String getLocalizedMessage()`: 返回異常對象的本地化信息。使用 `Throwable` 的子類覆蓋這個方法，可以生成本地化信息。如果子類沒有覆蓋該方法，則該方法返回的信息與 `getMessage()`返回的結果相同
- `void printStackTrace()`: 在控制檯上打印 `Throwable` 對象封裝的異常信息

### try-catch-finally 如何使用？

- `try`塊：用於捕獲異常。其後可接零個或多個 `catch` 塊，如果沒有 `catch` 塊，則必須跟一個 `finally` 塊。
- `catch`塊：用於處理 try 捕獲到的異常。
- `finally` 塊：無論是否捕獲或處理異常，`finally` 塊裏的語句都會被執行。當在 `try` 塊或 `catch` 塊中遇到 `return` 語句時，`finally` 語句塊將在方法返回之前被執行。

代碼示例：

```java
try {
    System.out.println("Try to do something");
    throw new RuntimeException("RuntimeException");
} catch (Exception e) {
    System.out.println("Catch Exception -> " + e.getMessage());
} finally {
    System.out.println("Finally");
}
```

輸出：

```plain
Try to do something
Catch Exception -> RuntimeException
Finally
```

**注意：不要在 finally 語句塊中使用 return!** 當 try 語句和 finally 語句中都有 return 語句時，try 語句塊中的 return 語句會被忽略。這是因爲 try 語句中的 return 返回值會先被暫存在一個本地變量中，當執行到 finally 語句中的 return 之後，這個本地變量的值就變爲了 finally 語句中的 return 返回值。

代碼示例：

```java
public static void main(String[] args) {
    System.out.println(f(2));
}

public static int f(int value) {
    try {
        return value * value;
    } finally {
        if (value == 2) {
            return 0;
        }
    }
}
```

輸出：

```plain
0
```

### finally 中的代碼一定會執行嗎？

不一定的！在某些情況下，finally 中的代碼不會被執行。

就比如說 finally 之前虛擬機被終止運行的話，finally 中的代碼就不會被執行。

```java
try {
    System.out.println("Try to do something");
    throw new RuntimeException("RuntimeException");
} catch (Exception e) {
    System.out.println("Catch Exception -> " + e.getMessage());
    // 終止當前正在運行的Java虛擬機
    System.exit(1);
} finally {
    System.out.println("Finally");
}
```

輸出：

```plain
Try to do something
Catch Exception -> RuntimeException
```

另外，在以下 2 種特殊情況下，`finally` 塊的代碼也不會被執行：

1. 程序所在的線程死亡。
2. 關閉 CPU。

相關 issue：<https://github.com/Snailclimb/JavaGuide/issues/190>。

🧗🏻 進階一下：從字節碼角度分析`try catch finally`這個語法糖背後的實現原理。

### 如何使用 `try-with-resources` 代替`try-catch-finally`？

1. **適用範圍（資源的定義）：** 任何實現 `java.lang.AutoCloseable`或者 `java.io.Closeable` 的對象
2. **關閉資源和 finally 塊的執行順序：** 在 `try-with-resources` 語句中，任何 catch 或 finally 塊在聲明的資源關閉後運行

《Effective Java》中明確指出：

> 面對必須要關閉的資源，我們總是應該優先使用 `try-with-resources` 而不是`try-finally`。隨之產生的代碼更簡短，更清晰，產生的異常對我們也更有用。`try-with-resources`語句讓我們更容易編寫必須要關閉的資源的代碼，若採用`try-finally`則幾乎做不到這點。

Java 中類似於`InputStream`、`OutputStream`、`Scanner`、`PrintWriter`等的資源都需要我們調用`close()`方法來手動關閉，一般情況下我們都是通過`try-catch-finally`語句來實現這個需求，如下：

```java
//讀取文本文件的內容
Scanner scanner = null;
try {
    scanner = new Scanner(new File("D://read.txt"));
    while (scanner.hasNext()) {
        System.out.println(scanner.nextLine());
    }
} catch (FileNotFoundException e) {
    e.printStackTrace();
} finally {
    if (scanner != null) {
        scanner.close();
    }
}
```

使用 Java 7 之後的 `try-with-resources` 語句改造上面的代碼:

```java
try (Scanner scanner = new Scanner(new File("test.txt"))) {
    while (scanner.hasNext()) {
        System.out.println(scanner.nextLine());
    }
} catch (FileNotFoundException fnfe) {
    fnfe.printStackTrace();
}
```

當然多個資源需要關閉的時候，使用 `try-with-resources` 實現起來也非常簡單，如果你還是用`try-catch-finally`可能會帶來很多問題。

通過使用分號分隔，可以在`try-with-resources`塊中聲明多個資源。

```java
try (BufferedInputStream bin = new BufferedInputStream(new FileInputStream(new File("test.txt")));
     BufferedOutputStream bout = new BufferedOutputStream(new FileOutputStream(new File("out.txt")))) {
    int b;
    while ((b = bin.read()) != -1) {
        bout.write(b);
    }
}
catch (IOException e) {
    e.printStackTrace();
}
```

### ⭐️異常使用有哪些需要注意的地方？

- 不要把異常定義爲靜態變量，因爲這樣會導致異常棧信息錯亂。每次手動拋出異常，我們都需要手動 new 一個異常對象拋出。
- 拋出的異常信息一定要有意義。
- 建議拋出更加具體的異常，比如字符串轉換爲數字格式錯誤的時候應該拋出`NumberFormatException`而不是其父類`IllegalArgumentException`。
- 避免重複記錄日誌：如果在捕獲異常的地方已經記錄了足夠的信息（包括異常類型、錯誤信息和堆棧跟蹤等），那麼在業務代碼中再次拋出這個異常時，就不應該再次記錄相同的錯誤信息。重複記錄日誌會使得日誌文件膨脹，並且可能會掩蓋問題的實際原因，使得問題更難以追蹤和解決。
- ……

## 泛型

### 什麼是泛型？有什麼作用？

**Java 泛型（Generics）** 是 JDK 5 中引入的一個新特性。使用泛型參數，可以增強代碼的可讀性以及穩定性。

編譯器可以對泛型參數進行檢測，並且通過泛型參數可以指定傳入的對象類型。比如 `ArrayList<Person> persons = new ArrayList<Person>()` 這行代碼就指明瞭該 `ArrayList` 對象只能傳入 `Person` 對象，如果傳入其他類型的對象就會報錯。

```java
ArrayList<E> extends AbstractList<E>
```

並且，原生 `List` 返回類型是 `Object` ，需要手動轉換類型才能使用，使用泛型後編譯器自動轉換。

### 泛型的使用方式有哪幾種？

泛型一般有三種使用方式:**泛型類**、**泛型接口**、**泛型方法**。

**1.泛型類**：

```java
//此處T可以隨便寫爲任意標識，常見的如T、E、K、V等形式的參數常用於表示泛型
//在實例化泛型類時，必須指定T的具體類型
public class Generic<T>{

    private T key;

    public Generic(T key) {
        this.key = key;
    }

    public T getKey(){
        return key;
    }
}
```

如何實例化泛型類：

```java
Generic<Integer> genericInteger = new Generic<Integer>(123456);
```

**2.泛型接口**：

```java
public interface Generator<T> {
    public T method();
}
```

實現泛型接口，不指定類型：

```java
class GeneratorImpl<T> implements Generator<T>{
    @Override
    public T method() {
        return null;
    }
}
```

實現泛型接口，指定類型：

```java
class GeneratorImpl implements Generator<String> {
    @Override
    public String method() {
        return "hello";
    }
}
```

**3.泛型方法**：

```java
   public static < E > void printArray( E[] inputArray )
   {
         for ( E element : inputArray ){
            System.out.printf( "%s ", element );
         }
         System.out.println();
    }
```

使用：

```java
// 創建不同類型數組：Integer, Double 和 Character
Integer[] intArray = { 1, 2, 3 };
String[] stringArray = { "Hello", "World" };
printArray( intArray  );
printArray( stringArray  );
```

> 注意: `public static < E > void printArray( E[] inputArray )` 一般被稱爲靜態泛型方法;在 java 中泛型只是一個佔位符，必須在傳遞類型後才能使用。類在實例化時才能真正的傳遞類型參數，由於靜態方法的加載先於類的實例化，也就是說類中的泛型還沒有傳遞真正的類型參數，靜態的方法的加載就已經完成了，所以靜態泛型方法是沒有辦法使用類上聲明的泛型的。只能使用自己聲明的 `<E>`

### 項目中哪裏用到了泛型？

- 自定義接口通用返回結果 `CommonResult<T>` 通過參數 `T` 可根據具體的返回類型動態指定結果的數據類型
- 定義 `Excel` 處理類 `ExcelUtil<T>` 用於動態指定 `Excel` 導出的數據類型
- 構建集合工具類（參考 `Collections` 中的 `sort`, `binarySearch` 方法）。
- ……

## ⭐️反射

關於反射的詳細解讀，請看這篇文章 [Java 反射機制詳解](https://javaguide.cn/java/basis/reflection.html) 。

### 什麼是反射？

簡單來說，Java 反射 (Reflection) 是一種**在程序運行時，動態地獲取類的信息並操作類或對象（方法、屬性）的能力**。

通常情況下，我們寫的代碼在編譯時類型就已經確定了，要調用哪個方法、訪問哪個字段都是明確的。但反射允許我們在**運行時**纔去探知一個類有哪些方法、哪些屬性、它的構造函數是怎樣的，甚至可以動態地創建對象、調用方法或修改屬性，哪怕這些方法或屬性是私有的。

正是這種在運行時“反觀自身”並進行操作的能力，使得反射成爲許多**通用框架和庫的基石**。它讓代碼更加靈活，能夠處理在編譯時未知的類型。

### 反射有什麼優缺點？

**優點：**

1. **靈活性和動態性**：反射允許程序在運行時動態地加載類、創建對象、調用方法和訪問字段。這樣可以根據實際需求（如配置文件、用戶輸入、註解等）動態地適應和擴展程序的行爲，顯著提高了系統的靈活性和適應性。
2. **框架開發的基礎**：許多現代 Java 框架（如 Spring、Hibernate、MyBatis）都大量使用反射來實現依賴注入（DI）、面向切面編程（AOP）、對象關係映射（ORM）、註解處理等核心功能。反射是實現這些“魔法”功能不可或缺的基礎工具。
3. **解耦合和通用性**：通過反射，可以編寫更通用、可重用和高度解耦的代碼，降低模塊之間的依賴。例如，可以通過反射實現通用的對象拷貝、序列化、Bean 工具等。

**缺點：**

1. **性能開銷**：反射操作通常比直接代碼調用要慢。因爲涉及到動態類型解析、方法查找以及 JIT 編譯器的優化受限等因素。不過，對於大多數框架場景，這種性能損耗通常是可以接受的，或者框架本身會做一些緩存優化。
2. **安全性問題**：反射可以繞過 Java 語言的訪問控制機制（如訪問 `private` 字段和方法），破壞了封裝性，可能導致數據泄露或程序被惡意篡改。此外，還可以繞過泛型檢查，帶來類型安全隱患。
3. **代碼可讀性和維護性**：過度使用反射會使代碼變得複雜、難以理解和調試。錯誤通常在運行時纔會暴露，不像編譯期錯誤那樣容易發現。

相關閱讀：[Java Reflection: Why is it so slow?](https://stackoverflow.com/questions/1392351/java-reflection-why-is-it-so-slow) 。

### 反射的應用場景？

我們平時寫業務代碼可能很少直接跟 Java 的反射（Reflection）打交道。但你可能沒意識到，你天天都在享受反射帶來的便利！**很多流行的框架，比如 Spring/Spring Boot、MyBatis 等，底層都大量運用了反射機制**，這才讓它們能夠那麼靈活和強大。

下面簡單列舉幾個最場景的場景幫助大家理解。

**1.依賴注入與控制反轉（IoC）**

以 Spring/Spring Boot 爲代表的 IoC 框架，會在啓動時掃描帶有特定註解（如 `@Component`, `@Service`, `@Repository`, `@Controller`）的類，利用反射實例化對象（Bean），並通過反射注入依賴（如 `@Autowired`、構造器注入等）。

**2.註解處理**

註解本身只是個“標記”，得有人去讀這個標記才知道要做什麼。反射就是那個“讀取器”。框架通過反射檢查類、方法、字段上有沒有特定的註解，然後根據註解信息執行相應的邏輯。比如，看到 `@Value`，就用反射讀取註解內容，去配置文件找對應的值，再用反射把值設置給字段。

**3.動態代理與 AOP**

想在調用某個方法前後自動加點料（比如打日誌、開事務、做權限檢查）？AOP（面向切面編程）就是幹這個的，而動態代理是實現 AOP 的常用手段。JDK 自帶的動態代理（Proxy 和 InvocationHandler）就離不開反射。代理對象在內部調用真實對象的方法時，就是通過反射的 `Method.invoke` 來完成的。

```java
public class DebugInvocationHandler implements InvocationHandler {
    private final Object target; // 真實對象

    public DebugInvocationHandler(Object target) { this.target = target; }

    // proxy: 代理對象, method: 被調用的方法, args: 方法參數
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("切面邏輯：調用方法 " + method.getName() + " 之前");
        // 通過反射調用真實對象的同名方法
        Object result = method.invoke(target, args);
        System.out.println("切面邏輯：調用方法 " + method.getName() + " 之後");
        return result;
    }
}
```

**4.對象關係映射（ORM）**

像 MyBatis、Hibernate 這種框架，能幫你把數據庫查出來的一行行數據，自動變成一個個 Java 對象。它是怎麼知道數據庫字段對應哪個 Java 屬性的？還是靠反射。它通過反射獲取 Java 類的屬性列表，然後把查詢結果按名字或配置對應起來，再用反射調用 setter 或直接修改字段值。反過來，保存對象到數據庫時，也是用反射讀取屬性值來拼 SQL。

## 代理

關於 Java 代理的詳細介紹，可以看看筆者寫的 [Java 代理模式詳解](https://javaguide.cn/java/basis/proxy.html "Java 代理模式詳解")這篇文章。

### 如何實現動態代理？

動態代理是一種非常強大的設計模式，它允許我們在**不修改源代碼**的情況下，對一個類或對象的方法進行**功能增強（Enhancement）**。

在 Java 中，實現動態代理最主流的方式有兩種：**JDK 動態代理** 和 **CGLIB 動態代理**。

**第一種：JDK 動態代理**

Java 官方提供的，其核心要求是目標類必須實現一個或多個接口。JDK 動態代理在運行時，會利用 `Proxy.newProxyInstance()` 方法，動態地創建一個實現了這些接口的代理類的實例。這個代理類在內存中生成，你看不到它的 `.java` 或 `.class` 文件。

當你調用代理對象的任何一個方法時，這個調用都會被轉發到我們提供的一個 `InvocationHandler` 接口的 `invoke` 方法中。在 `invoke` 方法裏，我們就可以在調用原始方法（目標方法）之前或之後，加入我們自己的增強邏輯。

**第二種：CGLIB 動態代理**

CGLIB 是一個第三方的代碼生成庫。它的原理與 JDK 完全不同，它不要求被代理的類實現接口。它在運行時，動態生成目標類的子類作爲代理類（通過 ASM 字節碼操作技術）。然後，它會重寫父類（也就是被代理類）中所有非 `final`、`private` 和 `static` 的方法。

當你調用代理對象的任何一個方法時，這個調用會被 CGLIB 的 `MethodInterceptor` 接口的 `intercept` 方法攔截。和 `InvocationHandler` 的 `invoke` 方法一樣，我們可以在 `intercept` 方法裏，在調用原始的父類方法之前或之後，加入我們的增強邏輯。

### 靜態代理和動態代理有什麼區別？

靜態代理和動態代理的核心差異在於 **代理關係的確定時機、實現靈活性及維護成本** 。

| 對比維度         | 靜態代理 (Static Proxy)                                                                  | 動態代理 (Dynamic Proxy)                                                       |
| ---------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 代理關係確定時機 | 編譯期（編譯後生成固定的 `.class` 字節碼文件）                                           | 運行時（動態生成代理類字節碼並加載到 JVM）                                     |
| 實現方式         | 手動編寫代理類，需與目標類實現同一接口，一對一綁定                                       | 無需手動編寫代理類，通過 `Handler`/`Interceptor` 封裝增強邏輯，一對多複用      |
| 接口依賴         | 必須實現接口（代理類與目標類遵循同一接口規範）                                           | 支持代理接口或直接代理實現類                                                   |
| 代碼量與維護性   | 代碼量大（目標類越多，代理類越多），維護成本高；接口新增方法時，目標類與代理類需同步修改 | 代碼量極少（通用增強邏輯可複用），維護性好；與接口解耦，接口變更不影響代理邏輯 |
| 核心優勢         | 實現簡單、邏輯直觀，無額外框架依賴                                                       | 靈活性強、複用性高，降低重複編碼，適配複雜場景                                 |
| 典型應用場景     | 簡單的裝飾器模式、少量固定類的增強需求                                                   | Spring AOP、RPC 框架（如 Dubbo）、ORM 框架                                     |

### ⭐️JDK 動態代理和 CGLIB 動態代理有什麼區別？

1. JDK 動態代理是官方的，它要求被代理的類必須實現接口。它的原理是動態生成一個接口的實現類來作爲代理。CGLIB 是第三方的，它不需要接口。它的原理是動態生成一個被代理類的子類來作爲代理。但也正因爲是繼承，所以它不能代理 `final` 的類，被代理的方法也不能是 `final` 或 `private` 。
2. 就二者的效率來說，大部分情況都是 JDK 動態代理更優秀，隨着 JDK 版本的升級，這個優勢更加明顯。

### ⭐️介紹一下動態代理在框架中的實際應用場景

動態代理最典型的應用場景就是**Spring AOP**。

AOP(Aspect-Oriented Programming:面向切面編程)能夠將那些與業務無關，卻爲業務模塊所共同調用的邏輯或責任（例如事務處理、日誌管理、權限控制等）封裝起來，便於減少系統的重複代碼，降低模塊間的耦合度，並有利於未來的可拓展性和可維護性。

Spring AOP 就是基於動態代理的，如果要代理的對象，實現了某個接口，那麼 Spring AOP 會使用 **JDK Proxy**，去創建代理對象，而對於沒有實現接口的對象，就無法使用 JDK Proxy 去進行代理了，這時候 Spring AOP 會使用 **Cglib** 生成一個被代理對象的子類來作爲代理，如下圖所示：

![SpringAOPProcess](https://oss.javaguide.cn/github/javaguide/system-design/framework/spring/230ae587a322d6e4d09510161987d346.jpeg)

## 註解

### 何謂註解？

`Annotation` （註解） 是 Java5 開始引入的新特性，可以看作是一種特殊的註釋，主要用於修飾類、方法或者變量，提供某些信息供程序在編譯或者運行時使用。

註解本質是一個繼承了`Annotation` 的特殊接口：

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.SOURCE)
public @interface Override {

}

public interface Override extends Annotation{

}
```

JDK 提供了很多內置的註解（比如 `@Override`、`@Deprecated`），同時，我們還可以自定義註解。

### 註解的解析方法有哪幾種？

註解只有被解析之後纔會生效，常見的解析方法有兩種：

- **編譯期直接掃描**：編譯器在編譯 Java 代碼的時候掃描對應的註解並處理，比如某個方法使用`@Override` 註解，編譯器在編譯的時候就會檢測當前的方法是否重寫了父類對應的方法。
- **運行期通過反射處理**：像框架中自帶的註解(比如 Spring 框架的 `@Value`、`@Component`)都是通過反射來進行處理的。

## ⭐️SPI

關於 SPI 的詳細解讀，請看這篇文章 [Java SPI 機制詳解](https://javaguide.cn/java/basis/spi.html) 。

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

### SPI 的優缺點？

通過 SPI 機制能夠大大地提高接口設計的靈活性，但是 SPI 機制也存在一些缺點，比如：

- 需要遍歷加載所有的實現類，不能做到按需加載，這樣效率還是相對較低的。
- 當多個 `ServiceLoader` 同時 `load` 時，會有併發問題。

## ⭐️序列化和反序列化

關於序列化和反序列化的詳細解讀，請看這篇文章 [Java 序列化詳解](https://javaguide.cn/java/basis/serialization.html) ，裏面涉及到的知識點和麪試題更全面。

### 什麼是序列化?什麼是反序列化?

如果我們需要持久化 Java 對象比如將 Java 對象保存在文件中，或者在網絡傳輸 Java 對象，這些場景都需要用到序列化。

簡單來說：

- **序列化**：將數據結構或對象轉換成可以存儲或傳輸的形式，通常是二進制字節流，也可以是 JSON, XML 等文本格式
- **反序列化**：將在序列化過程中所生成的數據轉換爲原始數據結構或者對象的過程

對於 Java 這種面向對象編程語言來說，我們序列化的都是對象（Object）也就是實例化後的類(Class)，但是在 C++這種半面向對象的語言中，struct(結構體)定義的是數據結構類型，而 class 對應的是對象類型。

下面是序列化和反序列化常見應用場景：

- 對象在進行網絡傳輸（比如遠程方法調用 RPC 的時候）之前需要先被序列化，接收到序列化的對象之後需要再進行反序列化；
- 將對象存儲到文件之前需要進行序列化，將對象從文件中讀取出來需要進行反序列化；
- 將對象存儲到數據庫（如 Redis）之前需要用到序列化，將對象從緩存數據庫中讀取出來需要反序列化；
- 將對象存儲到內存之前需要進行序列化，從內存中讀取出來之後需要進行反序列化。

維基百科是如是介紹序列化的：

> **序列化**（serialization）在計算機科學的數據處理中，是指將數據結構或對象狀態轉換成可取用格式（例如存成文件，存於緩衝，或經由網絡中發送），以留待後續在相同或另一臺計算機環境中，能恢復原先狀態的過程。依照序列化格式重新獲取字節的結果時，可以利用它來產生與原始對象相同語義的副本。對於許多對象，像是使用大量引用的複雜對象，這種序列化重建的過程並不容易。面向對象中的對象序列化，並不概括之前原始對象所關係的函數。這種過程也稱爲對象編組（marshalling）。從一系列字節提取數據結構的反向操作，是反序列化（也稱爲解編組、deserialization、unmarshalling）。

綜上：**序列化的主要目的是通過網絡傳輸對象或者說是將對象存儲到文件系統、數據庫、內存中。**

![](https://oss.javaguide.cn/github/javaguide/a478c74d-2c48-40ae-9374-87aacf05188c.png)

<p style="text-align:right;font-size:13px;color:gray">https://www.corejavaguru.com/java/serialization/interview-questions-1</p>

**序列化協議對應於 TCP/IP 4 層模型的哪一層？**

我們知道網絡通信的雙方必須要採用和遵守相同的協議。TCP/IP 四層模型是下面這樣的，序列化協議屬於哪一層呢？

1. 應用層
2. 傳輸層
3. 網絡層
4. 網絡接口層

![TCP/IP 四層模型](https://oss.javaguide.cn/github/javaguide/cs-basics/network/tcp-ip-4-model.png)

如上圖所示，OSI 七層協議模型中，表示層做的事情主要就是對應用層的用戶數據進行處理轉換爲二進制流。反過來的話，就是將二進制流轉換成應用層的用戶數據。這不就對應的是序列化和反序列化麼？

因爲，OSI 七層協議模型中的應用層、表示層和會話層對應的都是 TCP/IP 四層模型中的應用層，所以序列化協議屬於 TCP/IP 協議應用層的一部分。

### 如果有些字段不想進行序列化怎麼辦？

對於不想進行序列化的變量，使用 `transient` 關鍵字修飾。

`transient` 關鍵字的作用是：阻止實例中那些用此關鍵字修飾的變量序列化；當對象被反序列化時，被 `transient` 修飾的變量值不會被持久化和恢復。

關於 `transient` 還有幾點注意：

- `transient` 只能修飾變量，不能修飾類和方法。
- `transient` 修飾的變量，在反序列化後變量值將會被置成類型的默認值。例如，如果是修飾 `int` 類型，那麼反序列後結果就是 `0`。
- `static` 變量因爲不屬於任何對象(Object)，所以無論有沒有 `transient` 關鍵字修飾，均不會被序列化。

### 常見序列化協議有哪些？

JDK 自帶的序列化方式一般不會用 ，因爲序列化效率低並且存在安全問題。比較常用的序列化協議有 Hessian、Kryo、Protobuf、ProtoStuff，這些都是基於二進制的序列化協議。

像 JSON 和 XML 這種屬於文本類序列化方式。雖然可讀性比較好，但是性能較差，一般不會選擇。

### 爲什麼不推薦使用 JDK 自帶的序列化？

我們很少或者說幾乎不會直接使用 JDK 自帶的序列化方式，主要原因有下面這些原因：

- **不支持跨語言調用** : 如果調用的是其他語言開發的服務的時候就不支持了。
- **性能差**：相比於其他序列化框架性能更低，主要原因是序列化之後的字節數組體積較大，導致傳輸成本加大。
- **存在安全問題**：序列化和反序列化本身並不存在問題。但當輸入的反序列化的數據可被用戶控制，那麼攻擊者即可通過構造惡意輸入，讓反序列化產生非預期的對象，在此過程中執行構造的任意代碼。相關閱讀：[應用安全：JAVA 反序列化漏洞之殤](https://cryin.github.io/blog/secure-development-java-deserialization-vulnerability/) 。

## I/O

關於 I/O 的詳細解讀，請看下面這幾篇文章，裏面涉及到的知識點和麪試題更全面。

- [Java IO 基礎知識總結](https://javaguide.cn/java/io/io-basis.html)
- [Java IO 設計模式總結](https://javaguide.cn/java/io/io-design-patterns.html)
- [Java IO 模型詳解](https://javaguide.cn/java/io/io-model.html)

### Java IO 流了解嗎？

IO 即 `Input/Output`，輸入和輸出。數據輸入到計算機內存的過程即輸入，反之輸出到外部存儲（比如數據庫，文件，遠程主機）的過程即輸出。數據傳輸過程類似於水流，因此稱爲 IO 流。IO 流在 Java 中分爲輸入流和輸出流，而根據數據的處理方式又分爲字節流和字符流。

Java IO 流的 40 多個類都是從如下 4 個抽象類基類中派生出來的。

- `InputStream`/`Reader`: 所有的輸入流的基類，前者是字節輸入流，後者是字符輸入流。
- `OutputStream`/`Writer`: 所有輸出流的基類，前者是字節輸出流，後者是字符輸出流。

### I/O 流爲什麼要分爲字節流和字符流呢?

問題本質想問：**不管是文件讀寫還是網絡發送接收，信息的最小存儲單元都是字節，那爲什麼 I/O 流操作要分爲字節流操作和字符流操作呢？**

個人認爲主要有兩點原因：

- 字符流是由 Java 虛擬機將字節轉換得到的，這個過程還算是比較耗時；
- 如果我們不知道編碼類型的話，使用字節流的過程中很容易出現亂碼問題。

### Java IO 中的設計模式有哪些？

參考答案：[Java IO 設計模式總結](https://javaguide.cn/java/io/io-design-patterns.html)

### ⭐️BIO、NIO 和 AIO 的區別？

參考答案：[Java IO 模型詳解](https://javaguide.cn/java/io/io-model.html)

## 語法糖

### 什麼是語法糖？

**語法糖（Syntactic sugar）** 代指的是編程語言爲了方便程序員開發程序而設計的一種特殊語法，這種語法對編程語言的功能並沒有影響。實現相同的功能，基於語法糖寫出來的代碼往往更簡單簡潔且更易閱讀。

舉個例子，Java 中的 `for-each` 就是一個常用的語法糖，其原理其實就是基於普通的 for 循環和迭代器。

```java
String[] strs = {"JavaGuide", "公衆號：JavaGuide", "博客：https://javaguide.cn/"};
for (String s : strs) {
    System.out.println(s);
}
```

不過，JVM 其實並不能識別語法糖，Java 語法糖要想被正確執行，需要先通過編譯器進行解糖，也就是在程序編譯階段將其轉換成 JVM 認識的基本語法。這也側面說明，Java 中真正支持語法糖的是 Java 編譯器而不是 JVM。如果你去看`com.sun.tools.javac.main.JavaCompiler`的源碼，你會發現在`compile()`中有一個步驟就是調用`desugar()`，這個方法就是負責解語法糖的實現的。

### Java 中有哪些常見的語法糖？

Java 中最常用的語法糖主要有泛型、自動拆裝箱、變長參數、枚舉、內部類、增強 for 循環、try-with-resources 語法、lambda 表達式等。

關於這些語法糖的詳細解讀，請看這篇文章 [Java 語法糖詳解](./syntactic-sugar.md) 。

<!-- @include: @article-footer.snippet.md -->

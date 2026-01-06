---
title: Java基礎常見面試題總結(中)
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: 面向對象, 面向過程, OOP, POP, Java對象, 構造方法, 封裝, 繼承, 多態, 接口, 抽象類, 默認方法, 靜態方法, 私有方法, 深拷貝, 淺拷貝, 引用拷貝, Object類, equals, hashCode, ==, 字符串, String, StringBuffer, StringBuilder, 不可變性, 字符串常量池, intern, 字符串拼接, Java基礎, 面試題
  - - meta
    - name: description
      content: 全網質量最高的Java基礎常見知識點和麪試題總結，希望對你有幫助！
---

<!-- @include: @article-header.snippet.md -->

## 面向對象基礎

### ⭐️面向對象和麪向過程的區別

面向過程編程（Procedural-Oriented Programming，POP）和麪向對象編程（Object-Oriented Programming，OOP）是兩種常見的編程範式，兩者的主要區別在於解決問題的方式不同：

- **面向過程編程（POP）**：面向過程把解決問題的過程拆成一個個方法，通過一個個方法的執行解決問題。
- **面向對象編程（OOP）**：面向對象會先抽象出對象，然後用對象執行方法的方式解決問題。

相比較於 POP，OOP 開發的程序一般具有下面這些優點：

- **易維護**：由於良好的結構和封裝性，OOP 程序通常更容易維護。
- **易複用**：通過繼承和多態，OOP 設計使得代碼更具複用性，方便擴展功能。
- **易擴展**：模塊化設計使得系統擴展變得更加容易和靈活。

POP 的編程方式通常更爲簡單和直接，適合處理一些較簡單的任務。

POP 和 OOP 的性能差異主要取決於它們的運行機制，而不僅僅是編程範式本身。因此，簡單地比較兩者的性能是一個常見的誤區（相關 issue : [面向過程：面向過程性能比面向對象高？？](https://github.com/Snailclimb/JavaGuide/issues/431) ）。

![ POP 和 OOP  性能比較不合適](https://oss.javaguide.cn/github/javaguide/java/basis/pop-vs-oop-performance.png)

在選擇編程範式時，性能並不是唯一的考慮因素。代碼的可維護性、可擴展性和開發效率同樣重要。

現代編程語言基本都支持多種編程範式，既可以用來進行面向過程編程，也可以進行面向對象編程。

下面是一個求圓的面積和周長的示例，簡單分別展示了面向對象和麪向過程兩種不同的解決方案。

**面向對象**：

```java
public class Circle {
    // 定義圓的半徑
    private double radius;

    // 構造函數
    public Circle(double radius) {
        this.radius = radius;
    }

    // 計算圓的面積
    public double getArea() {
        return Math.PI * radius * radius;
    }

    // 計算圓的周長
    public double getPerimeter() {
        return 2 * Math.PI * radius;
    }

    public static void main(String[] args) {
        // 創建一個半徑爲3的圓
        Circle circle = new Circle(3.0);

        // 輸出圓的面積和周長
        System.out.println("圓的面積爲：" + circle.getArea());
        System.out.println("圓的周長爲：" + circle.getPerimeter());
    }
}
```

我們定義了一個 `Circle` 類來表示圓，該類包含了圓的半徑屬性和計算面積、周長的方法。

**面向過程**：

```java
public class Main {
    public static void main(String[] args) {
        // 定義圓的半徑
        double radius = 3.0;

        // 計算圓的面積和周長
        double area = Math.PI * radius * radius;
        double perimeter = 2 * Math.PI * radius;

        // 輸出圓的面積和周長
        System.out.println("圓的面積爲：" + area);
        System.out.println("圓的周長爲：" + perimeter);
    }
}
```

我們直接定義了圓的半徑，並使用該半徑直接計算出圓的面積和周長。

### 創建一個對象用什麼運算符?對象實體與對象引用有何不同?

new 運算符，new 創建對象實例（對象實例在堆內存中），對象引用指向對象實例（對象引用存放在棧內存中）。

- 一個對象引用可以指向 0 個或 1 個對象（一根繩子可以不繫氣球，也可以系一個氣球）；
- 一個對象可以有 n 個引用指向它（可以用 n 條繩子繫住一個氣球）。

### ⭐️對象的相等和引用相等的區別

- 對象的相等一般比較的是內存中存放的內容是否相等。
- 引用相等一般比較的是他們指向的內存地址是否相等。

這裏舉一個例子：

```java
String str1 = "hello";
String str2 = new String("hello");
String str3 = "hello";
// 使用 == 比較字符串的引用相等
System.out.println(str1 == str2);
System.out.println(str1 == str3);
// 使用 equals 方法比較字符串的相等
System.out.println(str1.equals(str2));
System.out.println(str1.equals(str3));

```

輸出結果：

```plain
false
true
true
true
```

從上面的代碼輸出結果可以看出：

- `str1` 和 `str2` 不相等，而 `str1` 和 `str3` 相等。這是因爲 `==` 運算符比較的是字符串的引用是否相等。
- `str1`、 `str2`、`str3` 三者的內容都相等。這是因爲`equals` 方法比較的是字符串的內容，即使這些字符串的對象引用不同，只要它們的內容相等，就認爲它們是相等的。

### 如果一個類沒有聲明構造方法，該程序能正確執行嗎?

構造方法是一種特殊的方法，主要作用是完成對象的初始化工作。

如果一個類沒有聲明構造方法，也可以執行！因爲一個類即使沒有聲明構造方法也會有默認的不帶參數的構造方法。如果我們自己添加了類的構造方法（無論是否有參），Java 就不會添加默認的無參數的構造方法了。

我們一直在不知不覺地使用構造方法，這也是爲什麼我們在創建對象的時候後面要加一個括號（因爲要調用無參的構造方法）。如果我們重載了有參的構造方法，記得都要把無參的構造方法也寫出來（無論是否用到），因爲這可以幫助我們在創建對象的時候少踩坑。

### 構造方法有哪些特點？是否可被 override?

構造方法具有以下特點：

- **名稱與類名相同**：構造方法的名稱必須與類名完全一致。
- **沒有返回值**：構造方法沒有返回類型，且不能使用 `void` 聲明。
- **自動執行**：在生成類的對象時，構造方法會自動執行，無需顯式調用。

構造方法**不能被重寫（override）**，但**可以被重載（overload）**。因此，一個類中可以有多個構造方法，這些構造方法可以具有不同的參數列表，以提供不同的對象初始化方式。

### ⭐️面向對象三大特徵

#### 封裝

封裝是指把一個對象的狀態信息（也就是屬性）隱藏在對象內部，不允許外部對象直接訪問對象的內部信息。但是可以提供一些可以被外界訪問的方法來操作屬性。就好像我們看不到掛在牆上的空調的內部的零件信息（也就是屬性），但是可以通過遙控器（方法）來控制空調。如果屬性不想被外界訪問，我們大可不必提供方法給外界訪問。但是如果一個類沒有提供給外界訪問的方法，那麼這個類也沒有什麼意義了。就好像如果沒有空調遙控器，那麼我們就無法操控空凋製冷，空調本身就沒有意義了（當然現在還有很多其他方法 ，這裏只是爲了舉例子）。

```java
public class Student {
    private int id;//id屬性私有化
    private String name;//name屬性私有化

    //獲取id的方法
    public int getId() {
        return id;
    }

    //設置id的方法
    public void setId(int id) {
        this.id = id;
    }

    //獲取name的方法
    public String getName() {
        return name;
    }

    //設置name的方法
    public void setName(String name) {
        this.name = name;
    }
}
```

#### 繼承

不同類型的對象，相互之間經常有一定數量的共同點。例如，小明同學、小紅同學、小李同學，都共享學生的特性（班級、學號等）。同時，每一個對象還定義了額外的特性使得他們與衆不同。例如小明的數學比較好，小紅的性格惹人喜愛；小李的力氣比較大。繼承是使用已存在的類的定義作爲基礎建立新類的技術，新類的定義可以增加新的數據或新的功能，也可以用父類的功能，但不能選擇性地繼承父類。通過使用繼承，可以快速地創建新的類，可以提高代碼的重用，程序的可維護性，節省大量創建新類的時間 ，提高我們的開發效率。

**關於繼承如下 3 點請記住：**

1. 子類擁有父類對象所有的屬性和方法（包括私有屬性和私有方法），但是父類中的私有屬性和方法子類是無法訪問，**只是擁有**。
2. 子類可以擁有自己屬性和方法，即子類可以對父類進行擴展。
3. 子類可以用自己的方式實現父類的方法。（以後介紹）。

#### 多態

多態，顧名思義，表示一個對象具有多種的狀態，具體表現爲父類的引用指向子類的實例。

**多態的特點:**

- 對象類型和引用類型之間具有繼承（類）/實現（接口）的關係；
- 引用類型變量發出的方法調用的到底是哪個類中的方法，必須在程序運行期間才能確定；
- 多態不能調用“只在子類存在但在父類不存在”的方法；
- 如果子類重寫了父類的方法，真正執行的是子類重寫的方法，如果子類沒有重寫父類的方法，執行的是父類的方法。

### ⭐️接口和抽象類有什麼共同點和區別？

#### 接口和抽象類的共同點

- **實例化**：接口和抽象類都不能直接實例化，只能被實現（接口）或繼承（抽象類）後才能創建具體的對象。
- **抽象方法**：接口和抽象類都可以包含抽象方法。抽象方法沒有方法體，必須在子類或實現類中實現。

#### 接口和抽象類的區別

- **設計目的**：接口主要用於對類的行爲進行約束，你實現了某個接口就具有了對應的行爲。抽象類主要用於代碼複用，強調的是所屬關係。
- **繼承和實現**：一個類只能繼承一個類（包括抽象類），因爲 Java 不支持多繼承。但一個類可以實現多個接口，一個接口也可以繼承多個其他接口。
- **成員變量**：接口中的成員變量只能是 `public static final` 類型的，不能被修改且必須有初始值。抽象類的成員變量可以有任何修飾符（`private`, `protected`, `public`），可以在子類中被重新定義或賦值。
- **方法**：
  - Java 8 之前，接口中的方法默認是 `public abstract` ，也就是只能有方法聲明。自 Java 8 起，可以在接口中定義 `default`（默認） 方法和 `static` （靜態）方法。 自 Java 9 起，接口可以包含 `private` 方法。
  - 抽象類可以包含抽象方法和非抽象方法。抽象方法沒有方法體，必須在子類中實現。非抽象方法有具體實現，可以直接在抽象類中使用或在子類中重寫。

在 Java 8 及以上版本中，接口引入了新的方法類型：`default` 方法、`static` 方法和 `private` 方法。這些方法讓接口的使用更加靈活。

Java 8 引入的`default` 方法用於提供接口方法的默認實現，可以在實現類中被覆蓋。這樣就可以在不修改實現類的情況下向現有接口添加新功能，從而增強接口的擴展性和向後兼容性。

```java
public interface MyInterface {
    default void defaultMethod() {
        System.out.println("This is a default method.");
    }
}
```

Java 8 引入的`static` 方法無法在實現類中被覆蓋，只能通過接口名直接調用（ `MyInterface.staticMethod()`），類似於類中的靜態方法。`static` 方法通常用於定義一些通用的、與接口相關的工具方法，一般很少用。

```java
public interface MyInterface {
    static void staticMethod() {
        System.out.println("This is a static method in the interface.");
    }
}
```

Java 9 允許在接口中使用 `private` 方法。`private`方法可以用於在接口內部共享代碼，不對外暴露。

```java
public interface MyInterface {
    // default 方法
    default void defaultMethod() {
        commonMethod();
    }

    // static 方法
    static void staticMethod() {
        commonMethod();
    }

    // 私有靜態方法，可以被 static 和 default 方法調用
    private static void commonMethod() {
        System.out.println("This is a private method used internally.");
    }

      // 實例私有方法，只能被 default 方法調用。
    private void instanceCommonMethod() {
        System.out.println("This is a private instance method used internally.");
    }
}
```

### 深拷貝和淺拷貝區別瞭解嗎？什麼是引用拷貝？

關於深拷貝和淺拷貝區別，我這裏先給結論：

- **淺拷貝**：淺拷貝會在堆上創建一個新的對象（區別於引用拷貝的一點），不過，如果原對象內部的屬性是引用類型的話，淺拷貝會直接複製內部對象的引用地址，也就是說拷貝對象和原對象共用同一個內部對象。
- **深拷貝**：深拷貝會完全複製整個對象，包括這個對象所包含的內部對象。

上面的結論沒有完全理解的話也沒關係，我們來看一個具體的案例！

#### 淺拷貝

淺拷貝的示例代碼如下，我們這裏實現了 `Cloneable` 接口，並重寫了 `clone()` 方法。

`clone()` 方法的實現很簡單，直接調用的是父類 `Object` 的 `clone()` 方法。

```java
public class Address implements Cloneable{
    private String name;
    // 省略構造函數、Getter&Setter方法
    @Override
    public Address clone() {
        try {
            return (Address) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new AssertionError();
        }
    }
}

public class Person implements Cloneable {
    private Address address;
    // 省略構造函數、Getter&Setter方法
    @Override
    public Person clone() {
        try {
            Person person = (Person) super.clone();
            return person;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError();
        }
    }
}
```

測試：

```java
Person person1 = new Person(new Address("武漢"));
Person person1Copy = person1.clone();
// true
System.out.println(person1.getAddress() == person1Copy.getAddress());
```

從輸出結構就可以看出， `person1` 的克隆對象和 `person1` 使用的仍然是同一個 `Address` 對象。

#### 深拷貝

這裏我們簡單對 `Person` 類的 `clone()` 方法進行修改，連帶着要把 `Person` 對象內部的 `Address` 對象一起復制。

```java
@Override
public Person clone() {
    try {
        Person person = (Person) super.clone();
        person.setAddress(person.getAddress().clone());
        return person;
    } catch (CloneNotSupportedException e) {
        throw new AssertionError();
    }
}
```

測試：

```java
Person person1 = new Person(new Address("武漢"));
Person person1Copy = person1.clone();
// false
System.out.println(person1.getAddress() == person1Copy.getAddress());
```

從輸出結構就可以看出，顯然 `person1` 的克隆對象和 `person1` 包含的 `Address` 對象已經是不同的了。

**那什麼是引用拷貝呢？** 簡單來說，引用拷貝就是兩個不同的引用指向同一個對象。

我專門畫了一張圖來描述淺拷貝、深拷貝、引用拷貝：

![shallow&deep-copy](https://oss.javaguide.cn/github/javaguide/java/basis/shallow&deep-copy.png)

## ⭐️Object

### Object 類的常見方法有哪些？

Object 類是一個特殊的類，是所有類的父類，主要提供了以下 11 個方法：

```java
/**
 * native 方法，用於返回當前運行時對象的 Class 對象，使用了 final 關鍵字修飾，故不允許子類重寫。
 */
public final native Class<?> getClass()
/**
 * native 方法，用於返回對象的哈希碼，主要使用在哈希表中，比如 JDK 中的HashMap。
 */
public native int hashCode()
/**
 * 用於比較 2 個對象的內存地址是否相等，String 類對該方法進行了重寫以用於比較字符串的值是否相等。
 */
public boolean equals(Object obj)
/**
 * native 方法，用於創建並返回當前對象的一份拷貝。
 */
protected native Object clone() throws CloneNotSupportedException
/**
 * 返回類的名字實例的哈希碼的 16 進制的字符串。建議 Object 所有的子類都重寫這個方法。
 */
public String toString()
/**
 * native 方法，並且不能重寫。喚醒一個在此對象監視器上等待的線程(監視器相當於就是鎖的概念)。如果有多個線程在等待只會任意喚醒一個。
 */
public final native void notify()
/**
 * native 方法，並且不能重寫。跟 notify 一樣，唯一的區別就是會喚醒在此對象監視器上等待的所有線程，而不是一個線程。
 */
public final native void notifyAll()
/**
 * native方法，並且不能重寫。暫停線程的執行。注意：sleep 方法沒有釋放鎖，而 wait 方法釋放了鎖 ，timeout 是等待時間。
 */
public final native void wait(long timeout) throws InterruptedException
/**
 * 多了 nanos 參數，這個參數表示額外時間（以納秒爲單位，範圍是 0-999999）。 所以超時的時間還需要加上 nanos 納秒。。
 */
public final void wait(long timeout, int nanos) throws InterruptedException
/**
 * 跟之前的2個wait方法一樣，只不過該方法一直等待，沒有超時時間這個概念
 */
public final void wait() throws InterruptedException
/**
 * 實例被垃圾回收器回收的時候觸發的操作
 */
protected void finalize() throws Throwable { }
```

### == 和 equals() 的區別

**`==`** 對於基本類型和引用類型的作用效果是不同的：

- 對於基本數據類型來說，`==` 比較的是值。
- 對於引用數據類型來說，`==` 比較的是對象的內存地址。

> 因爲 Java 只有值傳遞，所以，對於 == 來說，不管是比較基本數據類型，還是引用數據類型的變量，其本質比較的都是值，只是引用類型變量存的值是對象的地址。

**`equals()`** 不能用於判斷基本數據類型的變量，只能用來判斷兩個對象是否相等。`equals()`方法存在於`Object`類中，而`Object`類是所有類的直接或間接父類，因此所有的類都有`equals()`方法。

`Object` 類 `equals()` 方法：

```java
public boolean equals(Object obj) {
     return (this == obj);
}
```

`equals()` 方法存在兩種使用情況：

- **類沒有重寫 `equals()`方法**：通過`equals()`比較該類的兩個對象時，等價於通過“==”比較這兩個對象，使用的默認是 `Object`類`equals()`方法。
- **類重寫了 `equals()`方法**：一般我們都重寫 `equals()`方法來比較兩個對象中的屬性是否相等；若它們的屬性相等，則返回 true(即，認爲這兩個對象相等)。

舉個例子（這裏只是爲了舉例。實際上，你按照下面這種寫法的話，像 IDEA 這種比較智能的 IDE 都會提示你將 `==` 換成 `equals()` ）：

```java
String a = new String("ab"); // a 爲一個引用
String b = new String("ab"); // b爲另一個引用,對象的內容一樣
String aa = "ab"; // 放在常量池中
String bb = "ab"; // 從常量池中查找
System.out.println(aa == bb);// true
System.out.println(a == b);// false
System.out.println(a.equals(b));// true
System.out.println(42 == 42.0);// true
```

`String` 中的 `equals` 方法是被重寫過的，因爲 `Object` 的 `equals` 方法是比較的對象的內存地址，而 `String` 的 `equals` 方法比較的是對象的值。

當使用字符串字面量創建 `String` 類型的對象（如`String aa = "ab"`）時，虛擬機會在常量池中查找有沒有已經存在的值和要創建的值相同的對象，如果有就把它賦給當前引用；如果沒有，就在常量池中創建一個 `String` 對象並賦給當前引用。但當使用`new`關鍵字創建對象（如`String a = new String("ab")`）時，虛擬機總是會在堆內存中**創建一個新的對象**並使用常量池中的值（如果沒有，會先在字符串常量池中創建字符串對象 "ab"）進行初始化，然後賦給當前引用。

`String`類`equals()`方法：

```java
public boolean equals(Object anObject) {
    if (this == anObject) {
        return true;
    }
    if (anObject instanceof String) {
        String anotherString = (String)anObject;
        int n = value.length;
        if (n == anotherString.value.length) {
            char v1[] = value;
            char v2[] = anotherString.value;
            int i = 0;
            while (n-- != 0) {
                if (v1[i] != v2[i])
                    return false;
                i++;
            }
            return true;
        }
    }
    return false;
}
```

### hashCode() 有什麼用？

`hashCode()` 的作用是獲取哈希碼（`int` 整數），也稱爲散列碼。這個哈希碼的作用是確定該對象在哈希表中的索引位置。

![hashCode() 方法](https://oss.javaguide.cn/github/javaguide/java/basis/java-hashcode-method.png)

`hashCode()` 定義在 JDK 的 `Object` 類中，這就意味着 Java 中的任何類都包含有 `hashCode()` 函數。另外需要注意的是：`Object` 的 `hashCode()` 方法是本地方法，也就是用 C 語言或 C++ 實現的。

> ⚠️ 注意：該方法在 **Oracle OpenJDK8** 中默認是 "使用線程局部狀態來實現 Marsaglia's xor-shift 隨機數生成", 並不是 "地址" 或者 "地址轉換而來", 不同 JDK/VM 可能不同。在 **Oracle OpenJDK8** 中有六種生成方式 (其中第五種是返回地址), 通過添加 VM 參數: -XX:hashCode=4 啓用第五種。參考源碼:
>
> - <https://hg.openjdk.org/jdk8u/jdk8u/hotspot/file/87ee5ee27509/src/share/vm/runtime/globals.hpp>（1127 行）
> - <https://hg.openjdk.org/jdk8u/jdk8u/hotspot/file/87ee5ee27509/src/share/vm/runtime/synchronizer.cpp>（537 行開始）

```java
public native int hashCode();
```

散列表存儲的是鍵值對(key-value)，它的特點是：**能根據“鍵”快速的檢索出對應的“值”。這其中就利用到了散列碼！（可以快速找到所需要的對象）**

### 爲什麼要有 hashCode？

我們以“HashSet 如何檢查重複”爲例子來說明爲什麼要有 hashCode？

當我們把對象加入 HashSet 時，HashSet 會先調用對象的 `hashCode()` 方法，得到一個“哈希值”，並通過內部散列函數對這個哈希值再做一次簡單的轉換（比如取餘），決定這條數據應該放進底層數組的哪一個桶（bucket，對應到底層數組的某個位置）：

1. 如果該桶當前是空的，就直接將對象對應的節點插入到這個桶中。
2. 如果該桶中已經有其他元素，HashSet 會在這個桶對應的鏈表或紅黑樹中逐個比較：
   - 對於**哈希值不同**的節點，直接跳過；
   - 對於**哈希值相同**的節點，則會進一步調用 equals() 方法來檢查這兩個對象是否“相等”：
     – 如果 `equals()` 返回 true，說明集合中已經存在與當前對象等價的元素，`HashSet` 就不會再次加入它；
     – 如果返回 false， 則認爲是新元素，會將該對象作爲一個新節點加入到**同一個桶**的鏈表或紅黑樹中。

通過先利用 `hashCode()` 將候選範圍縮小到同一個桶內，再在桶內少量元素上調用 `equals()` 做精確判斷，`HashSet` 大大減少了 `equals()` 的調用次數，從而提高了查找和插入的執行效率。

**那爲什麼 JDK 還要同時提供這兩個方法呢？**

這是因爲在一些容器（比如 `HashMap`、`HashSet`）中，有了 `hashCode()` 之後，判斷元素是否在對應容器中的效率會更高（參考添加元素進`HashSet`的過程）！

我們在前面也提到了添加元素進`HashSet`的過程，如果 `HashSet` 在對比的時候，同樣的 `hashCode` 有多個對象，它會繼續使用 `equals()` 來判斷是否真的相同。也就是說 `hashCode` 幫助我們大大縮小了查找成本。

**那爲什麼不只提供 `hashCode()` 方法呢？**

這是因爲兩個對象的`hashCode` 值相等並不代表兩個對象就相等。

**那爲什麼兩個對象有相同的 `hashCode` 值，它們也不一定是相等的？**

因爲 `hashCode()` 所使用的哈希算法也許剛好會讓多個對象傳回相同的哈希值。越糟糕的哈希算法越容易碰撞，但這也與數據值域分佈的特性有關（所謂哈希碰撞也就是指的是不同的對象得到相同的 `hashCode` )。

總結下來就是：

- 如果兩個對象的`hashCode` 值相等，那這兩個對象不一定相等（哈希碰撞）。
- 如果兩個對象的`hashCode` 值相等並且`equals()`方法也返回 `true`，我們才認爲這兩個對象相等。
- 如果兩個對象的`hashCode` 值不相等，我們就可以直接認爲這兩個對象不相等。

相信大家看了我前面對 `hashCode()` 和 `equals()` 的介紹之後，下面這個問題已經難不倒你們了。

### 爲什麼重寫 equals() 時必須重寫 hashCode() 方法？

因爲兩個相等的對象的 `hashCode` 值必須是相等。也就是說如果 `equals` 方法判斷兩個對象是相等的，那這兩個對象的 `hashCode` 值也要相等。

如果重寫 `equals()` 時沒有重寫 `hashCode()` 方法的話就可能會導致 `equals` 方法判斷是相等的兩個對象，`hashCode` 值卻不相等。

**思考**：重寫 `equals()` 時沒有重寫 `hashCode()` 方法的話，使用 `HashMap` 可能會出現什麼問題。

**總結**：

- `equals` 方法判斷兩個對象是相等的，那這兩個對象的 `hashCode` 值也要相等。
- 兩個對象有相同的 `hashCode` 值，他們也不一定是相等的（哈希碰撞）。

更多關於 `hashCode()` 和 `equals()` 的內容可以查看：[Java hashCode() 和 equals()的若干問題解答](https://www.cnblogs.com/skywang12345/p/3324958.html)

## String

### ⭐️String、StringBuffer、StringBuilder 的區別？

**可變性**

`String` 是不可變的（後面會詳細分析原因）。

`StringBuilder` 與 `StringBuffer` 都繼承自 `AbstractStringBuilder` 類，在 `AbstractStringBuilder` 中也是使用字符數組保存字符串，不過沒有使用 `final` 和 `private` 關鍵字修飾，最關鍵的是這個 `AbstractStringBuilder` 類還提供了很多修改字符串的方法比如 `append` 方法。

```java
abstract class AbstractStringBuilder implements Appendable, CharSequence {
    char[] value;
    public AbstractStringBuilder append(String str) {
        if (str == null)
            return appendNull();
        int len = str.length();
        ensureCapacityInternal(count + len);
        str.getChars(0, len, value, count);
        count += len;
        return this;
    }
    //...
}
```

**線程安全性**

`String` 中的對象是不可變的，也就可以理解爲常量，線程安全。`AbstractStringBuilder` 是 `StringBuilder` 與 `StringBuffer` 的公共父類，定義了一些字符串的基本操作，如 `expandCapacity`、`append`、`insert`、`indexOf` 等公共方法。`StringBuffer` 對方法加了同步鎖或者對調用的方法加了同步鎖，所以是線程安全的。`StringBuilder` 並沒有對方法進行加同步鎖，所以是非線程安全的。

<img src="https://oss.javaguide.cn/github/javaguide/java/basis/stringbuffer-methods.png" style="zoom:50%;" />

**性能**

每次對 `String` 類型進行改變的時候，都會生成一個新的 `String` 對象，然後將指針指向新的 `String` 對象。`StringBuffer` 每次都會對 `StringBuffer` 對象本身進行操作，而不是生成新的對象並改變對象引用。相同情況下使用 `StringBuilder` 相比使用 `StringBuffer` 僅能獲得 10%~15% 左右的性能提升，但卻要冒多線程不安全的風險。

**對於三者使用的總結：**

- 操作少量的數據: 適用 `String`
- 單線程操作字符串緩衝區下操作大量數據: 適用 `StringBuilder`
- 多線程操作字符串緩衝區下操作大量數據: 適用 `StringBuffer`

### ⭐️String 爲什麼是不可變的?

`String` 類中使用 `final` 關鍵字修飾字符數組來保存字符串，~~所以`String` 對象是不可變的。~~

```java
public final class String implements java.io.Serializable, Comparable<String>, CharSequence {
    private final char value[];
  //...
}
```

> 🐛 修正：我們知道被 `final` 關鍵字修飾的類不能被繼承，修飾的方法不能被重寫，修飾的變量是基本數據類型則值不能改變，修飾的變量是引用類型則不能再指向其他對象。因此，`final` 關鍵字修飾的數組保存字符串並不是 `String` 不可變的根本原因，因爲這個數組保存的字符串是可變的（`final` 修飾引用類型變量的情況）。
>
> `String` 真正不可變有下面幾點原因：
>
> 1. 保存字符串的數組被 `final` 修飾且爲私有的，並且`String` 類沒有提供/暴露修改這個字符串的方法。
> 2. `String` 類被 `final` 修飾導致其不能被繼承，進而避免了子類破壞 `String` 不可變。
>
> 相關閱讀：[如何理解 String 類型值的不可變？ - 知乎提問](https://www.zhihu.com/question/20618891/answer/114125846)
>
> 補充（來自[issue 675](https://github.com/Snailclimb/JavaGuide/issues/675)）：在 Java 9 之後，`String`、`StringBuilder` 與 `StringBuffer` 的實現改用 `byte` 數組存儲字符串。
>
> ```java
> public final class String implements java.io.Serializable,Comparable<String>, CharSequence {
>     // @Stable 註解表示變量最多被修改一次，稱爲“穩定的”。
>     @Stable
>     private final byte[] value;
> }
>
> abstract class AbstractStringBuilder implements Appendable, CharSequence {
>     byte[] value;
>
> }
> ```
>
> **Java 9 爲何要將 `String` 的底層實現由 `char[]` 改成了 `byte[]` ?**
>
> 新版的 String 其實支持兩個編碼方案：Latin-1 和 UTF-16。如果字符串中包含的漢字沒有超過 Latin-1 可表示範圍內的字符，那就會使用 Latin-1 作爲編碼方案。Latin-1 編碼方案下，`byte` 佔一個字節(8 位)，`char` 佔用 2 個字節（16），`byte` 相較 `char` 節省一半的內存空間。
>
> JDK 官方就說了絕大部分字符串對象只包含 Latin-1 可表示的字符。
>
> ![](https://oss.javaguide.cn/github/javaguide/jdk9-string-latin1.png)
>
> 如果字符串中包含的漢字超過 Latin-1 可表示範圍內的字符，`byte` 和 `char` 所佔用的空間是一樣的。
>
> 這是官方的介紹：<https://openjdk.java.net/jeps/254> 。

### ⭐️字符串拼接用“+” 還是 StringBuilder?

Java 語言本身並不支持運算符重載，“+”和“+=”是專門爲 String 類重載過的運算符，也是 Java 中僅有的兩個重載過的運算符。

```java
String str1 = "he";
String str2 = "llo";
String str3 = "world";
String str4 = str1 + str2 + str3;
```

上面的代碼對應的字節碼如下：

![](https://oss.javaguide.cn/github/javaguide/java/image-20220422161637929.png)

可以看出，字符串對象通過“+”的字符串拼接方式，實際上是通過 `StringBuilder` 調用 `append()` 方法實現的，拼接完成之後調用 `toString()` 得到一個 `String` 對象 。

不過，在循環內使用“+”進行字符串的拼接的話，存在比較明顯的缺陷：**編譯器不會創建單個 `StringBuilder` 以複用，會導致創建過多的 `StringBuilder` 對象**。

```java
String[] arr = {"he", "llo", "world"};
String s = "";
for (int i = 0; i < arr.length; i++) {
    s += arr[i];
}
System.out.println(s);
```

`StringBuilder` 對象是在循環內部被創建的，這意味着每循環一次就會創建一個 `StringBuilder` 對象。

![](https://oss.javaguide.cn/github/javaguide/java/image-20220422161320823.png)

如果直接使用 `StringBuilder` 對象進行字符串拼接的話，就不會存在這個問題了。

```java
String[] arr = {"he", "llo", "world"};
StringBuilder s = new StringBuilder();
for (String value : arr) {
    s.append(value);
}
System.out.println(s);
```

![](https://oss.javaguide.cn/github/javaguide/java/image-20220422162327415.png)

如果你使用 IDEA 的話，IDEA 自帶的代碼檢查機制也會提示你修改代碼。

在 JDK 9 中，字符串相加“+”改爲用動態方法 `makeConcatWithConstants()` 來實現，通過提前分配空間從而減少了部分臨時對象的創建。然而這種優化主要針對簡單的字符串拼接，如： `a+b+c` 。對於循環中的大量拼接操作，仍然會逐個動態分配內存（類似於兩個兩個 append 的概念），並不如手動使用 StringBuilder 來進行拼接效率高。這個改進是 JDK9 的 [JEP 280](https://openjdk.org/jeps/280) 提出的，關於這部分改進的詳細介紹，推薦閱讀這篇文章：還在無腦用 [StringBuilder？來重溫一下字符串拼接吧](https://juejin.cn/post/7182872058743750715) 以及參考 [issue#2442](https://github.com/Snailclimb/JavaGuide/issues/2442)。

### String#equals() 和 Object#equals() 有何區別？

`String` 中的 `equals` 方法是被重寫過的，比較的是 String 字符串的值是否相等。 `Object` 的 `equals` 方法是比較的對象的內存地址。

### ⭐️字符串常量池的作用瞭解嗎？

**字符串常量池** 是 JVM 爲了提升性能和減少內存消耗針對字符串（String 類）專門開闢的一塊區域，主要目的是爲了避免字符串的重複創建。

```java
// 1.在字符串常量池中查詢字符串對象 "ab"，如果沒有則創建"ab"並放入字符串常量池
// 2.將字符串對象 "ab" 的引用賦值給 aa
String aa = "ab";
// 直接返回字符串常量池中字符串對象 "ab"，賦值給引用 bb
String bb = "ab";
System.out.println(aa==bb); // true
```

更多關於字符串常量池的介紹可以看一下 [Java 內存區域詳解](https://javaguide.cn/java/jvm/memory-area.html) 這篇文章。

### ⭐️String s1 = new String("abc");這句話創建了幾個字符串對象？

先說答案：會創建 1 或 2 個字符串對象。

1. 字符串常量池中不存在 "abc"：會創建 2 個 字符串對象。一個在字符串常量池中，由 `ldc` 指令觸發創建。一個在堆中，由 `new String()` 創建，並使用常量池中的 "abc" 進行初始化。
2. 字符串常量池中已存在 "abc"：會創建 1 個 字符串對象。該對象在堆中，由 `new String()` 創建，並使用常量池中的 "abc" 進行初始化。

下面開始詳細分析。

1、如果字符串常量池中不存在字符串對象 “abc”，那麼它首先會在字符串常量池中創建字符串對象 "abc"，然後在堆內存中再創建其中一個字符串對象 "abc"。

示例代碼（JDK 1.8）：

```java
String s1 = new String("abc");
```

對應的字節碼：

```java
// 在堆內存中分配一個尚未初始化的 String 對象。
// #2 是常量池中的一個符號引用，指向 java/lang/String 類。
// 在類加載的解析階段，這個符號引用會被解析成直接引用，即指向實際的 java/lang/String 類。
0 new #2 <java/lang/String>
// 複製棧頂的 String 對象引用，爲後續的構造函數調用做準備。
// 此時操作數棧中有兩個相同的對象引用：一個用於傳遞給構造函數，另一個用於保持對新對象的引用，後續將其存儲到局部變量表。
3 dup
// JVM 先檢查字符串常量池中是否存在 "abc"。
// 如果常量池中已存在 "abc"，則直接返回該字符串的引用；
// 如果常量池中不存在 "abc"，則 JVM 會在常量池中創建該字符串字面量並返回它的引用。
// 這個引用被壓入操作數棧，用作構造函數的參數。
4 ldc #3 <abc>
// 調用構造方法，使用從常量池中加載的 "abc" 初始化堆中的 String 對象
// 新的 String 對象將包含與常量池中的 "abc" 相同的內容，但它是一個獨立的對象，存儲於堆中。
6 invokespecial #4 <java/lang/String.<init> : (Ljava/lang/String;)V>
// 將堆中的 String 對象引用存儲到局部變量表
9 astore_1
// 返回，結束方法
10 return
```

`ldc (load constant)` 指令的確是從常量池中加載各種類型的常量，包括字符串常量、整數常量、浮點數常量，甚至類引用等。對於字符串常量，`ldc` 指令的行爲如下：

1. **從常量池加載字符串**：`ldc` 首先檢查字符串常量池中是否已經有內容相同的字符串對象。
2. **複用已有字符串對象**：如果字符串常量池中已經存在內容相同的字符串對象，`ldc` 會將該對象的引用加載到操作數棧上。
3. **沒有則創建新對象並加入常量池**：如果字符串常量池中沒有相同內容的字符串對象，JVM 會在常量池中創建一個新的字符串對象，並將其引用加載到操作數棧中。

2、如果字符串常量池中已存在字符串對象“abc”，則只會在堆中創建 1 個字符串對象“abc”。

示例代碼（JDK 1.8）：

```java
// 字符串常量池中已存在字符串對象“abc”
String s1 = "abc";
// 下面這段代碼只會在堆中創建 1 個字符串對象“abc”
String s2 = new String("abc");
```

對應的字節碼：

```java
0 ldc #2 <abc>
2 astore_1
3 new #3 <java/lang/String>
6 dup
7 ldc #2 <abc>
9 invokespecial #4 <java/lang/String.<init> : (Ljava/lang/String;)V>
12 astore_2
13 return
```

這裏就不對上面的字節碼進行詳細註釋了，7 這個位置的 `ldc` 命令不會在堆中創建新的字符串對象“abc”，這是因爲 0 這個位置已經執行了一次 `ldc` 命令，已經在堆中創建過一次字符串對象“abc”了。7 這個位置執行 `ldc` 命令會直接返回字符串常量池中字符串對象“abc”對應的引用。

### String#intern 方法有什麼作用?

`String.intern()` 是一個 `native` (本地) 方法，用來處理字符串常量池中的字符串對象引用。它的工作流程可以概括爲以下兩種情況：

1. **常量池中已有相同內容的字符串對象**：如果字符串常量池中已經有一個與調用 `intern()` 方法的字符串內容相同的 `String` 對象，`intern()` 方法會直接返回常量池中該對象的引用。
2. **常量池中沒有相同內容的字符串對象**：如果字符串常量池中還沒有一個與調用 `intern()` 方法的字符串內容相同的對象，`intern()` 方法會將當前字符串對象的引用添加到字符串常量池中，並返回該引用。

總結：

- `intern()` 方法的主要作用是確保字符串引用在常量池中的唯一性。
- 當調用 `intern()` 時，如果常量池中已經存在相同內容的字符串，則返回常量池中已有對象的引用；否則，將該字符串添加到常量池並返回其引用。

示例代碼（JDK 1.8） :

```java
// s1 指向字符串常量池中的 "Java" 對象
String s1 = "Java";
// s2 也指向字符串常量池中的 "Java" 對象，和 s1 是同一個對象
String s2 = s1.intern();
// 在堆中創建一個新的 "Java" 對象，s3 指向它
String s3 = new String("Java");
// s4 指向字符串常量池中的 "Java" 對象，和 s1 是同一個對象
String s4 = s3.intern();
// s1 和 s2 指向的是同一個常量池中的對象
System.out.println(s1 == s2); // true
// s3 指向堆中的對象，s4 指向常量池中的對象，所以不同
System.out.println(s3 == s4); // false
// s1 和 s4 都指向常量池中的同一個對象
System.out.println(s1 == s4); // true
```

### String 類型的變量和常量做“+”運算時發生了什麼？

先來看字符串不加 `final` 關鍵字拼接的情況（JDK1.8）：

```java
String str1 = "str";
String str2 = "ing";
String str3 = "str" + "ing";
String str4 = str1 + str2;
String str5 = "string";
System.out.println(str3 == str4);//false
System.out.println(str3 == str5);//true
System.out.println(str4 == str5);//false
```

> **注意**：比較 String 字符串的值是否相等，可以使用 `equals()` 方法。 `String` 中的 `equals` 方法是被重寫過的。 `Object` 的 `equals` 方法是比較的對象的內存地址，而 `String` 的 `equals` 方法比較的是字符串的值是否相等。如果你使用 `==` 比較兩個字符串是否相等的話，IDEA 還是提示你使用 `equals()` 方法替換。

![](https://oss.javaguide.cn/java-guide-blog/image-20210817123252441.png)

**對於編譯期可以確定值的字符串，也就是常量字符串 ，jvm 會將其存入字符串常量池。並且，字符串常量拼接得到的字符串常量在編譯階段就已經被存放字符串常量池，這個得益於編譯器的優化。**

在編譯過程中，Javac 編譯器（下文中統稱爲編譯器）會進行一個叫做 **常量摺疊(Constant Folding)** 的代碼優化。《深入理解 Java 虛擬機》中是也有介紹到：

![](https://oss.javaguide.cn/javaguide/image-20210817142715396.png)

常量摺疊會把常量表達式的值求出來作爲常量嵌在最終生成的代碼中，這是 Javac 編譯器會對源代碼做的極少量優化措施之一(代碼優化幾乎都在即時編譯器中進行)。

對於 `String str3 = "str" + "ing";` 編譯器會給你優化成 `String str3 = "string";` 。

並不是所有的常量都會進行摺疊，只有編譯器在程序編譯期就可以確定值的常量纔可以：

- 基本數據類型( `byte`、`boolean`、`short`、`char`、`int`、`float`、`long`、`double`)以及字符串常量。
- `final` 修飾的基本數據類型和字符串變量
- 字符串通過 “+”拼接得到的字符串、基本數據類型之間算數運算（加減乘除）、基本數據類型的位運算（<<、\>>、\>>> ）

**引用的值在程序編譯期是無法確定的，編譯器無法對其進行優化。**

對象引用和“+”的字符串拼接方式，實際上是通過 `StringBuilder` 調用 `append()` 方法實現的，拼接完成之後調用 `toString()` 得到一個 `String` 對象 。

```java
String str4 = new StringBuilder().append(str1).append(str2).toString();
```

我們在平時寫代碼的時候，儘量避免多個字符串對象拼接，因爲這樣會重新創建對象。如果需要改變字符串的話，可以使用 `StringBuilder` 或者 `StringBuffer`。

不過，字符串使用 `final` 關鍵字聲明之後，可以讓編譯器當做常量來處理。

示例代碼：

```java
final String str1 = "str";
final String str2 = "ing";
// 下面兩個表達式其實是等價的
String c = "str" + "ing";// 常量池中的對象
String d = str1 + str2; // 常量池中的對象
System.out.println(c == d);// true
```

被 `final` 關鍵字修飾之後的 `String` 會被編譯器當做常量來處理，編譯器在程序編譯期就可以確定它的值，其效果就相當於訪問常量。

如果 ，編譯器在運行時才能知道其確切值的話，就無法對其優化。

示例代碼（`str2` 在運行時才能確定其值）：

```java
final String str1 = "str";
final String str2 = getStr();
String c = "str" + "ing";// 常量池中的對象
String d = str1 + str2; // 在堆上創建的新的對象
System.out.println(c == d);// false
public static String getStr() {
      return "ing";
}
```

## 參考

- 深入解析 String#intern：<https://tech.meituan.com/2014/03/06/in-depth-understanding-string-intern.html>
- Java String 源碼解讀：<http://keaper.cn/2020/09/08/java-string-mian-mian-guan/>
- R 大（RednaxelaFX）關於常量摺疊的回答：<https://www.zhihu.com/question/55976094/answer/147302764>

<!-- @include: @article-footer.snippet.md -->

---
title: Java 21 新特性概覽(重要)
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 21,JDK21,LTS,字符串模板,Sequenced Collections,分代 ZGC,記錄模式,switch 模式匹配,虛擬線程,外部函數與內存 API
  - - meta
    - name: description
      content: 概覽 JDK 21 的關鍵新特性與實踐影響，重點介紹字符串模板、Sequenced Collections、分代 ZGC、虛擬線程等。
---

JDK 21 於 2023 年 9 月 19 日 發佈，這是一個非常重要的版本，里程碑式。

JDK21 是 LTS（長期支持版），至此爲止，目前有 JDK8、JDK11、JDK17 和 JDK21 這四個長期支持版了。

JDK 21 共有 15 個新特性，這篇文章會挑選其中較爲重要的一些新特性進行詳細介紹：

- [JEP 430：String Templates（字符串模板）](https://openjdk.org/jeps/430)（預覽）
- [JEP 431：Sequenced Collections（序列化集合）](https://openjdk.org/jeps/431)

- [JEP 439：Generational ZGC（分代 ZGC）](https://openjdk.org/jeps/439)

- [JEP 440：Record Patterns（記錄模式）](https://openjdk.org/jeps/440)

- [JEP 441：Pattern Matching for switch（switch 的模式匹配）](https://openjdk.org/jeps/442)

- [JEP 442：Foreign Function & Memory API（外部函數和內存 API）](https://openjdk.org/jeps/442)（第三次預覽）

- [JEP 443：Unnamed Patterns and Variables（未命名模式和變量](https://openjdk.org/jeps/443)（預覽）

- [JEP 444：Virtual Threads（虛擬線程）](https://openjdk.org/jeps/444)

- [JEP 445：Unnamed Classes and Instance Main Methods（未命名類和實例 main 方法 ）](https://openjdk.org/jeps/445)（預覽）

## JEP 430：字符串模板（預覽）

String Templates(字符串模板) 目前仍然是 JDK 21 中的一個預覽功能。

String Templates 提供了一種更簡潔、更直觀的方式來動態構建字符串。通過使用佔位符`${}`，我們可以將變量的值直接嵌入到字符串中，而不需要手動處理。在運行時，Java 編譯器會將這些佔位符替換爲實際的變量值。並且，表達式支持局部變量、靜態/非靜態字段甚至方法、計算結果等特性。

實際上，String Templates（字符串模板）再大多數編程語言中都存在:

```typescript
"Greetings {{ name }}!";  //Angular
`Greetings ${ name }!`;    //Typescript
$"Greetings { name }!"    //Visual basic
f"Greetings { name }!"    //Python
```

Java 在沒有 String Templates 之前，我們通常使用字符串拼接或格式化方法來構建字符串：

```java
//concatenation
message = "Greetings " + name + "!";

//String.format()
message = String.format("Greetings %s!", name);  //concatenation

//MessageFormat
message = new MessageFormat("Greetings {0}!").format(name);

//StringBuilder
message = new StringBuilder().append("Greetings ").append(name).append("!").toString();
```

這些方法或多或少都存在一些缺點，比如難以閱讀、冗長、複雜。

Java 使用 String Templates 進行字符串拼接，可以直接在字符串中嵌入表達式，而無需進行額外的處理：

```java
String message = STR."Greetings \{name}!";
```

在上面的模板表達式中：

- STR 是模板處理器。
- `\{name}`爲表達式，運行時，這些表達式將被相應的變量值替換。

Java 目前支持三種模板處理器：

- STR：自動執行字符串插值，即將模板中的每個嵌入式表達式替換爲其值（轉換爲字符串）。
- FMT：和 STR 類似，但是它還可以接受格式說明符，這些格式說明符出現在嵌入式表達式的左邊，用來控制輸出的樣式。
- RAW：不會像 STR 和 FMT 模板處理器那樣自動處理字符串模板，而是返回一個 `StringTemplate` 對象，這個對象包含了模板中的文本和表達式的信息。

```java
String name = "Lokesh";

//STR
String message = STR."Greetings \{name}.";

//FMT
String message = FMT."Greetings %-12s\{name}.";

//RAW
StringTemplate st = RAW."Greetings \{name}.";
String message = STR.process(st);
```

除了 JDK 自帶的三種模板處理器外，你還可以實現 `StringTemplate.Processor` 接口來創建自己的模板處理器，只需要繼承 `StringTemplate.Processor`接口，然後實現 `process` 方法即可。

我們可以使用局部變量、靜態/非靜態字段甚至方法作爲嵌入表達式：

```java
//variable
message = STR."Greetings \{name}!";

//method
message = STR."Greetings \{getName()}!";

//field
message = STR."Greetings \{this.name}!";
```

還可以在表達式中執行計算並打印結果：

```java
int x = 10, y = 20;
String s = STR."\{x} + \{y} = \{x + y}";  //"10 + 20 = 30"
```

爲了提高可讀性，我們可以將嵌入的表達式分成多行:

```java
String time = STR."The current time is \{
    //sample comment - current time in HH:mm:ss
    DateTimeFormatter
      .ofPattern("HH:mm:ss")
      .format(LocalTime.now())
  }.";
```

## JEP431：序列化集合

JDK 21 引入了一種新的集合類型：**Sequenced Collections（序列化集合，也叫有序集合）**，這是一種具有確定出現順序（encounter order）的集合（無論我們遍歷這樣的集合多少次，元素的出現順序始終是固定的）。序列化集合提供了處理集合的第一個和最後一個元素以及反向視圖（與原始集合相反的順序）的簡單方法。

Sequenced Collections 包括以下三個接口：

- [`SequencedCollection`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedCollection.html)
- [`SequencedSet`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedSet.html)
- [`SequencedMap`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html)

`SequencedCollection` 接口繼承了 `Collection`接口， 提供了在集合兩端訪問、添加或刪除元素以及獲取集合的反向視圖的方法。

```java
interface SequencedCollection<E> extends Collection<E> {

  // New Method

  SequencedCollection<E> reversed();

  // Promoted methods from Deque<E>

  void addFirst(E);
  void addLast(E);

  E getFirst();
  E getLast();

  E removeFirst();
  E removeLast();
}
```

`List` 和 `Deque` 接口實現了`SequencedCollection` 接口。

這裏以 `ArrayList` 爲例，演示一下實際使用效果：

```java
ArrayList<Integer> arrayList = new ArrayList<>();

arrayList.add(1);   // List contains: [1]

arrayList.addFirst(0);  // List contains: [0, 1]
arrayList.addLast(2);   // List contains: [0, 1, 2]

Integer firstElement = arrayList.getFirst();  // 0
Integer lastElement = arrayList.getLast();  // 2

List<Integer> reversed = arrayList.reversed();
System.out.println(reversed); // Prints [2, 1, 0]
```

`SequencedSet`接口直接繼承了 `SequencedCollection` 接口並重寫了 `reversed()` 方法。

```java
interface SequencedSet<E> extends SequencedCollection<E>, Set<E> {

    SequencedSet<E> reversed();
}
```

`SortedSet` 和 `LinkedHashSet` 實現了`SequencedSet`接口。

這裏以 `LinkedHashSet` 爲例，演示一下實際使用效果：

```java
LinkedHashSet<Integer> linkedHashSet = new LinkedHashSet<>(List.of(1, 2, 3));

Integer firstElement = linkedHashSet.getFirst();   // 1
Integer lastElement = linkedHashSet.getLast();    // 3

linkedHashSet.addFirst(0);  //List contains: [0, 1, 2, 3]
linkedHashSet.addLast(4);   //List contains: [0, 1, 2, 3, 4]

System.out.println(linkedHashSet.reversed());   //Prints [4, 3, 2, 1, 0]
```

`SequencedMap` 接口繼承了 `Map`接口， 提供了在集合兩端訪問、添加或刪除鍵值對、獲取包含 key 的 `SequencedSet`、包含 value 的 `SequencedCollection`、包含 entry（鍵值對） 的 `SequencedSet`以及獲取集合的反向視圖的方法。

```java
interface SequencedMap<K,V> extends Map<K,V> {

  // New Methods

  SequencedMap<K,V> reversed();

  SequencedSet<K> sequencedKeySet();
  SequencedCollection<V> sequencedValues();
  SequencedSet<Entry<K,V>> sequencedEntrySet();

  V putFirst(K, V);
  V putLast(K, V);


  // Promoted Methods from NavigableMap<K, V>

  Entry<K, V> firstEntry();
  Entry<K, V> lastEntry();

  Entry<K, V> pollFirstEntry();
  Entry<K, V> pollLastEntry();
}
```

`SortedMap` 和`LinkedHashMap` 實現了`SequencedMap` 接口。

這裏以 `LinkedHashMap` 爲例，演示一下實際使用效果：

```java
LinkedHashMap<Integer, String> map = new LinkedHashMap<>();

map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

map.firstEntry();   //1=One
map.lastEntry();    //3=Three

System.out.println(map);  //{1=One, 2=Two, 3=Three}

Map.Entry<Integer, String> first = map.pollFirstEntry();   //1=One
Map.Entry<Integer, String> last = map.pollLastEntry();    //3=Three

System.out.println(map);  //{2=Two}

map.putFirst(1, "One");     //{1=One, 2=Two}
map.putLast(3, "Three");    //{1=One, 2=Two, 3=Three}

System.out.println(map);  //{1=One, 2=Two, 3=Three}
System.out.println(map.reversed());   //{3=Three, 2=Two, 1=One}
```

## JEP 439：分代 ZGC

JDK21 中對 ZGC 進行了功能擴展，增加了分代 GC 功能。不過，默認是關閉的，需要通過配置打開：

```bash
// 啓用分代ZGC
java -XX:+UseZGC -XX:+ZGenerational ...
```

在未來的版本中，官方會把 ZGenerational 設爲默認值，即默認打開 ZGC 的分代 GC。在更晚的版本中，非分代 ZGC 就被移除。

> In a future release we intend to make Generational ZGC the default, at which point -XX:-ZGenerational will select non-generational ZGC. In an even later release we intend to remove non-generational ZGC, at which point the ZGenerational option will become obsolete.
>
> 在將來的版本中，我們打算將 Generational ZGC 作爲默認選項，此時-XX:-ZGenerational 將選擇非分代 ZGC。在更晚的版本中，我們打算移除非分代 ZGC，此時 ZGenerational 選項將變得過時。

分代 ZGC 可以顯著減少垃圾回收過程中的停頓時間，並提高應用程序的響應性能。這對於大型 Java 應用程序和高併發場景下的性能優化非常有價值。

## JEP 440：記錄模式

記錄模式在 Java 19 進行了第一次預覽， 由 [JEP 405](https://openjdk.org/jeps/405) 提出。JDK 20 中是第二次預覽，由 [JEP 432](https://openjdk.org/jeps/432) 提出。最終，記錄模式在 JDK21 順利轉正。

[Java 20 新特性概覽](./java20.md)已經詳細介紹過記錄模式，這裏就不重複了。

## JEP 441：switch 的模式匹配

增強 Java 中的 switch 表達式和語句，允許在 case 標籤中使用模式。當模式匹配時，執行 case 標籤對應的代碼。

在下面的代碼中，switch 表達式使用了類型模式來進行匹配。

```java
static String formatterPatternSwitch(Object obj) {
    return switch (obj) {
        case Integer i -> String.format("int %d", i);
        case Long l    -> String.format("long %d", l);
        case Double d  -> String.format("double %f", d);
        case String s  -> String.format("String %s", s);
        default        -> obj.toString();
    };
}
```

## JEP 442：外部函數和內存 API（第三次預覽）

Java 程序可以通過該 API 與 Java 運行時之外的代碼和數據進行互操作。通過高效地調用外部函數（即 JVM 之外的代碼）和安全地訪問外部內存（即不受 JVM 管理的內存），該 API 使 Java 程序能夠調用本機庫並處理本機數據，而不會像 JNI 那樣危險和脆弱。

外部函數和內存 API 在 Java 17 中進行了第一輪孵化，由 [JEP 412](https://openjdk.java.net/jeps/412) 提出。Java 18 中進行了第二次孵化，由[JEP 419](https://openjdk.org/jeps/419) 提出。Java 19 中是第一次預覽，由 [JEP 424](https://openjdk.org/jeps/424) 提出。JDK 20 中是第二次預覽，由 [JEP 434](https://openjdk.org/jeps/434) 提出。JDK 21 中是第三次預覽，由 [JEP 442](https://openjdk.org/jeps/442) 提出。

在 [Java 19 新特性概覽](./java19.md) 中，我有詳細介紹到外部函數和內存 API，這裏就不再做額外的介紹了。

## JEP 443：未命名模式和變量（預覽）

未命名模式和變量使得我們可以使用下劃線 `_` 表示未命名的變量以及模式匹配時不使用的組件，旨在提高代碼的可讀性和可維護性。

未命名變量的典型場景是 `try-with-resources` 語句、 `catch` 子句中的異常變量和`for`循環。當變量不需要使用的時候就可以使用下劃線 `_`代替，這樣清晰標識未被使用的變量。

```java
try (var _ = ScopedContext.acquire()) {
  // No use of acquired resource
}
try { ... }
catch (Exception _) { ... }
catch (Throwable _) { ... }

for (int i = 0, _ = runOnce(); i < arr.length; i++) {
  ...
}
```

未命名模式是一個無條件的模式，並不綁定任何值。未命名模式變量出現在類型模式中。

```java
if (r instanceof ColoredPoint(_, Color c)) { ... c ... }

switch (b) {
    case Box(RedBall _), Box(BlueBall _) -> processBox(b);
    case Box(GreenBall _)                -> stopProcessing();
    case Box(_)                          -> pickAnotherBox();
}
```

## JEP 444：虛擬線程

虛擬線程是一項重量級的更新，一定一定要重視！

虛擬線程在 Java 19 中進行了第一次預覽，由[JEP 425](https://openjdk.org/jeps/425)提出。JDK 20 中是第二次預覽。最終，虛擬線程在 JDK21 順利轉正。

[Java 20 新特性概覽](./java20.md)已經詳細介紹過虛擬線程，這裏就不重複了。

## JEP 445：未命名類和實例 main 方法 （預覽）

這個特性主要簡化了 `main` 方法的聲明。對於 Java 初學者來說，這個 `main` 方法的聲明引入了太多的 Java 語法概念，不利於初學者快速上手。

沒有使用該特性之前定義一個 `main` 方法：

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

使用該新特性之後定義一個 `main` 方法：

```java
class HelloWorld {
    void main() {
        System.out.println("Hello, World!");
    }
}
```

進一步精簡(未命名的類允許我們不定義類名)：

```java
void main() {
   System.out.println("Hello, World!");
}
```

## 參考

- Java 21 String Templates：<https://howtodoinjava.com/java/java-string-templates/>
- Java 21 Sequenced Collections：<https://howtodoinjava.com/java/sequenced-collections/>

---
title: Java8 新特性實戰
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 8,Lambda,Stream API,Optional,Date/Time API,默認方法,函數式接口
  - - meta
    - name: description
      content: 實戰講解 Java 8 的核心新特性，包括 Lambda、Stream、Optional、日期時間 API 與接口默認方法等。
---

> 本文來自[cowbi](https://github.com/cowbi)的投稿~

<!-- markdownlint-disable MD024 -->

Oracle 於 2014 發佈了 Java8（jdk1.8），諸多原因使它成爲目前市場上使用最多的 jdk 版本。雖然發佈距今已將近 7 年，但很多程序員對其新特性還是不夠了解，尤其是用慣了 Java8 之前版本的老程序員，比如我。

爲了不脫離隊伍太遠，還是有必要對這些新特性做一些總結梳理。它較 jdk.7 有很多變化或者說是優化，比如 interface 裏可以有靜態方法，並且可以有方法體，這一點就顛覆了之前的認知；`java.util.HashMap` 數據結構裏增加了紅黑樹；還有衆所周知的 Lambda 表達式等等。本文不能把所有的新特性都給大家一一分享，只列出比較常用的新特性給大家做詳細講解。更多相關內容請看[官網關於 Java8 的新特性的介紹](https://www.oracle.com/java/technologies/javase/8-whats-new.html)。

## Interface

interface 的設計初衷是面向抽象，提高擴展性。這也留有一點遺憾，Interface 修改的時候，實現它的類也必須跟着改。

爲了解決接口的修改與現有的實現不兼容的問題。新 interface 的方法可以用`default` 或 `static`修飾，這樣就可以有方法體，實現類也不必重寫此方法。

一個 interface 中可以有多個方法被它們修飾，這 2 個修飾符的區別主要也是普通方法和靜態方法的區別。

1. `default`修飾的方法，是普通實例方法，可以用`this`調用，可以被子類繼承、重寫。
2. `static`修飾的方法，使用上和一般類靜態方法一樣。但它不能被子類繼承，只能用`Interface`調用。

我們來看一個實際的例子。

```java
public interface InterfaceNew {
    static void sm() {
        System.out.println("interface提供的方式實現");
    }
    static void sm2() {
        System.out.println("interface提供的方式實現");
    }

    default void def() {
        System.out.println("interface default方法");
    }
    default void def2() {
        System.out.println("interface default2方法");
    }
    //須要實現類重寫
    void f();
}

public interface InterfaceNew1 {
    default void def() {
        System.out.println("InterfaceNew1 default方法");
    }
}
```

如果有一個類既實現了 `InterfaceNew` 接口又實現了 `InterfaceNew1`接口，它們都有`def()`，並且 `InterfaceNew` 接口和 `InterfaceNew1`接口沒有繼承關係的話，這時就必須重寫`def()`。不然的話，編譯的時候就會報錯。

```java
public class InterfaceNewImpl implements InterfaceNew , InterfaceNew1{
    public static void main(String[] args) {
        InterfaceNewImpl interfaceNew = new InterfaceNewImpl();
        interfaceNew.def();
    }

    @Override
    public void def() {
        InterfaceNew1.super.def();
    }

    @Override
    public void f() {
    }
}
```

**在 Java 8 ，接口和抽象類有什麼區別的？**

很多小夥伴認爲：“既然 interface 也可以有自己的方法實現，似乎和 abstract class 沒多大區別了。”

其實它們還是有區別的

1. interface 和 class 的區別，好像是廢話，主要有：

   - 接口多實現，類單繼承
   - 接口的方法是 public abstract 修飾，變量是 public static final 修飾。 abstract class 可以用其他修飾符

2. interface 的方法是更像是一個擴展插件。而 abstract class 的方法是要繼承的。

開始我們也提到，interface 新增`default`和`static`修飾的方法，爲了解決接口的修改與現有的實現不兼容的問題，並不是爲了要替代`abstract class`。在使用上，該用 abstract class 的地方還是要用 abstract class，不要因爲 interface 的新特性而將之替換。

**記住接口永遠和類不一樣。**

## functional interface 函數式接口

**定義**：也稱 SAM 接口，即 Single Abstract Method interfaces，有且只有一個抽象方法，但可以有多個非抽象方法的接口。

在 java 8 中專門有一個包放函數式接口`java.util.function`，該包下的所有接口都有 `@FunctionalInterface` 註解，提供函數式編程。

在其他包中也有函數式接口，其中一些沒有`@FunctionalInterface` 註解，但是隻要符合函數式接口的定義就是函數式接口，與是否有`@FunctionalInterface`註解無關，註解只是在編譯時起到強制規範定義的作用。其在 Lambda 表達式中有廣泛的應用。

## Lambda 表達式

接下來談衆所周知的 Lambda 表達式。它是推動 Java 8 發佈的最重要新特性。是繼泛型(`Generics`)和註解(`Annotation`)以來最大的變化。

使用 Lambda 表達式可以使代碼變的更加簡潔緊湊。讓 java 也能支持簡單的*函數式編程*。

> Lambda 表達式是一個匿名函數，java 8 允許把函數作爲參數傳遞進方法中。

### 語法格式

```java
(parameters) -> expression 或
(parameters) ->{ statements; }
```

### Lambda 實戰

我們用常用的實例來感受 Lambda 帶來的便利

#### 替代匿名內部類

過去給方法傳動態參數的唯一方法是使用內部類。比如

**1.`Runnable` 接口**

```java
new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("The runable now is using!");
            }
}).start();
//用lambda
new Thread(() -> System.out.println("It's a lambda function!")).start();
```

**2.`Comparator` 接口**

```java
List<Integer> strings = Arrays.asList(1, 2, 3);

Collections.sort(strings, new Comparator<Integer>() {
@Override
public int compare(Integer o1, Integer o2) {
    return o1 - o2;}
});

//Lambda
Collections.sort(strings, (Integer o1, Integer o2) -> o1 - o2);
//分解開
Comparator<Integer> comparator = (Integer o1, Integer o2) -> o1 - o2;
Collections.sort(strings, comparator);
```

**3.`Listener` 接口**

```java
JButton button = new JButton();
button.addItemListener(new ItemListener() {
@Override
public void itemStateChanged(ItemEvent e) {
   e.getItem();
}
});
//lambda
button.addItemListener(e -> e.getItem());
```

**4.自定義接口**

上面的 3 個例子是我們在開發過程中最常見的，從中也能體會到 Lambda 帶來的便捷與清爽。它只保留實際用到的代碼，把無用代碼全部省略。那它對接口有沒有要求呢？我們發現這些匿名內部類只重寫了接口的一個方法，當然也只有一個方法須要重寫。這就是我們上文提到的**函數式接口**，也就是說只要方法的參數是函數式接口都可以用 Lambda 表達式。

```java
@FunctionalInterface
public interface Comparator<T>{}

@FunctionalInterface
public interface Runnable{}
```

我們自定義一個函數式接口

```java
@FunctionalInterface
public interface LambdaInterface {
 void f();
}
//使用
public class LambdaClass {
    public static void forEg() {
        lambdaInterfaceDemo(()-> System.out.println("自定義函數式接口"));
    }
    //函數式接口參數
    static void lambdaInterfaceDemo(LambdaInterface i){
        i.f();
    }
}
```

#### 集合迭代

```java
void lamndaFor() {
        List<String> strings = Arrays.asList("1", "2", "3");
        //傳統foreach
        for (String s : strings) {
            System.out.println(s);
        }
        //Lambda foreach
        strings.forEach((s) -> System.out.println(s));
        //or
        strings.forEach(System.out::println);
     //map
        Map<Integer, String> map = new HashMap<>();
        map.forEach((k,v)->System.out.println(v));
}
```

#### 方法的引用

Java 8 允許使用 `::` 關鍵字來傳遞方法或者構造函數引用，無論如何，表達式返回的類型必須是 functional-interface。

```java
public class LambdaClassSuper {
    LambdaInterface sf(){
        return null;
    }
}

public class LambdaClass extends LambdaClassSuper {
    public static LambdaInterface staticF() {
        return null;
    }

    public LambdaInterface f() {
        return null;
    }

    void show() {
        //1.調用靜態函數，返回類型必須是functional-interface
        LambdaInterface t = LambdaClass::staticF;

        //2.實例方法調用
        LambdaClass lambdaClass = new LambdaClass();
        LambdaInterface lambdaInterface = lambdaClass::f;

        //3.超類上的方法調用
        LambdaInterface superf = super::sf;

        //4. 構造方法調用
        LambdaInterface tt = LambdaClassSuper::new;
    }
}
```

#### 訪問變量

```java
int i = 0;
Collections.sort(strings, (Integer o1, Integer o2) -> o1 - i);
//i =3;
```

lambda 表達式可以引用外邊變量，但是該變量默認擁有 final 屬性，不能被修改，如果修改，編譯時就報錯。

## Stream

java 新增了 `java.util.stream` 包，它和之前的流大同小異。之前接觸最多的是資源流，比如`java.io.FileInputStream`，通過流把文件從一個地方輸入到另一個地方，它只是內容搬運工，對文件內容不做任何*CRUD*。

`Stream`依然不存儲數據，不同的是它可以檢索(Retrieve)和邏輯處理集合數據、包括篩選、排序、統計、計數等。可以想象成是 Sql 語句。

它的源數據可以是 `Collection`、`Array` 等。由於它的方法參數都是函數式接口類型，所以一般和 Lambda 配合使用。

### 流類型

1. stream 串行流
2. parallelStream 並行流，可多線程執行

### 常用方法

接下來我們看`java.util.stream.Stream`常用方法

```java
/**
* 返回一個串行流
*/
default Stream<E> stream()

/**
* 返回一個並行流
*/
default Stream<E> parallelStream()

/**
* 返回T的流
*/
public static<T> Stream<T> of(T t)

/**
* 返回其元素是指定值的順序流。
*/
public static<T> Stream<T> of(T... values) {
    return Arrays.stream(values);
}


/**
* 過濾，返回由與給定predicate匹配的該流的元素組成的流
*/
Stream<T> filter(Predicate<? super T> predicate);

/**
* 此流的所有元素是否與提供的predicate匹配。
*/
boolean allMatch(Predicate<? super T> predicate)

/**
* 此流任意元素是否有與提供的predicate匹配。
*/
boolean anyMatch(Predicate<? super T> predicate);

/**
* 返回一個 Stream的構建器。
*/
public static<T> Builder<T> builder();

/**
* 使用 Collector對此流的元素進行歸納
*/
<R, A> R collect(Collector<? super T, A, R> collector);

/**
 * 返回此流中的元素數。
*/
long count();

/**
* 返回由該流的不同元素（根據 Object.equals(Object) ）組成的流。
*/
Stream<T> distinct();

/**
 * 遍歷
*/
void forEach(Consumer<? super T> action);

/**
* 用於獲取指定數量的流，截短長度不能超過 maxSize 。
*/
Stream<T> limit(long maxSize);

/**
* 用於映射每個元素到對應的結果
*/
<R> Stream<R> map(Function<? super T, ? extends R> mapper);

/**
* 根據提供的 Comparator進行排序。
*/
Stream<T> sorted(Comparator<? super T> comparator);

/**
* 丟棄此流中的前 n 個元素，返回由剩餘元素組成的新流。
*/
Stream<T> skip(long n);

/**
* 返回一個包含此流的元素的數組。
*/
Object[] toArray();

/**
* 使用提供的 generator函數返回一個包含此流的元素的數組，以分配返回的數組，以及分區執行或調整大小可能需要的任何其他數組。
*/
<A> A[] toArray(IntFunction<A[]> generator);

/**
* 合併流
*/
public static <T> Stream<T> concat(Stream<? extends T> a, Stream<? extends T> b)
```

### 實戰

本文列出 `Stream` 具有代表性的方法之使用，更多的使用方法還是要看 Api。

```java
@Test
public void test() {
  List<String> strings = Arrays.asList("abc", "def", "gkh", "abc");
    //返回符合條件的stream
    Stream<String> stringStream = strings.stream().filter(s -> "abc".equals(s));
    //計算流符合條件的流的數量
    long count = stringStream.count();

    //forEach遍歷->打印元素
    strings.stream().forEach(System.out::println);

    //limit 獲取到1個元素的stream
    Stream<String> limit = strings.stream().limit(1);
    //toArray 比如我們想看這個limitStream裏面是什麼，比如轉換成String[],比如循環
    String[] array = limit.toArray(String[]::new);

    //map 對每個元素進行操作返回新流
    Stream<String> map = strings.stream().map(s -> s + "22");

    //sorted 排序並打印
    strings.stream().sorted().forEach(System.out::println);

    //Collectors collect 把abc放入容器中
    List<String> collect = strings.stream().filter(string -> "abc".equals(string)).collect(Collectors.toList());
    //把list轉爲string，各元素用，號隔開
    String mergedString = strings.stream().filter(string -> !string.isEmpty()).collect(Collectors.joining(","));

    //對數組的統計，比如用
    List<Integer> number = Arrays.asList(1, 2, 5, 4);

    IntSummaryStatistics statistics = number.stream().mapToInt((x) -> x).summaryStatistics();
    System.out.println("列表中最大的數 : "+statistics.getMax());
    System.out.println("列表中最小的數 : "+statistics.getMin());
    System.out.println("平均數 : "+statistics.getAverage());
    System.out.println("所有數之和 : "+statistics.getSum());

    //concat 合併流
    List<String> strings2 = Arrays.asList("xyz", "jqx");
    Stream.concat(strings2.stream(),strings.stream()).count();

    //注意 一個Stream只能操作一次，不能斷開，否則會報錯。
    Stream stream = strings.stream();
    //第一次使用
    stream.limit(2);
    //第二次使用
    stream.forEach(System.out::println);
    //報錯 java.lang.IllegalStateException: stream has already been operated upon or closed

    //但是可以這樣, 連續使用
    stream.limit(2).forEach(System.out::println);
}
```

### 延遲執行

在執行返回 `Stream` 的方法時，並不立刻執行，而是等返回一個非 `Stream` 的方法後才執行。因爲拿到 `Stream` 並不能直接用，而是需要處理成一個常規類型。這裏的 `Stream` 可以想象成是二進制流（2 個完全不一樣的東東），拿到也看不懂。

我們下面分解一下 `filter` 方法。

```java
@Test
public void laziness(){
  List<String> strings = Arrays.asList("abc", "def", "gkh", "abc");
  Stream<Integer> stream = strings.stream().filter(new Predicate() {
      @Override
      public boolean test(Object o) {
        System.out.println("Predicate.test 執行");
        return true;
        }
      });

   System.out.println("count 執行");
   stream.count();
}
/*-------執行結果--------*/
count 執行
Predicate.test 執行
Predicate.test 執行
Predicate.test 執行
Predicate.test 執行
```

按執行順序應該是先打印 4 次「`Predicate.test` 執行」，再打印「`count` 執行」。實際結果恰恰相反。說明 filter 中的方法並沒有立刻執行，而是等調用`count()`方法後才執行。

上面都是串行 `Stream` 的實例。並行 `parallelStream` 在使用方法上和串行一樣。主要區別是 `parallelStream` 可多線程執行，是基於 ForkJoin 框架實現的，有時間大家可以瞭解一下 `ForkJoin` 框架和 `ForkJoinPool`。這裏可以簡單的理解它是通過線程池來實現的，這樣就會涉及到線程安全，線程消耗等問題。下面我們通過代碼來體驗一下並行流的多線程執行。

```java
@Test
public void parallelStreamTest(){
   List<Integer> numbers = Arrays.asList(1, 2, 5, 4);
   numbers.parallelStream() .forEach(num->System.out.println(Thread.currentThread().getName()+">>"+num));
}
//執行結果
main>>5
ForkJoinPool.commonPool-worker-2>>4
ForkJoinPool.commonPool-worker-11>>1
ForkJoinPool.commonPool-worker-9>>2
```

從結果中我們看到，for-each 用到的是多線程。

### 小結

從源碼和實例中我們可以總結出一些 stream 的特點

1. 通過簡單的鏈式編程，使得它可以方便地對遍歷處理後的數據進行再處理。
2. 方法參數都是函數式接口類型
3. 一個 Stream 只能操作一次，操作完就關閉了，繼續使用這個 stream 會報錯。
4. Stream 不保存數據，不改變數據源

## Optional

在[阿里巴巴開發手冊關於 Optional 的介紹](https://share.weiyun.com/ThuqEbD5)中這樣寫到：

> 防止 NPE，是程序員的基本修養，注意 NPE 產生的場景：
>
> 1） 返回類型爲基本數據類型，return 包裝數據類型的對象時，自動拆箱有可能產生 NPE。
>
> 反例：public int f() { return Integer 對象}， 如果爲 null，自動解箱拋 NPE。
>
> 2） 數據庫的查詢結果可能爲 null。
>
> 3） 集合裏的元素即使 isNotEmpty，取出的數據元素也可能爲 null。
>
> 4） 遠程調用返回對象時，一律要求進行空指針判斷，防止 NPE。
>
> 5） 對於 Session 中獲取的數據，建議進行 NPE 檢查，避免空指針。
>
> 6） 級聯調用 obj.getA().getB().getC()；一連串調用，易產生 NPE。
>
> 正例：使用 JDK8 的 Optional 類來防止 NPE 問題。

他建議使用 `Optional` 解決 NPE（`java.lang.NullPointerException`）問題，它就是爲 NPE 而生的，其中可以包含空值或非空值。下面我們通過源碼逐步揭開 `Optional` 的紅蓋頭。

假設有一個 `Zoo` 類，裏面有個屬性 `Dog`，需求要獲取 `Dog` 的 `age`。

```java
class Zoo {
   private Dog dog;
}

class Dog {
   private int age;
}
```

傳統解決 NPE 的辦法如下：

```java
Zoo zoo = getZoo();
if(zoo != null){
   Dog dog = zoo.getDog();
   if(dog != null){
      int age = dog.getAge();
      System.out.println(age);
   }
}
```

層層判斷對象非空，有人說這種方式很醜陋不優雅，我並不這麼認爲。反而覺得很整潔，易讀，易懂。你們覺得呢？

`Optional` 是這樣的實現的：

```java
Optional.ofNullable(zoo).map(o -> o.getDog()).map(d -> d.getAge()).ifPresent(age ->
    System.out.println(age)
);
```

是不是簡潔了很多呢？

### 如何創建一個 Optional

上例中`Optional.ofNullable`是其中一種創建 Optional 的方式。我們先看一下它的含義和其他創建 Optional 的源碼方法。

```java
/**
* Common instance for {@code empty()}. 全局EMPTY對象
*/
private static final Optional<?> EMPTY = new Optional<>();

/**
* Optional維護的值
*/
private final T value;

/**
* 如果value是null就返回EMPTY，否則就返回of(T)
*/
public static <T> Optional<T> ofNullable(T value) {
   return value == null ? empty() : of(value);
}
/**
* 返回 EMPTY 對象
*/
public static<T> Optional<T> empty() {
   Optional<T> t = (Optional<T>) EMPTY;
   return t;
}
/**
* 返回Optional對象
*/
public static <T> Optional<T> of(T value) {
    return new Optional<>(value);
}
/**
* 私有構造方法，給value賦值
*/
private Optional(T value) {
  this.value = Objects.requireNonNull(value);
}
/**
* 所以如果of(T value) 的value是null，會拋出NullPointerException異常，這樣貌似就沒處理NPE問題
*/
public static <T> T requireNonNull(T obj) {
  if (obj == null)
         throw new NullPointerException();
  return obj;
}
```

`ofNullable` 方法和`of`方法唯一區別就是當 value 爲 null 時，`ofNullable` 返回的是`EMPTY`，of 會拋出 `NullPointerException` 異常。如果需要把 `NullPointerException` 暴漏出來就用 `of`，否則就用 `ofNullable`。

**`map()` 和 `flatMap()` 有什麼區別的？**

`map` 和 `flatMap` 都是將一個函數應用於集合中的每個元素，但不同的是`map`返回一個新的集合，`flatMap`是將每個元素都映射爲一個集合，最後再將這個集合展平。

在實際應用場景中，如果`map`返回的是數組，那麼最後得到的是一個二維數組，使用`flatMap`就是爲了將這個二維數組展平變成一個一維數組。

```java
public class MapAndFlatMapExample {
    public static void main(String[] args) {
        List<String[]> listOfArrays = Arrays.asList(
                new String[]{"apple", "banana", "cherry"},
                new String[]{"orange", "grape", "pear"},
                new String[]{"kiwi", "melon", "pineapple"}
        );

        List<String[]> mapResult = listOfArrays.stream()
                .map(array -> Arrays.stream(array).map(String::toUpperCase).toArray(String[]::new))
                .collect(Collectors.toList());

        System.out.println("Using map:");
        mapResult.forEach(arrays-> System.out.println(Arrays.toString(arrays)));

        List<String> flatMapResult = listOfArrays.stream()
                .flatMap(array -> Arrays.stream(array).map(String::toUpperCase))
                .collect(Collectors.toList());

        System.out.println("Using flatMap:");
        System.out.println(flatMapResult);
    }
}

```

運行結果:

```plain
Using map:
[[APPLE, BANANA, CHERRY], [ORANGE, GRAPE, PEAR], [KIWI, MELON, PINEAPPLE]]

Using flatMap:
[APPLE, BANANA, CHERRY, ORANGE, GRAPE, PEAR, KIWI, MELON, PINEAPPLE]
```

最簡單的理解就是`flatMap()`可以將`map()`的結果展開。

在`Optional`裏面，當使用`map()`時，如果映射函數返回的是一個普通值，它會將這個值包裝在一個新的`Optional`中。而使用`flatMap`時，如果映射函數返回的是一個`Optional`，它會將這個返回的`Optional`展平，不再包裝成嵌套的`Optional`。

下面是一個對比的示例代碼：

```java
public static void main(String[] args) {
        int userId = 1;

        // 使用flatMap的代碼
        String cityUsingFlatMap = getUserById(userId)
                .flatMap(OptionalExample::getAddressByUser)
                .map(Address::getCity)
                .orElse("Unknown");

        System.out.println("User's city using flatMap: " + cityUsingFlatMap);

        // 不使用flatMap的代碼
        Optional<Optional<Address>> optionalAddress = getUserById(userId)
                .map(OptionalExample::getAddressByUser);

        String cityWithoutFlatMap;
        if (optionalAddress.isPresent()) {
            Optional<Address> addressOptional = optionalAddress.get();
            if (addressOptional.isPresent()) {
                Address address = addressOptional.get();
                cityWithoutFlatMap = address.getCity();
            } else {
                cityWithoutFlatMap = "Unknown";
            }
        } else {
            cityWithoutFlatMap = "Unknown";
        }

        System.out.println("User's city without flatMap: " + cityWithoutFlatMap);
    }
```

在`Stream`和`Optional`中正確使用`flatMap`可以減少很多不必要的代碼。

### 判斷 value 是否爲 null

```java
/**
* value是否爲null
*/
public boolean isPresent() {
    return value != null;
}
/**
* 如果value不爲null執行consumer.accept
*/
public void ifPresent(Consumer<? super T> consumer) {
   if (value != null)
    consumer.accept(value);
}
```

### 獲取 value

```java
/**
* Return the value if present, otherwise invoke {@code other} and return
* the result of that invocation.
* 如果value != null 返回value，否則返回other的執行結果
*/
public T orElseGet(Supplier<? extends T> other) {
    return value != null ? value : other.get();
}

/**
* 如果value != null 返回value，否則返回T
*/
public T orElse(T other) {
    return value != null ? value : other;
}

/**
* 如果value != null 返回value，否則拋出參數返回的異常
*/
public <X extends Throwable> T orElseThrow(Supplier<? extends X> exceptionSupplier) throws X {
        if (value != null) {
            return value;
        } else {
            throw exceptionSupplier.get();
        }
}
/**
* value爲null拋出NoSuchElementException，不爲空返回value。
*/
public T get() {
  if (value == null) {
      throw new NoSuchElementException("No value present");
  }
  return value;
}
```

### 過濾值

```java
/**
* 1. 如果是empty返回empty
* 2. predicate.test(value)==true 返回this，否則返回empty
*/
public Optional<T> filter(Predicate<? super T> predicate) {
        Objects.requireNonNull(predicate);
        if (!isPresent())
            return this;
        else
            return predicate.test(value) ? this : empty();
}
```

### 小結

看完 `Optional` 源碼，`Optional` 的方法真的非常簡單，值得注意的是如果堅決不想看見 `NPE`，就不要用 `of()`、 `get()`、`flatMap(..)`。最後再綜合用一下 `Optional` 的高頻方法。

```java
Optional.ofNullable(zoo).map(o -> o.getDog()).map(d -> d.getAge()).filter(v->v==1).orElse(3);
```

## Date-Time API

這是對`java.util.Date`強有力的補充，解決了 Date 類的大部分痛點：

1. 非線程安全
2. 時區處理麻煩
3. 各種格式化、和時間計算繁瑣
4. 設計有缺陷，Date 類同時包含日期和時間；還有一個 java.sql.Date，容易混淆。

我們從常用的時間實例來對比 java.util.Date 和新 Date 有什麼區別。用`java.util.Date`的代碼該改改了。

### java.time 主要類

`java.util.Date` 既包含日期又包含時間，而 `java.time` 把它們進行了分離

```java
LocalDateTime.class //日期+時間 format: yyyy-MM-ddTHH:mm:ss.SSS
LocalDate.class //日期 format: yyyy-MM-dd
LocalTime.class //時間 format: HH:mm:ss
```

### 格式化

**Java 8 之前:**

```java
public void oldFormat(){
    Date now = new Date();
    //format yyyy-MM-dd
    SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
    String date  = sdf.format(now);
    System.out.println(String.format("date format : %s", date));

    //format HH:mm:ss
    SimpleDateFormat sdft = new SimpleDateFormat("HH:mm:ss");
    String time = sdft.format(now);
    System.out.println(String.format("time format : %s", time));

    //format yyyy-MM-dd HH:mm:ss
    SimpleDateFormat sdfdt = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
    String datetime = sdfdt.format(now);
    System.out.println(String.format("dateTime format : %s", datetime));
}
```

**Java 8 之後:**

```java
public void newFormat(){
    //format yyyy-MM-dd
    LocalDate date = LocalDate.now();
    System.out.println(String.format("date format : %s", date));

    //format HH:mm:ss
    LocalTime time = LocalTime.now().withNano(0);
    System.out.println(String.format("time format : %s", time));

    //format yyyy-MM-dd HH:mm:ss
    LocalDateTime dateTime = LocalDateTime.now();
    DateTimeFormatter dateTimeFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
    String dateTimeStr = dateTime.format(dateTimeFormatter);
    System.out.println(String.format("dateTime format : %s", dateTimeStr));
}
```

### 字符串轉日期格式

**Java 8 之前:**

```java
//已棄用
Date date = new Date("2021-01-26");
//替換爲
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
Date date1 = sdf.parse("2021-01-26");
```

**Java 8 之後:**

```java
LocalDate date = LocalDate.of(2021, 1, 26);
LocalDate.parse("2021-01-26");

LocalDateTime dateTime = LocalDateTime.of(2021, 1, 26, 12, 12, 22);
LocalDateTime.parse("2021-01-26T12:12:22");

LocalTime time = LocalTime.of(12, 12, 22);
LocalTime.parse("12:12:22");
```

**Java 8 之前** 轉換都需要藉助 `SimpleDateFormat` 類，而**Java 8 之後**只需要 `LocalDate`、`LocalTime`、`LocalDateTime`的 `of` 或 `parse` 方法。

### 日期計算

下面僅以**一週後日期**爲例，其他單位（年、月、日、1/2 日、時等等）大同小異。另外，這些單位都在 _java.time.temporal.ChronoUnit_ 枚舉中定義。

**Java 8 之前:**

```java
public void afterDay(){
     //一週後的日期
     SimpleDateFormat formatDate = new SimpleDateFormat("yyyy-MM-dd");
     Calendar ca = Calendar.getInstance();
     ca.add(Calendar.DATE, 7);
     Date d = ca.getTime();
     String after = formatDate.format(d);
     System.out.println("一週後日期：" + after);

   //算兩個日期間隔多少天，計算間隔多少年，多少月方法類似
     String dates1 = "2021-12-23";
   String dates2 = "2021-02-26";
     SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd");
     Date date1 = format.parse(dates1);
     Date date2 = format.parse(dates2);
     int day = (int) ((date1.getTime() - date2.getTime()) / (1000 * 3600 * 24));
     System.out.println(dates1 + "和" + dates2 + "相差" + day + "天");
     //結果：2021-02-26和2021-12-23相差300天
}
```

**Java 8 之後:**

```java
public void pushWeek(){
     //一週後的日期
     LocalDate localDate = LocalDate.now();
     //方法1
     LocalDate after = localDate.plus(1, ChronoUnit.WEEKS);
     //方法2
     LocalDate after2 = localDate.plusWeeks(1);
     System.out.println("一週後日期：" + after);

     //算兩個日期間隔多少天，計算間隔多少年，多少月
     LocalDate date1 = LocalDate.parse("2021-02-26");
     LocalDate date2 = LocalDate.parse("2021-12-23");
     Period period = Period.between(date1, date2);
     System.out.println("date1 到 date2 相隔："
                + period.getYears() + "年"
                + period.getMonths() + "月"
                + period.getDays() + "天");
   //打印結果是 “date1 到 date2 相隔：0年9月27天”
     //這裏period.getDays()得到的天是拋去年月以外的天數，並不是總天數
     //如果要獲取純粹的總天數應該用下面的方法
     long day = date2.toEpochDay() - date1.toEpochDay();
     System.out.println(date1 + "和" + date2 + "相差" + day + "天");
     //打印結果：2021-02-26和2021-12-23相差300天
}
```

### 獲取指定日期

除了日期計算繁瑣，獲取特定一個日期也很麻煩，比如獲取本月最後一天，第一天。

**Java 8 之前:**

```java
public void getDay() {

        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd");
        //獲取當前月第一天：
        Calendar c = Calendar.getInstance();
        c.set(Calendar.DAY_OF_MONTH, 1);
        String first = format.format(c.getTime());
        System.out.println("first day:" + first);

        //獲取當前月最後一天
        Calendar ca = Calendar.getInstance();
        ca.set(Calendar.DAY_OF_MONTH, ca.getActualMaximum(Calendar.DAY_OF_MONTH));
        String last = format.format(ca.getTime());
        System.out.println("last day:" + last);

        //當年最後一天
        Calendar currCal = Calendar.getInstance();
        Calendar calendar = Calendar.getInstance();
        calendar.clear();
        calendar.set(Calendar.YEAR, currCal.get(Calendar.YEAR));
        calendar.roll(Calendar.DAY_OF_YEAR, -1);
        Date time = calendar.getTime();
        System.out.println("last day:" + format.format(time));
}
```

**Java 8 之後:**

```java
public void getDayNew() {
    LocalDate today = LocalDate.now();
    //獲取當前月第一天：
    LocalDate firstDayOfThisMonth = today.with(TemporalAdjusters.firstDayOfMonth());
    // 取本月最後一天
    LocalDate lastDayOfThisMonth = today.with(TemporalAdjusters.lastDayOfMonth());
    //取下一天：
    LocalDate nextDay = lastDayOfThisMonth.plusDays(1);
    //當年最後一天
    LocalDate lastday = today.with(TemporalAdjusters.lastDayOfYear());
    //2021年最後一個週日，如果用Calendar是不得煩死。
    LocalDate lastMondayOf2021 = LocalDate.parse("2021-12-31").with(TemporalAdjusters.lastInMonth(DayOfWeek.SUNDAY));
}
```

`java.time.temporal.TemporalAdjusters` 裏面還有很多便捷的算法，這裏就不帶大家看 Api 了，都很簡單，看了秒懂。

### JDBC 和 java8

現在 jdbc 時間類型和 java8 時間類型對應關係是

1. `Date` ---> `LocalDate`
2. `Time` ---> `LocalTime`
3. `Timestamp` ---> `LocalDateTime`

而之前統統對應 `Date`，也只有 `Date`。

### 時區

> 時區：正式的時區劃分爲每隔經度 15° 劃分一個時區，全球共 24 個時區，每個時區相差 1 小時。但爲了行政上的方便，常將 1 個國家或 1 個省份劃在一起，比如我國幅員寬廣，大概橫跨 5 個時區，實際上只用東八時區的標準時即北京時間爲準。

`java.util.Date` 對象實質上存的是 1970 年 1 月 1 日 0 點（ GMT）至 Date 對象所表示時刻所經過的毫秒數。也就是說不管在哪個時區 new Date，它記錄的毫秒數都一樣，和時區無關。但在使用上應該把它轉換成當地時間，這就涉及到了時間的國際化。`java.util.Date` 本身並不支持國際化，需要藉助 `TimeZone`。

```java
//北京時間：Wed Jan 27 14:05:29 CST 2021
Date date = new Date();

SimpleDateFormat bjSdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
//北京時區
bjSdf.setTimeZone(TimeZone.getTimeZone("Asia/Shanghai"));
System.out.println("毫秒數:" + date.getTime() + ", 北京時間:" + bjSdf.format(date));

//東京時區
SimpleDateFormat tokyoSdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
tokyoSdf.setTimeZone(TimeZone.getTimeZone("Asia/Tokyo"));  // 設置東京時區
System.out.println("毫秒數:" + date.getTime() + ", 東京時間:" + tokyoSdf.format(date));

//如果直接print會自動轉成當前時區的時間
System.out.println(date);
//Wed Jan 27 14:05:29 CST 2021
```

在新特性中引入了 `java.time.ZonedDateTime` 來表示帶時區的時間。它可以看成是 `LocalDateTime + ZoneId`。

```java
//當前時區時間
ZonedDateTime zonedDateTime = ZonedDateTime.now();
System.out.println("當前時區時間: " + zonedDateTime);

//東京時間
ZoneId zoneId = ZoneId.of(ZoneId.SHORT_IDS.get("JST"));
ZonedDateTime tokyoTime = zonedDateTime.withZoneSameInstant(zoneId);
System.out.println("東京時間: " + tokyoTime);

// ZonedDateTime 轉 LocalDateTime
LocalDateTime localDateTime = tokyoTime.toLocalDateTime();
System.out.println("東京時間轉當地時間: " + localDateTime);

//LocalDateTime 轉 ZonedDateTime
ZonedDateTime localZoned = localDateTime.atZone(ZoneId.systemDefault());
System.out.println("本地時區時間: " + localZoned);

//打印結果
當前時區時間: 2021-01-27T14:43:58.735+08:00[Asia/Shanghai]
東京時間: 2021-01-27T15:43:58.735+09:00[Asia/Tokyo]
東京時間轉當地時間: 2021-01-27T15:43:58.735
當地時區時間: 2021-01-27T15:53:35.618+08:00[Asia/Shanghai]
```

### 小結

通過上面比較新老 `Date` 的不同，當然只列出部分功能上的區別，更多功能還得自己去挖掘。總之 date-time-api 給日期操作帶來了福利。在日常工作中遇到 date 類型的操作，第一考慮的是 date-time-api，實在解決不了再考慮老的 Date。

## 總結

我們梳理總結的 java 8 新特性有

- Interface & functional Interface
- Lambda
- Stream
- Optional
- Date time-api

這些都是開發當中比較常用的特性。梳理下來發現它們真香，而我卻沒有更早的應用。總覺得學習 java 8 新特性比較麻煩，一直使用老的實現方式。其實這些新特性幾天就可以掌握，一但掌握，效率會有很大的提高。其實我們漲工資也是漲的學習的錢，不學習終究會被淘汰，35 歲危機會提前來臨。

<!-- @include: @article-footer.snippet.md -->

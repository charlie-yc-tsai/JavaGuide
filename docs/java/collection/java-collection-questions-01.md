---
title: Java集合常見面試題總結(上)
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: Collection,List,Set,Queue,Deque,PriorityQueue
  - - meta
    - name: description
      content: Java集合常見知識點和麪試題總結，希望對你有幫助！
---

<!-- @include: @small-advertisement.snippet.md -->

<!-- markdownlint-disable MD024 -->

## 集合概述

### Java 集合概覽

Java 集合，也叫作容器，主要是由兩大接口派生而來：一個是 `Collection`接口，主要用於存放單一元素；另一個是 `Map` 接口，主要用於存放鍵值對。對於`Collection` 接口，下面又有三個主要的子接口：`List`、`Set` 、 `Queue`。

Java 集合框架如下圖所示：

![Java 集合框架概覽](https://oss.javaguide.cn/github/javaguide/java/collection/java-collection-hierarchy.png)

注：圖中只列舉了主要的繼承派生關係，並沒有列舉所有關係。比方省略了`AbstractList`, `NavigableSet`等抽象類以及其他的一些輔助類，如想深入瞭解，可自行查看源碼。

### ⭐️說說 List, Set, Queue, Map 四者的區別？

- `List`(對付順序的好幫手): 存儲的元素是有序的、可重複的。
- `Set`(注重獨一無二的性質): 存儲的元素不可重複的。
- `Queue`(實現排隊功能的叫號機): 按特定的排隊規則來確定先後順序，存儲的元素是有序的、可重複的。
- `Map`(用 key 來搜索的專家): 使用鍵值對（key-value）存儲，類似於數學上的函數 y=f(x)，"x" 代表 key，"y" 代表 value，key 是無序的、不可重複的，value 是無序的、可重複的，每個鍵最多映射到一個值。

### 集合框架底層數據結構總結

先來看一下 `Collection` 接口下面的集合。

#### List

- `ArrayList`：`Object[]` 數組。詳細可以查看：[ArrayList 源碼分析](./arraylist-source-code.md)。
- `Vector`：`Object[]` 數組。
- `LinkedList`：雙向鏈表(JDK1.6 之前爲循環鏈表，JDK1.7 取消了循環)。詳細可以查看：[LinkedList 源碼分析](./linkedlist-source-code.md)。

#### Set

- `HashSet`(無序，唯一): 基於 `HashMap` 實現的，底層採用 `HashMap` 來保存元素。
- `LinkedHashSet`: `LinkedHashSet` 是 `HashSet` 的子類，並且其內部是通過 `LinkedHashMap` 來實現的。
- `TreeSet`(有序，唯一): 紅黑樹(自平衡的排序二叉樹)。

#### Queue

- `PriorityQueue`: `Object[]` 數組來實現小頂堆。詳細可以查看：[PriorityQueue 源碼分析](./priorityqueue-source-code.md)。
- `DelayQueue`:`PriorityQueue`。詳細可以查看：[DelayQueue 源碼分析](./delayqueue-source-code.md)。
- `ArrayDeque`: 可擴容動態雙向數組。

再來看看 `Map` 接口下面的集合。

#### Map

- `HashMap`：JDK1.8 之前 `HashMap` 由數組+鏈表組成的，數組是 `HashMap` 的主體，鏈表則是主要爲了解決哈希衝突而存在的（“拉鍊法”解決衝突）。JDK1.8 以後在解決哈希衝突時有了較大的變化，當鏈表長度大於閾值（默認爲 8）（將鏈表轉換成紅黑樹前會判斷，如果當前數組的長度小於 64，那麼會選擇先進行數組擴容，而不是轉換爲紅黑樹）時，將鏈表轉化爲紅黑樹，以減少搜索時間。詳細可以查看：[HashMap 源碼分析](./hashmap-source-code.md)。
- `LinkedHashMap`：`LinkedHashMap` 繼承自 `HashMap`，所以它的底層仍然是基於拉鍊式散列結構即由數組和鏈表或紅黑樹組成。另外，`LinkedHashMap` 在上面結構的基礎上，增加了一條雙向鏈表，使得上面的結構可以保持鍵值對的插入順序。同時通過對鏈表進行相應的操作，實現了訪問順序相關邏輯。詳細可以查看：[LinkedHashMap 源碼分析](./linkedhashmap-source-code.md)
- `Hashtable`：數組+鏈表組成的，數組是 `Hashtable` 的主體，鏈表則是主要爲了解決哈希衝突而存在的。
- `TreeMap`：紅黑樹（自平衡的排序二叉樹）。

### 如何選用集合?

我們主要根據集合的特點來選擇合適的集合。比如：

- 我們需要根據鍵值獲取到元素值時就選用 `Map` 接口下的集合，需要排序時選擇 `TreeMap`,不需要排序時就選擇 `HashMap`,需要保證線程安全就選用 `ConcurrentHashMap`。
- 我們只需要存放元素值時，就選擇實現`Collection` 接口的集合，需要保證元素唯一時選擇實現 `Set` 接口的集合比如 `TreeSet` 或 `HashSet`，不需要就選擇實現 `List` 接口的比如 `ArrayList` 或 `LinkedList`，然後再根據實現這些接口的集合的特點來選用。

### 爲什麼要使用集合？

當我們需要存儲一組類型相同的數據時，數組是最常用且最基本的容器之一。但是，使用數組存儲對象存在一些不足之處，因爲在實際開發中，存儲的數據類型多種多樣且數量不確定。這時，Java 集合就派上用場了。與數組相比，Java 集合提供了更靈活、更有效的方法來存儲多個數據對象。Java 集合框架中的各種集合類和接口可以存儲不同類型和數量的對象，同時還具有多樣化的操作方式。相較於數組，Java 集合的優勢在於它們的大小可變、支持泛型、具有內建算法等。總的來說，Java 集合提高了數據的存儲和處理靈活性，可以更好地適應現代軟件開發中多樣化的數據需求，並支持高質量的代碼編寫。

## List

### ⭐️ArrayList 和 Array（數組）的區別？

`ArrayList` 內部基於動態數組實現，比 `Array`（靜態數組） 使用起來更加靈活：

- `ArrayList`會根據實際存儲的元素動態地擴容或縮容，而 `Array` 被創建之後就不能改變它的長度了。
- `ArrayList` 允許你使用泛型來確保類型安全，`Array` 則不可以。
- `ArrayList` 中只能存儲對象。對於基本類型數據，需要使用其對應的包裝類（如 Integer、Double 等）。`Array` 可以直接存儲基本類型數據，也可以存儲對象。
- `ArrayList` 支持插入、刪除、遍歷等常見操作，並且提供了豐富的 API 操作方法，比如 `add()`、`remove()`等。`Array` 只是一個固定長度的數組，只能按照下標訪問其中的元素，不具備動態添加、刪除元素的能力。
- `ArrayList`創建時不需要指定大小，而`Array`創建時必須指定大小。

下面是二者使用的簡單對比：

`Array`：

```java
 // 初始化一個 String 類型的數組
 String[] stringArr = new String[]{"hello", "world", "!"};
 // 修改數組元素的值
 stringArr[0] = "goodbye";
 System.out.println(Arrays.toString(stringArr));// [goodbye, world, !]
 // 刪除數組中的元素，需要手動移動後面的元素
 for (int i = 0; i < stringArr.length - 1; i++) {
     stringArr[i] = stringArr[i + 1];
 }
 stringArr[stringArr.length - 1] = null;
 System.out.println(Arrays.toString(stringArr));// [world, !, null]
```

`ArrayList` ：

```java
// 初始化一個 String 類型的 ArrayList
 ArrayList<String> stringList = new ArrayList<>(Arrays.asList("hello", "world", "!"));
// 添加元素到 ArrayList 中
 stringList.add("goodbye");
 System.out.println(stringList);// [hello, world, !, goodbye]
 // 修改 ArrayList 中的元素
 stringList.set(0, "hi");
 System.out.println(stringList);// [hi, world, !, goodbye]
 // 刪除 ArrayList 中的元素
 stringList.remove(0);
 System.out.println(stringList); // [world, !, goodbye]
```

### ArrayList 和 Vector 的區別?（瞭解即可）

- `ArrayList` 是 `List` 的主要實現類，底層使用 `Object[]`存儲，適用於頻繁的查找工作，線程不安全 。
- `Vector` 是 `List` 的古老實現類，底層使用`Object[]` 存儲，線程安全。

### Vector 和 Stack 的區別?（瞭解即可）

- `Vector` 和 `Stack` 兩者都是線程安全的，都是使用 `synchronized` 關鍵字進行同步處理。
- `Stack` 繼承自 `Vector`，是一個後進先出的棧，而 `Vector` 是一個列表。

隨着 Java 併發編程的發展，`Vector` 和 `Stack` 已經被淘汰，推薦使用併發集合類（例如 `ConcurrentHashMap`、`CopyOnWriteArrayList` 等）或者手動實現線程安全的方法來提供安全的多線程操作支持。

### ArrayList 可以添加 null 值嗎？

`ArrayList` 中可以存儲任何類型的對象，包括 `null` 值。不過，不建議向`ArrayList` 中添加 `null` 值， `null` 值無意義，會讓代碼難以維護比如忘記做判空處理就會導致空指針異常。

示例代碼：

```java
ArrayList<String> listOfStrings = new ArrayList<>();
listOfStrings.add(null);
listOfStrings.add("java");
System.out.println(listOfStrings);
```

輸出：

```plain
[null, java]
```

### ⭐️ArrayList 插入和刪除元素的時間複雜度？

對於插入：

- 頭部插入：由於需要將所有元素都依次向後移動一個位置，因此時間複雜度是 O(n)。
- 尾部插入：當 `ArrayList` 的容量未達到極限時，往列表末尾插入元素的時間複雜度是 O(1)，因爲它只需要在數組末尾添加一個元素即可；當容量已達到極限並且需要擴容時，則需要執行一次 O(n) 的操作將原數組複製到新的更大的數組中，然後再執行 O(1) 的操作添加元素。
- 指定位置插入：需要將目標位置之後的所有元素都向後移動一個位置，然後再把新元素放入指定位置。這個過程需要移動平均 n/2 個元素，因此時間複雜度爲 O(n)。

對於刪除：

- 頭部刪除：由於需要將所有元素依次向前移動一個位置，因此時間複雜度是 O(n)。
- 尾部刪除：當刪除的元素位於列表末尾時，時間複雜度爲 O(1)。
- 指定位置刪除：需要將目標元素之後的所有元素向前移動一個位置以填補被刪除的空白位置，因此需要移動平均 n/2 個元素，時間複雜度爲 O(n)。

這裏簡單列舉一個例子：

```java
// ArrayList的底層數組大小爲10，此時存儲了7個元素
+---+---+---+---+---+---+---+---+---+---+
| 1 | 2 | 3 | 4 | 5 | 6 | 7 |   |   |   |
+---+---+---+---+---+---+---+---+---+---+
  0   1   2   3   4   5   6   7   8   9
// 在索引爲1的位置插入一個元素8，該元素後面的所有元素都要向右移動一位
+---+---+---+---+---+---+---+---+---+---+
| 1 | 8 | 2 | 3 | 4 | 5 | 6 | 7 |   |   |
+---+---+---+---+---+---+---+---+---+---+
  0   1   2   3   4   5   6   7   8   9
// 刪除索引爲1的位置的元素，該元素後面的所有元素都要向左移動一位
+---+---+---+---+---+---+---+---+---+---+
| 1 | 2 | 3 | 4 | 5 | 6 | 7 |   |   |   |
+---+---+---+---+---+---+---+---+---+---+
  0   1   2   3   4   5   6   7   8   9
```

### ⭐️LinkedList 插入和刪除元素的時間複雜度？

- 頭部插入/刪除：只需要修改頭結點的指針即可完成插入/刪除操作，因此時間複雜度爲 O(1)。
- 尾部插入/刪除：只需要修改尾結點的指針即可完成插入/刪除操作，因此時間複雜度爲 O(1)。
- 指定位置插入/刪除：需要先移動到指定位置，再修改指定節點的指針完成插入/刪除，不過由於有頭尾指針，可以從較近的指針出發，因此需要遍歷平均 n/4 個元素，時間複雜度爲 O(n)。

這裏簡單列舉一個例子：假如我們要刪除節點 9 的話，需要先遍歷鏈表找到該節點。然後，再執行相應節點指針指向的更改，具體的源碼可以參考：[LinkedList 源碼分析](https://javaguide.cn/java/collection/linkedlist-source-code.html) 。

![unlink 方法邏輯](https://oss.javaguide.cn/github/javaguide/java/collection/linkedlist-unlink.jpg)

### LinkedList 爲什麼不能實現 RandomAccess 接口？

`RandomAccess` 是一個標記接口，用來表明實現該接口的類支持隨機訪問（即可以通過索引快速訪問元素）。由於 `LinkedList` 底層數據結構是鏈表，內存地址不連續，只能通過指針來定位，不支持隨機快速訪問，所以不能實現 `RandomAccess` 接口。

### ⭐️ArrayList 與 LinkedList 區別?

- **是否保證線程安全：** `ArrayList` 和 `LinkedList` 都是不同步的，也就是不保證線程安全；
- **底層數據結構：** `ArrayList` 底層使用的是 **`Object` 數組**；`LinkedList` 底層使用的是 **雙向鏈表** 數據結構（JDK1.6 之前爲循環鏈表，JDK1.7 取消了循環。注意雙向鏈表和雙向循環鏈表的區別，下面有介紹到！）
- **插入和刪除是否受元素位置的影響：**
  - `ArrayList` 採用數組存儲，所以插入和刪除元素的時間複雜度受元素位置的影響。 比如：執行`add(E e)`方法的時候， `ArrayList` 會默認在將指定的元素追加到此列表的末尾，這種情況時間複雜度就是 O(1)。但是如果要在指定位置 i 插入和刪除元素的話（`add(int index, E element)`），時間複雜度就爲 O(n)。因爲在進行上述操作的時候集合中第 i 和第 i 個元素之後的(n-i)個元素都要執行向後位/向前移一位的操作。
  - `LinkedList` 採用鏈表存儲，所以在頭尾插入或者刪除元素不受元素位置的影響（`add(E e)`、`addFirst(E e)`、`addLast(E e)`、`removeFirst()`、 `removeLast()`），時間複雜度爲 O(1)，如果是要在指定位置 `i` 插入和刪除元素的話（`add(int index, E element)`，`remove(Object o)`,`remove(int index)`）， 時間複雜度爲 O(n) ，因爲需要先移動到指定位置再插入和刪除。
- **是否支持快速隨機訪問：** `LinkedList` 不支持高效的隨機元素訪問，而 `ArrayList`（實現了 `RandomAccess` 接口） 支持。快速隨機訪問就是通過元素的序號快速獲取元素對象(對應於`get(int index)`方法)。
- **內存空間佔用：** `ArrayList` 的空間浪費主要體現在在 list 列表的結尾會預留一定的容量空間，而 LinkedList 的空間花費則體現在它的每一個元素都需要消耗比 ArrayList 更多的空間（因爲要存放直接後繼和直接前驅以及數據）。

我們在項目中一般是不會使用到 `LinkedList` 的，需要用到 `LinkedList` 的場景幾乎都可以使用 `ArrayList` 來代替，並且，性能通常會更好！就連 `LinkedList` 的作者約書亞 · 布洛克（Josh Bloch）自己都說從來不會使用 `LinkedList` 。

![](https://oss.javaguide.cn/github/javaguide/redisimage-20220412110853807.png)

另外，不要下意識地認爲 `LinkedList` 作爲鏈表就最適合元素增刪的場景。我在上面也說了，`LinkedList` 僅僅在頭尾插入或者刪除元素的時候時間複雜度近似 O(1)，其他情況增刪元素的平均時間複雜度都是 O(n) 。

#### 補充內容: 雙向鏈表和雙向循環鏈表

**雙向鏈表：** 包含兩個指針，一個 prev 指向前一個節點，一個 next 指向後一個節點。

![雙向鏈表](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/bidirectional-linkedlist.png)

**雙向循環鏈表：** 最後一個節點的 next 指向 head，而 head 的 prev 指向最後一個節點，構成一個環。

![雙向循環鏈表](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/bidirectional-circular-linkedlist.png)

#### 補充內容:RandomAccess 接口

```java
public interface RandomAccess {
}
```

查看源碼我們發現實際上 `RandomAccess` 接口中什麼都沒有定義。所以，在我看來 `RandomAccess` 接口不過是一個標識罷了。標識什麼？ 標識實現這個接口的類具有隨機訪問功能。

在 `binarySearch()` 方法中，它要判斷傳入的 list 是否 `RandomAccess` 的實例，如果是，調用`indexedBinarySearch()`方法，如果不是，那麼調用`iteratorBinarySearch()`方法

```java
    public static <T>
    int binarySearch(List<? extends Comparable<? super T>> list, T key) {
        if (list instanceof RandomAccess || list.size()<BINARYSEARCH_THRESHOLD)
            return Collections.indexedBinarySearch(list, key);
        else
            return Collections.iteratorBinarySearch(list, key);
    }
```

`ArrayList` 實現了 `RandomAccess` 接口， 而 `LinkedList` 沒有實現。爲什麼呢？我覺得還是和底層數據結構有關！`ArrayList` 底層是數組，而 `LinkedList` 底層是鏈表。數組天然支持隨機訪問，時間複雜度爲 O(1)，所以稱爲快速隨機訪問。鏈表需要遍歷到特定位置才能訪問特定位置的元素，時間複雜度爲 O(n)，所以不支持快速隨機訪問。`ArrayList` 實現了 `RandomAccess` 接口，就表明了他具有快速隨機訪問功能。 `RandomAccess` 接口只是標識，並不是說 `ArrayList` 實現 `RandomAccess` 接口才具有快速隨機訪問功能的！

### ⭐️說一說 ArrayList 的擴容機制吧

詳見筆主的這篇文章: [ArrayList 擴容機制分析](https://javaguide.cn/java/collection/arraylist-source-code.html#arraylist-擴容機制分析)。

### ⭐️集合中的 fail-fast 和 fail-safe 是什麼？

`fail-fast`（快速失敗）和 `fail-safe`（安全失敗）是Java集合框架在處理併發修改問題時，兩種截然不同的設計哲學和容錯策略。

關於`fail-fast`引用`medium`中一篇文章關於`fail-fast`和`fail-safe`的說法：

> Fail-fast systems are designed to immediately stop functioning upon encountering an unexpected condition. This immediate failure helps to catch errors early, making debugging more straightforward.

快速失敗的思想即針對可能發生的異常進行提前表明故障並停止運行，通過儘早的發現和停止錯誤，降低故障系統級聯的風險。

在`java.util`包下的大部分集合（如 `ArrayList`, `HashMap`）是不支持線程安全的，爲了能夠提前發現併發操作導致線程安全風險，提出通過維護一個`modCount`記錄修改的次數，迭代期間通過比對預期修改次數`expectedModCount`和`modCount`是否一致來判斷是否存在併發操作，從而實現快速失敗，由此保證在避免在異常時執行非必要的複雜代碼。

**ArrayList (fail-fast) 示例：**

```java
     // 使用線程不安全的 ArrayList，它是一種 fail-fast 集合
      List<Integer> list = new ArrayList<>();
      CountDownLatch latch = new CountDownLatch(2);

      for (int i = 0; i < 5; i++) {
          list.add(i);
      }
      System.out.println("Initial list: " + list);

      Thread t1 = new Thread(() -> {
          try {
              for (Integer i : list) {
                  System.out.println("Iterator Thread (t1) sees: " + i);
                  Thread.sleep(100);
              }
          } catch (ConcurrentModificationException e) {
              System.err.println("!!! Iterator Thread (t1) caught ConcurrentModificationException as expected.");
          } catch (InterruptedException e) {
              e.printStackTrace();
          } finally {
              latch.countDown();
          }
      });

      Thread t2 = new Thread(() -> {
          try {
              Thread.sleep(50);
              System.out.println("-> Modifier Thread (t2) is removing element 1...");
              list.remove(Integer.valueOf(1));
              System.out.println("-> Modifier Thread (t2) finished removal.");
          } catch (InterruptedException e) {
              e.printStackTrace();
          } finally {
              latch.countDown();
          }
      });

      t1.start();
      t2.start();
      latch.await();

      System.out.println("Final list state: " + list);
```

輸出：

```
Initial list: [0, 1, 2, 3, 4]
Iterator Thread (t1) sees: 0
-> Modifier Thread (t2) is removing element 1...
-> Modifier Thread (t2) finished removal.
!!! Iterator Thread (t1) caught ConcurrentModificationException as expected.
Final list state: [0, 2, 3, 4]
```

程序在線程 t2 修改列表後，線程 t1 的下一次迭代操作立刻就拋出了 `ConcurrentModificationException`。這是因爲 ArrayList 的迭代器在每次 `next()` 調用時，都會檢查 `modCount` 是否被改變。一旦發現集合在迭代器不知情的情況下被修改，它會立即“快速失敗”，以防止在不一致的數據上繼續操作導致不可預期的後果。

對此我們也給出`for`循環底層迭代器獲取下一個元素時的`next`方法，可以看到其內部的`checkForComodification`具有針對修改次數比對的邏輯：

```java
 public E next() {
 			//檢查是否存在併發修改
            checkForComodification();
            //......
            //返回下一個元素
            return (E) elementData[lastRet = i];
        }

final void checkForComodification() {
		//當前循環遍歷次數和預期修改次數不一致時，就會拋出ConcurrentModificationException
            if (modCount != expectedModCount)
                throw new ConcurrentModificationException();
        }

```

而`fail-safe`也就是安全失敗的含義，它旨在即使面對意外情況也能恢復並繼續運行，這使得它特別適用於不確定或者不穩定的環境：

> Fail-safe systems take a different approach, aiming to recover and continue even in the face of unexpected conditions. This makes them particularly suited for uncertain or volatile environments.

該思想常運用於併發容器，最經典的實現就是`CopyOnWriteArrayList`的實現，通過寫時複製（Copy-On-Write）的思想保證在進行修改操作時複製出一份快照，基於這份快照完成添加或者刪除操作後，將`CopyOnWriteArrayList`底層的數組引用指向這個新的數組空間，由此避免迭代時被併發修改所幹擾所導致併發操作安全問題，當然這種做法也存在缺點，即進行遍歷操作時無法獲得實時結果：

![](https://oss.javaguide.cn/github/javaguide/java/collection/fail-fast-and-fail-safe-copyonwritearraylist.png)

對應我們也給出`CopyOnWriteArrayList`實現`fail-safe`的核心代碼，可以看到它的實現就是通過`getArray`獲取數組引用然後通過`Arrays.copyOf`得到一個數組的快照，基於這個快照完成添加操作後，修改底層`array`變量指向的引用地址由此完成寫時複製：

```java
public boolean add(E e) {
        final ReentrantLock lock = this.lock;
        lock.lock();
        try {
        	//獲取原有數組
            Object[] elements = getArray();
            int len = elements.length;
            //基於原有數組複製出一份內存快照
            Object[] newElements = Arrays.copyOf(elements, len + 1);
            //進行添加操作
            newElements[len] = e;
            //array指向新的數組
            setArray(newElements);
            return true;
        } finally {
            lock.unlock();
        }
    }
```

## Set

### Comparable 和 Comparator 的區別

`Comparable` 接口和 `Comparator` 接口都是 Java 中用於排序的接口，它們在實現類對象之間比較大小、排序等方面發揮了重要作用：

- `Comparable` 接口實際上是出自`java.lang`包 它有一個 `compareTo(Object obj)`方法用來排序
- `Comparator`接口實際上是出自 `java.util` 包它有一個`compare(Object obj1, Object obj2)`方法用來排序

一般我們需要對一個集合使用自定義排序時，我們就要重寫`compareTo()`方法或`compare()`方法，當我們需要對某一個集合實現兩種排序方式，比如一個 `song` 對象中的歌名和歌手名分別採用一種排序方法的話，我們可以重寫`compareTo()`方法和使用自制的`Comparator`方法或者以兩個 `Comparator` 來實現歌名排序和歌星名排序，第二種代表我們只能使用兩個參數版的 `Collections.sort()`.

#### Comparator 定製排序

```java
ArrayList<Integer> arrayList = new ArrayList<Integer>();
arrayList.add(-1);
arrayList.add(3);
arrayList.add(3);
arrayList.add(-5);
arrayList.add(7);
arrayList.add(4);
arrayList.add(-9);
arrayList.add(-7);
System.out.println("原始數組:");
System.out.println(arrayList);
// void reverse(List list)：反轉
Collections.reverse(arrayList);
System.out.println("Collections.reverse(arrayList):");
System.out.println(arrayList);

// void sort(List list),按自然排序的升序排序
Collections.sort(arrayList);
System.out.println("Collections.sort(arrayList):");
System.out.println(arrayList);
// 定製排序的用法
Collections.sort(arrayList, new Comparator<Integer>() {
    @Override
    public int compare(Integer o1, Integer o2) {
        return o2.compareTo(o1);
    }
});
System.out.println("定製排序後：");
System.out.println(arrayList);
```

Output:

```plain
原始數組:
[-1, 3, 3, -5, 7, 4, -9, -7]
Collections.reverse(arrayList):
[-7, -9, 4, 7, -5, 3, 3, -1]
Collections.sort(arrayList):
[-9, -7, -5, -1, 3, 3, 4, 7]
定製排序後：
[7, 4, 3, 3, -1, -5, -7, -9]
```

#### 重寫 compareTo 方法實現按年齡來排序

```java
// person對象沒有實現Comparable接口，所以必須實現，這樣纔不會出錯，纔可以使treemap中的數據按順序排列
// 前面一個例子的String類已經默認實現了Comparable接口，詳細可以查看String類的API文檔，另外其他
// 像Integer類等都已經實現了Comparable接口，所以不需要另外實現了
public  class Person implements Comparable<Person> {
    private String name;
    private int age;

    public Person(String name, int age) {
        super();
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    /**
     * T重寫compareTo方法實現按年齡來排序
     */
    @Override
    public int compareTo(Person o) {
        if (this.age > o.getAge()) {
            return 1;
        }
        if (this.age < o.getAge()) {
            return -1;
        }
        return 0;
    }
}

```

```java
    public static void main(String[] args) {
        TreeMap<Person, String> pdata = new TreeMap<Person, String>();
        pdata.put(new Person("張三", 30), "zhangsan");
        pdata.put(new Person("李四", 20), "lisi");
        pdata.put(new Person("王五", 10), "wangwu");
        pdata.put(new Person("小紅", 5), "xiaohong");
        // 得到key的值的同時得到key所對應的值
        Set<Person> keys = pdata.keySet();
        for (Person key : keys) {
            System.out.println(key.getAge() + "-" + key.getName());

        }
    }
```

Output：

```plain
5-小紅
10-王五
20-李四
30-張三
```

### 無序性和不可重複性的含義是什麼

- 無序性不等於隨機性 ，無序性是指存儲的數據在底層數組中並非按照數組索引的順序添加 ，而是根據數據的哈希值決定的。
- 不可重複性是指添加的元素按照 `equals()` 判斷時 ，返回 false，需要同時重寫 `equals()` 方法和 `hashCode()` 方法。

### 比較 HashSet、LinkedHashSet 和 TreeSet 三者的異同

- `HashSet`、`LinkedHashSet` 和 `TreeSet` 都是 `Set` 接口的實現類，都能保證元素唯一，並且都不是線程安全的。
- `HashSet`、`LinkedHashSet` 和 `TreeSet` 的主要區別在於底層數據結構不同。`HashSet` 的底層數據結構是哈希表（基於 `HashMap` 實現）。`LinkedHashSet` 的底層數據結構是鏈表和哈希表，元素的插入和取出順序滿足 FIFO。`TreeSet` 底層數據結構是紅黑樹，元素是有序的，排序的方式有自然排序和定製排序。
- 底層數據結構不同又導致這三者的應用場景不同。`HashSet` 用於不需要保證元素插入和取出順序的場景，`LinkedHashSet` 用於保證元素的插入和取出順序滿足 FIFO 的場景，`TreeSet` 用於支持對元素自定義排序規則的場景。

## Queue

### Queue 與 Deque 的區別

`Queue` 是單端隊列，只能從一端插入元素，另一端刪除元素，實現上一般遵循 **先進先出（FIFO）** 規則。

`Queue` 擴展了 `Collection` 的接口，根據 **因爲容量問題而導致操作失敗後處理方式的不同** 可以分爲兩類方法: 一種在操作失敗後會拋出異常，另一種則會返回特殊值。

| `Queue` 接口 | 拋出異常  | 返回特殊值 |
| ------------ | --------- | ---------- |
| 插入隊尾     | add(E e)  | offer(E e) |
| 刪除隊首     | remove()  | poll()     |
| 查詢隊首元素 | element() | peek()     |

`Deque` 是雙端隊列，在隊列的兩端均可以插入或刪除元素。

`Deque` 擴展了 `Queue` 的接口, 增加了在隊首和隊尾進行插入和刪除的方法，同樣根據失敗後處理方式的不同分爲兩類：

| `Deque` 接口 | 拋出異常      | 返回特殊值      |
| ------------ | ------------- | --------------- |
| 插入隊首     | addFirst(E e) | offerFirst(E e) |
| 插入隊尾     | addLast(E e)  | offerLast(E e)  |
| 刪除隊首     | removeFirst() | pollFirst()     |
| 刪除隊尾     | removeLast()  | pollLast()      |
| 查詢隊首元素 | getFirst()    | peekFirst()     |
| 查詢隊尾元素 | getLast()     | peekLast()      |

事實上，`Deque` 還提供有 `push()` 和 `pop()` 等其他方法，可用於模擬棧。

### ArrayDeque 與 LinkedList 的區別

`ArrayDeque` 和 `LinkedList` 都實現了 `Deque` 接口，兩者都具有隊列的功能，但兩者有什麼區別呢？

- `ArrayDeque` 是基於可變長的數組和雙指針來實現，而 `LinkedList` 則通過鏈表來實現。

- `ArrayDeque` 不支持存儲 `NULL` 數據，但 `LinkedList` 支持。

- `ArrayDeque` 是在 JDK1.6 才被引入的，而`LinkedList` 早在 JDK1.2 時就已經存在。

- `ArrayDeque` 插入時可能存在擴容過程, 不過均攤後的插入操作依然爲 O(1)。雖然 `LinkedList` 不需要擴容，但是每次插入數據時均需要申請新的堆空間，均攤性能相比更慢。

從性能的角度上，選用 `ArrayDeque` 來實現隊列要比 `LinkedList` 更好。此外，`ArrayDeque` 也可以用於實現棧。

### 說一說 PriorityQueue

`PriorityQueue` 是在 JDK1.5 中被引入的, 其與 `Queue` 的區別在於元素出隊順序是與優先級相關的，即總是優先級最高的元素先出隊。

這裏列舉其相關的一些要點：

- `PriorityQueue` 利用了二叉堆的數據結構來實現的，底層使用可變長的數組來存儲數據
- `PriorityQueue` 通過堆元素的上浮和下沉，實現了在 O(logn) 的時間複雜度內插入元素和刪除堆頂元素。
- `PriorityQueue` 是非線程安全的，且不支持存儲 `NULL` 和 `non-comparable` 的對象。
- `PriorityQueue` 默認是小頂堆，但可以接收一個 `Comparator` 作爲構造參數，從而來自定義元素優先級的先後。

`PriorityQueue` 在面試中可能更多的會出現在手撕算法的時候，典型例題包括堆排序、求第 K 大的數、帶權圖的遍歷等，所以需要會熟練使用纔行。

### 什麼是 BlockingQueue？

`BlockingQueue` （阻塞隊列）是一個接口，繼承自 `Queue`。`BlockingQueue`阻塞的原因是其支持當隊列沒有元素時一直阻塞，直到有元素；還支持如果隊列已滿，一直等到隊列可以放入新元素時再放入。

```java
public interface BlockingQueue<E> extends Queue<E> {
  // ...
}
```

`BlockingQueue` 常用於生產者-消費者模型中，生產者線程會向隊列中添加數據，而消費者線程會從隊列中取出數據進行處理。

![BlockingQueue](https://oss.javaguide.cn/github/javaguide/java/collection/blocking-queue.png)

### BlockingQueue 的實現類有哪些？

![BlockingQueue 的實現類](https://oss.javaguide.cn/github/javaguide/java/collection/blocking-queue-hierarchy.png)

Java 中常用的阻塞隊列實現類有以下幾種：

1. `ArrayBlockingQueue`：使用數組實現的有界阻塞隊列。在創建時需要指定容量大小，並支持公平和非公平兩種方式的鎖訪問機制。
2. `LinkedBlockingQueue`：使用單向鏈表實現的可選有界阻塞隊列。在創建時可以指定容量大小，如果不指定則默認爲`Integer.MAX_VALUE`。和`ArrayBlockingQueue`不同的是， 它僅支持非公平的鎖訪問機制。
3. `PriorityBlockingQueue`：支持優先級排序的無界阻塞隊列。元素必須實現`Comparable`接口或者在構造函數中傳入`Comparator`對象，並且不能插入 null 元素。
4. `SynchronousQueue`：同步隊列，是一種不存儲元素的阻塞隊列。每個插入操作都必須等待對應的刪除操作，反之刪除操作也必須等待插入操作。因此，`SynchronousQueue`通常用於線程之間的直接傳遞數據。
5. `DelayQueue`：延遲隊列，其中的元素只有到了其指定的延遲時間，才能夠從隊列中出隊。
6. ……

日常開發中，這些隊列使用的其實都不多，瞭解即可。

### ⭐️ArrayBlockingQueue 和 LinkedBlockingQueue 有什麼區別？

`ArrayBlockingQueue` 和 `LinkedBlockingQueue` 是 Java 併發包中常用的兩種阻塞隊列實現，它們都是線程安全的。不過，不過它們之間也存在下面這些區別：

- 底層實現：`ArrayBlockingQueue` 基於數組實現，而 `LinkedBlockingQueue` 基於鏈表實現。
- 是否有界：`ArrayBlockingQueue` 是有界隊列，必須在創建時指定容量大小。`LinkedBlockingQueue` 創建時可以不指定容量大小，默認是`Integer.MAX_VALUE`，也就是無界的。但也可以指定隊列大小，從而成爲有界的。
- 鎖是否分離： `ArrayBlockingQueue`中的鎖是沒有分離的，即生產和消費用的是同一個鎖；`LinkedBlockingQueue`中的鎖是分離的，即生產用的是`putLock`，消費是`takeLock`，這樣可以防止生產者和消費者線程之間的鎖爭奪。
- 內存佔用：`ArrayBlockingQueue` 需要提前分配數組內存，而 `LinkedBlockingQueue` 則是動態分配鏈表節點內存。這意味着，`ArrayBlockingQueue` 在創建時就會佔用一定的內存空間，且往往申請的內存比實際所用的內存更大，而`LinkedBlockingQueue` 則是根據元素的增加而逐漸佔用內存空間。

<!-- @include: @article-footer.snippet.md -->

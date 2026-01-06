---
title: Java 常見併發容器總結
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: 併發容器,ConcurrentHashMap,CopyOnWriteArrayList,ConcurrentLinkedQueue,BlockingQueue,ConcurrentSkipListMap,JUC
  - - meta
    - name: description
      content: 總覽 JUC 併發容器及特性，涵蓋線程安全 Map、讀多寫少 List、非阻塞隊列與阻塞隊列、跳錶等常用數據結構。
---

JDK 提供的這些容器大部分在 `java.util.concurrent` 包中。

- **`ConcurrentHashMap`** : 線程安全的 `HashMap`
- **`CopyOnWriteArrayList`** : 線程安全的 `List`，在讀多寫少的場合性能非常好，遠遠好於 `Vector`。
- **`ConcurrentLinkedQueue`** : 高效的併發隊列，使用鏈表實現。可以看做一個線程安全的 `LinkedList`，這是一個非阻塞隊列。
- **`BlockingQueue`** : 這是一個接口，JDK 內部通過鏈表、數組等方式實現了這個接口。表示阻塞隊列，非常適合用於作爲數據共享的通道。
- **`ConcurrentSkipListMap`** : 跳錶的實現。這是一個 Map，使用跳錶的數據結構進行快速查找。

## ConcurrentHashMap

我們知道，`HashMap` 是線程不安全的，如果在併發場景下使用，一種常見的解決方式是通過 `Collections.synchronizedMap()` 方法對 `HashMap` 進行包裝，使其變爲線程安全。不過，這種方式是通過一個全局鎖來同步不同線程間的併發訪問，會導致嚴重的性能瓶頸，尤其是在高併發場景下。

爲了解決這一問題，`ConcurrentHashMap` 應運而生，作爲 `HashMap` 的線程安全版本，它提供了更高效的併發處理能力。

在 JDK1.7 的時候，`ConcurrentHashMap` 對整個桶數組進行了分割分段(`Segment`，分段鎖)，每一把鎖只鎖容器其中一部分數據（下面有示意圖），多線程訪問容器裏不同數據段的數據，就不會存在鎖競爭，提高併發訪問率。

![Java7 ConcurrentHashMap 存儲結構](https://oss.javaguide.cn/github/javaguide/java/collection/java7_concurrenthashmap.png)

到了 JDK1.8 的時候，`ConcurrentHashMap` 取消了 `Segment` 分段鎖，採用 `Node + CAS + synchronized` 來保證併發安全。數據結構跟 `HashMap` 1.8 的結構類似，數組+鏈表/紅黑二叉樹。Java 8 在鏈表長度超過一定閾值（8）時將鏈表（尋址時間複雜度爲 O(N)）轉換爲紅黑樹（尋址時間複雜度爲 O(log(N))）。

Java 8 中，鎖粒度更細，`synchronized` 只鎖定當前鏈表或紅黑二叉樹的首節點，這樣只要 hash 不衝突，就不會產生併發，就不會影響其他 Node 的讀寫，效率大幅提升。

![Java8 ConcurrentHashMap 存儲結構](https://oss.javaguide.cn/github/javaguide/java/collection/java8_concurrenthashmap.png)

關於 `ConcurrentHashMap` 的詳細介紹，請看我寫的這篇文章：[`ConcurrentHashMap` 源碼分析](./../collection/concurrent-hash-map-source-code.md)。

## CopyOnWriteArrayList

在 JDK1.5 之前，如果想要使用併發安全的 `List` 只能選擇 `Vector`。而 `Vector` 是一種老舊的集合，已經被淘汰。`Vector` 對於增刪改查等方法基本都加了 `synchronized`，這種方式雖然能夠保證同步，但這相當於對整個 `Vector` 加上了一把大鎖，使得每個方法執行的時候都要去獲得鎖，導致性能非常低下。

JDK1.5 引入了 `Java.util.concurrent`（JUC）包，其中提供了很多線程安全且併發性能良好的容器，其中唯一的線程安全 `List` 實現就是 `CopyOnWriteArrayList` 。

對於大部分業務場景來說，讀取操作往往是遠大於寫入操作的。由於讀取操作不會對原有數據進行修改，因此，對於每次讀取都進行加鎖其實是一種資源浪費。相比之下，我們應該允許多個線程同時訪問 `List` 的內部數據，畢竟對於讀取操作來說是安全的。

這種思路與 `ReentrantReadWriteLock` 讀寫鎖的設計思想非常類似，即讀讀不互斥、讀寫互斥、寫寫互斥（只有讀讀不互斥）。`CopyOnWriteArrayList` 更進一步地實現了這一思想。爲了將讀操作性能發揮到極致，`CopyOnWriteArrayList` 中的讀取操作是完全無需加鎖的。更加厲害的是，寫入操作也不會阻塞讀取操作，只有寫寫纔會互斥。這樣一來，讀操作的性能就可以大幅度提升。

`CopyOnWriteArrayList` 線程安全的核心在於其採用了 **寫時複製（Copy-On-Write）** 的策略，從 `CopyOnWriteArrayList` 的名字就能看出了。

當需要修改（ `add`，`set`、`remove` 等操作） `CopyOnWriteArrayList` 的內容時，不會直接修改原數組，而是會先創建底層數組的副本，對副本數組進行修改，修改完之後再將修改後的數組賦值回去，這樣就可以保證寫操作不會影響讀操作了。

關於 `CopyOnWriteArrayList` 的詳細介紹，請看我寫的這篇文章：[`CopyOnWriteArrayList` 源碼分析](./../collection/copyonwritearraylist-source-code.md)。

## ConcurrentLinkedQueue

Java 提供的線程安全的 `Queue` 可以分爲**阻塞隊列**和**非阻塞隊列**，其中阻塞隊列的典型例子是 `BlockingQueue`，非阻塞隊列的典型例子是 `ConcurrentLinkedQueue`，在實際應用中要根據實際需要選用阻塞隊列或者非阻塞隊列。 **阻塞隊列可以通過加鎖來實現，非阻塞隊列可以通過 CAS 操作實現。**

從名字可以看出，`ConcurrentLinkedQueue`這個隊列使用鏈表作爲其數據結構．`ConcurrentLinkedQueue` 應該算是在高併發環境中性能最好的隊列了。它之所有能有很好的性能，是因爲其內部複雜的實現。

`ConcurrentLinkedQueue` 內部代碼我們就不分析了，大家知道 `ConcurrentLinkedQueue` 主要使用 CAS 非阻塞算法來實現線程安全就好了。

`ConcurrentLinkedQueue` 適合在對性能要求相對較高，同時對隊列的讀寫存在多個線程同時進行的場景，即如果對隊列加鎖的成本較高則適合使用無鎖的 `ConcurrentLinkedQueue` 來替代。

## BlockingQueue

### BlockingQueue 簡介

上面我們己經提到了 `ConcurrentLinkedQueue` 作爲高性能的非阻塞隊列。下面我們要講到的是阻塞隊列——`BlockingQueue`。阻塞隊列（`BlockingQueue`）被廣泛使用在“生產者-消費者”問題中，其原因是 `BlockingQueue` 提供了可阻塞的插入和移除的方法。當隊列容器已滿，生產者線程會被阻塞，直到隊列未滿；當隊列容器爲空時，消費者線程會被阻塞，直至隊列非空時爲止。

`BlockingQueue` 是一個接口，繼承自 `Queue`，所以其實現類也可以作爲 `Queue` 的實現來使用，而 `Queue` 又繼承自 `Collection` 接口。下面是 `BlockingQueue` 的相關實現類：

![BlockingQueue 的實現類](https://oss.javaguide.cn/github/javaguide/java/51622268.jpg)

下面主要介紹一下 3 個常見的 `BlockingQueue` 的實現類：`ArrayBlockingQueue`、`LinkedBlockingQueue`、`PriorityBlockingQueue` 。

### ArrayBlockingQueue

`ArrayBlockingQueue` 是 `BlockingQueue` 接口的有界隊列實現類，底層採用數組來實現。

```java
public class ArrayBlockingQueue<E>
extends AbstractQueue<E>
implements BlockingQueue<E>, Serializable{}
```

`ArrayBlockingQueue` 一旦創建，容量不能改變。其併發控制採用可重入鎖 `ReentrantLock` ，不管是插入操作還是讀取操作，都需要獲取到鎖才能進行操作。當隊列容量滿時，嘗試將元素放入隊列將導致操作阻塞;嘗試從一個空隊列中取一個元素也會同樣阻塞。

`ArrayBlockingQueue` 默認情況下不能保證線程訪問隊列的公平性，所謂公平性是指嚴格按照線程等待的絕對時間順序，即最先等待的線程能夠最先訪問到 `ArrayBlockingQueue`。而非公平性則是指訪問 `ArrayBlockingQueue` 的順序不是遵守嚴格的時間順序，有可能存在，當 `ArrayBlockingQueue` 可以被訪問時，長時間阻塞的線程依然無法訪問到 `ArrayBlockingQueue`。如果保證公平性，通常會降低吞吐量。如果需要獲得公平性的 `ArrayBlockingQueue`，可採用如下代碼：

```java
private static ArrayBlockingQueue<Integer> blockingQueue = new ArrayBlockingQueue<Integer>(10,true);
```

### LinkedBlockingQueue

`LinkedBlockingQueue` 底層基於**單向鏈表**實現的阻塞隊列，可以當做無界隊列也可以當做有界隊列來使用，同樣滿足 FIFO 的特性，與 `ArrayBlockingQueue` 相比起來具有更高的吞吐量，爲了防止 `LinkedBlockingQueue` 容量迅速增，損耗大量內存。通常在創建 `LinkedBlockingQueue` 對象時，會指定其大小，如果未指定，容量等於 `Integer.MAX_VALUE` 。

**相關構造方法:**

```java
    /**
     *某種意義上的無界隊列
     * Creates a {@code LinkedBlockingQueue} with a capacity of
     * {@link Integer#MAX_VALUE}.
     */
    public LinkedBlockingQueue() {
        this(Integer.MAX_VALUE);
    }

    /**
     *有界隊列
     * Creates a {@code LinkedBlockingQueue} with the given (fixed) capacity.
     *
     * @param capacity the capacity of this queue
     * @throws IllegalArgumentException if {@code capacity} is not greater
     *         than zero
     */
    public LinkedBlockingQueue(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException();
        this.capacity = capacity;
        last = head = new Node<E>(null);
    }
```

### PriorityBlockingQueue

`PriorityBlockingQueue` 是一個支持優先級的無界阻塞隊列。默認情況下元素採用自然順序進行排序，也可以通過自定義類實現 `compareTo()` 方法來指定元素排序規則，或者初始化時通過構造器參數 `Comparator` 來指定排序規則。

`PriorityBlockingQueue` 併發控制採用的是可重入鎖 `ReentrantLock`，隊列爲無界隊列（`ArrayBlockingQueue` 是有界隊列，`LinkedBlockingQueue` 也可以通過在構造函數中傳入 `capacity` 指定隊列最大的容量，但是 `PriorityBlockingQueue` 只能指定初始的隊列大小，後面插入元素的時候，**如果空間不夠的話會自動擴容**）。

簡單地說，它就是 `PriorityQueue` 的線程安全版本。不可以插入 null 值，同時，插入隊列的對象必須是可比較大小的（comparable），否則報 `ClassCastException` 異常。它的插入操作 put 方法不會 block，因爲它是無界隊列（take 方法在隊列爲空的時候會阻塞）。

**推薦文章：** [《解讀 Java 併發隊列 BlockingQueue》](https://javadoop.com/post/java-concurrent-queue)

## ConcurrentSkipListMap

> 下面這部分內容參考了極客時間專欄[《數據結構與算法之美》](https://time.geekbang.org/column/intro/126?code=zl3GYeAsRI4rEJIBNu5B/km7LSZsPDlGWQEpAYw5Vu0=&utm_term=SPoster "《數據結構與算法之美》")以及《實戰 Java 高併發程序設計》。

爲了引出 `ConcurrentSkipListMap`，先帶着大家簡單理解一下跳錶。

對於一個單鏈表，即使鏈表是有序的，如果我們想要在其中查找某個數據，也只能從頭到尾遍歷鏈表，這樣效率自然就會很低，跳錶就不一樣了。跳錶是一種可以用來快速查找的數據結構，有點類似於平衡樹。它們都可以對元素進行快速的查找。但一個重要的區別是：對平衡樹的插入和刪除往往很可能導致平衡樹進行一次全局的調整。而對跳錶的插入和刪除只需要對整個數據結構的局部進行操作即可。這樣帶來的好處是：在高併發的情況下，你會需要一個全局鎖來保證整個平衡樹的線程安全。而對於跳錶，你只需要部分鎖即可。這樣，在高併發環境下，你就可以擁有更好的性能。而就查詢的性能而言，跳錶的時間複雜度也是 **O(logn)** 所以在併發數據結構中，JDK 使用跳錶來實現一個 Map。

跳錶的本質是同時維護了多個鏈表，並且鏈表是分層的，

![2級索引跳錶](https://oss.javaguide.cn/github/javaguide/java/93666217.jpg)

最低層的鏈表維護了跳錶內所有的元素，每上面一層鏈表都是下面一層的子集。

跳錶內的所有鏈表的元素都是排序的。查找時，可以從頂級鏈表開始找。一旦發現被查找的元素小於當前訪問節點的後繼節點（或後繼節點爲空），就會轉入下一層鏈表繼續找。這也就是說在查找過程中，搜索是跳躍式的。如上圖所示，在跳錶中查找元素 18。

![在跳錶中查找元素18](https://oss.javaguide.cn/github/javaguide/java/32005738.jpg)

查找 18 的時候原來需要遍歷 18 次，現在只需要 7 次即可。針對鏈表長度比較大的時候，構建索引查找效率的提升就會非常明顯。

從上面很容易看出，**跳錶是一種利用空間換時間的算法。**

使用跳錶實現 `Map` 和使用哈希算法實現 `Map` 的另外一個不同之處是：哈希並不會保存元素的順序，而跳錶內所有的元素都是排序的。因此在對跳錶進行遍歷時，你會得到一個有序的結果。所以，如果你的應用需要有序性，那麼跳錶就是你不二的選擇。JDK 中實現這一數據結構的類是 `ConcurrentSkipListMap`。

## 參考

- 《實戰 Java 高併發程序設計》
- <https://javadoop.com/post/java-concurrent-queue>
- <https://juejin.im/post/5aeebd02518825672f19c546>

<!-- @include: @article-footer.snippet.md -->

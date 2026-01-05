---
title: LinkedHashMap 源碼分析
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: LinkedHashMap,插入順序,訪問順序,雙向鏈表,LRU,迭代有序,HashMap 擴展,遍歷效率
  - - meta
    - name: description
      content: 解析 LinkedHashMap 在 HashMap 基礎上維護雙向鏈表以實現插入/訪問有序的機制，及其在 LRU 緩存等場景的應用。
---

## LinkedHashMap 簡介

`LinkedHashMap` 是 Java 提供的一個集合類，它繼承自 `HashMap`，並在 `HashMap` 基礎上維護一條雙向鏈表，使得具備如下特性:

1. 支持遍歷時會按照插入順序有序進行迭代。
2. 支持按照元素訪問順序排序,適用於封裝 LRU 緩存工具。
3. 因爲內部使用雙向鏈表維護各個節點，所以遍歷時的效率和元素個數成正比，相較於和容量成正比的 HashMap 來說，迭代效率會高很多。

`LinkedHashMap` 邏輯結構如下圖所示，它是在 `HashMap` 基礎上在各個節點之間維護一條雙向鏈表，使得原本散列在不同 bucket 上的節點、鏈表、紅黑樹有序關聯起來。

![LinkedHashMap 邏輯結構](https://oss.javaguide.cn/github/javaguide/java/collection/linkhashmap-structure-overview.png)

## LinkedHashMap 使用示例

### 插入順序遍歷

如下所示，我們按照順序往 `LinkedHashMap` 添加元素然後進行遍歷。

```java
HashMap < String, String > map = new LinkedHashMap < > ();
map.put("a", "2");
map.put("g", "3");
map.put("r", "1");
map.put("e", "23");

for (Map.Entry < String, String > entry: map.entrySet()) {
    System.out.println(entry.getKey() + ":" + entry.getValue());
}
```

輸出：

```java
a:2
g:3
r:1
e:23
```

可以看出，`LinkedHashMap` 的迭代順序是和插入順序一致的,這一點是 `HashMap` 所不具備的。

### 訪問順序遍歷

`LinkedHashMap` 定義了排序模式 `accessOrder`(boolean 類型，默認爲 false)，訪問順序則爲 true，插入順序則爲 false。

爲了實現訪問順序遍歷，我們可以使用傳入 `accessOrder` 屬性的 `LinkedHashMap` 構造方法，並將 `accessOrder` 設置爲 true，表示其具備訪問有序性。

```java
LinkedHashMap<Integer, String> map = new LinkedHashMap<>(16, 0.75f, true);
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");
map.put(4, "four");
map.put(5, "five");
//訪問元素2,該元素會被移動至鏈表末端
map.get(2);
//訪問元素3,該元素會被移動至鏈表末端
map.get(3);
for (Map.Entry<Integer, String> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " : " + entry.getValue());
}
```

輸出：

```java
1 : one
4 : four
5 : five
2 : two
3 : three
```

可以看出，`LinkedHashMap` 的迭代順序是和訪問順序一致的。

### LRU 緩存

從上一個我們可以瞭解到通過 `LinkedHashMap` 我們可以封裝一個簡易版的 LRU（**L**east **R**ecently **U**sed，最近最少使用） 緩存，確保當存放的元素超過容器容量時，將最近最少訪問的元素移除。

![](https://oss.javaguide.cn/github/javaguide/java/collection/lru-cache.png)

具體實現思路如下：

- 繼承 `LinkedHashMap`;
- 構造方法中指定 `accessOrder` 爲 true ，這樣在訪問元素時就會把該元素移動到鏈表尾部，鏈表首元素就是最近最少被訪問的元素；
- 重寫`removeEldestEntry` 方法，該方法會返回一個 boolean 值，告知 `LinkedHashMap` 是否需要移除鏈表首元素（緩存容量有限）。

```java
public class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LRUCache(int capacity) {
        super(capacity, 0.75f, true);
        this.capacity = capacity;
    }

    /**
     * 判斷size超過容量時返回true，告知LinkedHashMap移除最老的緩存項(即鏈表的第一個元素)
     */
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

測試代碼如下，筆者初始化緩存容量爲 3，然後按照次序先後添加 4 個元素。

```java
LRUCache<Integer, String> cache = new LRUCache<>(3);
cache.put(1, "one");
cache.put(2, "two");
cache.put(3, "three");
cache.put(4, "four");
cache.put(5, "five");
for (int i = 1; i <= 5; i++) {
    System.out.println(cache.get(i));
}
```

輸出：

```java
null
null
three
four
five
```

從輸出結果來看，由於緩存容量爲 3 ，因此，添加第 4 個元素時，第 1 個元素會被刪除。添加第 5 個元素時，第 2 個元素會被刪除。

## LinkedHashMap 源碼解析

### Node 的設計

在正式討論 `LinkedHashMap` 前，我們先來聊聊 `LinkedHashMap` 節點 `Entry` 的設計,我們都知道 `HashMap` 的 bucket 上的因爲衝突轉爲鏈表的節點會在符合以下兩個條件時會將鏈表轉爲紅黑樹:

1. ~~鏈表上的節點個數達到樹化的閾值 7，即`TREEIFY_THRESHOLD - 1`。~~
2. bucket 的容量達到最小的樹化容量即`MIN_TREEIFY_CAPACITY`。

> **🐛 修正（參見：[issue#2147](https://github.com/Snailclimb/JavaGuide/issues/2147)）**：
>
> 鏈表上的節點個數達到樹化的閾值是 8 而非 7。因爲源碼的判斷是從鏈表初始元素開始遍歷，下標是從 0 開始的，所以判斷條件設置爲 8-1=7，其實是迭代到尾部元素時再判斷整個鏈表長度大於等於 8 才進行樹化操作。
>
> ![](https://oss.javaguide.cn/github/javaguide/java/jvm/LinkedHashMap-putval-TREEIFY.png)

而 `LinkedHashMap` 是在 `HashMap` 的基礎上爲 bucket 上的每一個節點建立一條雙向鏈表，這就使得轉爲紅黑樹的樹節點也需要具備雙向鏈表節點的特性，即每一個樹節點都需要擁有兩個引用存儲前驅節點和後繼節點的地址,所以對於樹節點類 `TreeNode` 的設計就是一個比較棘手的問題。

對此我們不妨來看看兩者之間節點類的類圖，可以看到:

1. `LinkedHashMap` 的節點內部類 `Entry` 基於 `HashMap` 的基礎上，增加 `before` 和 `after` 指針使節點具備雙向鏈表的特性。
2. `HashMap` 的樹節點 `TreeNode` 繼承了具備雙向鏈表特性的 `LinkedHashMap` 的 `Entry`。

![LinkedHashMap 和 HashMap 之間的關係](https://oss.javaguide.cn/github/javaguide/java/collection/map-hashmap-linkedhashmap.png)

很多讀者此時就會有這樣一個疑問，爲什麼 `HashMap` 的樹節點 `TreeNode` 要通過 `LinkedHashMap` 獲取雙向鏈表的特性呢?爲什麼不直接在 `Node` 上實現前驅和後繼指針呢?

先來回答第一個問題，我們都知道 `LinkedHashMap` 是在 `HashMap` 基礎上對節點增加雙向指針實現雙向鏈表的特性,所以 `LinkedHashMap` 內部鏈表轉紅黑樹時，對應的節點會轉爲樹節點 `TreeNode`,爲了保證使用 `LinkedHashMap` 時樹節點具備雙向鏈表的特性，所以樹節點 `TreeNode` 需要繼承 `LinkedHashMap` 的 `Entry`。

再來說說第二個問題，我們直接在 `HashMap` 的節點 `Node` 上直接實現前驅和後繼指針,然後 `TreeNode` 直接繼承 `Node` 獲取雙向鏈表的特性爲什麼不行呢？其實這樣做也是可以的。只不過這種做法會使得使用 `HashMap` 時存儲鍵值對的節點類 `Node` 多了兩個沒有必要的引用，佔用沒必要的內存空間。

所以，爲了保證 `HashMap` 底層的節點類 `Node` 沒有多餘的引用，又要保證 `LinkedHashMap` 的節點類 `Entry` 擁有存儲鏈表的引用，設計者就讓 `LinkedHashMap` 的節點 `Entry` 去繼承 Node 並增加存儲前驅後繼節點的引用 `before`、`after`，讓需要用到鏈表特性的節點去實現需要的邏輯。然後樹節點 `TreeNode` 再通過繼承 `Entry` 獲取 `before`、`after` 兩個指針。

```java
static class Entry<K,V> extends HashMap.Node<K,V> {
        Entry<K,V> before, after;
        Entry(int hash, K key, V value, Node<K,V> next) {
            super(hash, key, value, next);
        }
    }
```

但是這樣做，不也使得使用 `HashMap` 時的 `TreeNode` 多了兩個沒有必要的引用嗎?這不也是一種空間的浪費嗎？

```java
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
  //略

}
```

對於這個問題,引用作者的一段註釋，作者們認爲在良好的 `hashCode` 算法時，`HashMap` 轉紅黑樹的概率不大。就算轉爲紅黑樹變爲樹節點，也可能會因爲移除或者擴容將 `TreeNode` 變爲 `Node`，所以 `TreeNode` 的使用概率不算很大，對於這一點資源空間的浪費是可以接受的。

```bash
Because TreeNodes are about twice the size of regular nodes, we
use them only when bins contain enough nodes to warrant use
(see TREEIFY_THRESHOLD). And when they become too small (due to
removal or resizing) they are converted back to plain bins.  In
usages with well-distributed user hashCodes, tree bins are
rarely used.  Ideally, under random hashCodes, the frequency of
nodes in bins follows a Poisson distribution
```

### 構造方法

`LinkedHashMap` 構造方法有 4 個實現也比較簡單，直接調用父類即 `HashMap` 的構造方法完成初始化。

```java
public LinkedHashMap() {
    super();
    accessOrder = false;
}

public LinkedHashMap(int initialCapacity) {
    super(initialCapacity);
    accessOrder = false;
}

public LinkedHashMap(int initialCapacity, float loadFactor) {
    super(initialCapacity, loadFactor);
    accessOrder = false;
}

public LinkedHashMap(int initialCapacity,
    float loadFactor,
    boolean accessOrder) {
    super(initialCapacity, loadFactor);
    this.accessOrder = accessOrder;
}
```

我們上面也提到了，默認情況下 `accessOrder` 爲 false，如果我們要讓 `LinkedHashMap` 實現鍵值對按照訪問順序排序(即將最近未訪問的元素排在鏈表首部、最近訪問的元素移動到鏈表尾部)，需要調用第 4 個構造方法將 `accessOrder` 設置爲 true。

### get 方法

`get` 方法是 `LinkedHashMap` 增刪改查操作中唯一一個重寫的方法， `accessOrder` 爲 true 的情況下， 它會在元素查詢完成之後，將當前訪問的元素移到鏈表的末尾。

```java
public V get(Object key) {
     Node < K, V > e;
     //獲取key的鍵值對,若爲空直接返回
     if ((e = getNode(hash(key), key)) == null)
         return null;
     //若accessOrder爲true，則調用afterNodeAccess將當前元素移到鏈表末尾
     if (accessOrder)
         afterNodeAccess(e);
     //返回鍵值對的值
     return e.value;
 }
```

從源碼可以看出，`get` 的執行步驟非常簡單:

1. 調用父類即 `HashMap` 的 `getNode` 獲取鍵值對，若爲空則直接返回。
2. 判斷 `accessOrder` 是否爲 true，若爲 true 則說明需要保證 `LinkedHashMap` 的鏈表訪問有序性，執行步驟 3。
3. 調用 `LinkedHashMap` 重寫的 `afterNodeAccess` 將當前元素添加到鏈表末尾。

關鍵點在於 `afterNodeAccess` 方法的實現，這個方法負責將元素移動到鏈表末尾。

```java
void afterNodeAccess(Node < K, V > e) { // move node to last
    LinkedHashMap.Entry < K, V > last;
    //如果accessOrder 且當前節點不爲鏈表尾節點
    if (accessOrder && (last = tail) != e) {

        //獲取當前節點、以及前驅節點和後繼節點
        LinkedHashMap.Entry < K, V > p =
            (LinkedHashMap.Entry < K, V > ) e, b = p.before, a = p.after;

        //將當前節點的後繼節點指針指向空，使其和後繼節點斷開聯繫
        p.after = null;

        //如果前驅節點爲空，則說明當前節點是鏈表的首節點，故將後繼節點設置爲首節點
        if (b == null)
            head = a;
        else
            //如果前驅節點不爲空，則讓前驅節點指向後繼節點
            b.after = a;

        //如果後繼節點不爲空，則讓後繼節點指向前驅節點
        if (a != null)
            a.before = b;
        else
            //如果後繼節點爲空，則說明當前節點在鏈表最末尾，直接讓last 指向前驅節點,這個 else其實 沒有意義，因爲最開頭if已經確保了p不是尾結點了，自然after不會是null
            last = b;

        //如果last爲空，則說明當前鏈表只有一個節點p，則將head指向p
        if (last == null)
            head = p;
        else {
            //反之讓p的前驅指針指向尾節點，再讓尾節點的前驅指針指向p
            p.before = last;
            last.after = p;
        }
        //tail指向p，自此將節點p移動到鏈表末尾
        tail = p;

        ++modCount;
    }
}
```

從源碼可以看出， `afterNodeAccess` 方法完成了下面這些操作:

1. 如果 `accessOrder` 爲 true 且鏈表尾部不爲當前節點 p，我們則需要將當前節點移到鏈表尾部。
2. 獲取當前節點 p、以及它的前驅節點 b 和後繼節點 a。
3. 將當前節點 p 的後繼指針設置爲 null，使其和後繼節點 p 斷開聯繫。
4. 嘗試將前驅節點指向後繼節點，若前驅節點爲空，則說明當前節點 p 就是鏈表首節點，故直接將後繼節點 a 設置爲首節點，隨後我們再將 p 追加到 a 的末尾。
5. 再嘗試讓後繼節點 a 指向前驅節點 b。
6. 上述操作讓前驅節點和後繼節點完成關聯，並將當前節點 p 獨立出來，這一步則是將當前節點 p 追加到鏈表末端，如果鏈表末端爲空，則說明當前鏈表只有一個節點 p，所以直接讓 head 指向 p 即可。
7. 上述操作已經將 p 成功到達鏈表末端，最後我們將 tail 指針即指向鏈表末端的指針指向 p 即可。

可以結合這張圖理解，展示了 key 爲 13 的元素被移動到了鏈表尾部。

![LinkedHashMap 移動元素 13 到鏈表尾部](https://oss.javaguide.cn/github/javaguide/java/collection/linkedhashmap-get.png)

看不太懂也沒關係，知道這個方法的作用就夠了，後續有時間再慢慢消化。

### remove 方法後置操作——afterNodeRemoval

`LinkedHashMap` 並沒有對 `remove` 方法進行重寫，而是直接繼承 `HashMap` 的 `remove` 方法，爲了保證鍵值對移除後雙向鏈表中的節點也會同步被移除，`LinkedHashMap` 重寫了 `HashMap` 的空實現方法 `afterNodeRemoval`。

```java
final Node<K,V> removeNode(int hash, Object key, Object value,
                               boolean matchValue, boolean movable) {
        //略
            if (node != null && (!matchValue || (v = node.value) == value ||
                                 (value != null && value.equals(v)))) {
                if (node instanceof TreeNode)
                    ((TreeNode<K,V>)node).removeTreeNode(this, tab, movable);
                else if (node == p)
                    tab[index] = node.next;
                else
                    p.next = node.next;
                ++modCount;
                --size;
                //HashMap的removeNode完成元素移除後會調用afterNodeRemoval進行移除後置操作
                afterNodeRemoval(node);
                return node;
            }
        }
        return null;
    }
//空實現
void afterNodeRemoval(Node<K,V> p) { }
```

我們可以看到從 `HashMap` 繼承來的 `remove` 方法內部調用的 `removeNode` 方法將節點從 bucket 刪除後，調用了 `afterNodeRemoval`。

```java
void afterNodeRemoval(Node<K,V> e) { // unlink

    //獲取當前節點p、以及e的前驅節點b和後繼節點a
        LinkedHashMap.Entry<K,V> p =
            (LinkedHashMap.Entry<K,V>)e, b = p.before, a = p.after;
    //將p的前驅和後繼指針都設置爲null，使其和前驅、後繼節點斷開聯繫
        p.before = p.after = null;

    //如果前驅節點爲空，則說明當前節點p是鏈表首節點，讓head指針指向後繼節點a即可
        if (b == null)
            head = a;
        else
        //如果前驅節點b不爲空，則讓b直接指向後繼節點a
            b.after = a;

    //如果後繼節點爲空，則說明當前節點p在鏈表末端，所以直接讓tail指針指向前驅節點a即可
        if (a == null)
            tail = b;
        else
        //反之後繼節點的前驅指針直接指向前驅節點
            a.before = b;
    }
```

從源碼可以看出， `afterNodeRemoval` 方法的整體操作就是讓當前節點 p 和前驅節點、後繼節點斷開聯繫，等待 gc 回收，整體步驟爲:

1. 獲取當前節點 p、以及 p 的前驅節點 b 和後繼節點 a。
2. 讓當前節點 p 和其前驅、後繼節點斷開聯繫。
3. 嘗試讓前驅節點 b 指向後繼節點 a，若 b 爲空則說明當前節點 p 在鏈表首部，我們直接將 head 指向後繼節點 a 即可。
4. 嘗試讓後繼節點 a 指向前驅節點 b，若 a 爲空則說明當前節點 p 在鏈表末端，所以直接讓 tail 指針指向前驅節點 b 即可。

可以結合這張圖理解，展示了 key 爲 13 的元素被刪除，也就是從鏈表中移除了這個元素。

![LinkedHashMap 刪除元素 13](https://oss.javaguide.cn/github/javaguide/java/collection/linkedhashmap-remove.png)

看不太懂也沒關係，知道這個方法的作用就夠了，後續有時間再慢慢消化。

### put 方法後置操作——afterNodeInsertion

同樣的 `LinkedHashMap` 並沒有實現插入方法，而是直接繼承 `HashMap` 的所有插入方法交由用戶使用，但爲了維護雙向鏈表訪問的有序性，它做了這樣兩件事:

1. 重寫 `afterNodeAccess`(上文提到過),如果當前被插入的 key 已存在與 `map` 中，因爲 `LinkedHashMap` 的插入操作會將新節點追加至鏈表末尾，所以對於存在的 key 則調用 `afterNodeAccess` 將其放到鏈表末端。
2. 重寫了 `HashMap` 的 `afterNodeInsertion` 方法，當 `removeEldestEntry` 返回 true 時，會將鏈表首節點移除。

這一點我們可以在 `HashMap` 的插入操作核心方法 `putVal` 中看到。

```java
final V putVal(int hash, K key, V value, boolean onlyIfAbsent,
                   boolean evict) {
          //略
            if (e != null) { // existing mapping for key
                V oldValue = e.value;
                if (!onlyIfAbsent || oldValue == null)
                    e.value = value;
                 //如果當前的key在map中存在，則調用afterNodeAccess
                afterNodeAccess(e);
                return oldValue;
            }
        }
        ++modCount;
        if (++size > threshold)
            resize();
         //調用插入後置方法，該方法被LinkedHashMap重寫
        afterNodeInsertion(evict);
        return null;
    }
```

上述步驟的源碼上文已經解釋過了，所以這裏我們着重瞭解一下 `afterNodeInsertion` 的工作流程，假設我們的重寫了 `removeEldestEntry`，當鏈表 `size` 超過 `capacity` 時，就返回 true。

```java
/**
 * 判斷size超過容量時返回true，告知LinkedHashMap移除最老的緩存項(即鏈表的第一個元素)
 */
protected boolean removeEldestEntry(Map.Entry < K, V > eldest) {
    return size() > capacity;
}
```

以下圖爲例，假設筆者最後新插入了一個不存在的節點 19,假設 `capacity` 爲 4，所以 `removeEldestEntry` 返回 true，我們要將鏈表首節點移除。

![LinkedHashMap 中插入新元素 19](https://oss.javaguide.cn/github/javaguide/java/collection/linkedhashmap-after-insert-1.png)

移除的步驟很簡單，查看鏈表首節點是否存在，若存在則斷開首節點和後繼節點的關係，並讓首節點指針指向下一節點，所以 head 指針指向了 12，節點 10 成爲沒有任何引用指向的空對象，等待 GC。

![LinkedHashMap 中插入新元素 19](https://oss.javaguide.cn/github/javaguide/java/collection/linkedhashmap-after-insert-2.png)

```java
void afterNodeInsertion(boolean evict) { // possibly remove eldest
        LinkedHashMap.Entry<K,V> first;
        //如果evict爲true且隊首元素不爲空以及removeEldestEntry返回true，則說明我們需要最老的元素(即在鏈表首部的元素)移除。
        if (evict && (first = head) != null && removeEldestEntry(first)) {
          //獲取鏈表首部的鍵值對的key
            K key = first.key;
            //調用removeNode將元素從HashMap的bucket中移除，並和LinkedHashMap的雙向鏈表斷開，等待gc回收
            removeNode(hash(key), key, null, false, true);
        }
    }
```

從源碼可以看出， `afterNodeInsertion` 方法完成了下面這些操作:

1. 判斷 `eldest` 是否爲 true，只有爲 true 才能說明可能需要將最年長的鍵值對(即鏈表首部的元素)進行移除，具體是否具體要進行移除，還得確定鏈表是否爲空`((first = head) != null)`，以及 `removeEldestEntry` 方法是否返回 true，只有這兩個方法返回 true 才能確定當前鏈表不爲空，且鏈表需要進行移除操作了。
2. 獲取鏈表第一個元素的 key。
3. 調用 `HashMap` 的 `removeNode` 方法，該方法我們上文提到過，它會將節點從 `HashMap` 的 bucket 中移除，並且 `LinkedHashMap` 還重寫了 `removeNode` 中的 `afterNodeRemoval` 方法，所以這一步將通過調用 `removeNode` 將元素從 `HashMap` 的 bucket 中移除，並和 `LinkedHashMap` 的雙向鏈表斷開，等待 gc 回收。

## LinkedHashMap 和 HashMap 遍歷性能比較

`LinkedHashMap` 維護了一個雙向鏈表來記錄數據插入的順序，因此在迭代遍歷生成的迭代器的時候，是按照雙向鏈表的路徑進行遍歷的。這一點相比於 `HashMap` 那種遍歷整個 bucket 的方式來說，高效許多。

這一點我們可以從兩者的迭代器中得以印證，先來看看 `HashMap` 的迭代器，可以看到 `HashMap` 迭代鍵值對時會用到一個 `nextNode` 方法，該方法會返回 next 指向的下一個元素，並會從 next 開始遍歷 bucket 找到下一個 bucket 中不爲空的元素 Node。

```java
 final class EntryIterator extends HashIterator
 implements Iterator < Map.Entry < K, V >> {
     public final Map.Entry < K,
     V > next() {
         return nextNode();
     }
 }

 //獲取下一個Node
 final Node < K, V > nextNode() {
     Node < K, V > [] t;
     //獲取下一個元素next
     Node < K, V > e = next;
     if (modCount != expectedModCount)
         throw new ConcurrentModificationException();
     if (e == null)
         throw new NoSuchElementException();
     //將next指向bucket中下一個不爲空的Node
     if ((next = (current = e).next) == null && (t = table) != null) {
         do {} while (index < t.length && (next = t[index++]) == null);
     }
     return e;
 }
```

相比之下 `LinkedHashMap` 的迭代器則是直接使用通過 `after` 指針快速定位到當前節點的後繼節點，簡潔高效許多。

```java
 final class LinkedEntryIterator extends LinkedHashIterator
 implements Iterator < Map.Entry < K, V >> {
     public final Map.Entry < K,
     V > next() {
         return nextNode();
     }
 }
 //獲取下一個Node
 final LinkedHashMap.Entry < K, V > nextNode() {
     //獲取下一個節點next
     LinkedHashMap.Entry < K, V > e = next;
     if (modCount != expectedModCount)
         throw new ConcurrentModificationException();
     if (e == null)
         throw new NoSuchElementException();
     //current 指針指向當前節點
     current = e;
     //next直接當前節點的after指針快速定位到下一個節點
     next = e.after;
     return e;
 }
```

爲了驗證筆者所說的觀點，筆者對這兩個容器進行了壓測，測試插入 1000w 和迭代 1000w 條數據的耗時，代碼如下:

```java
int count = 1000_0000;
Map<Integer, Integer> hashMap = new HashMap<>();
Map<Integer, Integer> linkedHashMap = new LinkedHashMap<>();

long start, end;

start = System.currentTimeMillis();
for (int i = 0; i < count; i++) {
    hashMap.put(ThreadLocalRandom.current().nextInt(1, count), ThreadLocalRandom.current().nextInt(0, count));
}
end = System.currentTimeMillis();
System.out.println("map time putVal: " + (end - start));

start = System.currentTimeMillis();
for (int i = 0; i < count; i++) {
    linkedHashMap.put(ThreadLocalRandom.current().nextInt(1, count), ThreadLocalRandom.current().nextInt(0, count));
}
end = System.currentTimeMillis();
System.out.println("linkedHashMap putVal time: " + (end - start));

start = System.currentTimeMillis();
long num = 0;
for (Integer v : hashMap.values()) {
    num = num + v;
}
end = System.currentTimeMillis();
System.out.println("map get time: " + (end - start));

start = System.currentTimeMillis();
for (Integer v : linkedHashMap.values()) {
    num = num + v;
}
end = System.currentTimeMillis();
System.out.println("linkedHashMap get time: " + (end - start));
System.out.println(num);
```

從輸出結果來看，因爲 `LinkedHashMap` 需要維護雙向鏈表的緣故，插入元素相較於 `HashMap` 會更耗時，但是有了雙向鏈表明確的前後節點關係，迭代效率相對於前者高效了許多。不過，總體來說卻別不大，畢竟數據量這麼龐大。

```bash
map time putVal: 5880
linkedHashMap putVal time: 7567
map get time: 143
linkedHashMap get time: 67
63208969074998
```

## LinkedHashMap 常見面試題

### 什麼是 LinkedHashMap？

`LinkedHashMap` 是 Java 集合框架中 `HashMap` 的一個子類，它繼承了 `HashMap` 的所有屬性和方法，並且在 `HashMap` 的基礎重寫了 `afterNodeRemoval`、`afterNodeInsertion`、`afterNodeAccess` 方法。使之擁有順序插入和訪問有序的特性。

### LinkedHashMap 如何按照插入順序迭代元素？

`LinkedHashMap` 按照插入順序迭代元素是它的默認行爲。`LinkedHashMap` 內部維護了一個雙向鏈表，用於記錄元素的插入順序。因此，當使用迭代器迭代元素時，元素的順序與它們最初插入的順序相同。

### LinkedHashMap 如何按照訪問順序迭代元素？

`LinkedHashMap` 可以通過構造函數中的 `accessOrder` 參數指定按照訪問順序迭代元素。當 `accessOrder` 爲 true 時，每次訪問一個元素時，該元素會被移動到鏈表的末尾，因此下次訪問該元素時，它就會成爲鏈表中的最後一個元素，從而實現按照訪問順序迭代元素。

### LinkedHashMap 如何實現 LRU 緩存？

將 `accessOrder` 設置爲 true 並重寫 `removeEldestEntry` 方法當鏈表大小超過容量時返回 true，使得每次訪問一個元素時，該元素會被移動到鏈表的末尾。一旦插入操作讓 `removeEldestEntry` 返回 true 時，視爲緩存已滿，`LinkedHashMap` 就會將鏈表首元素移除，由此我們就能實現一個 LRU 緩存。

### LinkedHashMap 和 HashMap 有什麼區別？

`LinkedHashMap` 和 `HashMap` 都是 Java 集合框架中的 Map 接口的實現類。它們的最大區別在於迭代元素的順序。`HashMap` 迭代元素的順序是不確定的，而 `LinkedHashMap` 提供了按照插入順序或訪問順序迭代元素的功能。此外，`LinkedHashMap` 內部維護了一個雙向鏈表，用於記錄元素的插入順序或訪問順序，而 `HashMap` 則沒有這個鏈表。因此，`LinkedHashMap` 的插入性能可能會比 `HashMap` 略低，但它提供了更多的功能並且迭代效率相較於 `HashMap` 更加高效。

## 參考文獻

- LinkedHashMap 源碼詳細分析（JDK1.8）:<https://www.imooc.com/article/22931>
- HashMap 與 LinkedHashMap:<https://www.cnblogs.com/Spground/p/8536148.html>
- 源於 LinkedHashMap 源碼: <https://leetcode.cn/problems/lru-cache/solution/yuan-yu-linkedhashmapyuan-ma-by-jeromememory/>
<!-- @include: @article-footer.snippet.md -->

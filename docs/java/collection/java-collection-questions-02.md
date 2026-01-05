---
title: Java集合常見面試題總結(下)
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: HashMap,ConcurrentHashMap,Hashtable,List,Set
  - - meta
    - name: description
      content: Java集合常見知識點和麪試題總結，希望對你有幫助！
---

<!-- @include: @article-header.snippet.md -->

## Map（重要）

### ⭐️HashMap 和 Hashtable 的區別

- **線程是否安全：** `HashMap` 是非線程安全的，`Hashtable` 是線程安全的,因爲 `Hashtable` 內部的方法基本都經過`synchronized` 修飾。（如果你要保證線程安全的話就使用 `ConcurrentHashMap` 吧！）；
- **效率：** 因爲線程安全的問題，`HashMap` 要比 `Hashtable` 效率高一點。另外，`Hashtable` 基本被淘汰，不要在代碼中使用它；
- **對 Null key 和 Null value 的支持：** `HashMap` 可以存儲 null 的 key 和 value，但 null 作爲鍵只能有一個，null 作爲值可以有多個；Hashtable 不允許有 null 鍵和 null 值，否則會拋出 `NullPointerException`。
- **初始容量大小和每次擴充容量大小的不同：** ① 創建時如果不指定容量初始值，`Hashtable` 默認的初始大小爲 11，之後每次擴充，容量變爲原來的 2n+1。`HashMap` 默認的初始化大小爲 16。之後每次擴充，容量變爲原來的 2 倍。② 創建時如果給定了容量初始值，那麼 `Hashtable` 會直接使用你給定的大小，而 `HashMap` 會將其擴充爲 2 的冪次方大小（`HashMap` 中的`tableSizeFor()`方法保證，下面給出了源代碼）。也就是說 `HashMap` 總是使用 2 的冪作爲哈希表的大小,後面會介紹到爲什麼是 2 的冪次方。
- **底層數據結構：** JDK1.8 以後的 `HashMap` 在解決哈希衝突時有了較大的變化，當鏈表長度大於閾值（默認爲 8）時，將鏈表轉化爲紅黑樹（將鏈表轉換成紅黑樹前會判斷，如果當前數組的長度小於 64，那麼會選擇先進行數組擴容，而不是轉換爲紅黑樹），以減少搜索時間（後文中我會結合源碼對這一過程進行分析）。`Hashtable` 沒有這樣的機制。
- **哈希函數的實現**：`HashMap` 對哈希值進行了高位和低位的混合擾動處理以減少衝突，而 `Hashtable` 直接使用鍵的 `hashCode()` 值。

**`HashMap` 中帶有初始容量的構造函數：**

```java
    public HashMap(int initialCapacity, float loadFactor) {
        if (initialCapacity < 0)
            throw new IllegalArgumentException("Illegal initial capacity: " +
                                               initialCapacity);
        if (initialCapacity > MAXIMUM_CAPACITY)
            initialCapacity = MAXIMUM_CAPACITY;
        if (loadFactor <= 0 || Float.isNaN(loadFactor))
            throw new IllegalArgumentException("Illegal load factor: " +
                                               loadFactor);
        this.loadFactor = loadFactor;
        this.threshold = tableSizeFor(initialCapacity);
    }
     public HashMap(int initialCapacity) {
        this(initialCapacity, DEFAULT_LOAD_FACTOR);
    }
```

下面這個方法保證了 `HashMap` 總是使用 2 的冪作爲哈希表的大小。

```java
/**
 * Returns a power of two size for the given target capacity.
 */
static final int tableSizeFor(int cap) {
    int n = cap - 1;
    n |= n >>> 1;
    n |= n >>> 2;
    n |= n >>> 4;
    n |= n >>> 8;
    n |= n >>> 16;
    return (n < 0) ? 1 : (n >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : n + 1;
}
```

### HashMap 和 HashSet 區別

如果你看過 `HashSet` 源碼的話就應該知道：`HashSet` 底層就是基於 `HashMap` 實現的。（`HashSet` 的源碼非常非常少，因爲除了 `clone()`、`writeObject()`、`readObject()`是 `HashSet` 自己不得不實現之外，其他方法都是直接調用 `HashMap` 中的方法。

|               `HashMap`                |                                                        `HashSet`                                                         |
| :------------------------------------: | :----------------------------------------------------------------------------------------------------------------------: |
|           實現了 `Map` 接口            |                                                     實現 `Set` 接口                                                      |
|               存儲鍵值對               |                                                        僅存儲對象                                                        |
|     調用 `put()`向 map 中添加元素      |                                           調用 `add()`方法向 `Set` 中添加元素                                            |
| `HashMap` 使用鍵（Key）計算 `hashcode` | `HashSet` 使用成員對象來計算 `hashcode` 值，對於兩個對象來說 `hashcode` 可能相同，所以`equals()`方法用來判斷對象的相等性 |

### ⭐️HashMap 和 TreeMap 區別

`TreeMap` 和`HashMap` 都繼承自`AbstractMap` ，但是需要注意的是`TreeMap`它還實現了`NavigableMap`接口和`SortedMap` 接口。

![TreeMap 繼承關係圖](https://oss.javaguide.cn/github/javaguide/java/collection/treemap_hierarchy.png)

實現 `NavigableMap` 接口讓 `TreeMap` 有了對集合內元素的搜索的能力。

`NavigableMap` 接口提供了豐富的方法來探索和操作鍵值對:

1. **定向搜索**: `ceilingEntry()`, `floorEntry()`, `higherEntry()`和 `lowerEntry()` 等方法可以用於定位大於等於、小於等於、嚴格大於、嚴格小於給定鍵的最接近的鍵值對。
2. **子集操作**: `subMap()`, `headMap()`和 `tailMap()` 方法可以高效地創建原集合的子集視圖，而無需複製整個集合。
3. **逆序視圖**:`descendingMap()` 方法返回一個逆序的 `NavigableMap` 視圖，使得可以反向迭代整個 `TreeMap`。
4. **邊界操作**: `firstEntry()`, `lastEntry()`, `pollFirstEntry()`和 `pollLastEntry()` 等方法可以方便地訪問和移除元素。

這些方法都是基於紅黑樹數據結構的屬性實現的，紅黑樹保持平衡狀態，從而保證了搜索操作的時間複雜度爲 O(log n)，這讓 `TreeMap` 成爲了處理有序集合搜索問題的強大工具。

實現`SortedMap`接口讓 `TreeMap` 有了對集合中的元素根據鍵排序的能力。默認是按 key 的升序排序，不過我們也可以指定排序的比較器。示例代碼如下：

```java
/**
 * @author shuang.kou
 * @createTime 2020年06月15日 17:02:00
 */
public class Person {
    private Integer age;

    public Person(Integer age) {
        this.age = age;
    }

    public Integer getAge() {
        return age;
    }


    public static void main(String[] args) {
        TreeMap<Person, String> treeMap = new TreeMap<>(new Comparator<Person>() {
            @Override
            public int compare(Person person1, Person person2) {
                int num = person1.getAge() - person2.getAge();
                return Integer.compare(num, 0);
            }
        });
        treeMap.put(new Person(3), "person1");
        treeMap.put(new Person(18), "person2");
        treeMap.put(new Person(35), "person3");
        treeMap.put(new Person(16), "person4");
        treeMap.entrySet().stream().forEach(personStringEntry -> {
            System.out.println(personStringEntry.getValue());
        });
    }
}
```

輸出:

```plain
person1
person4
person2
person3
```

可以看出，`TreeMap` 中的元素已經是按照 `Person` 的 age 字段的升序來排列了。

上面，我們是通過傳入匿名內部類的方式實現的，你可以將代碼替換成 Lambda 表達式實現的方式：

```java
TreeMap<Person, String> treeMap = new TreeMap<>((person1, person2) -> {
  int num = person1.getAge() - person2.getAge();
  return Integer.compare(num, 0);
});
```

**綜上，相比於`HashMap`來說， `TreeMap` 主要多了對集合中的元素根據鍵排序的能力以及對集合內元素的搜索的能力。**

### HashSet 如何檢查重複?

以下內容摘自我的 Java 啓蒙書《Head first java》第二版：

> 當你把對象加入`HashSet`時，`HashSet` 會先計算對象的`hashcode`值來判斷對象加入的位置，同時也會與其他加入的對象的 `hashcode` 值作比較，如果沒有相符的 `hashcode`，`HashSet` 會假設對象沒有重複出現。但是如果發現有相同 `hashcode` 值的對象，這時會調用`equals()`方法來檢查 `hashcode` 相等的對象是否真的相同。如果兩者相同，`HashSet` 就不會讓加入操作成功。

在 JDK1.8 中，`HashSet`的`add()`方法只是簡單的調用了`HashMap`的`put()`方法，並且判斷了一下返回值以確保是否有重複元素。直接看一下`HashSet`中的源碼：

```java
// Returns: true if this set did not already contain the specified element
// 返回值：當 set 中沒有包含 add 的元素時返回真
public boolean add(E e) {
        return map.put(e, PRESENT)==null;
}
```

而在`HashMap`的`putVal()`方法中也能看到如下說明：

```java
// Returns : previous value, or null if none
// 返回值：如果插入位置沒有元素返回null，否則返回上一個元素
final V putVal(int hash, K key, V value, boolean onlyIfAbsent,
                   boolean evict) {
...
}
```

也就是說，在 JDK1.8 中，實際上無論`HashSet`中是否已經存在了某元素，`HashSet`都會直接插入，只是會在`add()`方法的返回值處告訴我們插入前是否存在相同元素。

### ⭐️HashMap 的底層實現

#### JDK1.8 之前

JDK1.8 之前 `HashMap` 底層是 **數組和鏈表** 結合在一起使用也就是 **鏈表散列**。HashMap 通過 key 的 `hashcode` 經過擾動函數處理過後得到 hash 值，然後通過 `(n - 1) & hash` 判斷當前元素存放的位置（這裏的 n 指的是數組的長度），如果當前位置存在元素的話，就判斷該元素與要存入的元素的 hash 值以及 key 是否相同，如果相同的話，直接覆蓋，不相同就通過拉鍊法解決衝突。

`HashMap` 中的擾動函數（`hash` 方法）是用來優化哈希值的分佈。通過對原始的 `hashCode()` 進行額外處理，擾動函數可以減小由於糟糕的 `hashCode()` 實現導致的碰撞，從而提高數據的分佈均勻性。

**JDK 1.8 HashMap 的 hash 方法源碼:**

JDK 1.8 的 hash 方法 相比於 JDK 1.7 hash 方法更加簡化，但是原理不變。

```java
    static final int hash(Object key) {
      int h;
      // key.hashCode()：返回散列值也就是hashcode
      // ^：按位異或
      // >>>:無符號右移，忽略符號位，空位都以0補齊
      return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
  }
```

對比一下 JDK1.7 的 HashMap 的 hash 方法源碼.

```java
static int hash(int h) {
    // This function ensures that hashCodes that differ only by
    // constant multiples at each bit position have a bounded
    // number of collisions (approximately 8 at default load factor).

    h ^= (h >>> 20) ^ (h >>> 12);
    return h ^ (h >>> 7) ^ (h >>> 4);
}
```

相比於 JDK1.8 的 hash 方法 ，JDK 1.7 的 hash 方法的性能會稍差一點點，因爲畢竟擾動了 4 次。

所謂 **“拉鍊法”** 就是：將鏈表和數組相結合。也就是說創建一個鏈表數組，數組中每一格就是一個鏈表。若遇到哈希衝突，則將衝突的值加到鏈表中即可。

![jdk1.8 之前的內部結構-HashMap](https://oss.javaguide.cn/github/javaguide/java/collection/jdk1.7_hashmap.png)

#### JDK1.8 之後

相比於之前的版本， JDK1.8 之後在解決哈希衝突時有了較大的變化，當鏈表長度大於閾值（默認爲 8）（將鏈表轉換成紅黑樹前會判斷，如果當前數組的長度小於 64，那麼會選擇先進行數組擴容，而不是轉換爲紅黑樹）時，將鏈表轉化爲紅黑樹。

這樣做的目的是減少搜索時間：鏈表的查詢效率爲 O(n)（n 是鏈表的長度），紅黑樹是一種自平衡二叉搜索樹，其查詢效率爲 O(log n)。當鏈表較短時，O(n) 和 O(log n) 的性能差異不明顯。但當鏈表變長時，查詢性能會顯著下降。

![jdk1.8之後的內部結構-HashMap](https://oss.javaguide.cn/github/javaguide/java/collection/jdk1.8_hashmap.png)

**爲什麼優先擴容而非直接轉爲紅黑樹？**

數組擴容能減少哈希衝突的發生概率（即將元素重新分散到新的、更大的數組中），這在多數情況下比直接轉換爲紅黑樹更高效。

紅黑樹需要保持自平衡，維護成本較高。並且，過早引入紅黑樹反而會增加複雜度。

**爲什麼選擇閾值 8 和 64？**

1. 泊松分佈表明，鏈表長度達到 8 的概率極低（小於千萬分之一）。在絕大多數情況下，鏈表長度都不會超過 8。閾值設置爲 8，可以保證性能和空間效率的平衡。
2. 數組長度閾值 64 同樣是經過實踐驗證的經驗值。在小數組中擴容成本低，優先擴容可以避免過早引入紅黑樹。數組大小達到 64 時，衝突概率較高，此時紅黑樹的性能優勢開始顯現。

> TreeMap、TreeSet 以及 JDK1.8 之後的 HashMap 底層都用到了紅黑樹。紅黑樹就是爲了解決二叉查找樹的缺陷，因爲二叉查找樹在某些情況下會退化成一個線性結構。

我們來結合源碼分析一下 `HashMap` 鏈表到紅黑樹的轉換。

**1、 `putVal` 方法中執行鏈表轉紅黑樹的判斷邏輯。**

鏈表的長度大於 8 的時候，就執行 `treeifyBin` （轉換紅黑樹）的邏輯。

```java
// 遍歷鏈表
for (int binCount = 0; ; ++binCount) {
    // 遍歷到鏈表最後一個節點
    if ((e = p.next) == null) {
        p.next = newNode(hash, key, value, null);
        // 如果鏈表元素個數大於TREEIFY_THRESHOLD（8）
        if (binCount >= TREEIFY_THRESHOLD - 1) // -1 for 1st
            // 紅黑樹轉換（並不會直接轉換成紅黑樹）
            treeifyBin(tab, hash);
        break;
    }
    if (e.hash == hash &&
        ((k = e.key) == key || (key != null && key.equals(k))))
        break;
    p = e;
}
```

**2、`treeifyBin` 方法中判斷是否真的轉換爲紅黑樹。**

```java
final void treeifyBin(Node<K,V>[] tab, int hash) {
    int n, index; Node<K,V> e;
    // 判斷當前數組的長度是否小於 64
    if (tab == null || (n = tab.length) < MIN_TREEIFY_CAPACITY)
        // 如果當前數組的長度小於 64，那麼會選擇先進行數組擴容
        resize();
    else if ((e = tab[index = (n - 1) & hash]) != null) {
        // 否則纔將列表轉換爲紅黑樹

        TreeNode<K,V> hd = null, tl = null;
        do {
            TreeNode<K,V> p = replacementTreeNode(e, null);
            if (tl == null)
                hd = p;
            else {
                p.prev = tl;
                tl.next = p;
            }
            tl = p;
        } while ((e = e.next) != null);
        if ((tab[index] = hd) != null)
            hd.treeify(tab);
    }
}
```

將鏈表轉換成紅黑樹前會判斷，如果當前數組的長度小於 64，那麼會選擇先進行數組擴容，而不是轉換爲紅黑樹。

### ⭐️HashMap 的長度爲什麼是 2 的冪次方

爲了讓 `HashMap` 存取高效並減少碰撞，我們需要確保數據儘量均勻分佈。哈希值在 Java 中通常使用 `int` 表示，其範圍是 `-2147483648 ~ 2147483647`前後加起來大概 40 億的映射空間，只要哈希函數映射得比較均勻鬆散，一般應用是很難出現碰撞的。但是，問題是一個 40 億長度的數組，內存是放不下的。所以，這個散列值是不能直接拿來用的。用之前還要先做對數組的長度取模運算，得到的餘數才能用來要存放的位置也就是對應的數組下標。

**這個算法應該如何設計呢？**

我們首先可能會想到採用 % 取餘的操作來實現。但是，重點來了：“**取餘(%)操作中如果除數是 2 的冪次則等價於與其除數減一的與(&)操作**（也就是說 `hash%length==hash&(length-1)` 的前提是 length 是 2 的 n 次方）。” 並且，**採用二進制位操作 & 相對於 % 能夠提高運算效率**。

除了上面所說的位運算比取餘效率高之外，我覺得更重要的一個原因是：**長度是 2 的冪次方，可以讓 `HashMap` 在擴容的時候更均勻**。例如:

- length = 8 時，length - 1 = 7 的二進制位`0111`
- length = 16 時，length - 1 = 15 的二進制位`1111`

這時候原本存在 `HashMap` 中的元素計算新的數組位置時 `hash&(length-1)`，取決 hash 的第四個二進制位（從右數），會出現兩種情況：

1. 第四個二進制位爲 0，數組位置不變，也就是說當前元素在新數組和舊數組的位置相同。
2. 第四個二進制位爲 1，數組位置在新數組擴容之後的那一部分。

這裏列舉一個例子：

```plain
假設有一個元素的哈希值爲 10101100

舊數組元素位置計算：
hash        = 10101100
length - 1  = 00000111
& -----------------
index       = 00000100  (4)

新數組元素位置計算：
hash        = 10101100
length - 1  = 00001111
& -----------------
index       = 00001100  (12)

看第四位（從右數）：
1.高位爲 0：位置不變。
2.高位爲 1：移動到新位置（原索引位置+原容量）。
```

⚠️注意：這裏列舉的場景看的是第四個二進制位，更準確點來說看的是高位（從右數），例如 `length = 32` 時，`length - 1 = 31`，二進制爲 `11111`，這裏看的就是第五個二進制位。

也就是說擴容之後，在舊數組元素 hash 值比較均勻（至於 hash 值均不均勻，取決於前面講的對象的 `hashcode()` 方法和擾動函數）的情況下，新數組元素也會被分配的比較均勻，最好的情況是會有一半在新數組的前半部分，一半在新數組後半部分。

這樣也使得擴容機制變得簡單和高效，擴容後只需檢查哈希值高位的變化來決定元素的新位置，要麼位置不變（高位爲 0），要麼就是移動到新位置（高位爲 1，原索引位置+原容量）。

最後，簡單總結一下 `HashMap` 的長度是 2 的冪次方的原因：

1. 位運算效率更高：位運算(&)比取餘運算(%)更高效。當長度爲 2 的冪次方時，`hash % length` 等價於 `hash & (length - 1)`。
2. 可以更好地保證哈希值的均勻分佈：擴容之後，在舊數組元素 hash 值比較均勻的情況下，新數組元素也會被分配的比較均勻，最好的情況是會有一半在新數組的前半部分，一半在新數組後半部分。
3. 擴容機制變得簡單和高效：擴容後只需檢查哈希值高位的變化來決定元素的新位置，要麼位置不變（高位爲 0），要麼就是移動到新位置（高位爲 1，原索引位置+原容量）。

### ⭐️HashMap 多線程操作導致死循環問題

JDK1.7 及之前版本的 `HashMap` 在多線程環境下擴容操作可能存在死循環問題，這是由於當一個桶位中有多個元素需要進行擴容時，多個線程同時對鏈表進行操作，頭插法可能會導致鏈表中的節點指向錯誤的位置，從而形成一個環形鏈表，進而使得查詢元素的操作陷入死循環無法結束。

爲了解決這個問題，JDK1.8 版本的 HashMap 採用了尾插法而不是頭插法來避免鏈表倒置，使得插入的節點永遠都是放在鏈表的末尾，避免了鏈表中的環形結構。但是還是不建議在多線程下使用 `HashMap`，因爲多線程下使用 `HashMap` 還是會存在數據覆蓋的問題。併發環境下，推薦使用 `ConcurrentHashMap` 。

一般面試中這樣介紹就差不多，不需要記各種細節，個人覺得也沒必要記。如果想要詳細瞭解 `HashMap` 擴容導致死循環問題，可以看看耗子叔的這篇文章：[Java HashMap 的死循環](https://coolshell.cn/articles/9606.html)。

### ⭐️HashMap 爲什麼線程不安全？

`HashMap` 不是線程安全的。在多線程環境下對 `HashMap` 進行併發寫操作，可能會導致兩種主要問題：

1. **數據丟失**：併發 `put` 操作可能導致一個線程的寫入被另一個線程覆蓋。
2. **無限循環**：在 JDK 7 及以前的版本中，併發擴容時，由於頭插法可能導致鏈表形成環，從而在 `get` 操作時引發無限循環，CPU 飆升至 100%。

數據丟失這個在 JDK1.7 和 JDK 1.8 中都存在，這裏以 JDK 1.8 爲例進行介紹。

JDK 1.8 後，在 `HashMap` 中，多個鍵值對可能會被分配到同一個桶（bucket），並以鏈表或紅黑樹的形式存儲。多個線程對 `HashMap` 的 `put` 操作會導致線程不安全，具體來說會有數據覆蓋的風險。

舉個例子：

- 兩個線程 1,2 同時進行 put 操作，並且發生了哈希衝突（hash 函數計算出的插入下標是相同的）。
- 不同的線程可能在不同的時間片獲得 CPU 執行的機會，當前線程 1 執行完哈希衝突判斷後，由於時間片耗盡掛起。線程 2 先完成了插入操作。
- 隨後，線程 1 獲得時間片，由於之前已經進行過 hash 碰撞的判斷，所有此時會直接進行插入，這就導致線程 2 插入的數據被線程 1 覆蓋了。

```java
public V put(K key, V value) {
    return putVal(hash(key), key, value, false, true);
}

final V putVal(int hash, K key, V value, boolean onlyIfAbsent,
                   boolean evict) {
    // ...
    // 判斷是否出現 hash 碰撞
    // (n - 1) & hash 確定元素存放在哪個桶中，桶爲空，新生成結點放入桶中(此時，這個結點是放在數組中)
    if ((p = tab[i = (n - 1) & hash]) == null)
        tab[i] = newNode(hash, key, value, null);
    // 桶中已經存在元素（處理hash衝突）
    else {
    // ...
}
```

還有一種情況是這兩個線程同時 `put` 操作導致 `size` 的值不正確，進而導致數據覆蓋的問題：

1. 線程 1 執行 `if(++size > threshold)` 判斷時，假設獲得 `size` 的值爲 10，由於時間片耗盡掛起。
2. 線程 2 也執行 `if(++size > threshold)` 判斷，獲得 `size` 的值也爲 10，並將元素插入到該桶位中，並將 `size` 的值更新爲 11。
3. 隨後，線程 1 獲得時間片，它也將元素放入桶位中，並將 size 的值更新爲 11。
4. 線程 1、2 都執行了一次 `put` 操作，但是 `size` 的值只增加了 1，也就導致實際上只有一個元素被添加到了 `HashMap` 中。

```java
public V put(K key, V value) {
    return putVal(hash(key), key, value, false, true);
}

final V putVal(int hash, K key, V value, boolean onlyIfAbsent,
                   boolean evict) {
    // ...
    // 實際大小大於閾值則擴容
    if (++size > threshold)
        resize();
    // 插入後回調
    afterNodeInsertion(evict);
    return null;
}
```

### HashMap 常見的遍歷方式?

[HashMap 的 7 種遍歷方式與性能分析！](https://mp.weixin.qq.com/s/zQBN3UvJDhRTKP6SzcZFKw)

**🐛 修正（參見：[issue#1411](https://github.com/Snailclimb/JavaGuide/issues/1411)）**：

這篇文章對於 parallelStream 遍歷方式的性能分析有誤，先說結論：**存在阻塞時 parallelStream 性能最高, 非阻塞時 parallelStream 性能最低** 。

當遍歷不存在阻塞時, parallelStream 的性能是最低的：

```plain
Benchmark               Mode  Cnt     Score      Error  Units
Test.entrySet           avgt    5   288.651 ±   10.536  ns/op
Test.keySet             avgt    5   584.594 ±   21.431  ns/op
Test.lambda             avgt    5   221.791 ±   10.198  ns/op
Test.parallelStream     avgt    5  6919.163 ± 1116.139  ns/op
```

加入阻塞代碼`Thread.sleep(10)`後, parallelStream 的性能纔是最高的:

```plain
Benchmark               Mode  Cnt           Score          Error  Units
Test.entrySet           avgt    5  1554828440.000 ± 23657748.653  ns/op
Test.keySet             avgt    5  1550612500.000 ±  6474562.858  ns/op
Test.lambda             avgt    5  1551065180.000 ± 19164407.426  ns/op
Test.parallelStream     avgt    5   186345456.667 ±  3210435.590  ns/op
```

### ⭐️ConcurrentHashMap 和 Hashtable 的區別

`ConcurrentHashMap` 和 `Hashtable` 的區別主要體現在實現線程安全的方式上不同。

- **底層數據結構：** JDK1.7 的 `ConcurrentHashMap` 底層採用 **分段的數組+鏈表** 實現，在 JDK1.8 中採用的數據結構跟 `HashMap` 的結構一樣，數組+鏈表/紅黑二叉樹。`Hashtable` 和 JDK1.8 之前的 `HashMap` 的底層數據結構類似都是採用 **數組+鏈表** 的形式，數組是 HashMap 的主體，鏈表則是主要爲了解決哈希衝突而存在的；
- **實現線程安全的方式（重要）：**
  - 在 JDK1.7 的時候，`ConcurrentHashMap` 對整個桶數組進行了分割分段(`Segment`，分段鎖)，每一把鎖只鎖容器其中一部分數據（下面有示意圖），多線程訪問容器裏不同數據段的數據，就不會存在鎖競爭，提高併發訪問率。
  - 到了 JDK1.8 的時候，`ConcurrentHashMap` 已經摒棄了 `Segment` 的概念，而是直接用 `Node` 數組+鏈表+紅黑樹的數據結構來實現，併發控制使用 `synchronized` 和 CAS 來操作。（JDK1.6 以後 `synchronized` 鎖做了很多優化） 整個看起來就像是優化過且線程安全的 `HashMap`，雖然在 JDK1.8 中還能看到 `Segment` 的數據結構，但是已經簡化了屬性，只是爲了兼容舊版本；
  - **`Hashtable`(同一把鎖)** :使用 `synchronized` 來保證線程安全，效率非常低下。當一個線程訪問同步方法時，其他線程也訪問同步方法，可能會進入阻塞或輪詢狀態，如使用 put 添加元素，另一個線程不能使用 put 添加元素，也不能使用 get，競爭會越來越激烈效率越低。

下面，我們再來看看兩者底層數據結構的對比圖。

**Hashtable** :

![Hashtable 的內部結構](https://oss.javaguide.cn/github/javaguide/java/collection/jdk1.7_hashmap.png)

<p style="text-align:right;font-size:13px;color:gray">https://www.cnblogs.com/chengxiao/p/6842045.html></p>

**JDK1.7 的 ConcurrentHashMap**：

![Java7 ConcurrentHashMap 存儲結構](https://oss.javaguide.cn/github/javaguide/java/collection/java7_concurrenthashmap.png)

`ConcurrentHashMap` 是由 `Segment` 數組結構和 `HashEntry` 數組結構組成。

`Segment` 數組中的每個元素包含一個 `HashEntry` 數組，每個 `HashEntry` 數組屬於鏈表結構。

**JDK1.8 的 ConcurrentHashMap**：

![Java8 ConcurrentHashMap 存儲結構](https://oss.javaguide.cn/github/javaguide/java/collection/java8_concurrenthashmap.png)

JDK1.8 的 `ConcurrentHashMap` 不再是 **Segment 數組 + HashEntry 數組 + 鏈表**，而是 **Node 數組 + 鏈表 / 紅黑樹**。不過，Node 只能用於鏈表的情況，紅黑樹的情況需要使用 **`TreeNode`**。當衝突鏈表達到一定長度時，鏈表會轉換成紅黑樹。

`TreeNode`是存儲紅黑樹節點，被`TreeBin`包裝。`TreeBin`通過`root`屬性維護紅黑樹的根結點，因爲紅黑樹在旋轉的時候，根結點可能會被它原來的子節點替換掉，在這個時間點，如果有其他線程要寫這棵紅黑樹就會發生線程不安全問題，所以在 `ConcurrentHashMap` 中`TreeBin`通過`waiter`屬性維護當前使用這棵紅黑樹的線程，來防止其他線程的進入。

```java
static final class TreeBin<K,V> extends Node<K,V> {
        TreeNode<K,V> root;
        volatile TreeNode<K,V> first;
        volatile Thread waiter;
        volatile int lockState;
        // values for lockState
        static final int WRITER = 1; // set while holding write lock
        static final int WAITER = 2; // set when waiting for write lock
        static final int READER = 4; // increment value for setting read lock
...
}
```

### ⭐️ConcurrentHashMap 線程安全的具體實現方式/底層具體實現

#### JDK1.8 之前

![Java7 ConcurrentHashMap 存儲結構](https://oss.javaguide.cn/github/javaguide/java/collection/java7_concurrenthashmap.png)

首先將數據分爲一段一段（這個“段”就是 `Segment`）的存儲，然後給每一段數據配一把鎖，當一個線程佔用鎖訪問其中一個段數據時，其他段的數據也能被其他線程訪問。

**`ConcurrentHashMap` 是由 `Segment` 數組結構和 `HashEntry` 數組結構組成**。

`Segment` 繼承了 `ReentrantLock`,所以 `Segment` 是一種可重入鎖，扮演鎖的角色。`HashEntry` 用於存儲鍵值對數據。

```java
static class Segment<K,V> extends ReentrantLock implements Serializable {
}
```

一個 `ConcurrentHashMap` 裏包含一個 `Segment` 數組，`Segment` 的個數一旦**初始化就不能改變**。 `Segment` 數組的大小默認是 16，也就是說默認可以同時支持 16 個線程併發寫。

`Segment` 的結構和 `HashMap` 類似，是一種數組和鏈表結構，一個 `Segment` 包含一個 `HashEntry` 數組，每個 `HashEntry` 是一個鏈表結構的元素，每個 `Segment` 守護着一個 `HashEntry` 數組裏的元素，當對 `HashEntry` 數組的數據進行修改時，必須首先獲得對應的 `Segment` 的鎖。也就是說，對同一 `Segment` 的併發寫入會被阻塞，不同 `Segment` 的寫入是可以併發執行的。

#### JDK1.8 之後

![Java8 ConcurrentHashMap 存儲結構](https://oss.javaguide.cn/github/javaguide/java/collection/java8_concurrenthashmap.png)

Java 8 幾乎完全重寫了 `ConcurrentHashMap`，代碼量從原來 Java 7 中的 1000 多行，變成了現在的 6000 多行。

`ConcurrentHashMap` 取消了 `Segment` 分段鎖，採用 `Node + CAS + synchronized` 來保證併發安全。數據結構跟 `HashMap` 1.8 的結構類似，數組+鏈表/紅黑二叉樹。Java 8 在鏈表長度超過一定閾值（8）時將鏈表（尋址時間複雜度爲 O(N)）轉換爲紅黑樹（尋址時間複雜度爲 O(log(N))）。

Java 8 中，鎖粒度更細，`synchronized` 只鎖定當前鏈表或紅黑二叉樹的首節點，這樣只要 hash 不衝突，就不會產生併發，就不會影響其他 Node 的讀寫，效率大幅提升。

### ⭐️JDK 1.7 和 JDK 1.8 的 ConcurrentHashMap 實現有什麼不同？

- **線程安全實現方式**：JDK 1.7 採用 `Segment` 分段鎖來保證安全， `Segment` 是繼承自 `ReentrantLock`。JDK1.8 放棄了 `Segment` 分段鎖的設計，採用 `Node + CAS + synchronized` 保證線程安全，鎖粒度更細，`synchronized` 只鎖定當前鏈表或紅黑二叉樹的首節點。
- **Hash 碰撞解決方法** : JDK 1.7 採用拉鍊法，JDK1.8 採用拉鍊法結合紅黑樹（鏈表長度超過一定閾值時，將鏈表轉換爲紅黑樹）。
- **併發度**：JDK 1.7 最大併發度是 Segment 的個數，默認是 16。JDK 1.8 最大併發度是 Node 數組的大小，併發度更大。

### ConcurrentHashMap 爲什麼 key 和 value 不能爲 null？

`ConcurrentHashMap` 的 key 和 value 不能爲 null 主要是爲了避免二義性。null 是一個特殊的值，表示沒有對象或沒有引用。如果你用 null 作爲鍵，那麼你就無法區分這個鍵是否存在於 `ConcurrentHashMap` 中，還是根本沒有這個鍵。同樣，如果你用 null 作爲值，那麼你就無法區分這個值是否是真正存儲在 `ConcurrentHashMap` 中的，還是因爲找不到對應的鍵而返回的。

拿 get 方法取值來說，返回的結果爲 null 存在兩種情況：

- 值沒有在集合中 ；
- 值本身就是 null。

這也就是二義性的由來。

具體可以參考 [ConcurrentHashMap 源碼分析](https://javaguide.cn/java/collection/concurrent-hash-map-source-code.html) 。

多線程環境下，存在一個線程操作該 `ConcurrentHashMap` 時，其他的線程將該 `ConcurrentHashMap` 修改的情況，所以無法通過 `containsKey(key)` 來判斷否存在這個鍵值對，也就沒辦法解決二義性問題了。

與此形成對比的是，`HashMap` 可以存儲 null 的 key 和 value，但 null 作爲鍵只能有一個，null 作爲值可以有多個。如果傳入 null 作爲參數，就會返回 hash 值爲 0 的位置的值。單線程環境下，不存在一個線程操作該 HashMap 時，其他的線程將該 `HashMap` 修改的情況，所以可以通過 `contains(key)`來做判斷是否存在這個鍵值對，從而做相應的處理，也就不存在二義性問題。

也就是說，多線程下無法正確判定鍵值對是否存在（存在其他線程修改的情況），單線程是可以的（不存在其他線程修改的情況）。

如果你確實需要在 ConcurrentHashMap 中使用 null 的話，可以使用一個特殊的靜態空對象來代替 null。

```java
public static final Object NULL = new Object();
```

最後，再分享一下 `ConcurrentHashMap` 作者本人 (Doug Lea)對於這個問題的回答：

> The main reason that nulls aren't allowed in ConcurrentMaps (ConcurrentHashMaps, ConcurrentSkipListMaps) is that ambiguities that may be just barely tolerable in non-concurrent maps can't be accommodated. The main one is that if `map.get(key)` returns `null`, you can't detect whether the key explicitly maps to `null` vs the key isn't mapped. In a non-concurrent map, you can check this via `map.contains(key)`, but in a concurrent one, the map might have changed between calls.

翻譯過來之後的，大致意思還是單線程下可以容忍歧義，而多線程下無法容忍。

### ⭐️ConcurrentHashMap 能保證複合操作的原子性嗎？

`ConcurrentHashMap` 是線程安全的，意味着它可以保證多個線程同時對它進行讀寫操作時，不會出現數據不一致的情況，也不會導致 JDK1.7 及之前版本的 `HashMap` 多線程操作導致死循環問題。但是，這並不意味着它可以保證所有的複合操作都是原子性的，一定不要搞混了！

複合操作是指由多個基本操作(如`put`、`get`、`remove`、`containsKey`等)組成的操作，例如先判斷某個鍵是否存在`containsKey(key)`，然後根據結果進行插入或更新`put(key, value)`。這種操作在執行過程中可能會被其他線程打斷，導致結果不符合預期。

例如，有兩個線程 A 和 B 同時對 `ConcurrentHashMap` 進行復合操作，如下：

```java
// 線程 A
if (!map.containsKey(key)) {
map.put(key, value);
}
// 線程 B
if (!map.containsKey(key)) {
map.put(key, anotherValue);
}
```

如果線程 A 和 B 的執行順序是這樣：

1. 線程 A 判斷 map 中不存在 key
2. 線程 B 判斷 map 中不存在 key
3. 線程 B 將 (key, anotherValue) 插入 map
4. 線程 A 將 (key, value) 插入 map

那麼最終的結果是 (key, value)，而不是預期的 (key, anotherValue)。這就是複合操作的非原子性導致的問題。

**那如何保證 `ConcurrentHashMap` 複合操作的原子性呢？**

`ConcurrentHashMap` 提供了一些原子性的複合操作，如 `putIfAbsent`、`compute`、`computeIfAbsent` 、`computeIfPresent`、`merge`等。這些方法都可以接受一個函數作爲參數，根據給定的 key 和 value 來計算一個新的 value，並且將其更新到 map 中。

上面的代碼可以改寫爲：

```java
// 線程 A
map.putIfAbsent(key, value);
// 線程 B
map.putIfAbsent(key, anotherValue);
```

或者：

```java
// 線程 A
map.computeIfAbsent(key, k -> value);
// 線程 B
map.computeIfAbsent(key, k -> anotherValue);
```

很多同學可能會說了，這種情況也能加鎖同步呀！確實可以，但不建議使用加鎖的同步機制，違背了使用 `ConcurrentHashMap` 的初衷。在使用 `ConcurrentHashMap` 的時候，儘量使用這些原子性的複合操作方法來保證原子性。

## Collections 工具類（不重要）

**`Collections` 工具類常用方法**:

- 排序
- 查找,替換操作
- 同步控制(不推薦，需要線程安全的集合類型時請考慮使用 JUC 包下的併發集合)

### 排序操作

```java
void reverse(List list)//反轉
void shuffle(List list)//隨機排序
void sort(List list)//按自然排序的升序排序
void sort(List list, Comparator c)//定製排序，由Comparator控制排序邏輯
void swap(List list, int i , int j)//交換兩個索引位置的元素
void rotate(List list, int distance)//旋轉。當distance爲正數時，將list後distance個元素整體移到前面。當distance爲負數時，將 list的前distance個元素整體移到後面
```

### 查找,替換操作

```java
int binarySearch(List list, Object key)//對List進行二分查找，返回索引，注意List必須是有序的
int max(Collection coll)//根據元素的自然順序，返回最大的元素。 類比int min(Collection coll)
int max(Collection coll, Comparator c)//根據定製排序，返回最大元素，排序規則由Comparatator類控制。類比int min(Collection coll, Comparator c)
void fill(List list, Object obj)//用指定的元素代替指定list中的所有元素
int frequency(Collection c, Object o)//統計元素出現次數
int indexOfSubList(List list, List target)//統計target在list中第一次出現的索引，找不到則返回-1，類比int lastIndexOfSubList(List source, list target)
boolean replaceAll(List list, Object oldVal, Object newVal)//用新元素替換舊元素
```

### 同步控制

`Collections` 提供了多個`synchronizedXxx()`方法·，該方法可以將指定集合包裝成線程同步的集合，從而解決多線程併發訪問集合時的線程安全問題。

我們知道 `HashSet`，`TreeSet`，`ArrayList`,`LinkedList`,`HashMap`,`TreeMap` 都是線程不安全的。`Collections` 提供了多個靜態方法可以把他們包裝成線程同步的集合。

**最好不要用下面這些方法，效率非常低，需要線程安全的集合類型時請考慮使用 JUC 包下的併發集合。**

方法如下：

```java
synchronizedCollection(Collection<T>  c) //返回指定 collection 支持的同步（線程安全的）collection。
synchronizedList(List<T> list)//返回指定列表支持的同步（線程安全的）List。
synchronizedMap(Map<K,V> m) //返回由指定映射支持的同步（線程安全的）Map。
synchronizedSet(Set<T> s) //返回指定 set 支持的同步（線程安全的）set。
```

<!-- @include: @article-footer.snippet.md -->

---
title: HashMap 源碼分析
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: HashMap,哈希表,散列衝突,拉鍊法,紅黑樹,JDK1.8,擾動函數,負載因子,擴容,rehash,樹化閾值,TREEIFY_THRESHOLD,MIN_TREEIFY_CAPACITY,非線程安全,hashCode,數組+鏈表
  - - meta
    - name: description
      content: 深入解析 HashMap 底層實現，涵蓋 JDK1.7/1.8 結構差異、hash 計算與擾動函數、負載因子與擴容、鏈表轉紅黑樹的樹化機制等關鍵細節。
---

<!-- @include: @article-header.snippet.md -->

> 感謝 [changfubai](https://github.com/changfubai) 對本文的改進做出的貢獻！

## HashMap 簡介

HashMap 主要用來存放鍵值對，它基於哈希表的 Map 接口實現，是常用的 Java 集合之一，是非線程安全的。

`HashMap` 可以存儲 null 的 key 和 value，但 null 作爲鍵只能有一個，null 作爲值可以有多個

JDK1.8 之前 HashMap 由 數組+鏈表 組成的，數組是 HashMap 的主體，鏈表則是主要爲了解決哈希衝突而存在的（“拉鍊法”解決衝突）。 JDK1.8 以後的 `HashMap` 在解決哈希衝突時有了較大的變化，當鏈表長度大於等於閾值（默認爲 8）（將鏈表轉換成紅黑樹前會判斷，如果當前數組的長度小於 64，那麼會選擇先進行數組擴容，而不是轉換爲紅黑樹）時，將鏈表轉化爲紅黑樹，以減少搜索時間。

`HashMap` 默認的初始化大小爲 16。之後每次擴充，容量變爲原來的 2 倍。並且， `HashMap` 總是使用 2 的冪作爲哈希表的大小。

## 底層數據結構分析

### JDK1.8 之前

JDK1.8 之前 HashMap 底層是 **數組和鏈表** 結合在一起使用也就是 **鏈表散列**。

HashMap 通過 key 的 hashCode 經過擾動函數處理過後得到 hash 值，然後通過 `(n - 1) & hash` 判斷當前元素存放的位置（這裏的 n 指的是數組的長度），如果當前位置存在元素的話，就判斷該元素與要存入的元素的 hash 值以及 key 是否相同，如果相同的話，直接覆蓋，不相同就通過拉鍊法解決衝突。

所謂擾動函數指的就是 HashMap 的 hash 方法。使用 hash 方法也就是擾動函數是爲了防止一些實現比較差的 hashCode() 方法 換句話說使用擾動函數之後可以減少碰撞。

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

### JDK1.8 之後

相比於之前的版本，JDK1.8 以後在解決哈希衝突時有了較大的變化。

當鏈表長度大於閾值（默認爲 8）時，會首先調用 `treeifyBin()`方法。這個方法會根據 HashMap 數組來決定是否轉換爲紅黑樹。只有當數組長度大於或者等於 64 的情況下，纔會執行轉換紅黑樹操作，以減少搜索時間。否則，就是隻是執行 `resize()` 方法對數組擴容。相關源碼這裏就不貼了，重點關注 `treeifyBin()`方法即可！

![jdk1.8之後的內部結構-HashMap](https://oss.javaguide.cn/github/javaguide/java/collection/jdk1.8_hashmap.png)

**類的屬性：**

```java
public class HashMap<K,V> extends AbstractMap<K,V> implements Map<K,V>, Cloneable, Serializable {
    // 序列號
    private static final long serialVersionUID = 362498820763181265L;
    // 默認的初始容量是16
    static final int DEFAULT_INITIAL_CAPACITY = 1 << 4;
    // 最大容量
    static final int MAXIMUM_CAPACITY = 1 << 30;
    // 默認的負載因子
    static final float DEFAULT_LOAD_FACTOR = 0.75f;
    // 當桶(bucket)上的結點數大於等於這個值時會轉成紅黑樹
    static final int TREEIFY_THRESHOLD = 8;
    // 當桶(bucket)上的結點數小於等於這個值時樹轉鏈表
    static final int UNTREEIFY_THRESHOLD = 6;
    // 桶中結構轉化爲紅黑樹對應的table的最小容量
    static final int MIN_TREEIFY_CAPACITY = 64;
    // 存儲元素的數組，總是2的冪次倍
    transient Node<k,v>[] table;
    // 一個包含了映射中所有鍵值對的集合視圖
    transient Set<map.entry<k,v>> entrySet;
    // 存放元素的個數，注意這個不等於數組的長度。
    transient int size;
    // 每次擴容和更改map結構的計數器
    transient int modCount;
    // 閾值(容量*負載因子) 當實際大小超過閾值時，會進行擴容
    int threshold;
    // 負載因子
    final float loadFactor;
}
```

- **loadFactor 負載因子**

  loadFactor 負載因子是控制數組存放數據的疏密程度，loadFactor 越趨近於 1，那麼 數組中存放的數據(entry)也就越多，也就越密，也就是會讓鏈表的長度增加，loadFactor 越小，也就是趨近於 0，數組中存放的數據(entry)也就越少，也就越稀疏。

  **loadFactor 太大導致查找元素效率低，太小導致數組的利用率低，存放的數據會很分散。loadFactor 的默認值爲 0.75f 是官方給出的一個比較好的臨界值**。

  給定的默認容量爲 16，負載因子爲 0.75。Map 在使用過程中不斷的往裏面存放數據，當數量超過了 16 \* 0.75 = 12 就需要將當前 16 的容量進行擴容，而擴容這個過程涉及到 rehash、複製數據等操作，所以非常消耗性能。

- **threshold**

  **threshold = capacity \* loadFactor**，**當 Size>threshold**的時候，那麼就要考慮對數組的擴增了，也就是說，這個的意思就是 **衡量數組是否需要擴增的一個標準**。

**Node 節點類源碼:**

```java
// 繼承自 Map.Entry<K,V>
static class Node<K,V> implements Map.Entry<K,V> {
       final int hash;// 哈希值，存放元素到hashmap中時用來與其他元素hash值比較
       final K key;//鍵
       V value;//值
       // 指向下一個節點
       Node<K,V> next;
       Node(int hash, K key, V value, Node<K,V> next) {
            this.hash = hash;
            this.key = key;
            this.value = value;
            this.next = next;
        }
        public final K getKey()        { return key; }
        public final V getValue()      { return value; }
        public final String toString() { return key + "=" + value; }
        // 重寫hashCode()方法
        public final int hashCode() {
            return Objects.hashCode(key) ^ Objects.hashCode(value);
        }

        public final V setValue(V newValue) {
            V oldValue = value;
            value = newValue;
            return oldValue;
        }
        // 重寫 equals() 方法
        public final boolean equals(Object o) {
            if (o == this)
                return true;
            if (o instanceof Map.Entry) {
                Map.Entry<?,?> e = (Map.Entry<?,?>)o;
                if (Objects.equals(key, e.getKey()) &&
                    Objects.equals(value, e.getValue()))
                    return true;
            }
            return false;
        }
}
```

**樹節點類源碼:**

```java
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
        TreeNode<K,V> parent;  // 父
        TreeNode<K,V> left;    // 左
        TreeNode<K,V> right;   // 右
        TreeNode<K,V> prev;    // needed to unlink next upon deletion
        boolean red;           // 判斷顏色
        TreeNode(int hash, K key, V val, Node<K,V> next) {
            super(hash, key, val, next);
        }
        // 返回根節點
        final TreeNode<K,V> root() {
            for (TreeNode<K,V> r = this, p;;) {
                if ((p = r.parent) == null)
                    return r;
                r = p;
       }
```

## HashMap 源碼分析

### 構造方法

HashMap 中有四個構造方法，它們分別如下：

```java
    // 默認構造函數。
    public HashMap() {
        this.loadFactor = DEFAULT_LOAD_FACTOR; // all   other fields defaulted
     }

     // 包含另一個“Map”的構造函數
     public HashMap(Map<? extends K, ? extends V> m) {
         this.loadFactor = DEFAULT_LOAD_FACTOR;
         putMapEntries(m, false);//下面會分析到這個方法
     }

     // 指定“容量大小”的構造函數
     public HashMap(int initialCapacity) {
         this(initialCapacity, DEFAULT_LOAD_FACTOR);
     }

     // 指定“容量大小”和“負載因子”的構造函數
     public HashMap(int initialCapacity, float loadFactor) {
         if (initialCapacity < 0)
             throw new IllegalArgumentException("Illegal initial capacity: " + initialCapacity);
         if (initialCapacity > MAXIMUM_CAPACITY)
             initialCapacity = MAXIMUM_CAPACITY;
         if (loadFactor <= 0 || Float.isNaN(loadFactor))
             throw new IllegalArgumentException("Illegal load factor: " + loadFactor);
         this.loadFactor = loadFactor;
         // 初始容量暫時存放到 threshold ，在resize中再賦值給 newCap 進行table初始化
         this.threshold = tableSizeFor(initialCapacity);
     }
```

> 需要特別注意的是：傳入的 `initialCapacity` 並不是最終的數組容量。`HashMap` 會調用 `tableSizeFor()` 將其**向上取整爲大於或等於該值的最小 2 的冪次方**，並暫時保存到 `threshold` 字段。真正的 `table` 數組會在第一次擴容（`resize()`）時才初始化爲這個大小。
>
> 例如：`initialCapacity = 9` → `threshold = 16` → `table` 長度最終爲 16。

**putMapEntries 方法：**

```java
final void putMapEntries(Map<? extends K, ? extends V> m, boolean evict) {
    int s = m.size();
    if (s > 0) {
        // 判斷table是否已經初始化
        if (table == null) { // pre-size
            /*
             * 未初始化，s爲m的實際元素個數，ft=s/loadFactor => s=ft*loadFactor, 跟我們前面提到的
             * 閾值=容量*負載因子 是不是很像，是的，ft指的是要添加s個元素所需的最小的容量
             */
            float ft = ((float)s / loadFactor) + 1.0F;
            int t = ((ft < (float)MAXIMUM_CAPACITY) ?
                    (int)ft : MAXIMUM_CAPACITY);
            /*
             * 根據構造函數可知，table未初始化，threshold實際上是存放的初始化容量，如果添加s個元素所
             * 需的最小容量大於初始化容量，則將最小容量擴容爲最接近的2的冪次方大小作爲初始化。
             * 注意這裏不是初始化閾值
             */
            if (t > threshold)
                threshold = tableSizeFor(t);
        }
        // 已初始化，並且m元素個數大於閾值，進行擴容處理
        else if (s > threshold)
            resize();
        // 將m中的所有元素添加至HashMap中，如果table未初始化，putVal中會調用resize初始化或擴容
        for (Map.Entry<? extends K, ? extends V> e : m.entrySet()) {
            K key = e.getKey();
            V value = e.getValue();
            putVal(hash(key), key, value, false, evict);
        }
    }
}
```

### put 方法

HashMap 只提供了 put 用於添加元素，putVal 方法只是給 put 方法調用的一個方法，並沒有提供給用戶使用。

**對 putVal 方法添加元素的分析如下：**

1. 如果定位到的數組位置沒有元素 就直接插入。
2. 如果定位到的數組位置有元素就和要插入的 key 比較，如果 key 相同就直接覆蓋，如果 key 不相同，就判斷 p 是否是一個樹節點，如果是就調用`e = ((TreeNode<K,V>)p).putTreeVal(this, tab, hash, key, value)`將元素添加進入。如果不是就遍歷鏈表插入(插入的是鏈表尾部)。

![ ](https://oss.javaguide.cn/github/javaguide/database/sql/put.png)

```java
public V put(K key, V value) {
    return putVal(hash(key), key, value, false, true);
}

final V putVal(int hash, K key, V value, boolean onlyIfAbsent,
                   boolean evict) {
    Node<K,V>[] tab; Node<K,V> p; int n, i;
    // table未初始化或者長度爲0，進行擴容
    if ((tab = table) == null || (n = tab.length) == 0)
        n = (tab = resize()).length;
    // (n - 1) & hash 確定元素存放在哪個桶中，桶爲空，新生成結點放入桶中(此時，這個結點是放在數組中)
    if ((p = tab[i = (n - 1) & hash]) == null)
        tab[i] = newNode(hash, key, value, null);
    // 桶中已經存在元素（處理hash衝突）
    else {
        Node<K,V> e; K k;
        //快速判斷第一個節點table[i]的key是否與插入的key一樣，若相同就直接使用插入的值p替換掉舊的值e。
        if (p.hash == hash &&
            ((k = p.key) == key || (key != null && key.equals(k))))
                e = p;
        // 判斷插入的是否是紅黑樹節點
        else if (p instanceof TreeNode)
            // 放入樹中
            e = ((TreeNode<K,V>)p).putTreeVal(this, tab, hash, key, value);
        // 不是紅黑樹節點則說明爲鏈表結點
        else {
            // 在鏈表最末插入結點
            for (int binCount = 0; ; ++binCount) {
                // 到達鏈表的尾部
                if ((e = p.next) == null) {
                    // 在尾部插入新結點
                    p.next = newNode(hash, key, value, null);
                    // 結點數量達到閾值(默認爲 8 )，執行 treeifyBin 方法
                    // 這個方法會根據 HashMap 數組來決定是否轉換爲紅黑樹。
                    // 只有當數組長度大於或者等於 64 的情況下，纔會執行轉換紅黑樹操作，以減少搜索時間。否則，就是隻是對數組擴容。
                    if (binCount >= TREEIFY_THRESHOLD - 1) // -1 for 1st
                        treeifyBin(tab, hash);
                    // 跳出循環
                    break;
                }
                // 判斷鏈表中結點的key值與插入的元素的key值是否相等
                if (e.hash == hash &&
                    ((k = e.key) == key || (key != null && key.equals(k))))
                    // 相等，跳出循環
                    break;
                // 用於遍歷桶中的鏈表，與前面的e = p.next組合，可以遍歷鏈表
                p = e;
            }
        }
        // 表示在桶中找到key值、hash值與插入元素相等的結點
        if (e != null) {
            // 記錄e的value
            V oldValue = e.value;
            // onlyIfAbsent爲false或者舊值爲null
            if (!onlyIfAbsent || oldValue == null)
                //用新值替換舊值
                e.value = value;
            // 訪問後回調
            afterNodeAccess(e);
            // 返回舊值
            return oldValue;
        }
    }
    // 結構性修改
    ++modCount;
    // 實際大小大於閾值則擴容
    if (++size > threshold)
        resize();
    // 插入後回調
    afterNodeInsertion(evict);
    return null;
}
```

**我們再來對比一下 JDK1.7 put 方法的代碼**

**對於 put 方法的分析如下：**

- ① 如果定位到的數組位置沒有元素 就直接插入。
- ② 如果定位到的數組位置有元素，遍歷以這個元素爲頭結點的鏈表，依次和插入的 key 比較，如果 key 相同就直接覆蓋，不同就採用頭插法插入元素。

```java
public V put(K key, V value)
    if (table == EMPTY_TABLE) {
    inflateTable(threshold);
}
    if (key == null)
        return putForNullKey(value);
    int hash = hash(key);
    int i = indexFor(hash, table.length);
    for (Entry<K,V> e = table[i]; e != null; e = e.next) { // 先遍歷
        Object k;
        if (e.hash == hash && ((k = e.key) == key || key.equals(k))) {
            V oldValue = e.value;
            e.value = value;
            e.recordAccess(this);
            return oldValue;
        }
    }

    modCount++;
    addEntry(hash, key, value, i);  // 再插入
    return null;
}
```

### get 方法

```java
public V get(Object key) {
    Node<K,V> e;
    return (e = getNode(hash(key), key)) == null ? null : e.value;
}

final Node<K,V> getNode(int hash, Object key) {
    Node<K,V>[] tab; Node<K,V> first, e; int n; K k;
    if ((tab = table) != null && (n = tab.length) > 0 &&
        (first = tab[(n - 1) & hash]) != null) {
        // 數組元素相等
        if (first.hash == hash && // always check first node
            ((k = first.key) == key || (key != null && key.equals(k))))
            return first;
        // 桶中不止一個節點
        if ((e = first.next) != null) {
            // 在樹中get
            if (first instanceof TreeNode)
                return ((TreeNode<K,V>)first).getTreeNode(hash, key);
            // 在鏈表中get
            do {
                if (e.hash == hash &&
                    ((k = e.key) == key || (key != null && key.equals(k))))
                    return e;
            } while ((e = e.next) != null);
        }
    }
    return null;
}
```

### resize 方法

進行擴容，會伴隨着一次重新 hash 分配，並且會遍歷 hash 表中所有的元素，是非常耗時的。在編寫程序中，要儘量避免 resize。resize 方法實際上是將 table 初始化和 table 擴容 進行了整合，底層的行爲都是給 table 賦值一個新的數組。

```java
final Node<K,V>[] resize() {
    Node<K,V>[] oldTab = table;
    int oldCap = (oldTab == null) ? 0 : oldTab.length;
    int oldThr = threshold;
    int newCap, newThr = 0;
    if (oldCap > 0) {
        // 超過最大值就不再擴充了，就只好隨你碰撞去吧
        if (oldCap >= MAXIMUM_CAPACITY) {
            threshold = Integer.MAX_VALUE;
            return oldTab;
        }
        // 沒超過最大值，就擴充爲原來的2倍
        else if ((newCap = oldCap << 1) < MAXIMUM_CAPACITY && oldCap >= DEFAULT_INITIAL_CAPACITY)
            newThr = oldThr << 1; // double threshold
    }
    else if (oldThr > 0) // initial capacity was placed in threshold
        // 創建對象時初始化容量大小放在threshold中，此時只需要將其作爲新的數組容量
        newCap = oldThr;
    else {
        // signifies using defaults 無參構造函數創建的對象在這裏計算容量和閾值
        newCap = DEFAULT_INITIAL_CAPACITY;
        newThr = (int)(DEFAULT_LOAD_FACTOR * DEFAULT_INITIAL_CAPACITY);
    }
    if (newThr == 0) {
        // 創建時指定了初始化容量或者負載因子，在這裏進行閾值初始化，
    	// 或者擴容前的舊容量小於16，在這裏計算新的resize上限
        float ft = (float)newCap * loadFactor;
        newThr = (newCap < MAXIMUM_CAPACITY && ft < (float)MAXIMUM_CAPACITY ? (int)ft : Integer.MAX_VALUE);
    }
    threshold = newThr;
    @SuppressWarnings({"rawtypes","unchecked"})
        Node<K,V>[] newTab = (Node<K,V>[])new Node[newCap];
    table = newTab;
    if (oldTab != null) {
        // 把每個bucket都移動到新的buckets中
        for (int j = 0; j < oldCap; ++j) {
            Node<K,V> e;
            if ((e = oldTab[j]) != null) {
                oldTab[j] = null;
                if (e.next == null)
                    // 只有一個節點，直接計算元素新的位置即可
                    newTab[e.hash & (newCap - 1)] = e;
                else if (e instanceof TreeNode)
                    // 將紅黑樹拆分成2棵子樹，如果子樹節點數小於等於 UNTREEIFY_THRESHOLD（默認爲 6），則將子樹轉換爲鏈表。
                    // 如果子樹節點數大於 UNTREEIFY_THRESHOLD，則保持子樹的樹結構。
                    ((TreeNode<K,V>)e).split(this, newTab, j, oldCap);
                else {
                    Node<K,V> loHead = null, loTail = null;
                    Node<K,V> hiHead = null, hiTail = null;
                    Node<K,V> next;
                    do {
                        next = e.next;
                        // 原索引
                        if ((e.hash & oldCap) == 0) {
                            if (loTail == null)
                                loHead = e;
                            else
                                loTail.next = e;
                            loTail = e;
                        }
                        // 原索引+oldCap
                        else {
                            if (hiTail == null)
                                hiHead = e;
                            else
                                hiTail.next = e;
                            hiTail = e;
                        }
                    } while ((e = next) != null);
                    // 原索引放到bucket裏
                    if (loTail != null) {
                        loTail.next = null;
                        newTab[j] = loHead;
                    }
                    // 原索引+oldCap放到bucket裏
                    if (hiTail != null) {
                        hiTail.next = null;
                        newTab[j + oldCap] = hiHead;
                    }
                }
            }
        }
    }
    return newTab;
}
```

## HashMap 常用方法測試

```java
package map;

import java.util.Collection;
import java.util.HashMap;
import java.util.Set;

public class HashMapDemo {

    public static void main(String[] args) {
        HashMap<String, String> map = new HashMap<String, String>();
        // 鍵不能重複，值可以重複
        map.put("san", "張三");
        map.put("si", "李四");
        map.put("wu", "王五");
        map.put("wang", "老王");
        map.put("wang", "老王2");// 老王被覆蓋
        map.put("lao", "老王");
        System.out.println("-------直接輸出hashmap:-------");
        System.out.println(map);
        /**
         * 遍歷HashMap
         */
        // 1.獲取Map中的所有鍵
        System.out.println("-------foreach獲取Map中所有的鍵:------");
        Set<String> keys = map.keySet();
        for (String key : keys) {
            System.out.print(key+"  ");
        }
        System.out.println();//換行
        // 2.獲取Map中所有值
        System.out.println("-------foreach獲取Map中所有的值:------");
        Collection<String> values = map.values();
        for (String value : values) {
            System.out.print(value+"  ");
        }
        System.out.println();//換行
        // 3.得到key的值的同時得到key所對應的值
        System.out.println("-------得到key的值的同時得到key所對應的值:-------");
        Set<String> keys2 = map.keySet();
        for (String key : keys2) {
            System.out.print(key + "：" + map.get(key)+"   ");

        }
        /**
         * 如果既要遍歷key又要value，那麼建議這種方式，因爲如果先獲取keySet然後再執行map.get(key)，map內部會執行兩次遍歷。
         * 一次是在獲取keySet的時候，一次是在遍歷所有key的時候。
         */
        // 當我調用put(key,value)方法的時候，首先會把key和value封裝到
        // Entry這個靜態內部類對象中，把Entry對象再添加到數組中，所以我們想獲取
        // map中的所有鍵值對，我們只要獲取數組中的所有Entry對象，接下來
        // 調用Entry對象中的getKey()和getValue()方法就能獲取鍵值對了
        Set<java.util.Map.Entry<String, String>> entrys = map.entrySet();
        for (java.util.Map.Entry<String, String> entry : entrys) {
            System.out.println(entry.getKey() + "--" + entry.getValue());
        }

        /**
         * HashMap其他常用方法
         */
        System.out.println("after map.size()："+map.size());
        System.out.println("after map.isEmpty()："+map.isEmpty());
        System.out.println(map.remove("san"));
        System.out.println("after map.remove()："+map);
        System.out.println("after map.get(si)："+map.get("si"));
        System.out.println("after map.containsKey(si)："+map.containsKey("si"));
        System.out.println("after containsValue(李四)："+map.containsValue("李四"));
        System.out.println(map.replace("si", "李四2"));
        System.out.println("after map.replace(si, 李四2):"+map);
    }

}
```

<!-- @include: @article-footer.snippet.md -->

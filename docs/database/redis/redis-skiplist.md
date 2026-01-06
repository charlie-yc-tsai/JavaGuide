---
title: Redis爲什麼用跳錶實現有序集合
category: 數據庫
tag:
  - Redis
head:
  - - meta
    - name: keywords
      content: Redis,跳錶,有序集合,ZSet,時間複雜度,平衡樹對比,實現原理
  - - meta
    - name: description
      content: 深入講解 Redis 有序集合爲何選擇跳錶實現，結合時間複雜度與平衡樹對比，理解工程權衡與源碼細節。
---

## 前言

近幾年針對 Redis 面試時會涉及常見數據結構的底層設計，其中就有這麼一道比較有意思的面試題：“Redis 的有序集合底層爲什麼要用跳錶，而不用平衡樹、紅黑樹或者 B+樹？”。

本文就以這道大廠常問的面試題爲切入點，帶大家詳細瞭解一下跳錶這個數據結構。

本文整體脈絡如下圖所示，筆者會從有序集合的基本使用到跳錶的源碼分析和實現，讓你會對 Redis 的有序集合底層實現的跳錶有着更深刻的理解和掌握。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005468.png)

## 跳錶在 Redis 中的運用

這裏我們需要先了解一下 Redis 用到跳錶的數據結構有序集合的使用，Redis 有個比較常用的數據結構叫**有序集合(sorted set，簡稱 zset)**，正如其名它是一個可以保證有序且元素唯一的集合，所以它經常用於排行榜等需要進行統計排列的場景。

這裏我們通過命令行的形式演示一下排行榜的實現，可以看到筆者分別輸入 3 名用戶：**xiaoming**、**xiaohong**、**xiaowang**，它們的**score**分別是 60、80、60，最終按照成績升級降序排列。

```bash

127.0.0.1:6379> zadd rankList 60 xiaoming
(integer) 1
127.0.0.1:6379> zadd rankList 80 xiaohong
(integer) 1
127.0.0.1:6379> zadd rankList 60 xiaowang
(integer) 1

# 返回有序集中指定區間內的成員，通過索引，分數從高到低
127.0.0.1:6379> ZREVRANGE rankList 0 100 WITHSCORES
1) "xiaohong"
2) "80"
3) "xiaowang"
4) "60"
5) "xiaoming"
6) "60"
```

此時我們通過 `object` 指令查看 zset 的數據結構，可以看到當前有序集合存儲的還是**ziplist(壓縮列表)**。

```bash
127.0.0.1:6379> object encoding rankList
"ziplist"
```

因爲設計者考慮到 Redis 數據存放於內存，爲了節約寶貴的內存空間，在有序集合元素小於 64 字節且個數小於 128 的時候，會使用 ziplist，而這個閾值的默認值的設置就來自下面這兩個配置項。

```bash
zset-max-ziplist-value 64
zset-max-ziplist-entries 128
```

一旦有序集合中的某個元素超出這兩個其中的一個閾值它就會轉爲 **skiplist**（實際是 dict+skiplist，還會借用字典來提高獲取指定元素的效率）。

我們不妨在添加一個大於 64 字節的元素，可以看到有序集合的底層存儲轉爲 skiplist。

```bash
127.0.0.1:6379> zadd rankList 90 yigemingzihuichaoguo64zijiedeyonghumingchengyongyuceshitiaobiaodeshijiyunyong
(integer) 1

# 超過閾值，轉爲跳錶
127.0.0.1:6379> object encoding rankList
"skiplist"
```

也就是說，ZSet 有兩種不同的實現，分別是 ziplist 和 skiplist，具體使用哪種結構進行存儲的規則如下：

- 當有序集合對象同時滿足以下兩個條件時，使用 ziplist：
  1. ZSet 保存的鍵值對數量少於 128 個；
  2. 每個元素的長度小於 64 字節。
- 如果不滿足上述兩個條件，那麼使用 skiplist 。

## 手寫一個跳錶

爲了更好的回答上述問題以及更好的理解和掌握跳錶，這裏可以通過手寫一個簡單的跳錶的形式來幫助讀者理解跳錶這個數據結構。

我們都知道有序鏈表在添加、查詢、刪除的平均時間複雜都都是 **O(n)** 即線性增長，所以一旦節點數量達到一定體量後其性能表現就會非常差勁。而跳錶我們完全可以理解爲在原始鏈表基礎上，建立多級索引，通過多級索引檢索定位將增刪改查的時間複雜度變爲 **O(log n)** 。

可能這裏說的有些抽象，我們舉個例子，以下圖跳錶爲例，其原始鏈表存儲按序存儲 1-10，有 2 級索引，每級索引的索引個數都是基於下層元素個數的一半。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005436.png)

假如我們需要查詢元素 6，其工作流程如下：

1. 從 2 級索引開始，先來到節點 4。
2. 查看 4 的後繼節點，是 8 的 2 級索引，這個值大於 6，說明 2 級索引後續的索引都是大於 6 的，沒有再往後搜尋的必要，我們索引向下查找。
3. 來到 4 的 1 級索引，比對其後繼節點爲 6，查找結束。

相較於原始有序鏈表需要 6 次，我們的跳錶通過建立多級索引，我們只需兩次就直接定位到了目標元素，其查尋的複雜度被直接優化爲**O(log n)**。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005524.png)

對應的添加也是一個道理，假如我們需要在這個有序集合中添加一個元素 7，那麼我們就需要通過跳錶找到**小於元素 7 的最大值**，也就是下圖元素 6 的位置，將其插入到元素 6 的後面，讓元素 6 的索引指向新插入的節點 7，其工作流程如下：

1. 從 2 級索引開始定位到了元素 4 的索引。
2. 查看索引 4 的後繼索引爲 8，索引向下推進。
3. 來到 1 級索引，發現索引 4 後繼索引爲 6，小於插入元素 7，指針推進到索引 6 位置。
4. 繼續比較 6 的後繼節點爲索引 8，大於元素 7，索引繼續向下。
5. 最終我們來到 6 的原始節點，發現其後繼節點爲 7，指針沒有繼續向下的空間，自此我們可知元素 6 就是小於插入元素 7 的最大值，於是便將元素 7 插入。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005480.png)

這裏我們又面臨一個問題，我們是否需要爲元素 7 建立索引，索引多高合適？

我們上文提到，理想情況是每一層索引是下一層元素個數的二分之一，假設我們的總共有 16 個元素，對應各級索引元素個數應該是：

```bash
1. 一級索引:16/2=8
2. 二級索引:8/2 =4
3. 三級索引:4/2=2
```

由此我們用數學歸納法可知：

```bash
1. 一級索引:16/2=16/2^1=8
2. 二級索引:8/2 => 16/2^2 =4
3. 三級索引:4/2=>16/2^3=2
```

假設元素個數爲 n，那麼對應 k 層索引的元素個數 r 計算公式爲:

```bash
r=n/2^k
```

同理我們再來推斷以下索引的最大高度，一般來說最高級索引的元素個數爲 2，我們設元素總個數爲 n，索引高度爲 h，代入上述公式可得：

```bash
2= n/2^h
=> 2*2^h=n
=> 2^(h+1)=n
=> h+1=log2^n
=> h=log2^n -1
```

而 Redis 又是內存數據庫，我們假設元素最大個數是**65536**，我們把**65536**代入上述公式可知最大高度爲 16。所以我們建議添加一個元素後爲其建立的索引高度不超過 16。

因爲我們要求儘可能保證每一個上級索引都是下級索引的一半，在實現高度生成算法時，我們可以這樣設計：

1. 跳錶的高度計算從原始鏈表開始，即默認情況下插入的元素的高度爲 1，代表沒有索引，只有元素節點。
2. 設計一個爲插入元素生成節點索引高度 level 的方法。
3. 進行一次隨機運算，隨機數值範圍爲 0-1 之間。
4. 如果隨機數大於 0.5 則爲當前元素添加一級索引，自此我們保證生成一級索引的概率爲 **50%** ，這也就保證了 1 級索引理想情況下只有一半的元素會生成索引。
5. 同理後續每次隨機算法得到的值大於 0.5 時，我們的索引高度就加 1，這樣就可以保證節點生成的 2 級索引概率爲 **25%** ，3 級索引爲 **12.5%** ……

我們回過頭，上述插入 7 之後，我們通過隨機算法得到 2，即要爲其建立 1 級索引：

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005505.png)

最後我們再來說說刪除，假設我們這裏要刪除元素 10，我們必須定位到當前跳錶**各層**元素小於 10 的最大值，索引執行步驟爲：

1. 2 級索引 4 的後繼節點爲 8，指針推進。
2. 索引 8 無後繼節點，該層無要刪除的元素，指針直接向下。
3. 1 級索引 8 後繼節點爲 10，說明 1 級索引 8 在進行刪除時需要將自己的指針和 1 級索引 10 斷開聯繫，將 10 刪除。
4. 1 級索引完成定位後，指針向下，後繼節點爲 9，指針推進。
5. 9 的後繼節點爲 10，同理需要讓其指向 null，將 10 刪除。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005503.png)

### 模板定義

有了整體的思路之後，我們可以開始實現一個跳錶了，首先定義一下跳錶中的節點**Node**，從上文的演示中可以看出每一個**Node**它都包含以下幾個元素：

1. 存儲的**value**值。
2. 後繼節點的地址。
3. 多級索引。

爲了更方便統一管理**Node**後繼節點地址和多級索引指向的元素地址，筆者在**Node**中設置了一個**forwards**數組，用於記錄原始鏈表節點的後繼節點和多級索引的後繼節點指向。

以下圖爲例，我們**forwards**數組長度爲 5，其中**索引 0**記錄的是原始鏈表節點的後繼節點地址，而其餘自底向上表示從 1 級索引到 4 級索引的後繼節點指向。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005347.png)

於是我們的就有了這樣一個代碼定義，可以看出筆者對於數組的長度設置爲固定的 16**(上文的推算最大高度建議是 16)**，默認**data**爲-1，節點最大高度**maxLevel**初始化爲 1，注意這個**maxLevel**的值代表原始鏈表加上索引的總高度。

```java
/**
 * 跳錶索引最大高度爲16
 */
private static final int MAX_LEVEL = 16;

class Node {
    private int data = -1;
    private Node[] forwards = new Node[MAX_LEVEL];
    private int maxLevel = 0;

}
```

### 元素添加

定義好節點之後，我們先實現以下元素的添加，添加元素時首先自然是設置**data**這一步我們直接根據將傳入的**value**設置到**data**上即可。

然後就是高度**maxLevel**的設置 ，我們在上文也已經給出了思路，默認高度爲 1，即只有一個原始鏈表節點，通過隨機算法每次大於 0.5 索引高度加 1，由此我們得出高度計算的算法`randomLevel()`：

```java
/**
 * 理論來講，一級索引中元素個數應該佔原始數據的 50%，二級索引中元素個數佔 25%，三級索引12.5% ，一直到最頂層。
 * 因爲這裏每一層的晉升概率是 50%。對於每一個新插入的節點，都需要調用 randomLevel 生成一個合理的層數。
 * 該 randomLevel 方法會隨機生成 1~MAX_LEVEL 之間的數，且 ：
 * 50%的概率返回 1
 * 25%的概率返回 2
 *  12.5%的概率返回 3 ...
 * @return
 */
private int randomLevel() {
    int level = 1;
    while (Math.random() > PROB && level < MAX_LEVEL) {
        ++level;
    }
    return level;
}
```

然後再設置當前要插入的**Node**和**Node**索引的後繼節點地址，這一步稍微複雜一點，我們假設當前節點的高度爲 4，即 1 個節點加 3 個索引，所以我們創建一個長度爲 4 的數組**maxOfMinArr** ，遍歷各級索引節點中小於當前**value**的最大值。

假設我們要插入的**value**爲 5，我們的數組查找結果當前節點的前驅節點和 1 級索引、2 級索引的前驅節點都爲 4，三級索引爲空。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005299.png)

然後我們基於這個數組**maxOfMinArr** 定位到各級的後繼節點，讓插入的元素 5 指向這些後繼節點，而**maxOfMinArr**指向 5，結果如下圖：

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005369.png)

轉化成代碼就是下面這個形式，是不是很簡單呢？我們繼續：

```java
/**
 * 默認情況下的高度爲1，即只有自己一個節點
 */
private int levelCount = 1;

/**
 * 跳錶最底層的節點，即頭節點
 */
private Node h = new Node();

public void add(int value) {
    int level = randomLevel(); // 新節點的隨機高度

    Node newNode = new Node();
    newNode.data = value;
    newNode.maxLevel = level;

    // 用於記錄每層前驅節點的數組
    Node[] update = new Node[level];
    for (int i = 0; i < level; i++) {
        update[i] = h;
    }

    Node p = h;
    // 關鍵修正：從跳錶的當前最高層開始查找
    for (int i = levelCount - 1; i >= 0; i--) {
        while (p.forwards[i] != null && p.forwards[i].data < value) {
            p = p.forwards[i];
        }
        // 只記錄需要更新的層的前驅節點
        if (i < level) {
            update[i] = p;
        }
    }

    // 插入新節點
    for (int i = 0; i < level; i++) {
        newNode.forwards[i] = update[i].forwards[i];
        update[i].forwards[i] = newNode;
    }

    // 更新跳錶的總高度
    if (levelCount < level) {
        levelCount = level;
    }
}
```

### 元素查詢

查詢邏輯比較簡單，從跳錶最高級的索引開始定位找到小於要查的 value 的最大值，以下圖爲例，我們希望查找到節點 8：

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005323.png)

- **從最高層級開始 (3 級索引)** ：查找指針 `p` 從頭節點開始。在 3 級索引上，`p` 的後繼 `forwards[2]`（假設最高 3 層，索引從 0 開始）指向節點 `5`。由於 `5 < 8`，指針 `p` 向右移動到節點 `5`。節點 `5` 在 3 級索引上的後繼 `forwards[2]` 爲 `null`（或指向一個大於 `8` 的節點，圖中未畫出）。當前層級向右查找結束，指針 `p` 保持在節點 `5`，**向下移動到 2 級索引**。
- **在 2 級索引**：當前指針 `p` 爲節點 `5`。`p` 的後繼 `forwards[1]` 指向節點 `8`。由於 `8` 不小於 `8`（即 `8 < 8` 爲 `false`），當前層級向右查找結束（`p` 不會移動到節點 `8`）。指針 `p` 保持在節點 `5`，**向下移動到 1 級索引**。
- **在 1 級索引** ：當前指針 `p` 爲節點 `5`。`p` 的後繼 `forwards[0]` 指向最底層的節點 `5`。由於 `5 < 8`，指針 `p` 向右移動到最底層的節點 `5`。此時，當前指針 `p` 爲最底層的節點 `5`。其後繼 `forwards[0]` 指向最底層的節點 `6`。由於 `6 < 8`，指針 `p` 向右移動到最底層的節點 `6`。當前指針 `p` 爲最底層的節點 `6`。其後繼 `forwards[0]` 指向最底層的節點 `7`。由於 `7 < 8`，指針 `p` 向右移動到最底層的節點 `7`。當前指針 `p` 爲最底層的節點 `7`。其後繼 `forwards[0]` 指向最底層的節點 `8`。由於 `8` 不小於 `8`（即 `8 < 8` 爲 `false`），當前層級向右查找結束。此時，已經遍歷完所有層級，`for` 循環結束。
- **最終定位與檢查** ：經過所有層級的查找，指針 `p` 最終停留在最底層（0 級索引）的節點 `7`。這個節點是整個跳錶中值小於目標值 `8` 的那個最大的節點。檢查節點 `7` 的**後繼節點**（即 `p.forwards[0]`）：`p.forwards[0]` 指向節點 `8`。判斷 `p.forwards[0].data`（即節點 `8` 的值）是否等於目標值 `8`。條件滿足（`8 == 8`），**查找成功，找到節點 `8`**。

所以我們的代碼實現也很上述步驟差不多，從最高級索引開始向前查找，如果不爲空且小於要查找的值，則繼續向前搜尋，遇到不小於的節點則繼續向下，如此往復，直到得到當前跳錶中小於查找值的最大節點，查看其前驅是否等於要查找的值：

```java
public Node get(int value) {
    Node p = h; // 從頭節點開始

    // 從最高層級索引開始，逐層向下
    for (int i = levelCount - 1; i >= 0; i--) {
        // 在當前層級向右查找，直到 p.forwards[i] 爲 null
        // 或者 p.forwards[i].data 大於等於目標值 value
        while (p.forwards[i] != null && p.forwards[i].data < value) {
            p = p.forwards[i]; // 向右移動
        }
        // 此時 p.forwards[i] 爲 null，或者 p.forwards[i].data >= value
        // 或者 p 是當前層級中小於 value 的最大節點（如果存在這樣的節點）
    }

    // 經過所有層級的查找，p 現在是原始鏈表（0級索引）中
    // 小於目標值 value 的最大節點（或者頭節點，如果所有元素都大於等於 value）

    // 檢查 p 在原始鏈表中的下一個節點是否是目標值
    if (p.forwards[0] != null && p.forwards[0].data == value) {
        return p.forwards[0]; // 找到了，返回該節點
    }

    return null; // 未找到
}
```

### 元素刪除

最後是刪除邏輯，需要查找各層級小於要刪除節點的最大值，假設我們要刪除 10：

1. 3 級索引得到小於 10 的最大值爲 5，繼續向下。
2. 2 級索引從索引 5 開始查找，發現小於 10 的最大值爲 8，繼續向下。
3. 同理 1 級索引得到 8，繼續向下。
4. 原始節點找到 9。
5. 從最高級索引開始，查看每個小於 10 的節點後繼節點是否爲 10，如果等於 10，則讓這個節點指向 10 的後繼節點，將節點 10 及其索引交由 GC 回收。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005350.png)

```java
/**
 * 刪除
 *
 * @param value
 */
public void delete(int value) {
    Node p = h;
    //找到各級節點小於value的最大值
    Node[] updateArr = new Node[levelCount];
    for (int i = levelCount - 1; i >= 0; i--) {
        while (p.forwards[i] != null && p.forwards[i].data < value) {
            p = p.forwards[i];
        }
        updateArr[i] = p;
    }
    //查看原始層節點前驅是否等於value，若等於則說明存在要刪除的值
    if (p.forwards[0] != null && p.forwards[0].data == value) {
        //從最高級索引開始查看其前驅是否等於value，若等於則將當前節點指向value節點的後繼節點
        for (int i = levelCount - 1; i >= 0; i--) {
            if (updateArr[i].forwards[i] != null && updateArr[i].forwards[i].data == value) {
                updateArr[i].forwards[i] = updateArr[i].forwards[i].forwards[i];
            }
        }
    }

    //從最高級開始查看是否有一級索引爲空，若爲空則層級減1
    while (levelCount > 1 && h.forwards[levelCount - 1] == null) {
        levelCount--;
    }

}
```

### 完整代碼以及測試

完整代碼如下，讀者可自行參閱:

```java
public class SkipList {

    /**
     * 跳錶索引最大高度爲16
     */
    private static final int MAX_LEVEL = 16;

    /**
     * 每個節點添加一層索引高度的概率爲二分之一
     */
    private static final float PROB = 0.5f;

    /**
     * 默認情況下的高度爲1，即只有自己一個節點
     */
    private int levelCount = 1;

    /**
     * 跳錶最底層的節點，即頭節點
     */
    private Node h = new Node();

    public SkipList() {
    }

    public class Node {

        private int data = -1;
        /**
         *
         */
        private Node[] forwards = new Node[MAX_LEVEL];
        private int maxLevel = 0;

        @Override
        public String toString() {
            return "Node{"
                    + "data=" + data
                    + ", maxLevel=" + maxLevel
                    + '}';
        }
    }

    public void add(int value) {
        int level = randomLevel(); // 新節點的隨機高度

        Node newNode = new Node();
        newNode.data = value;
        newNode.maxLevel = level;

        // 用於記錄每層前驅節點的數組
        Node[] update = new Node[level];
        for (int i = 0; i < level; i++) {
            update[i] = h;
        }

        Node p = h;
        // 關鍵修正：從跳錶的當前最高層開始查找
        for (int i = levelCount - 1; i >= 0; i--) {
            while (p.forwards[i] != null && p.forwards[i].data < value) {
                p = p.forwards[i];
            }
            // 只記錄需要更新的層的前驅節點
            if (i < level) {
                update[i] = p;
            }
        }

        // 插入新節點
        for (int i = 0; i < level; i++) {
            newNode.forwards[i] = update[i].forwards[i];
            update[i].forwards[i] = newNode;
        }

        // 更新跳錶的總高度
        if (levelCount < level) {
            levelCount = level;
        }
    }

    /**
     * 理論來講，一級索引中元素個數應該佔原始數據的 50%，二級索引中元素個數佔 25%，三級索引12.5% ，一直到最頂層。
     * 因爲這裏每一層的晉升概率是 50%。對於每一個新插入的節點，都需要調用 randomLevel 生成一個合理的層數。 該 randomLevel
     * 方法會隨機生成 1~MAX_LEVEL 之間的數，且 ： 50%的概率返回 1 25%的概率返回 2 12.5%的概率返回 3 ...
     *
     * @return
     */
    private int randomLevel() {
        int level = 1;
        while (Math.random() > PROB && level < MAX_LEVEL) {
            ++level;
        }
        return level;
    }

    public Node get(int value) {
        Node p = h;
        //找到小於value的最大值
        for (int i = levelCount - 1; i >= 0; i--) {
            while (p.forwards[i] != null && p.forwards[i].data < value) {
                p = p.forwards[i];
            }
        }
        //如果p的前驅節點等於value則直接返回
        if (p.forwards[0] != null && p.forwards[0].data == value) {
            return p.forwards[0];
        }

        return null;
    }

    /**
     * 刪除
     *
     * @param value
     */
    public void delete(int value) {
        Node p = h;
        //找到各級節點小於value的最大值
        Node[] updateArr = new Node[levelCount];
        for (int i = levelCount - 1; i >= 0; i--) {
            while (p.forwards[i] != null && p.forwards[i].data < value) {
                p = p.forwards[i];
            }
            updateArr[i] = p;
        }
        //查看原始層節點前驅是否等於value，若等於則說明存在要刪除的值
        if (p.forwards[0] != null && p.forwards[0].data == value) {
            //從最高級索引開始查看其前驅是否等於value，若等於則將當前節點指向value節點的後繼節點
            for (int i = levelCount - 1; i >= 0; i--) {
                if (updateArr[i].forwards[i] != null && updateArr[i].forwards[i].data == value) {
                    updateArr[i].forwards[i] = updateArr[i].forwards[i].forwards[i];
                }
            }
        }

        //從最高級開始查看是否有一級索引爲空，若爲空則層級減1
        while (levelCount > 1 && h.forwards[levelCount - 1] == null) {
            levelCount--;
        }

    }

    public void printAll() {
        Node p = h;
        //基於最底層的非索引層進行遍歷，只要後繼節點不爲空，則速速出當前節點，並移動到後繼節點
        while (p.forwards[0] != null) {
            System.out.println(p.forwards[0]);
            p = p.forwards[0];
        }

    }
}

```

測試代碼：

```java
public static void main(String[] args) {
        SkipList skipList = new SkipList();
        for (int i = 0; i < 24; i++) {
            skipList.add(i);
        }

        System.out.println("**********輸出添加結果**********");
        skipList.printAll();

        SkipList.Node node = skipList.get(22);
        System.out.println("**********查詢結果:" + node+" **********");

        skipList.delete(22);
        System.out.println("**********刪除結果**********");
        skipList.printAll();


    }
```

**Redis 跳錶的特點**：

1. 採用**雙向鏈表**，不同於上面的示例，存在一個回退指針。主要用於簡化操作，例如刪除某個元素時，還需要找到該元素的前驅節點，使用回退指針會非常方便。
2. `score` 值可以重複，如果 `score` 值一樣，則按照 ele（節點存儲的值，爲 sds）字典排序
3. Redis 跳躍表默認允許最大的層數是 32，被源碼中 `ZSKIPLIST_MAXLEVEL` 定義。

## 和其餘三種數據結構的比較

最後，我們再來回答一下文章開頭的那道面試題: “Redis 的有序集合底層爲什麼要用跳錶，而不用平衡樹、紅黑樹或者 B+樹？”。

### 平衡樹 vs 跳錶

先來說說它和平衡樹的比較，平衡樹我們又會稱之爲 **AVL 樹**，是一個嚴格的平衡二叉樹，平衡條件必須滿足（所有節點的左右子樹高度差不超過 1，即平衡因子爲範圍爲 `[-1,1]`）。平衡樹的插入、刪除和查詢的時間複雜度和跳錶一樣都是 **O(log n)** 。

對於範圍查詢來說，它也可以通過中序遍歷的方式達到和跳錶一樣的效果。但是它的每一次插入或者刪除操作都需要保證整顆樹左右節點的絕對平衡，只要不平衡就要通過旋轉操作來保持平衡，這個過程是比較耗時的。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005312.png)

跳錶誕生的初衷就是爲了克服平衡樹的一些缺點，跳錶的發明者在論文[《Skip lists: a probabilistic alternative to balanced trees》](https://15721.courses.cs.cmu.edu/spring2018/papers/08-oltpindexes1/pugh-skiplists-cacm1990.pdf)中有詳細提到：

![](https://oss.javaguide.cn/github/javaguide/database/redis/skiplist-a-probabilistic-alternative-to-balanced-trees.png)

> Skip lists are a data structure that can be used in place of balanced trees. Skip lists use probabilistic balancing rather than strictly enforced balancing and as a result the algorithms for insertion and deletion in skip lists are much simpler and significantly faster than equivalent algorithms for balanced trees.
>
> 跳錶是一種可以用來代替平衡樹的數據結構。跳錶使用概率平衡而不是嚴格強制的平衡，因此，跳錶中的插入和刪除算法比平衡樹的等效算法簡單得多，速度也快得多。

筆者這裏也貼出了 AVL 樹插入操作的核心代碼，可以看出每一次添加操作都需要進行一次遞歸定位插入位置，然後還需要根據回溯到根節點檢查沿途的各層節點是否失衡，再通過旋轉節點的方式進行調整。

```java
// 向二分搜索樹中添加新的元素(key, value)
public void add(K key, V value) {
    root = add(root, key, value);
}

// 向以node爲根的二分搜索樹中插入元素(key, value)，遞歸算法
// 返回插入新節點後二分搜索樹的根
private Node add(Node node, K key, V value) {

    if (node == null) {
        size++;
        return new Node(key, value);
    }

    if (key.compareTo(node.key) < 0)
        node.left = add(node.left, key, value);
    else if (key.compareTo(node.key) > 0)
        node.right = add(node.right, key, value);
    else // key.compareTo(node.key) == 0
        node.value = value;

    node.height = 1 + Math.max(getHeight(node.left), getHeight(node.right));

    int balanceFactor = getBalanceFactor(node);

    // LL型需要右旋
    if (balanceFactor > 1 && getBalanceFactor(node.left) >= 0) {
        return rightRotate(node);
    }

    //RR型失衡需要左旋
    if (balanceFactor < -1 && getBalanceFactor(node.right) <= 0) {
        return leftRotate(node);
    }

    //LR需要先左旋成LL型，然後再右旋
    if (balanceFactor > 1 && getBalanceFactor(node.left) < 0) {
        node.left = leftRotate(node.left);
        return rightRotate(node);
    }

    //RL
    if (balanceFactor < -1 && getBalanceFactor(node.right) > 0) {
        node.right = rightRotate(node.right);
        return leftRotate(node);
    }
    return node;
}
```

### 紅黑樹 vs 跳錶

紅黑樹（Red Black Tree）也是一種自平衡二叉查找樹，它的查詢性能略微遜色於 AVL 樹，但插入和刪除效率更高。紅黑樹的插入、刪除和查詢的時間複雜度和跳錶一樣都是 **O(log n)** 。

紅黑樹是一個**黑平衡樹**，即從任意節點到另外一個葉子葉子節點，它所經過的黑節點是一樣的。當對它進行插入操作時，需要通過旋轉和染色（紅黑變換）來保證黑平衡。不過，相較於 AVL 樹爲了維持平衡的開銷要小一些。關於紅黑樹的詳細介紹，可以查看這篇文章：[紅黑樹](https://javaguide.cn/cs-basics/data-structure/red-black-tree.html)。

相比較於紅黑樹來說，跳錶的實現也更簡單一些。並且，按照區間來查找數據這個操作，紅黑樹的效率沒有跳錶高。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005709.png)

對應紅黑樹添加的核心代碼如下，讀者可自行參閱理解：

```java
private Node < K, V > add(Node < K, V > node, K key, V val) {

    if (node == null) {
        size++;
        return new Node(key, val);

    }

    if (key.compareTo(node.key) < 0) {
        node.left = add(node.left, key, val);
    } else if (key.compareTo(node.key) > 0) {
        node.right = add(node.right, key, val);
    } else {
        node.val = val;
    }

    //左節點不爲紅，右節點爲紅，左旋
    if (isRed(node.right) && !isRed(node.left)) {
        node = leftRotate(node);
    }

    //左鏈右旋
    if (isRed(node.left) && isRed(node.left.left)) {
        node = rightRotate(node);
    }

    //顏色翻轉
    if (isRed(node.left) && isRed(node.right)) {
        flipColors(node);
    }

    return node;
}
```

### B+樹 vs 跳錶

想必使用 MySQL 的讀者都知道 B+樹這個數據結構，B+樹是一種常用的數據結構，具有以下特點：

1. **多叉樹結構**：它是一棵多叉樹，每個節點可以包含多個子節點，減小了樹的高度，查詢效率高。
2. **存儲效率高**:其中非葉子節點存儲多個 key，葉子節點存儲 value，使得每個節點更夠存儲更多的鍵，根據索引進行範圍查詢時查詢效率更高。-
3. **平衡性**：它是絕對的平衡，即樹的各個分支高度相差不大，確保查詢和插入時間複雜度爲 **O(log n)** 。
4. **順序訪問**：葉子節點間通過鏈表指針相連，範圍查詢表現出色。
5. **數據均勻分佈**：B+樹插入時可能會導致數據重新分佈，使得數據在整棵樹分佈更加均勻，保證範圍查詢和刪除效率。

![](https://oss.javaguide.cn/javaguide/database/redis/skiplist/202401222005649.png)

所以，B+樹更適合作爲數據庫和文件系統中常用的索引結構之一，它的核心思想是通過可能少的 IO 定位到儘可能多的索引來獲得查詢數據。對於 Redis 這種內存數據庫來說，它對這些並不感冒，因爲 Redis 作爲內存數據庫它不可能存儲大量的數據，所以對於索引不需要通過 B+樹這種方式進行維護，只需按照概率進行隨機維護即可，節約內存。而且使用跳錶實現 zset 時相較前者來說更簡單一些，在進行插入時只需通過索引將數據插入到鏈表中合適的位置再隨機維護一定高度的索引即可，也不需要像 B+樹那樣插入時發現失衡時還需要對節點分裂與合併。

### Redis 作者給出的理由

當然我們也可以通過 Redis 的作者自己給出的理由:

> There are a few reasons:
> 1、They are not very memory intensive. It's up to you basically. Changing parameters about the probability of a node to have a given number of levels will make then less memory intensive than btrees.
> 2、A sorted set is often target of many ZRANGE or ZREVRANGE operations, that is, traversing the skip list as a linked list. With this operation the cache locality of skip lists is at least as good as with other kind of balanced trees.
> 3、They are simpler to implement, debug, and so forth. For instance thanks to the skip list simplicity I received a patch (already in Redis master) with augmented skip lists implementing ZRANK in O(log(N)). It required little changes to the code.

翻譯過來的意思就是:

> 有幾個原因：
>
> 1、它們不是很佔用內存。這主要取決於你。改變節點擁有給定層數的概率的參數，會使它們比 B 樹更節省內存。
>
> 2、有序集合經常是許多 ZRANGE 或 ZREVRANGE 操作的目標，也就是說，以鏈表的方式遍歷跳錶。通過這種操作，跳錶的緩存局部性至少和其他類型的平衡樹一樣好。
>
> 3、它們更容易實現、調試等等。例如，由於跳錶的簡單性，我收到了一個補丁（已經在 Redis 主分支中），用增強的跳錶實現了 O(log(N))的 ZRANK。它只需要對代碼做很少的修改。

## 小結

本文通過大量篇幅介紹跳錶的工作原理和實現，幫助讀者更進一步的熟悉跳錶這一數據結構的優劣，最後再結合各個數據結構操作的特點進行比對，從而幫助讀者更好的理解這道面試題，建議讀者實現理解跳錶時，儘可能配合執筆模擬來瞭解跳錶的增刪改查詳細過程。

## 參考

- 爲啥 redis 使用跳錶(skiplist)而不是使用 red-black？:<https://www.zhihu.com/question/20202931/answer/16086538>
- Skip List--跳錶（全網最詳細的跳錶文章沒有之一）:<https://www.jianshu.com/p/9d8296562806>
- Redis 對象與底層數據結構詳解:<https://blog.csdn.net/shark_chili3007/article/details/104171986>
- Redis 有序集合(sorted set):<https://www.runoob.com/redis/redis-sorted-sets.html>
- 紅黑樹和跳錶比較:<https://zhuanlan.zhihu.com/p/576984787>
- 爲什麼 redis 的 zset 用跳躍表而不用 b+ tree？:<https://blog.csdn.net/f80407515/article/details/129136998>

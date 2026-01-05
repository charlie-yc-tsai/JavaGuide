---
title: LinkedList 源碼分析
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: LinkedList,雙向鏈表,Deque,插入刪除複雜度,隨機訪問,頭尾操作,List 接口,鏈表結構
  - - meta
    - name: description
      content: 詳解 LinkedList 的數據結構與接口實現，分析頭尾插入刪除的時間複雜度、與 ArrayList 的差異以及不支持隨機訪問的原因。
---

<!-- @include: @article-header.snippet.md -->

## LinkedList 簡介

`LinkedList` 是一個基於雙向鏈表實現的集合類，經常被拿來和 `ArrayList` 做比較。關於 `LinkedList` 和`ArrayList`的詳細對比，我們 [Java 集合常見面試題總結(上)](./java-collection-questions-01.md)有詳細介紹到。

![雙向鏈表](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/bidirectional-linkedlist.png)

不過，我們在項目中一般是不會使用到 `LinkedList` 的，需要用到 `LinkedList` 的場景幾乎都可以使用 `ArrayList` 來代替，並且，性能通常會更好！就連 `LinkedList` 的作者約書亞 · 布洛克（Josh Bloch）自己都說從來不會使用 `LinkedList` 。

![](https://oss.javaguide.cn/github/javaguide/redisimage-20220412110853807.png)

另外，不要下意識地認爲 `LinkedList` 作爲鏈表就最適合元素增刪的場景。我在上面也說了，`LinkedList` 僅僅在頭尾插入或者刪除元素的時候時間複雜度近似 O(1)，其他情況增刪元素的平均時間複雜度都是 O(n) 。

### LinkedList 插入和刪除元素的時間複雜度？

- 頭部插入/刪除：只需要修改頭結點的指針即可完成插入/刪除操作，因此時間複雜度爲 O(1)。
- 尾部插入/刪除：只需要修改尾結點的指針即可完成插入/刪除操作，因此時間複雜度爲 O(1)。
- 指定位置插入/刪除：需要先移動到指定位置，再修改指定節點的指針完成插入/刪除，不過由於有頭尾指針，可以從較近的指針出發，因此需要遍歷平均 n/4 個元素，時間複雜度爲 O(n)。

### LinkedList 爲什麼不能實現 RandomAccess 接口？

`RandomAccess` 是一個標記接口，用來表明實現該接口的類支持隨機訪問（即可以通過索引快速訪問元素）。由於 `LinkedList` 底層數據結構是鏈表，內存地址不連續，只能通過指針來定位，不支持隨機快速訪問，所以不能實現 `RandomAccess` 接口。

## LinkedList 源碼分析

這裏以 JDK1.8 爲例，分析一下 `LinkedList` 的底層核心源碼。

`LinkedList` 的類定義如下：

```java
public class LinkedList<E>
    extends AbstractSequentialList<E>
    implements List<E>, Deque<E>, Cloneable, java.io.Serializable
{
  //...
}
```

`LinkedList` 繼承了 `AbstractSequentialList` ，而 `AbstractSequentialList` 又繼承於 `AbstractList` 。

閱讀過 `ArrayList` 的源碼我們就知道，`ArrayList` 同樣繼承了 `AbstractList` ， 所以 `LinkedList` 會有大部分方法和 `ArrayList` 相似。

`LinkedList` 實現了以下接口：

- `List` : 表明它是一個列表，支持添加、刪除、查找等操作，並且可以通過下標進行訪問。
- `Deque` ：繼承自 `Queue` 接口，具有雙端隊列的特性，支持從兩端插入和刪除元素，方便實現棧和隊列等數據結構。需要注意，`Deque` 的發音爲 "deck" [dɛk]，這個大部分人都會讀錯。
- `Cloneable` ：表明它具有拷貝能力，可以進行深拷貝或淺拷貝操作。
- `Serializable` : 表明它可以進行序列化操作，也就是可以將對象轉換爲字節流進行持久化存儲或網絡傳輸，非常方便。

![LinkedList 類圖](https://oss.javaguide.cn/github/javaguide/java/collection/linkedlist--class-diagram.png)

`LinkedList` 中的元素是通過 `Node` 定義的：

```java
private static class Node<E> {
    E item;// 節點值
    Node<E> next; // 指向的下一個節點（後繼節點）
    Node<E> prev; // 指向的前一個節點（前驅結點）

    // 初始化參數順序分別是：前驅結點、本身節點值、後繼節點
    Node(Node<E> prev, E element, Node<E> next) {
        this.item = element;
        this.next = next;
        this.prev = prev;
    }
}
```

### 初始化

`LinkedList` 中有一個無參構造函數和一個有參構造函數。

```java
// 創建一個空的鏈表對象
public LinkedList() {
}

// 接收一個集合類型作爲參數，會創建一個與傳入集合相同元素的鏈表對象
public LinkedList(Collection<? extends E> c) {
    this();
    addAll(c);
}
```

### 插入元素

`LinkedList` 除了實現了 `List` 接口相關方法，還實現了 `Deque` 接口的很多方法，所以我們有很多種方式插入元素。

我們這裏以 `List` 接口中相關的插入方法爲例進行源碼講解，對應的是`add()` 方法。

`add()` 方法有兩個版本：

- `add(E e)`：用於在 `LinkedList` 的尾部插入元素，即將新元素作爲鏈表的最後一個元素，時間複雜度爲 O(1)。
- `add(int index, E element)`:用於在指定位置插入元素。這種插入方式需要先移動到指定位置，再修改指定節點的指針完成插入/刪除，因此需要移動平均 n/4 個元素，時間複雜度爲 O(n)。

```java
// 在鏈表尾部插入元素
public boolean add(E e) {
    linkLast(e);
    return true;
}

// 在鏈表指定位置插入元素
public void add(int index, E element) {
    // 下標越界檢查
    checkPositionIndex(index);

    // 判斷 index 是不是鏈表尾部位置
    if (index == size)
        // 如果是就直接調用 linkLast 方法將元素節點插入鏈表尾部即可
        linkLast(element);
    else
        // 如果不是則調用 linkBefore 方法將其插入指定元素之前
        linkBefore(element, node(index));
}

// 將元素節點插入到鏈表尾部
void linkLast(E e) {
    // 將最後一個元素賦值（引用傳遞）給節點 l
    final Node<E> l = last;
    // 創建節點，並指定節點前驅爲鏈表尾節點 last，後繼引用爲空
    final Node<E> newNode = new Node<>(l, e, null);
    // 將 last 引用指向新節點
    last = newNode;
    // 判斷尾節點是否爲空
    // 如果 l 是null 意味着這是第一次添加元素
    if (l == null)
        // 如果是第一次添加，將first賦值爲新節點，此時鏈表只有一個元素
        first = newNode;
    else
        // 如果不是第一次添加，將新節點賦值給l（添加前的最後一個元素）的next
        l.next = newNode;
    size++;
    modCount++;
}

// 在指定元素之前插入元素
void linkBefore(E e, Node<E> succ) {
    // assert succ != null;斷言 succ不爲 null
    // 定義一個節點元素保存 succ 的 prev 引用，也就是它的前一節點信息
    final Node<E> pred = succ.prev;
    // 初始化節點，並指明前驅和後繼節點
    final Node<E> newNode = new Node<>(pred, e, succ);
    // 將 succ 節點前驅引用 prev 指向新節點
    succ.prev = newNode;
    // 判斷前驅節點是否爲空，爲空表示 succ 是第一個節點
    if (pred == null)
        // 新節點成爲第一個節點
        first = newNode;
    else
        // succ 節點前驅的後繼引用指向新節點
        pred.next = newNode;
    size++;
    modCount++;
}
```

### 獲取元素

`LinkedList`獲取元素相關的方法一共有 3 個：

1. `getFirst()`：獲取鏈表的第一個元素。
2. `getLast()`：獲取鏈表的最後一個元素。
3. `get(int index)`：獲取鏈表指定位置的元素。

```java
// 獲取鏈表的第一個元素
public E getFirst() {
    final Node<E> f = first;
    if (f == null)
        throw new NoSuchElementException();
    return f.item;
}

// 獲取鏈表的最後一個元素
public E getLast() {
    final Node<E> l = last;
    if (l == null)
        throw new NoSuchElementException();
    return l.item;
}

// 獲取鏈表指定位置的元素
public E get(int index) {
  // 下標越界檢查，如果越界就拋異常
  checkElementIndex(index);
  // 返回鏈表中對應下標的元素
  return node(index).item;
}
```

這裏的核心在於 `node(int index)` 這個方法：

```java
// 返回指定下標的非空節點
Node<E> node(int index) {
    // 斷言下標未越界
    // assert isElementIndex(index);
    // 如果index小於size的二分之一  從前開始查找（向後查找）  反之向前查找
    if (index < (size >> 1)) {
        Node<E> x = first;
        // 遍歷，循環向後查找，直至 i == index
        for (int i = 0; i < index; i++)
            x = x.next;
        return x;
    } else {
        Node<E> x = last;
        for (int i = size - 1; i > index; i--)
            x = x.prev;
        return x;
    }
}
```

`get(int index)` 或 `remove(int index)` 等方法內部都調用了該方法來獲取對應的節點。

從這個方法的源碼可以看出，該方法通過比較索引值與鏈表 size 的一半大小來確定從鏈表頭還是尾開始遍歷。如果索引值小於 size 的一半，就從鏈表頭開始遍歷，反之從鏈表尾開始遍歷。這樣可以在較短的時間內找到目標節點，充分利用了雙向鏈表的特性來提高效率。

### 刪除元素

`LinkedList`刪除元素相關的方法一共有 5 個：

1. `removeFirst()`：刪除並返回鏈表的第一個元素。
2. `removeLast()`：刪除並返回鏈表的最後一個元素。
3. `remove(E e)`：刪除鏈表中首次出現的指定元素，如果不存在該元素則返回 false。
4. `remove(int index)`：刪除指定索引處的元素，並返回該元素的值。
5. `void clear()`：移除此鏈表中的所有元素。

```java
// 刪除並返回鏈表的第一個元素
public E removeFirst() {
    final Node<E> f = first;
    if (f == null)
        throw new NoSuchElementException();
    return unlinkFirst(f);
}

// 刪除並返回鏈表的最後一個元素
public E removeLast() {
    final Node<E> l = last;
    if (l == null)
        throw new NoSuchElementException();
    return unlinkLast(l);
}

// 刪除鏈表中首次出現的指定元素，如果不存在該元素則返回 false
public boolean remove(Object o) {
    // 如果指定元素爲 null，遍歷鏈表找到第一個爲 null 的元素進行刪除
    if (o == null) {
        for (Node<E> x = first; x != null; x = x.next) {
            if (x.item == null) {
                unlink(x);
                return true;
            }
        }
    } else {
        // 如果不爲 null ,遍歷鏈表找到要刪除的節點
        for (Node<E> x = first; x != null; x = x.next) {
            if (o.equals(x.item)) {
                unlink(x);
                return true;
            }
        }
    }
    return false;
}

// 刪除鏈表指定位置的元素
public E remove(int index) {
    // 下標越界檢查，如果越界就拋異常
    checkElementIndex(index);
    return unlink(node(index));
}
```

這裏的核心在於 `unlink(Node<E> x)` 這個方法：

```java
E unlink(Node<E> x) {
    // 斷言 x 不爲 null
    // assert x != null;
    // 獲取當前節點（也就是待刪除節點）的元素
    final E element = x.item;
    // 獲取當前節點的下一個節點
    final Node<E> next = x.next;
    // 獲取當前節點的前一個節點
    final Node<E> prev = x.prev;

    // 如果前一個節點爲空，則說明當前節點是頭節點
    if (prev == null) {
        // 直接讓鏈表頭指向當前節點的下一個節點
        first = next;
    } else { // 如果前一個節點不爲空
        // 將前一個節點的 next 指針指向當前節點的下一個節點
        prev.next = next;
        // 將當前節點的 prev 指針置爲 null，，方便 GC 回收
        x.prev = null;
    }

    // 如果下一個節點爲空，則說明當前節點是尾節點
    if (next == null) {
        // 直接讓鏈表尾指向當前節點的前一個節點
        last = prev;
    } else { // 如果下一個節點不爲空
        // 將下一個節點的 prev 指針指向當前節點的前一個節點
        next.prev = prev;
        // 將當前節點的 next 指針置爲 null，方便 GC 回收
        x.next = null;
    }

    // 將當前節點元素置爲 null，方便 GC 回收
    x.item = null;
    size--;
    modCount++;
    return element;
}
```

`unlink()` 方法的邏輯如下：

1. 首先獲取待刪除節點 x 的前驅和後繼節點；
2. 判斷待刪除節點是否爲頭節點或尾節點：
   - 如果 x 是頭節點，則將 first 指向 x 的後繼節點 next
   - 如果 x 是尾節點，則將 last 指向 x 的前驅節點 prev
   - 如果 x 不是頭節點也不是尾節點，執行下一步操作
3. 將待刪除節點 x 的前驅的後繼指向待刪除節點的後繼 next，斷開 x 和 x.prev 之間的鏈接；
4. 將待刪除節點 x 的後繼的前驅指向待刪除節點的前驅 prev，斷開 x 和 x.next 之間的鏈接；
5. 將待刪除節點 x 的元素置空，修改鏈表長度。

可以參考下圖理解（圖源：[LinkedList 源碼分析(JDK 1.8)](https://www.tianxiaobo.com/2018/01/31/LinkedList-%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90-JDK-1-8/)）：

![unlink 方法邏輯](https://oss.javaguide.cn/github/javaguide/java/collection/linkedlist-unlink.jpg)

### 遍歷鏈表

推薦使用`for-each` 循環來遍歷 `LinkedList` 中的元素， `for-each` 循環最終會轉換成迭代器形式。

```java
LinkedList<String> list = new LinkedList<>();
list.add("apple");
list.add("banana");
list.add("pear");

for (String fruit : list) {
    System.out.println(fruit);
}
```

`LinkedList` 的遍歷的核心就是它的迭代器的實現。

```java
// 雙向迭代器
private class ListItr implements ListIterator<E> {
    // 表示上一次調用 next() 或 previous() 方法時經過的節點；
    private Node<E> lastReturned;
    // 表示下一個要遍歷的節點；
    private Node<E> next;
    // 表示下一個要遍歷的節點的下標，也就是當前節點的後繼節點的下標；
    private int nextIndex;
    // 表示當前遍歷期望的修改計數值，用於和 LinkedList 的 modCount 比較，判斷鏈表是否被其他線程修改過。
    private int expectedModCount = modCount;
    …………
}
```

下面我們對迭代器 `ListItr` 中的核心方法進行詳細介紹。

我們先來看下從頭到尾方向的迭代：

```java
// 判斷還有沒有下一個節點
public boolean hasNext() {
    // 判斷下一個節點的下標是否小於鏈表的大小，如果是則表示還有下一個元素可以遍歷
    return nextIndex < size;
}
// 獲取下一個節點
public E next() {
    // 檢查在迭代過程中鏈表是否被修改過
    checkForComodification();
    // 判斷是否還有下一個節點可以遍歷，如果沒有則拋出 NoSuchElementException 異常
    if (!hasNext())
        throw new NoSuchElementException();
    // 將 lastReturned 指向當前節點
    lastReturned = next;
    // 將 next 指向下一個節點
    next = next.next;
    nextIndex++;
    return lastReturned.item;
}
```

再來看一下從尾到頭方向的迭代：

```java
// 判斷是否還有前一個節點
public boolean hasPrevious() {
    return nextIndex > 0;
}

// 獲取前一個節點
public E previous() {
    // 檢查是否在迭代過程中鏈表被修改
    checkForComodification();
    // 如果沒有前一個節點，則拋出異常
    if (!hasPrevious())
        throw new NoSuchElementException();
    // 將 lastReturned 和 next 指針指向上一個節點
    lastReturned = next = (next == null) ? last : next.prev;
    nextIndex--;
    return lastReturned.item;
}
```

如果需要刪除或插入元素，也可以使用迭代器進行操作。

```java
LinkedList<String> list = new LinkedList<>();
list.add("apple");
list.add(null);
list.add("banana");

//  Collection 接口的 removeIf 方法底層依然是基於迭代器
list.removeIf(Objects::isNull);

for (String fruit : list) {
    System.out.println(fruit);
}
```

迭代器對應的移除元素的方法如下：

```java
// 從列表中刪除上次被返回的元素
public void remove() {
    // 檢查是否在迭代過程中鏈表被修改
    checkForComodification();
    // 如果上次返回的節點爲空，則拋出異常
    if (lastReturned == null)
        throw new IllegalStateException();

    // 獲取當前節點的下一個節點
    Node<E> lastNext = lastReturned.next;
    // 從鏈表中刪除上次返回的節點
    unlink(lastReturned);
    // 修改指針
    if (next == lastReturned)
        next = lastNext;
    else
        nextIndex--;
    // 將上次返回的節點引用置爲 null，方便 GC 回收
    lastReturned = null;
    expectedModCount++;
}
```

## LinkedList 常用方法測試

代碼：

```java
// 創建 LinkedList 對象
LinkedList<String> list = new LinkedList<>();

// 添加元素到鏈表末尾
list.add("apple");
list.add("banana");
list.add("pear");
System.out.println("鏈表內容：" + list);

// 在指定位置插入元素
list.add(1, "orange");
System.out.println("鏈表內容：" + list);

// 獲取指定位置的元素
String fruit = list.get(2);
System.out.println("索引爲 2 的元素：" + fruit);

// 修改指定位置的元素
list.set(3, "grape");
System.out.println("鏈表內容：" + list);

// 刪除指定位置的元素
list.remove(0);
System.out.println("鏈表內容：" + list);

// 刪除第一個出現的指定元素
list.remove("banana");
System.out.println("鏈表內容：" + list);

// 獲取鏈表的長度
int size = list.size();
System.out.println("鏈表長度：" + size);

// 清空鏈表
list.clear();
System.out.println("清空後的鏈表：" + list);
```

輸出：

```plain
索引爲 2 的元素：banana
鏈表內容：[apple, orange, banana, grape]
鏈表內容：[orange, banana, grape]
鏈表內容：[orange, grape]
鏈表長度：2
清空後的鏈表：[]
```

<!-- @include: @article-footer.snippet.md -->

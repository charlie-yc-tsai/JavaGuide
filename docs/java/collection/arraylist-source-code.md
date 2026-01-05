---
title: ArrayList 源碼分析
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: ArrayList,動態數組,ensureCapacity,RandomAccess,擴容機制,序列化,add/remove,索引訪問,性能,Vector 區別,列表實現
  - - meta
    - name: description
      content: 系統梳理 ArrayList 的底層原理與常見用法，包含動態數組結構、擴容策略、接口實現以及與 Vector 的差異與性能特點。
---

<!-- @include: @small-advertisement.snippet.md -->

## ArrayList 簡介

`ArrayList` 的底層是數組隊列，相當於動態數組。與 Java 中的數組相比，它的容量能動態增長。在添加大量元素前，應用程序可以使用`ensureCapacity`操作來增加 `ArrayList` 實例的容量。這可以減少遞增式再分配的數量。

`ArrayList` 繼承於 `AbstractList` ，實現了 `List`, `RandomAccess`, `Cloneable`, `java.io.Serializable` 這些接口。

```java

public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable{

  }
```

- `List` : 表明它是一個列表，支持添加、刪除、查找等操作，並且可以通過下標進行訪問。
- `RandomAccess` ：這是一個標誌接口，表明實現這個接口的 `List` 集合是支持 **快速隨機訪問** 的。在 `ArrayList` 中，我們即可以通過元素的序號快速獲取元素對象，這就是快速隨機訪問。
- `Cloneable` ：表明它具有拷貝能力，可以進行深拷貝或淺拷貝操作。
- `Serializable` : 表明它可以進行序列化操作，也就是可以將對象轉換爲字節流進行持久化存儲或網絡傳輸，非常方便。

![ArrayList 類圖](https://oss.javaguide.cn/github/javaguide/java/collection/arraylist-class-diagram.png)

### ArrayList 和 Vector 的區別?（瞭解即可）

- `ArrayList` 是 `List` 的主要實現類，底層使用 `Object[]`存儲，適用於頻繁的查找工作，線程不安全 。
- `Vector` 是 `List` 的古老實現類，底層使用`Object[]` 存儲，線程安全。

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

### Arraylist 與 LinkedList 區別?

- **是否保證線程安全：** `ArrayList` 和 `LinkedList` 都是不同步的，也就是不保證線程安全；
- **底層數據結構：** `ArrayList` 底層使用的是 **`Object` 數組**；`LinkedList` 底層使用的是 **雙向鏈表** 數據結構（JDK1.6 之前爲循環鏈表，JDK1.7 取消了循環。注意雙向鏈表和雙向循環鏈表的區別，下面有介紹到！）
- **插入和刪除是否受元素位置的影響：**
  - `ArrayList` 採用數組存儲，所以插入和刪除元素的時間複雜度受元素位置的影響。 比如：執行`add(E e)`方法的時候， `ArrayList` 會默認在將指定的元素追加到此列表的末尾，這種情況時間複雜度就是 O(1)。但是如果要在指定位置 i 插入和刪除元素的話（`add(int index, E element)`），時間複雜度就爲 O(n)。因爲在進行上述操作的時候集合中第 i 和第 i 個元素之後的(n-i)個元素都要執行向後位/向前移一位的操作。
  - `LinkedList` 採用鏈表存儲，所以在頭尾插入或者刪除元素不受元素位置的影響（`add(E e)`、`addFirst(E e)`、`addLast(E e)`、`removeFirst()`、 `removeLast()`），時間複雜度爲 O(1)，如果是要在指定位置 `i` 插入和刪除元素的話（`add(int index, E element)`，`remove(Object o)`,`remove(int index)`）， 時間複雜度爲 O(n) ，因爲需要先移動到指定位置再插入和刪除。
- **是否支持快速隨機訪問：** `LinkedList` 不支持高效的隨機元素訪問，而 `ArrayList`（實現了 `RandomAccess` 接口） 支持。快速隨機訪問就是通過元素的序號快速獲取元素對象(對應於`get(int index)`方法)。
- **內存空間佔用：** `ArrayList` 的空間浪費主要體現在在 list 列表的結尾會預留一定的容量空間，而 LinkedList 的空間花費則體現在它的每一個元素都需要消耗比 ArrayList 更多的空間（因爲要存放直接後繼和直接前驅以及數據）。

## ArrayList 核心源碼解讀

這裏以 JDK1.8 爲例，分析一下 `ArrayList` 的底層源碼。

```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    private static final long serialVersionUID = 8683452581122892189L;

    /**
     * 默認初始容量大小
     */
    private static final int DEFAULT_CAPACITY = 10;

    /**
     * 空數組（用於空實例）。
     */
    private static final Object[] EMPTY_ELEMENTDATA = {};

    //用於默認大小空實例的共享空數組實例。
    //我們把它從EMPTY_ELEMENTDATA數組中區分出來，以知道在添加第一個元素時容量需要增加多少。
    private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};

    /**
     * 保存ArrayList數據的數組
     */
    transient Object[] elementData; // non-private to simplify nested class access

    /**
     * ArrayList 所包含的元素個數
     */
    private int size;

    /**
     * 帶初始容量參數的構造函數（用戶可以在創建ArrayList對象時自己指定集合的初始大小）
     */
    public ArrayList(int initialCapacity) {
        if (initialCapacity > 0) {
            //如果傳入的參數大於0，創建initialCapacity大小的數組
            this.elementData = new Object[initialCapacity];
        } else if (initialCapacity == 0) {
            //如果傳入的參數等於0，創建空數組
            this.elementData = EMPTY_ELEMENTDATA;
        } else {
            //其他情況，拋出異常
            throw new IllegalArgumentException("Illegal Capacity: " +
                    initialCapacity);
        }
    }

    /**
     * 默認無參構造函數
     * DEFAULTCAPACITY_EMPTY_ELEMENTDATA 爲0.初始化爲10，也就是說初始其實是空數組 當添加第一個元素的時候數組容量才變成10
     */
    public ArrayList() {
        this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
    }

    /**
     * 構造一個包含指定集合的元素的列表，按照它們由集合的迭代器返回的順序。
     */
    public ArrayList(Collection<? extends E> c) {
        //將指定集合轉換爲數組
        elementData = c.toArray();
        //如果elementData數組的長度不爲0
        if ((size = elementData.length) != 0) {
            // 如果elementData不是Object類型數據（c.toArray可能返回的不是Object類型的數組所以加上下面的語句用於判斷）
            if (elementData.getClass() != Object[].class)
                //將原來不是Object類型的elementData數組的內容，賦值給新的Object類型的elementData數組
                elementData = Arrays.copyOf(elementData, size, Object[].class);
        } else {
            // 其他情況，用空數組代替
            this.elementData = EMPTY_ELEMENTDATA;
        }
    }

    /**
     * 修改這個ArrayList實例的容量是列表的當前大小。 應用程序可以使用此操作來最小化ArrayList實例的存儲。
     */
    public void trimToSize() {
        modCount++;
        if (size < elementData.length) {
            elementData = (size == 0)
                    ? EMPTY_ELEMENTDATA
                    : Arrays.copyOf(elementData, size);
        }
    }
//下面是ArrayList的擴容機制
//ArrayList的擴容機制提高了性能，如果每次只擴充一個，
//那麼頻繁的插入會導致頻繁的拷貝，降低性能，而ArrayList的擴容機制避免了這種情況。

    /**
     * 如有必要，增加此ArrayList實例的容量，以確保它至少能容納元素的數量
     *
     * @param minCapacity 所需的最小容量
     */
    public void ensureCapacity(int minCapacity) {
        // 如果不是默認空數組，則minExpand的值爲0；
        // 如果是默認空數組，則minExpand的值爲10
        int minExpand = (elementData != DEFAULTCAPACITY_EMPTY_ELEMENTDATA)
                // 如果不是默認元素表，則可以使用任意大小
                ? 0
                // 如果是默認空數組，它應該已經是默認大小
                : DEFAULT_CAPACITY;

        // 如果最小容量大於已有的最大容量
        if (minCapacity > minExpand) {
            // 根據需要的最小容量，確保容量足夠
            ensureExplicitCapacity(minCapacity);
        }
    }


    // 根據給定的最小容量和當前數組元素來計算所需容量。
    private static int calculateCapacity(Object[] elementData, int minCapacity) {
        // 如果當前數組元素爲空數組（初始情況），返回默認容量和最小容量中的較大值作爲所需容量
        if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
            return Math.max(DEFAULT_CAPACITY, minCapacity);
        }
        // 否則直接返回最小容量
        return minCapacity;
    }

    // 確保內部容量達到指定的最小容量。
    private void ensureCapacityInternal(int minCapacity) {
        ensureExplicitCapacity(calculateCapacity(elementData, minCapacity));
    }

    //判斷是否需要擴容
    private void ensureExplicitCapacity(int minCapacity) {
        modCount++;
        // overflow-conscious code
        if (minCapacity - elementData.length > 0)
            //調用grow方法進行擴容，調用此方法代表已經開始擴容了
            grow(minCapacity);
    }

    /**
     * 要分配的最大數組大小
     */
    private static final int MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8;

    /**
     * ArrayList擴容的核心方法。
     */
    private void grow(int minCapacity) {
        // oldCapacity爲舊容量，newCapacity爲新容量
        int oldCapacity = elementData.length;
        //將oldCapacity 右移一位，其效果相當於oldCapacity /2，
        //我們知道位運算的速度遠遠快於整除運算，整句運算式的結果就是將新容量更新爲舊容量的1.5倍，
        int newCapacity = oldCapacity + (oldCapacity >> 1);
        //然後檢查新容量是否大於最小需要容量，若還是小於最小需要容量，那麼就把最小需要容量當作數組的新容量，
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        //再檢查新容量是否超出了ArrayList所定義的最大容量，
        //若超出了，則調用hugeCapacity()來比較minCapacity和 MAX_ARRAY_SIZE，
        //如果minCapacity大於MAX_ARRAY_SIZE，則新容量則爲Integer.MAX_VALUE，否則，新容量大小則爲 MAX_ARRAY_SIZE。
        if (newCapacity - MAX_ARRAY_SIZE > 0)
            newCapacity = hugeCapacity(minCapacity);
        // minCapacity is usually close to size, so this is a win:
        elementData = Arrays.copyOf(elementData, newCapacity);
    }

    //比較minCapacity和 MAX_ARRAY_SIZE
    private static int hugeCapacity(int minCapacity) {
        if (minCapacity < 0) // overflow
            throw new OutOfMemoryError();
        return (minCapacity > MAX_ARRAY_SIZE) ?
                Integer.MAX_VALUE :
                MAX_ARRAY_SIZE;
    }

    /**
     * 返回此列表中的元素數。
     */
    public int size() {
        return size;
    }

    /**
     * 如果此列表不包含元素，則返回 true 。
     */
    public boolean isEmpty() {
        //注意=和==的區別
        return size == 0;
    }

    /**
     * 如果此列表包含指定的元素，則返回true 。
     */
    public boolean contains(Object o) {
        //indexOf()方法：返回此列表中指定元素的首次出現的索引，如果此列表不包含此元素，則爲-1
        return indexOf(o) >= 0;
    }

    /**
     * 返回此列表中指定元素的首次出現的索引，如果此列表不包含此元素，則爲-1
     */
    public int indexOf(Object o) {
        if (o == null) {
            for (int i = 0; i < size; i++)
                if (elementData[i] == null)
                    return i;
        } else {
            for (int i = 0; i < size; i++)
                //equals()方法比較
                if (o.equals(elementData[i]))
                    return i;
        }
        return -1;
    }

    /**
     * 返回此列表中指定元素的最後一次出現的索引，如果此列表不包含元素，則返回-1。.
     */
    public int lastIndexOf(Object o) {
        if (o == null) {
            for (int i = size - 1; i >= 0; i--)
                if (elementData[i] == null)
                    return i;
        } else {
            for (int i = size - 1; i >= 0; i--)
                if (o.equals(elementData[i]))
                    return i;
        }
        return -1;
    }

    /**
     * 返回此ArrayList實例的淺拷貝。 （元素本身不被複制。）
     */
    public Object clone() {
        try {
            ArrayList<?> v = (ArrayList<?>) super.clone();
            //Arrays.copyOf功能是實現數組的複製，返回複製後的數組。參數是被複制的數組和複製的長度
            v.elementData = Arrays.copyOf(elementData, size);
            v.modCount = 0;
            return v;
        } catch (CloneNotSupportedException e) {
            // 這不應該發生，因爲我們是可以克隆的
            throw new InternalError(e);
        }
    }

    /**
     * 以正確的順序（從第一個到最後一個元素）返回一個包含此列表中所有元素的數組。
     * 返回的數組將是“安全的”，因爲該列表不保留對它的引用。
     * （換句話說，這個方法必須分配一個新的數組）。
     * 因此，調用者可以自由地修改返回的數組結構。
     * 注意：如果元素是引用類型，修改元素的內容會影響到原列表中的對象。
     * 此方法充當基於數組和基於集合的API之間的橋樑。
     */
    public Object[] toArray() {
        return Arrays.copyOf(elementData, size);
    }

    /**
     * 以正確的順序返回一個包含此列表中所有元素的數組（從第一個到最後一個元素）;
     * 返回的數組的運行時類型是指定數組的運行時類型。 如果列表適合指定的數組，則返回其中。
     * 否則，將爲指定數組的運行時類型和此列表的大小分配一個新數組。
     * 如果列表適用於指定的數組，其餘空間（即數組的列表數量多於此元素），則緊跟在集合結束後的數組中的元素設置爲null 。
     * （這僅在調用者知道列表不包含任何空元素的情況下才能確定列表的長度。）
     */
    @SuppressWarnings("unchecked")
    public <T> T[] toArray(T[] a) {
        if (a.length < size)
            // 新建一個運行時類型的數組，但是ArrayList數組的內容
            return (T[]) Arrays.copyOf(elementData, size, a.getClass());
        //調用System提供的arraycopy()方法實現數組之間的複製
        System.arraycopy(elementData, 0, a, 0, size);
        if (a.length > size)
            a[size] = null;
        return a;
    }

    // Positional Access Operations

    @SuppressWarnings("unchecked")
    E elementData(int index) {
        return (E) elementData[index];
    }

    /**
     * 返回此列表中指定位置的元素。
     */
    public E get(int index) {
        rangeCheck(index);

        return elementData(index);
    }

    /**
     * 用指定的元素替換此列表中指定位置的元素。
     */
    public E set(int index, E element) {
        //對index進行界限檢查
        rangeCheck(index);

        E oldValue = elementData(index);
        elementData[index] = element;
        //返回原來在這個位置的元素
        return oldValue;
    }

    /**
     * 將指定的元素追加到此列表的末尾。
     */
    public boolean add(E e) {
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        //這裏看到ArrayList添加元素的實質就相當於爲數組賦值
        elementData[size++] = e;
        return true;
    }

    /**
     * 在此列表中的指定位置插入指定的元素。
     * 先調用 rangeCheckForAdd 對index進行界限檢查；然後調用 ensureCapacityInternal 方法保證capacity足夠大；
     * 再將從index開始之後的所有成員後移一個位置；將element插入index位置；最後size加1。
     */
    public void add(int index, E element) {
        rangeCheckForAdd(index);

        ensureCapacityInternal(size + 1);  // Increments modCount!!
        //arraycopy()這個實現數組之間複製的方法一定要看一下，下面就用到了arraycopy()方法實現數組自己複製自己
        System.arraycopy(elementData, index, elementData, index + 1,
                size - index);
        elementData[index] = element;
        size++;
    }

    /**
     * 刪除該列表中指定位置的元素。 將任何後續元素移動到左側（從其索引中減去一個元素）。
     */
    public E remove(int index) {
        rangeCheck(index);

        modCount++;
        E oldValue = elementData(index);

        int numMoved = size - index - 1;
        if (numMoved > 0)
            System.arraycopy(elementData, index + 1, elementData, index,
                    numMoved);
        elementData[--size] = null; // clear to let GC do its work
        //從列表中刪除的元素
        return oldValue;
    }

    /**
     * 從列表中刪除指定元素的第一個出現（如果存在）。 如果列表不包含該元素，則它不會更改。
     * 返回true，如果此列表包含指定的元素
     */
    public boolean remove(Object o) {
        if (o == null) {
            for (int index = 0; index < size; index++)
                if (elementData[index] == null) {
                    fastRemove(index);
                    return true;
                }
        } else {
            for (int index = 0; index < size; index++)
                if (o.equals(elementData[index])) {
                    fastRemove(index);
                    return true;
                }
        }
        return false;
    }

    /*
     * 該方法爲私有的移除方法，跳過了邊界檢查，並且不返回被移除的值。
     */
    private void fastRemove(int index) {
        modCount++;
        int numMoved = size - index - 1;
        if (numMoved > 0)
            System.arraycopy(elementData, index + 1, elementData, index,
                    numMoved);
        elementData[--size] = null; // 在移除元素後，將該位置的元素設爲 null，以便垃圾回收器（GC）能夠回收該元素。
    }

    /**
     * 從列表中刪除所有元素。
     */
    public void clear() {
        modCount++;

        // 把數組中所有的元素的值設爲null
        for (int i = 0; i < size; i++)
            elementData[i] = null;

        size = 0;
    }

    /**
     * 按指定集合的Iterator返回的順序將指定集合中的所有元素追加到此列表的末尾。
     */
    public boolean addAll(Collection<? extends E> c) {
        Object[] a = c.toArray();
        int numNew = a.length;
        ensureCapacityInternal(size + numNew);  // Increments modCount
        System.arraycopy(a, 0, elementData, size, numNew);
        size += numNew;
        return numNew != 0;
    }

    /**
     * 將指定集合中的所有元素插入到此列表中，從指定的位置開始。
     */
    public boolean addAll(int index, Collection<? extends E> c) {
        rangeCheckForAdd(index);

        Object[] a = c.toArray();
        int numNew = a.length;
        ensureCapacityInternal(size + numNew);  // Increments modCount

        int numMoved = size - index;
        if (numMoved > 0)
            System.arraycopy(elementData, index, elementData, index + numNew,
                    numMoved);

        System.arraycopy(a, 0, elementData, index, numNew);
        size += numNew;
        return numNew != 0;
    }

    /**
     * 從此列表中刪除所有索引爲fromIndex （含）和toIndex之間的元素。
     * 將任何後續元素移動到左側（減少其索引）。
     */
    protected void removeRange(int fromIndex, int toIndex) {
        modCount++;
        int numMoved = size - toIndex;
        System.arraycopy(elementData, toIndex, elementData, fromIndex,
                numMoved);

        // clear to let GC do its work
        int newSize = size - (toIndex - fromIndex);
        for (int i = newSize; i < size; i++) {
            elementData[i] = null;
        }
        size = newSize;
    }

    /**
     * 檢查給定的索引是否在範圍內。
     */
    private void rangeCheck(int index) {
        if (index >= size)
            throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
    }

    /**
     * add和addAll使用的rangeCheck的一個版本
     */
    private void rangeCheckForAdd(int index) {
        if (index > size || index < 0)
            throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
    }

    /**
     * 返回IndexOutOfBoundsException細節信息
     */
    private String outOfBoundsMsg(int index) {
        return "Index: " + index + ", Size: " + size;
    }

    /**
     * 從此列表中刪除指定集合中包含的所有元素。
     */
    public boolean removeAll(Collection<?> c) {
        Objects.requireNonNull(c);
        //如果此列表被修改則返回true
        return batchRemove(c, false);
    }

    /**
     * 僅保留此列表中包含在指定集合中的元素。
     * 換句話說，從此列表中刪除其中不包含在指定集合中的所有元素。
     */
    public boolean retainAll(Collection<?> c) {
        Objects.requireNonNull(c);
        return batchRemove(c, true);
    }


    /**
     * 從列表中的指定位置開始，返回列表中的元素（按正確順序）的列表迭代器。
     * 指定的索引表示初始調用將返回的第一個元素爲next 。 初始調用previous將返回指定索引減1的元素。
     * 返回的列表迭代器是fail-fast 。
     */
    public ListIterator<E> listIterator(int index) {
        if (index < 0 || index > size)
            throw new IndexOutOfBoundsException("Index: " + index);
        return new ListItr(index);
    }

    /**
     * 返回列表中的列表迭代器（按適當的順序）。
     * 返回的列表迭代器是fail-fast 。
     */
    public ListIterator<E> listIterator() {
        return new ListItr(0);
    }

    /**
     * 以正確的順序返回該列表中的元素的迭代器。
     * 返回的迭代器是fail-fast 。
     */
    public Iterator<E> iterator() {
        return new Itr();
    }
```

## ArrayList 擴容機制分析

### 先從 ArrayList 的構造函數說起

ArrayList 有三種方式來初始化，構造方法源碼如下（JDK8）：

```java
/**
 * 默認初始容量大小
 */
private static final int DEFAULT_CAPACITY = 10;

private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};

/**
 * 默認構造函數，使用初始容量10構造一個空列表(無參數構造)
 */
public ArrayList() {
    this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
}

/**
 * 帶初始容量參數的構造函數。（用戶自己指定容量）
 */
public ArrayList(int initialCapacity) {
    if (initialCapacity > 0) {//初始容量大於0
        //創建initialCapacity大小的數組
        this.elementData = new Object[initialCapacity];
    } else if (initialCapacity == 0) {//初始容量等於0
        //創建空數組
        this.elementData = EMPTY_ELEMENTDATA;
    } else {//初始容量小於0，拋出異常
        throw new IllegalArgumentException("Illegal Capacity: " + initialCapacity);
    }
}


/**
 *構造包含指定collection元素的列表，這些元素利用該集合的迭代器按順序返回
 *如果指定的集合爲null，throws NullPointerException。
 */
public ArrayList(Collection<? extends E> c) {
    elementData = c.toArray();
    if ((size = elementData.length) != 0) {
        // c.toArray might (incorrectly) not return Object[] (see 6260652)
        if (elementData.getClass() != Object[].class)
            elementData = Arrays.copyOf(elementData, size, Object[].class);
    } else {
        // replace with empty array.
        this.elementData = EMPTY_ELEMENTDATA;
    }
}
```

細心的同學一定會發現：**以無參數構造方法創建 `ArrayList` 時，實際上初始化賦值的是一個空數組。當真正對數組進行添加元素操作時，才真正分配容量。即向數組中添加第一個元素時，數組容量擴爲 10。** 下面在我們分析 `ArrayList` 擴容時會講到這一點內容！

> 補充：JDK6 new 無參構造的 `ArrayList` 對象時，直接創建了長度是 10 的 `Object[]` 數組 `elementData` 。

### 一步一步分析 ArrayList 擴容機制

這裏以無參構造函數創建的 `ArrayList` 爲例分析。

#### add 方法

```java
/**
* 將指定的元素追加到此列表的末尾。
*/
public boolean add(E e) {
    // 加元素之前，先調用ensureCapacityInternal方法
    ensureCapacityInternal(size + 1);  // Increments modCount!!
    // 這裏看到ArrayList添加元素的實質就相當於爲數組賦值
    elementData[size++] = e;
    return true;
}
```

**注意**：JDK11 移除了 `ensureCapacityInternal()` 和 `ensureExplicitCapacity()` 方法

`ensureCapacityInternal` 方法的源碼如下：

```java
// 根據給定的最小容量和當前數組元素來計算所需容量。
private static int calculateCapacity(Object[] elementData, int minCapacity) {
    // 如果當前數組元素爲空數組（初始情況），返回默認容量和最小容量中的較大值作爲所需容量
    if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
        return Math.max(DEFAULT_CAPACITY, minCapacity);
    }
    // 否則直接返回最小容量
    return minCapacity;
}

// 確保內部容量達到指定的最小容量。
private void ensureCapacityInternal(int minCapacity) {
    ensureExplicitCapacity(calculateCapacity(elementData, minCapacity));
}
```

`ensureCapacityInternal` 方法非常簡單，內部直接調用了 `ensureExplicitCapacity` 方法：

```java
//判斷是否需要擴容
private void ensureExplicitCapacity(int minCapacity) {
    modCount++;
    //判斷當前數組容量是否足以存儲minCapacity個元素
    if (minCapacity - elementData.length > 0)
        //調用grow方法進行擴容
        grow(minCapacity);
}
```

我們來仔細分析一下：

- 當我們要 `add` 進第 1 個元素到 `ArrayList` 時，`elementData.length` 爲 0 （因爲還是一個空的 list），因爲執行了 `ensureCapacityInternal()` 方法 ，所以 `minCapacity` 此時爲 10。此時，`minCapacity - elementData.length > 0`成立，所以會進入 `grow(minCapacity)` 方法。
- 當 `add` 第 2 個元素時，`minCapacity` 爲 2，此時 `elementData.length`(容量)在添加第一個元素後擴容成 `10` 了。此時，`minCapacity - elementData.length > 0` 不成立，所以不會進入 （執行）`grow(minCapacity)` 方法。
- 添加第 3、4···到第 10 個元素時，依然不會執行 grow 方法，數組容量都爲 10。

直到添加第 11 個元素，`minCapacity`(爲 11)比 `elementData.length`（爲 10）要大。進入 `grow` 方法進行擴容。

#### grow 方法

```java
/**
 * 要分配的最大數組大小
 */
private static final int MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8;

/**
 * ArrayList擴容的核心方法。
 */
private void grow(int minCapacity) {
    // oldCapacity爲舊容量，newCapacity爲新容量
    int oldCapacity = elementData.length;
    // 將oldCapacity 右移一位，其效果相當於oldCapacity /2，
    // 我們知道位運算的速度遠遠快於整除運算，整句運算式的結果就是將新容量更新爲舊容量的1.5倍，
    int newCapacity = oldCapacity + (oldCapacity >> 1);

    // 然後檢查新容量是否大於最小需要容量，若還是小於最小需要容量，那麼就把最小需要容量當作數組的新容量，
    if (newCapacity - minCapacity < 0)
        newCapacity = minCapacity;

    // 如果新容量大於 MAX_ARRAY_SIZE,進入(執行) `hugeCapacity()` 方法來比較 minCapacity 和 MAX_ARRAY_SIZE，
    // 如果minCapacity大於最大容量，則新容量則爲`Integer.MAX_VALUE`，否則，新容量大小則爲 MAX_ARRAY_SIZE 即爲 `Integer.MAX_VALUE - 8`。
    if (newCapacity - MAX_ARRAY_SIZE > 0)
        newCapacity = hugeCapacity(minCapacity);

    // minCapacity is usually close to size, so this is a win:
    elementData = Arrays.copyOf(elementData, newCapacity);
}
```

**`int newCapacity = oldCapacity + (oldCapacity >> 1)`,所以 ArrayList 每次擴容之後容量都會變爲原來的 1.5 倍左右（oldCapacity 爲偶數就是 1.5 倍，否則是 1.5 倍左右）！** 奇偶不同，比如：10+10/2 = 15, 33+33/2=49。如果是奇數的話會丟掉小數.

> ">>"（移位運算符）：>>1 右移一位相當於除 2，右移 n 位相當於除以 2 的 n 次方。這裏 oldCapacity 明顯右移了 1 位所以相當於 oldCapacity /2。對於大數據的 2 進制運算,位移運算符比那些普通運算符的運算要快很多,因爲程序僅僅移動一下而已,不去計算,這樣提高了效率,節省了資源

**我們再來通過例子探究一下`grow()` 方法：**

- 當 `add` 第 1 個元素時，`oldCapacity` 爲 0，經比較後第一個 if 判斷成立，`newCapacity = minCapacity`(爲 10)。但是第二個 if 判斷不會成立，即 `newCapacity` 不比 `MAX_ARRAY_SIZE` 大，則不會進入 `hugeCapacity` 方法。數組容量爲 10，`add` 方法中 return true,size 增爲 1。
- 當 `add` 第 11 個元素進入 `grow` 方法時，`newCapacity` 爲 15，比 `minCapacity`（爲 11）大，第一個 if 判斷不成立。新容量沒有大於數組最大 size，不會進入 `hugeCapacity` 方法。數組容量擴爲 15，add 方法中 return true,size 增爲 11。
- 以此類推······

**這裏補充一點比較重要，但是容易被忽視掉的知識點：**

- Java 中的 `length`屬性是針對數組說的,比如說你聲明瞭一個數組,想知道這個數組的長度則用到了 length 這個屬性.
- Java 中的 `length()` 方法是針對字符串說的,如果想看這個字符串的長度則用到 `length()` 這個方法.
- Java 中的 `size()` 方法是針對泛型集合說的,如果想看這個泛型有多少個元素,就調用此方法來查看!

#### hugeCapacity() 方法

從上面 `grow()` 方法源碼我們知道：如果新容量大於 `MAX_ARRAY_SIZE`,進入(執行) `hugeCapacity()` 方法來比較 `minCapacity` 和 `MAX_ARRAY_SIZE`，如果 `minCapacity` 大於最大容量，則新容量則爲`Integer.MAX_VALUE`，否則，新容量大小則爲 `MAX_ARRAY_SIZE` 即爲 `Integer.MAX_VALUE - 8`。

```java
private static int hugeCapacity(int minCapacity) {
    if (minCapacity < 0) // overflow
        throw new OutOfMemoryError();
    // 對minCapacity和MAX_ARRAY_SIZE進行比較
    // 若minCapacity大，將Integer.MAX_VALUE作爲新數組的大小
    // 若MAX_ARRAY_SIZE大，將MAX_ARRAY_SIZE作爲新數組的大小
    // MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8;
    return (minCapacity > MAX_ARRAY_SIZE) ?
        Integer.MAX_VALUE :
        MAX_ARRAY_SIZE;
}
```

### `System.arraycopy()` 和 `Arrays.copyOf()`方法

閱讀源碼的話，我們就會發現 `ArrayList` 中大量調用了這兩個方法。比如：我們上面講的擴容操作以及`add(int index, E element)`、`toArray()` 等方法中都用到了該方法！

#### `System.arraycopy()` 方法

源碼：

```java
    // 我們發現 arraycopy 是一個 native 方法,接下來我們解釋一下各個參數的具體意義
    /**
    *   複製數組
    * @param src 源數組
    * @param srcPos 源數組中的起始位置
    * @param dest 目標數組
    * @param destPos 目標數組中的起始位置
    * @param length 要複製的數組元素的數量
    */
    public static native void arraycopy(Object src,  int  srcPos,
                                        Object dest, int destPos,
                                        int length);
```

場景：

```java
    /**
     * 在此列表中的指定位置插入指定的元素。
     *先調用 rangeCheckForAdd 對index進行界限檢查；然後調用 ensureCapacityInternal 方法保證capacity足夠大；
     *再將從index開始之後的所有成員後移一個位置；將element插入index位置；最後size加1。
     */
    public void add(int index, E element) {
        rangeCheckForAdd(index);

        ensureCapacityInternal(size + 1);  // Increments modCount!!
        //arraycopy()方法實現數組自己複製自己
        //elementData:源數組;index:源數組中的起始位置;elementData：目標數組；index + 1：目標數組中的起始位置； size - index：要複製的數組元素的數量；
        System.arraycopy(elementData, index, elementData, index + 1, size - index);
        elementData[index] = element;
        size++;
    }
```

我們寫一個簡單的方法測試以下：

```java
public class ArraycopyTest {

  public static void main(String[] args) {
    // TODO Auto-generated method stub
    int[] a = new int[10];
    a[0] = 0;
    a[1] = 1;
    a[2] = 2;
    a[3] = 3;
    System.arraycopy(a, 2, a, 3, 3);
    a[2]=99;
    for (int i = 0; i < a.length; i++) {
      System.out.print(a[i] + " ");
    }
  }

}
```

結果：

```plain
0 1 99 2 3 0 0 0 0 0
```

#### `Arrays.copyOf()`方法

源碼：

```java
    public static int[] copyOf(int[] original, int newLength) {
      // 申請一個新的數組
        int[] copy = new int[newLength];
  // 調用System.arraycopy,將源數組中的數據進行拷貝,並返回新的數組
        System.arraycopy(original, 0, copy, 0,
                         Math.min(original.length, newLength));
        return copy;
    }
```

場景：

```java
   /**
     以正確的順序返回一個包含此列表中所有元素的數組（從第一個到最後一個元素）; 返回的數組的運行時類型是指定數組的運行時類型。
     */
    public Object[] toArray() {
    //elementData：要複製的數組；size：要複製的長度
        return Arrays.copyOf(elementData, size);
    }
```

個人覺得使用 `Arrays.copyOf()`方法主要是爲了給原有數組擴容，測試代碼如下：

```java
public class ArrayscopyOfTest {

  public static void main(String[] args) {
    int[] a = new int[3];
    a[0] = 0;
    a[1] = 1;
    a[2] = 2;
    int[] b = Arrays.copyOf(a, 10);
    System.out.println("b.length"+b.length);
  }
}
```

結果：

```plain
10
```

#### 兩者聯繫和區別

**聯繫：**

看兩者源代碼可以發現 `copyOf()`內部實際調用了 `System.arraycopy()` 方法

**區別：**

`arraycopy()` 需要目標數組，將原數組拷貝到你自己定義的數組裏或者原數組，而且可以選擇拷貝的起點和長度以及放入新數組中的位置 `copyOf()` 是系統自動在內部新建一個數組，並返回該數組。

### `ensureCapacity`方法

`ArrayList` 源碼中有一個 `ensureCapacity` 方法不知道大家注意到沒有，這個方法 `ArrayList` 內部沒有被調用過，所以很顯然是提供給用戶調用的，那麼這個方法有什麼作用呢？

```java
    /**
    如有必要，增加此 ArrayList 實例的容量，以確保它至少可以容納由minimum capacity參數指定的元素數。
     *
     * @param   minCapacity   所需的最小容量
     */
    public void ensureCapacity(int minCapacity) {
        int minExpand = (elementData != DEFAULTCAPACITY_EMPTY_ELEMENTDATA)
            // any size if not default element table
            ? 0
            // larger than default for default empty table. It's already
            // supposed to be at default size.
            : DEFAULT_CAPACITY;

        if (minCapacity > minExpand) {
            ensureExplicitCapacity(minCapacity);
        }
    }

```

理論上來說，最好在向 `ArrayList` 添加大量元素之前用 `ensureCapacity` 方法，以減少增量重新分配的次數

我們通過下面的代碼實際測試以下這個方法的效果：

```java
public class EnsureCapacityTest {
  public static void main(String[] args) {
    ArrayList<Object> list = new ArrayList<Object>();
    final int N = 10000000;
    long startTime = System.currentTimeMillis();
    for (int i = 0; i < N; i++) {
      list.add(i);
    }
    long endTime = System.currentTimeMillis();
    System.out.println("使用ensureCapacity方法前："+(endTime - startTime));

  }
}
```

運行結果：

```plain
使用ensureCapacity方法前：2158
```

```java
public class EnsureCapacityTest {
    public static void main(String[] args) {
        ArrayList<Object> list = new ArrayList<Object>();
        final int N = 10000000;
        long startTime1 = System.currentTimeMillis();
        list.ensureCapacity(N);
        for (int i = 0; i < N; i++) {
            list.add(i);
        }
        long endTime1 = System.currentTimeMillis();
        System.out.println("使用ensureCapacity方法後："+(endTime1 - startTime1));
    }
}
```

運行結果：

```plain
使用ensureCapacity方法後：1773
```

通過運行結果，我們可以看出向 `ArrayList` 添加大量元素之前使用`ensureCapacity` 方法可以提升性能。不過，這個性能差距幾乎可以忽略不計。而且，實際項目根本也不可能往 `ArrayList` 裏面添加這麼多元素。

<!-- @include: @article-footer.snippet.md -->

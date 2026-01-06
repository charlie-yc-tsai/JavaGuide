---
title: 線性數據結構
category: 計算機基礎
tag:
  - 數據結構
head:
  - - meta
    - name: keywords
      content: 數組,鏈表,棧,隊列,雙端隊列,複雜度分析,隨機訪問,插入刪除
  - - meta
    - name: description
      content: 總結數組/鏈表/棧/隊列的特性與操作，配合複雜度分析與典型應用，掌握線性結構的選型與實現。
---

## 1. 數組

**數組（Array）** 是一種很常見的數據結構。它由相同類型的元素（element）組成，並且是使用一塊連續的內存來存儲。

我們直接可以利用元素的索引（index）可以計算出該元素對應的存儲地址。

數組的特點是：**提供隨機訪問** 並且容量有限。

```java
假如數組的長度爲 n。
訪問：O（1）//訪問特定位置的元素
插入：O（n ）//最壞的情況發生在插入發生在數組的首部並需要移動所有元素時
刪除：O（n）//最壞的情況發生在刪除數組的開頭髮生並需要移動第一元素後面所有的元素時
```

![數組](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/array.png)

## 2. 鏈表

### 2.1. 鏈表簡介

**鏈表（LinkedList）** 雖然是一種線性表，但是並不會按線性的順序存儲數據，使用的不是連續的內存空間來存儲數據。

鏈表的插入和刪除操作的複雜度爲 O(1) ，只需要知道目標位置元素的上一個元素即可。但是，在查找一個節點或者訪問特定位置的節點的時候複雜度爲 O(n) 。

使用鏈表結構可以克服數組需要預先知道數據大小的缺點，鏈表結構可以充分利用計算機內存空間,實現靈活的內存動態管理。但鏈表不會節省空間，相比於數組會佔用更多的空間，因爲鏈表中每個節點存放的還有指向其他節點的指針。除此之外，鏈表不具有數組隨機讀取的優點。

### 2.2. 鏈表分類

**常見鏈表分類：**

1. 單鏈表
2. 雙向鏈表
3. 循環鏈表
4. 雙向循環鏈表

```java
假如鏈表中有n個元素。
訪問：O（n）//訪問特定位置的元素
插入刪除：O（1）//必須要要知道插入元素的位置
```

#### 2.2.1. 單鏈表

**單鏈表** 單向鏈表只有一個方向，結點只有一個後繼指針 next 指向後面的節點。因此，鏈表這種數據結構通常在物理內存上是不連續的。我們習慣性地把第一個結點叫作頭結點，鏈表通常有一個不保存任何值的 head 節點(頭結點)，通過頭結點我們可以遍歷整個鏈表。尾結點通常指向 null。

![單鏈表](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/single-linkedlist.png)

#### 2.2.2. 循環鏈表

**循環鏈表** 其實是一種特殊的單鏈表，和單鏈表不同的是循環鏈表的尾結點不是指向 null，而是指向鏈表的頭結點。

![循環鏈表](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/circular-linkedlist.png)

#### 2.2.3. 雙向鏈表

**雙向鏈表** 包含兩個指針，一個 prev 指向前一個節點，一個 next 指向後一個節點。

![雙向鏈表](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/bidirectional-linkedlist.png)

#### 2.2.4. 雙向循環鏈表

**雙向循環鏈表** 最後一個節點的 next 指向 head，而 head 的 prev 指向最後一個節點，構成一個環。

![雙向循環鏈表](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/bidirectional-circular-linkedlist.png)

### 2.3. 應用場景

- 如果需要支持隨機訪問的話，鏈表沒辦法做到。
- 如果需要存儲的數據元素的個數不確定，並且需要經常添加和刪除數據的話，使用鏈表比較合適。
- 如果需要存儲的數據元素的個數確定，並且不需要經常添加和刪除數據的話，使用數組比較合適。

### 2.4. 數組 vs 鏈表

- 數組支持隨機訪問，而鏈表不支持。
- 數組使用的是連續內存空間對 CPU 的緩存機制友好，鏈表則相反。
- 數組的大小固定，而鏈表則天然支持動態擴容。如果聲明的數組過小，需要另外申請一個更大的內存空間存放數組元素，然後將原數組拷貝進去，這個操作是比較耗時的！

## 3. 棧

### 3.1. 棧簡介

**棧 (Stack)** 只允許在有序的線性數據集合的一端（稱爲棧頂 top）進行加入數據（push）和移除數據（pop）。因而按照 **後進先出（LIFO, Last In First Out）** 的原理運作。**在棧中，push 和 pop 的操作都發生在棧頂。**

棧常用一維數組或鏈表來實現，用數組實現的棧叫作 **順序棧** ，用鏈表實現的棧叫作 **鏈式棧** 。

```java
假設堆棧中有n個元素。
訪問：O（n）//最壞情況
插入刪除：O（1）//頂端插入和刪除元素
```

![棧](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/%E6%A0%88.png)

### 3.2. 棧的常見應用場景

當我們我們要處理的數據只涉及在一端插入和刪除數據，並且滿足 **後進先出（LIFO, Last In First Out）** 的特性時，我們就可以使用棧這個數據結構。

#### 3.2.1. 實現瀏覽器的回退和前進功能

我們只需要使用兩個棧(Stack1 和 Stack2)和就能實現這個功能。比如你按順序查看了 1,2,3,4 這四個頁面，我們依次把 1,2,3,4 這四個頁面壓入 Stack1 中。當你想回頭看 2 這個頁面的時候，你點擊回退按鈕，我們依次把 4,3 這兩個頁面從 Stack1 彈出，然後壓入 Stack2 中。假如你又想回到頁面 3，你點擊前進按鈕，我們將 3 頁面從 Stack2 彈出，然後壓入到 Stack1 中。示例圖如下:

![棧實現瀏覽器倒退和前進](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/%E6%A0%88%E5%AE%9E%E7%8E%B0%E6%B5%8F%E8%A7%88%E5%99%A8%E5%80%92%E9%80%80%E5%92%8C%E5%89%8D%E8%BF%9B.png)

#### 3.2.2. 檢查符號是否成對出現

> 給定一個只包括 `'('`，`')'`，`'{'`，`'}'`，`'['`，`']'` 的字符串，判斷該字符串是否有效。
>
> 有效字符串需滿足：
>
> 1. 左括號必須用相同類型的右括號閉合。
> 2. 左括號必須以正確的順序閉合。
>
> 比如 "()"、"()[]{}"、"{[]}" 都是有效字符串，而 "(]"、"([)]" 則不是。

這個問題實際是 Leetcode 的一道題目，我們可以利用棧 `Stack` 來解決這個問題。

1. 首先我們將括號間的對應規則存放在 `Map` 中，這一點應該毋容置疑；
2. 創建一個棧。遍歷字符串，如果字符是左括號就直接加入`stack`中，否則將`stack` 的棧頂元素與這個括號做比較，如果不相等就直接返回 false。遍歷結束，如果`stack`爲空，返回 `true`。

```java
public boolean isValid(String s){
    // 括號之間的對應規則
    HashMap<Character, Character> mappings = new HashMap<Character, Character>();
    mappings.put(')', '(');
    mappings.put('}', '{');
    mappings.put(']', '[');
    Stack<Character> stack = new Stack<Character>();
    char[] chars = s.toCharArray();
    for (int i = 0; i < chars.length; i++) {
        if (mappings.containsKey(chars[i])) {
            char topElement = stack.empty() ? '#' : stack.pop();
            if (topElement != mappings.get(chars[i])) {
                return false;
            }
        } else {
            stack.push(chars[i]);
        }
    }
    return stack.isEmpty();
}
```

#### 3.2.3. 反轉字符串

將字符串中的每個字符先入棧再出棧就可以了。

#### 3.2.4. 維護函數調用

最後一個被調用的函數必須先完成執行，符合棧的 **後進先出（LIFO, Last In First Out）** 特性。  
例如遞歸函數調用可以通過棧來實現，每次遞歸調用都會將參數和返回地址壓棧。

#### 3.2.5 深度優先遍歷（DFS）

在深度優先搜索過程中，棧被用來保存搜索路徑，以便回溯到上一層。

### 3.3. 棧的實現

棧既可以通過數組實現，也可以通過鏈表來實現。不管基於數組還是鏈表，入棧、出棧的時間複雜度都爲 O(1)。

下面我們使用數組來實現一個棧，並且這個棧具有`push()`、`pop()`（返回棧頂元素並出棧）、`peek()` （返回棧頂元素不出棧）、`isEmpty()`、`size()`這些基本的方法。

> 提示：每次入棧之前先判斷棧的容量是否夠用，如果不夠用就用`Arrays.copyOf()`進行擴容；

```java
public class MyStack {
    private int[] storage;//存放棧中元素的數組
    private int capacity;//棧的容量
    private int count;//棧中元素數量
    private static final int GROW_FACTOR = 2;

    //不帶初始容量的構造方法。默認容量爲8
    public MyStack() {
        this.capacity = 8;
        this.storage=new int[8];
        this.count = 0;
    }

    //帶初始容量的構造方法
    public MyStack(int initialCapacity) {
        if (initialCapacity < 1)
            throw new IllegalArgumentException("Capacity too small.");

        this.capacity = initialCapacity;
        this.storage = new int[initialCapacity];
        this.count = 0;
    }

    //入棧
    public void push(int value) {
        if (count == capacity) {
            ensureCapacity();
        }
        storage[count++] = value;
    }

    //確保容量大小
    private void ensureCapacity() {
        int newCapacity = capacity * GROW_FACTOR;
        storage = Arrays.copyOf(storage, newCapacity);
        capacity = newCapacity;
    }

    //返回棧頂元素並出棧
    private int pop() {
        if (count == 0)
            throw new IllegalArgumentException("Stack is empty.");
        count--;
        return storage[count];
    }

    //返回棧頂元素不出棧
    private int peek() {
        if (count == 0){
            throw new IllegalArgumentException("Stack is empty.");
        }else {
            return storage[count-1];
        }
    }

    //判斷棧是否爲空
    private boolean isEmpty() {
        return count == 0;
    }

    //返回棧中元素的個數
    private int size() {
        return count;
    }

}
```

驗證

```java
MyStack myStack = new MyStack(3);
myStack.push(1);
myStack.push(2);
myStack.push(3);
myStack.push(4);
myStack.push(5);
myStack.push(6);
myStack.push(7);
myStack.push(8);
System.out.println(myStack.peek());//8
System.out.println(myStack.size());//8
for (int i = 0; i < 8; i++) {
    System.out.println(myStack.pop());
}
System.out.println(myStack.isEmpty());//true
myStack.pop();//報錯：java.lang.IllegalArgumentException: Stack is empty.
```

## 4. 隊列

### 4.1. 隊列簡介

**隊列（Queue）** 是 **先進先出 (FIFO，First In, First Out)** 的線性表。在具體應用中通常用鏈表或者數組來實現，用數組實現的隊列叫作 **順序隊列** ，用鏈表實現的隊列叫作 **鏈式隊列** 。**隊列只允許在後端（rear）進行插入操作也就是入隊 enqueue，在前端（front）進行刪除操作也就是出隊 dequeue**

隊列的操作方式和堆棧類似，唯一的區別在於隊列只允許新數據在後端進行添加。

```java
假設隊列中有n個元素。
訪問：O（n）//最壞情況
插入刪除：O（1）//後端插入前端刪除元素
```

![隊列](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/queue.png)

### 4.2. 隊列分類

#### 4.2.1. 單隊列

單隊列就是常見的隊列, 每次添加元素時，都是添加到隊尾。單隊列又分爲 **順序隊列（數組實現）** 和 **鏈式隊列（鏈表實現）**。

**順序隊列存在“假溢出”的問題也就是明明有位置卻不能添加的情況。**

假設下圖是一個順序隊列，我們將前兩個元素 1,2 出隊，併入隊兩個元素 7,8。當進行入隊、出隊操作的時候，front 和 rear 都會持續往後移動，當 rear 移動到最後的時候,我們無法再往隊列中添加數據，即使數組中還有空餘空間，這種現象就是 **”假溢出“** 。除了假溢出問題之外，如下圖所示，當添加元素 8 的時候，rear 指針移動到數組之外（越界）。

> 爲了避免當只有一個元素的時候，隊頭和隊尾重合使處理變得麻煩，所以引入兩個指針，front 指針指向對頭元素，rear 指針指向隊列最後一個元素的下一個位置，這樣當 front 等於 rear 時，此隊列不是還剩一個元素，而是空隊列。——From 《大話數據結構》

![順序隊列假溢出](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/seq-queue-false-overflow.png)

#### 4.2.2. 循環隊列

循環隊列可以解決順序隊列的假溢出和越界問題。解決辦法就是：從頭開始，這樣也就會形成頭尾相接的循環，這也就是循環隊列名字的由來。

還是用上面的圖，我們將 rear 指針指向數組下標爲 0 的位置就不會有越界問題了。當我們再向隊列中添加元素的時候， rear 向後移動。

![循環隊列](https://oss.javaguide.cn/github/javaguide/cs-basics/data-structure/circular-queue.png)

順序隊列中，我們說 `front==rear` 的時候隊列爲空，循環隊列中則不一樣，也可能爲滿，如上圖所示。解決辦法有兩種：

1. 可以設置一個標誌變量 `flag`,當 `front==rear` 並且 `flag=0` 的時候隊列爲空，當`front==rear` 並且 `flag=1` 的時候隊列爲滿。
2. 隊列爲空的時候就是 `front==rear` ，隊列滿的時候，我們保證數組還有一個空閒的位置，rear 就指向這個空閒位置，如下圖所示，那麼現在判斷隊列是否爲滿的條件就是：`(rear+1) % QueueSize==front` 。

#### 4.2.3 雙端隊列

**雙端隊列 (Deque)** 是一種在隊列的兩端都可以進行插入和刪除操作的隊列，相比單隊列來說更加靈活。

一般來說，我們可以對雙端隊列進行 `addFirst`、`addLast`、`removeFirst` 和 `removeLast` 操作。

#### 4.2.4 優先隊列

**優先隊列 (Priority Queue)** 從底層結構上來講並非線性的數據結構，它一般是由堆來實現的。

1. 在每個元素入隊時，優先隊列會將新元素其插入堆中並調整堆。
2. 在隊頭出隊時，優先隊列會返回堆頂元素並調整堆。

關於堆的具體實現可以看[堆](https://javaguide.cn/cs-basics/data-structure/heap.html)這一節。

總而言之，不論我們進行什麼操作，優先隊列都能按照**某種排序方式**進行一系列堆的相關操作，從而保證整個集合的**有序性**。

雖然優先隊列的底層並非嚴格的線性結構，但是在我們使用的過程中，我們是感知不到**堆**的，從使用者的眼中優先隊列可以被認爲是一種線性的數據結構：一種會自動排序的線性隊列。

### 4.3. 隊列的常見應用場景

當我們需要按照一定順序來處理數據的時候可以考慮使用隊列這個數據結構。

- **阻塞隊列：** 阻塞隊列可以看成在隊列基礎上加了阻塞操作的隊列。當隊列爲空的時候，出隊操作阻塞，當隊列滿的時候，入隊操作阻塞。使用阻塞隊列我們可以很容易實現“生產者 - 消費者“模型。
- **線程池中的請求/任務隊列：** 當線程池中沒有空閒線程時，新的任務請求線程資源會被如何處理呢？答案是這些任務會被放入任務隊列中，等待線程池中的線程空閒後再從隊列中取出任務執行。任務隊列分爲無界隊列（基於鏈表實現）和有界隊列（基於數組實現）。無界隊列的特點是隊列容量理論上沒有限制，任務可以持續入隊，直到系統資源耗盡。例如：`FixedThreadPool` 使用的阻塞隊列 `LinkedBlockingQueue`，其默認容量爲 `Integer.MAX_VALUE`，因此可以被視爲“無界隊列”。而有界隊列則不同，當隊列已滿時，如果再有新任務提交，由於隊列無法繼續容納任務，線程池會拒絕這些任務，並拋出 `java.util.concurrent.RejectedExecutionException` 異常。
- **棧**：雙端隊列天生便可以實現棧的全部功能（`push`、`pop` 和 `peek`），並且在 Deque 接口中已經實現了相關方法。Stack 類已經和 Vector 一樣被遺棄，現在在 Java 中普遍使用雙端隊列（Deque）來實現棧。
- **廣度優先搜索（BFS）**：在圖的廣度優先搜索過程中，隊列被用於存儲待訪問的節點，保證按照層次順序遍歷圖的節點。
- Linux 內核進程隊列（按優先級排隊）
- 現實生活中的派對，播放器上的播放列表;
- 消息隊列
- 等等……

<!-- @include: @article-footer.snippet.md -->

---
title: ArrayBlockingQueue 源碼分析
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: ArrayBlockingQueue,阻塞隊列,生產者消費者,有界隊列,JUC,put,take,線程池,ReentrantLock,Condition
  - - meta
    - name: description
      content: 講解 ArrayBlockingQueue 的有界阻塞隊列實現與典型生產者-消費者使用，結合線程池工作隊列分析鎖與條件的併發設計。
---

## 阻塞隊列簡介

### 阻塞隊列的歷史

Java 阻塞隊列的歷史可以追溯到 JDK1.5 版本，當時 Java 平臺增加了 `java.util.concurrent`，即我們常說的 JUC 包，其中包含了各種併發流程控制工具、併發容器、原子類等。這其中自然也包含了我們這篇文章所討論的阻塞隊列。

爲了解決高併發場景下多線程之間數據共享的問題，JDK1.5 版本中出現了 `ArrayBlockingQueue` 和 `LinkedBlockingQueue`，它們是帶有生產者-消費者模式實現的併發容器。其中，`ArrayBlockingQueue` 是有界隊列，即添加的元素達到上限之後，再次添加就會被阻塞或者拋出異常。而 `LinkedBlockingQueue` 則由鏈表構成的隊列，正是因爲鏈表的特性，所以 `LinkedBlockingQueue` 在添加元素上並不會向 `ArrayBlockingQueue` 那樣有着較多的約束，所以 `LinkedBlockingQueue` 設置隊列是否有界是可選的(注意這裏的無界並不是指可以添加任意數量的元素，而是說隊列的大小默認爲 `Integer.MAX_VALUE`，近乎於無限大)。

隨着 Java 的不斷發展，JDK 後續的幾個版本又對阻塞隊列進行了不少的更新和完善:

1. JDK1.6 版本:增加 `SynchronousQueue`，一個不存儲元素的阻塞隊列。
2. JDK1.7 版本:增加 `TransferQueue`，一個支持更多操作的阻塞隊列。
3. JDK1.8 版本:增加 `DelayQueue`，一個支持延遲獲取元素的阻塞隊列。

### 阻塞隊列的思想

阻塞隊列就是典型的生產者-消費者模型，它可以做到以下幾點:

1. 當阻塞隊列數據爲空時，所有的消費者線程都會被阻塞，等待隊列非空。
2. 當生產者往隊列裏填充數據後，隊列就會通知消費者隊列非空，消費者此時就可以進來消費。
3. 當阻塞隊列因爲消費者消費過慢或者生產者存放元素過快導致隊列填滿時無法容納新元素時，生產者就會被阻塞，等待隊列非滿時繼續存放元素。
4. 當消費者從隊列中消費一個元素之後，隊列就會通知生產者隊列非滿，生產者可以繼續填充數據了。

總結一下：阻塞隊列就說基於非空和非滿兩個條件實現生產者和消費者之間的交互，儘管這些交互流程和等待通知的機制實現非常複雜，好在 Doug Lea 的操刀之下已將阻塞隊列的細節屏蔽，我們只需調用 `put`、`take`、`offer`、`poll` 等 API 即可實現多線程之間的生產和消費。

這也使得阻塞隊列在多線程開發中有着廣泛的運用，最常見的例子無非是我們的線程池,從源碼中我們就能看出當核心線程無法及時處理任務時，這些任務都會扔到 `workQueue` 中。

```java
public ThreadPoolExecutor(int corePoolSize,
                            int maximumPoolSize,
                            long keepAliveTime,
                            TimeUnit unit,
                            BlockingQueue<Runnable> workQueue,
                            ThreadFactory threadFactory,
                            RejectedExecutionHandler handler) {// ...}
```

## ArrayBlockingQueue 常見方法及測試

簡單瞭解了阻塞隊列的歷史之後，我們就開始重點討論本篇文章所要介紹的併發容器——`ArrayBlockingQueue`。爲了後續更加深入的瞭解 `ArrayBlockingQueue`，我們不妨基於下面幾個實例瞭解以下 `ArrayBlockingQueue` 的使用。

先看看第一個例子，我們這裏會用兩個線程分別模擬生產者和消費者，生產者生產完會使用 `put` 方法生產 10 個元素給消費者進行消費，當隊列元素達到我們設置的上限 5 時，`put` 方法就會阻塞。
同理消費者也會通過 `take` 方法消費元素，當隊列爲空時，`take` 方法就會阻塞消費者線程。這裏筆者爲了保證消費者能夠在消費完 10 個元素後及時退出。便通過倒計時門閂，來控制消費者結束，生產者在這裏只會生產 10 個元素。當消費者將 10 個元素消費完成之後，按下倒計時門閂，所有線程都會停止。

```java
public class ProducerConsumerExample {

    public static void main(String[] args) throws InterruptedException {

        // 創建一個大小爲 5 的 ArrayBlockingQueue
        ArrayBlockingQueue<Integer> queue = new ArrayBlockingQueue<>(5);

        // 創建生產者線程
        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    // 向隊列中添加元素，如果隊列已滿則阻塞等待
                    queue.put(i);
                    System.out.println("生產者添加元素：" + i);
                }
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

        });

        CountDownLatch countDownLatch = new CountDownLatch(1);

        // 創建消費者線程
        Thread consumer = new Thread(() -> {
            try {
                int count = 0;
                while (true) {

                    // 從隊列中取出元素，如果隊列爲空則阻塞等待
                    int element = queue.take();
                    System.out.println("消費者取出元素：" + element);
                    ++count;
                    if (count == 10) {
                        break;
                    }
                }

                countDownLatch.countDown();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

        });

        // 啓動線程
        producer.start();
        consumer.start();

        // 等待線程結束
        producer.join();
        consumer.join();

        countDownLatch.await();

        producer.interrupt();
        consumer.interrupt();
    }

}
```

代碼輸出結果如下，可以看到只有生產者往隊列中投放元素之後消費者才能消費，這也就意味着當隊列中沒有數據的時消費者就會阻塞，等待隊列非空再繼續消費。

```cpp
生產者添加元素：1
生產者添加元素：2
消費者取出元素：1
消費者取出元素：2
生產者添加元素：3
消費者取出元素：3
生產者添加元素：4
生產者添加元素：5
消費者取出元素：4
生產者添加元素：6
消費者取出元素：5
生產者添加元素：7
生產者添加元素：8
生產者添加元素：9
生產者添加元素：10
消費者取出元素：6
消費者取出元素：7
消費者取出元素：8
消費者取出元素：9
消費者取出元素：10
```

瞭解了 `put`、`take` 這兩個會阻塞的存和取方法之後，我我們再來看看阻塞隊列中非阻塞的入隊和出隊方法 `offer` 和 `poll`。

如下所示，我們設置了一個大小爲 3 的阻塞隊列，我們會嘗試在隊列用 offer 方法存放 4 個元素，然後再從隊列中用 `poll` 嘗試取 4 次。

```cpp
public class OfferPollExample {

    public static void main(String[] args) {
        // 創建一個大小爲 3 的 ArrayBlockingQueue
        ArrayBlockingQueue<String> queue = new ArrayBlockingQueue<>(3);

        // 向隊列中添加元素
        System.out.println(queue.offer("A"));
        System.out.println(queue.offer("B"));
        System.out.println(queue.offer("C"));

        // 嘗試向隊列中添加元素，但隊列已滿，返回 false
        System.out.println(queue.offer("D"));

        // 從隊列中取出元素
        System.out.println(queue.poll());
        System.out.println(queue.poll());
        System.out.println(queue.poll());

        // 嘗試從隊列中取出元素，但隊列已空，返回 null
        System.out.println(queue.poll());
    }

}
```

最終代碼的輸出結果如下，可以看到因爲隊列的大小爲 3 的緣故，我們前 3 次存放到隊列的結果爲 true，第 4 次存放時，由於隊列已滿，所以存放結果返回 false。這也是爲什麼我們後續的 `poll` 方法只得到了 3 個元素的值。

```cpp
true
true
true
false
A
B
C
null
```

瞭解了阻塞存取和非阻塞存取，我們再來看看阻塞隊列的一個比較特殊的操作，某些場景下，我們希望能夠一次性將阻塞隊列的結果存到列表中再進行批量操作，我們就可以使用阻塞隊列的 `drainTo` 方法，這個方法會一次性將隊列中所有元素存放到列表，如果隊列中有元素，且成功存到 list 中則 `drainTo` 會返回本次轉移到 list 中的元素數，反之若隊列爲空，`drainTo` 則直接返回 0。

```java
public class DrainToExample {

    public static void main(String[] args) {
        // 創建一個大小爲 5 的 ArrayBlockingQueue
        ArrayBlockingQueue<Integer> queue = new ArrayBlockingQueue<>(5);

        // 向隊列中添加元素
        queue.add(1);
        queue.add(2);
        queue.add(3);
        queue.add(4);
        queue.add(5);

        // 創建一個 List，用於存儲從隊列中取出的元素
        List<Integer> list = new ArrayList<>();

        // 從隊列中取出所有元素，並添加到 List 中
        queue.drainTo(list);

        // 輸出 List 中的元素
        System.out.println(list);
    }

}
```

代碼輸出結果如下

```cpp
[1, 2, 3, 4, 5]
```

## ArrayBlockingQueue 源碼分析

自此我們對阻塞隊列的使用有了基本的印象，接下來我們就可以進一步瞭解一下 `ArrayBlockingQueue` 的工作機制了。

### 整體設計

在瞭解 `ArrayBlockingQueue` 的具體細節之前，我們先來看看 `ArrayBlockingQueue` 的類圖。

![ArrayBlockingQueue 類圖](https://oss.javaguide.cn/github/javaguide/java/collection/arrayblockingqueue-class-diagram.png)

從圖中我們可以看出，`ArrayBlockingQueue` 實現了阻塞隊列 `BlockingQueue` 這個接口，不難猜出通過實現 `BlockingQueue` 這個接口之後，`ArrayBlockingQueue` 就擁有了阻塞隊列那些常見的操作行爲。

同時， `ArrayBlockingQueue` 還繼承了 `AbstractQueue` 這個抽象類，這個繼承了 `AbstractCollection` 和 `Queue` 的抽象類，從抽象類的特定和語義我們也可以猜出，這個繼承關係使得 `ArrayBlockingQueue` 擁有了隊列的常見操作。

所以我們是否可以得出這樣一個結論，通過繼承 `AbstractQueue` 獲得隊列所有的操作模板，其實現的入隊和出隊操作的整體框架。然後 `ArrayBlockingQueue` 通過實現 `BlockingQueue` 獲取到阻塞隊列的常見操作並將這些操作實現，填充到 `AbstractQueue` 模板方法的細節中，由此 `ArrayBlockingQueue` 成爲一個完整的阻塞隊列。

爲了印證這一點，我們到源碼中一探究竟。首先我們先來看看 `AbstractQueue`，從類的繼承關係我們可以大致得出，它通過 `AbstractCollection` 獲得了集合的常見操作方法，然後通過 `Queue` 接口獲得了隊列的特性。

```java
public abstract class AbstractQueue<E>
    extends AbstractCollection<E>
    implements Queue<E> {
       //...
}
```

對於集合的操作無非是增刪改查，所以我們不妨從添加方法入手，從源碼中我們可以看到，它實現了 `AbstractCollection` 的 `add` 方法，其內部邏輯如下:

1. 調用繼承 `Queue` 接口得來的 `offer` 方法，如果 `offer` 成功則返回 `true`。
2. 如果 `offer` 失敗，即代表當前元素入隊失敗直接拋異常。

```java
public boolean add(E e) {
  if (offer(e))
      return true;
  else
      throw new IllegalStateException("Queue full");
}
```

而 `AbstractQueue` 中並沒有對 `Queue` 的 `offer` 的實現，很明顯這樣做的目的是定義好了 `add` 的核心邏輯，將 `offer` 的細節交由其子類即我們的 `ArrayBlockingQueue` 實現。

到此，我們對於抽象類 `AbstractQueue` 的分析就結束了，我們繼續看看 `ArrayBlockingQueue` 中實現的另一個重要接口 `BlockingQueue`。

點開 `BlockingQueue` 之後，我們可以看到這個接口同樣繼承了 `Queue` 接口，這就意味着它也具備了隊列所擁有的所有行爲。同時，它還定義了自己所需要實現的方法。

```java
public interface BlockingQueue<E> extends Queue<E> {

     //元素入隊成功返回true，反之則會拋出異常IllegalStateException
    boolean add(E e);

     //元素入隊成功返回true，反之返回false
    boolean offer(E e);

     //元素入隊成功則直接返回，如果隊列已滿元素不可入隊則將線程阻塞，因爲阻塞期間可能會被打斷，所以這裏方法簽名拋出了InterruptedException
    void put(E e) throws InterruptedException;

   //和上一個方法一樣,只不過隊列滿時只會阻塞單位爲unit，時間爲timeout的時長，如果在等待時長內沒有入隊成功則直接返回false。
    boolean offer(E e, long timeout, TimeUnit unit)
        throws InterruptedException;

    //從隊頭取出一個元素，如果隊列爲空則阻塞等待，因爲會阻塞線程的緣故，所以該方法可能會被打斷，所以簽名定義了InterruptedException
    E take() throws InterruptedException;

      //取出隊頭的元素並返回，如果當前隊列爲空則阻塞等待timeout且單位爲unit的時長，如果這個時間段沒有元素則直接返回null。
    E poll(long timeout, TimeUnit unit)
        throws InterruptedException;

      //獲取隊列剩餘元素個數
    int remainingCapacity();

     //刪除我們指定的對象，如果成功返回true，反之返回false。
    boolean remove(Object o);

    //判斷隊列中是否包含指定元素
    public boolean contains(Object o);

     //將隊列中的元素全部存到指定的集合中
    int drainTo(Collection<? super E> c);

    //轉移maxElements個元素到集合中
    int drainTo(Collection<? super E> c, int maxElements);
}
```

瞭解了 `BlockingQueue` 的常見操作後，我們就知道了 `ArrayBlockingQueue` 通過實現 `BlockingQueue` 的方法並重寫後，填充到 `AbstractQueue` 的方法上，由此我們便知道了上文中 `AbstractQueue` 的 `add` 方法的 `offer` 方法是哪裏是實現的了。

```java
public boolean add(E e) {
  //AbstractQueue的offer來自下層的ArrayBlockingQueue從BlockingQueue實現並重寫的offer方法
  if (offer(e))
      return true;
  else
      throw new IllegalStateException("Queue full");
}
```

### 初始化

瞭解 `ArrayBlockingQueue` 的細節前，我們不妨先看看其構造函數，瞭解一下其初始化過程。從源碼中我們可以看出 `ArrayBlockingQueue` 有 3 個構造方法，而最核心的構造方法就是下方這一個。

```java
// capacity 表示隊列初始容量，fair 表示 鎖的公平性
public ArrayBlockingQueue(int capacity, boolean fair) {
  //如果設置的隊列大小小於0，則直接拋出IllegalArgumentException
  if (capacity <= 0)
      throw new IllegalArgumentException();
  //初始化一個數組用於存放隊列的元素
  this.items = new Object[capacity];
  //創建阻塞隊列流程控制的鎖
  lock = new ReentrantLock(fair);
  //用lock鎖創建兩個條件控制隊列生產和消費
  notEmpty = lock.newCondition();
  notFull =  lock.newCondition();
}
```

這個構造方法裏面有兩個比較核心的成員變量 `notEmpty`(非空) 和 `notFull` （非滿） ，需要我們格外留意，它們是實現生產者和消費者有序工作的關鍵所在，這一點筆者會在後續的源碼解析中詳細說明，這裏我們只需初步瞭解一下阻塞隊列的構造即可。

另外兩個構造方法都是基於上述的構造方法，默認情況下，我們會使用下面這個構造方法，該構造方法就意味着 `ArrayBlockingQueue` 用的是非公平鎖，即各個生產者或者消費者線程收到通知後，對於鎖的爭搶是隨機的。

```java
 public ArrayBlockingQueue(int capacity) {
        this(capacity, false);
    }
```

還有一個不怎麼常用的構造方法，在初始化容量和鎖的非公平性之後，它還提供了一個 `Collection` 參數，從源碼中不難看出這個構造方法是將外部傳入的集合的元素在初始化時直接存放到阻塞隊列中。

```java
public ArrayBlockingQueue(int capacity, boolean fair,
                              Collection<? extends E> c) {
  //初始化容量和鎖的公平性
  this(capacity, fair);

  final ReentrantLock lock = this.lock;
  //上鎖並將c中的元素存放到ArrayBlockingQueue底層的數組中
  lock.lock();
  try {
      int i = 0;
      try {
                //遍歷並添加元素到數組中
          for (E e : c) {
              checkNotNull(e);
              items[i++] = e;
          }
      } catch (ArrayIndexOutOfBoundsException ex) {
          throw new IllegalArgumentException();
      }
      //記錄當前隊列容量
      count = i;
                      //更新下一次put或者offer或用add方法添加到隊列底層數組的位置
      putIndex = (i == capacity) ? 0 : i;
  } finally {
      //完成遍歷後釋放鎖
      lock.unlock();
  }
}
```

### 阻塞式獲取和新增元素

`ArrayBlockingQueue` 阻塞式獲取和新增元素對應的就是生產者-消費者模型，雖然它也支持非阻塞式獲取和新增元素（例如 `poll()` 和 `offer(E e)` 方法，後文會介紹到），但一般不會使用。

`ArrayBlockingQueue` 阻塞式獲取和新增元素的方法爲：

- `put(E e)`：將元素插入隊列中，如果隊列已滿，則該方法會一直阻塞，直到隊列有空間可用或者線程被中斷。
- `take()` ：獲取並移除隊列頭部的元素，如果隊列爲空，則該方法會一直阻塞，直到隊列非空或者線程被中斷。

這兩個方法實現的關鍵就是在於兩個條件對象 `notEmpty`(非空) 和 `notFull` （非滿），這個我們在上文的構造方法中有提到。

接下來筆者就通過兩張圖讓大家瞭解一下這兩個條件是如何在阻塞隊列中運用的。

![ArrayBlockingQueue 非空條件](https://oss.javaguide.cn/github/javaguide/java/collection/ArrayBlockingQueue-notEmpty-take.png)

假設我們的代碼消費者先啓動，當它發現隊列中沒有數據，那麼非空條件就會將這個線程掛起，即等待條件非空時掛起。然後 CPU 執行權到達生產者，生產者發現隊列中可以存放數據，於是將數據存放進去，通知此時條件非空，此時消費者就會被喚醒到隊列中使用 `take` 等方法獲取值了。

![ArrayBlockingQueue 非滿條件](https://oss.javaguide.cn/github/javaguide/java/collection/ArrayBlockingQueue-notFull-put.png)

隨後的執行中，生產者生產速度遠遠大於消費者消費速度，於是生產者將隊列塞滿後再次嘗試將數據存入隊列，發現隊列已滿，於是阻塞隊列就將當前線程掛起，等待非滿。然後消費者拿着 CPU 執行權進行消費，於是隊列可以存放新數據了，發出一個非滿的通知，此時掛起的生產者就會等待 CPU 執行權到來時再次嘗試將數據存到隊列中。

簡單瞭解阻塞隊列的基於兩個條件的交互流程之後，我們不妨看看 `put` 和 `take` 方法的源碼。

```java
public void put(E e) throws InterruptedException {
    //確保插入的元素不爲null
    checkNotNull(e);
    //加鎖
    final ReentrantLock lock = this.lock;
    //這裏使用lockInterruptibly()方法而不是lock()方法是爲了能夠響應中斷操作，如果在等待獲取鎖的過程中被打斷則該方法會拋出InterruptedException異常。
    lock.lockInterruptibly();
    try {
            //如果count等數組長度則說明隊列已滿，當前線程將被掛起放到AQS隊列中，等待隊列非滿時插入（非滿條件）。
       //在等待期間，鎖會被釋放，其他線程可以繼續對隊列進行操作。
        while (count == items.length)
            notFull.await();
           //如果隊列可以存放元素，則調用enqueue將元素入隊
        enqueue(e);
    } finally {
        //釋放鎖
        lock.unlock();
    }
}
```

`put`方法內部調用了 `enqueue` 方法來實現元素入隊，我們繼續深入查看一下 `enqueue` 方法的實現細節：

```java
private void enqueue(E x) {
   //獲取隊列底層的數組
    final Object[] items = this.items;
    //將putindex位置的值設置爲我們傳入的x
    items[putIndex] = x;
    //更新putindex，如果putindex等於數組長度，則更新爲0
    if (++putIndex == items.length)
        putIndex = 0;
    //隊列長度+1
    count++;
    //通知隊列非空，那些因爲獲取元素而阻塞的線程可以繼續工作了
    notEmpty.signal();
}
```

從源碼中可以看到入隊操作的邏輯就是在數組中追加一個新元素，整體執行步驟爲:

1. 獲取 `ArrayBlockingQueue` 底層的數組 `items`。
2. 將元素存到 `putIndex` 位置。
3. 更新 `putIndex` 到下一個位置，如果 `putIndex` 等於隊列長度，則說明 `putIndex` 已經到達數組末尾了，下一次插入則需要 0 開始。(`ArrayBlockingQueue` 用到了循環隊列的思想，即從頭到尾循環複用一個數組)
4. 更新 `count` 的值，表示當前隊列長度+1。
5. 調用 `notEmpty.signal()` 通知隊列非空，消費者可以從隊列中獲取值了。

自此我們瞭解了 `put` 方法的流程，爲了更加完整的瞭解 `ArrayBlockingQueue` 關於生產者-消費者模型的設計，我們繼續看看阻塞獲取隊列元素的 `take` 方法。

```java
public E take() throws InterruptedException {
       //獲取鎖
     final ReentrantLock lock = this.lock;
     lock.lockInterruptibly();
     try {
             //如果隊列中元素個數爲0，則將當前線程打斷並存入AQS隊列中，等待隊列非空時獲取並移除元素（非空條件）
         while (count == 0)
             notEmpty.await();
            //如果隊列不爲空則調用dequeue獲取元素
         return dequeue();
     } finally {
          //釋放鎖
         lock.unlock();
     }
}
```

理解了 `put` 方法再看`take` 方法就很簡單了，其核心邏輯和`put` 方法正好是相反的，比如`put` 方法在隊列滿的時候等待隊列非滿時插入元素（非滿條件），而`take` 方法等待隊列非空時獲取並移除元素（非空條件）。

`take`方法內部調用了 `dequeue` 方法來實現元素出隊，其核心邏輯和 `enqueue` 方法也是相反的。

```java
private E dequeue() {
  //獲取阻塞隊列底層的數組
  final Object[] items = this.items;
  @SuppressWarnings("unchecked")
  //從隊列中獲取takeIndex位置的元素
  E x = (E) items[takeIndex];
  //將takeIndex置空
  items[takeIndex] = null;
  //takeIndex向後挪動，如果等於數組長度則更新爲0
  if (++takeIndex == items.length)
      takeIndex = 0;
  //隊列長度減1
  count--;
  if (itrs != null)
      itrs.elementDequeued();
  //通知那些被打斷的線程當前隊列狀態非滿，可以繼續存放元素
  notFull.signal();
  return x;
}
```

由於`dequeue` 方法（出隊）和上面介紹的 `enqueue` 方法（入隊）的步驟大致類似，這裏就不重複介紹了。

爲了幫助理解，我專門畫了一張圖來展示 `notEmpty`(非空) 和 `notFull` （非滿）這兩個條件對象是如何控制 `ArrayBlockingQueue` 的存和取的。

![ArrayBlockingQueue 非空非滿](https://oss.javaguide.cn/github/javaguide/java/collection/ArrayBlockingQueue-notEmpty-notFull.png)

- **消費者**：當消費者從隊列中 `take` 或者 `poll` 等操作取出一個元素之後，就會通知隊列非滿，此時那些等待非滿的生產者就會被喚醒等待獲取 CPU 時間片進行入隊操作。
- **生產者**：當生產者將元素存到隊列中後，就會觸發通知隊列非空，此時消費者就會被喚醒等待 CPU 時間片嘗試獲取元素。如此往復，兩個條件對象就構成一個環路，控制着多線程之間的存和取。

### 非阻塞式獲取和新增元素

`ArrayBlockingQueue` 非阻塞式獲取和新增元素的方法爲：

- `offer(E e)`：將元素插入隊列尾部。如果隊列已滿，則該方法會直接返回 false，不會等待並阻塞線程。
- `poll()`：獲取並移除隊列頭部的元素，如果隊列爲空，則該方法會直接返回 null，不會等待並阻塞線程。
- `add(E e)`：將元素插入隊列尾部。如果隊列已滿則會拋出 `IllegalStateException` 異常，底層基於 `offer(E e)` 方法。
- `remove()`：移除隊列頭部的元素，如果隊列爲空則會拋出 `NoSuchElementException` 異常，底層基於 `poll()`。
- `peek()`：獲取但不移除隊列頭部的元素，如果隊列爲空，則該方法會直接返回 null，不會等待並阻塞線程。

先來看看 `offer` 方法，邏輯和 `put` 差不多，唯一的區別就是入隊失敗時不會阻塞當前線程，而是直接返回 `false`。

```java
public boolean offer(E e) {
        //確保插入的元素不爲null
        checkNotNull(e);
        //獲取鎖
        final ReentrantLock lock = this.lock;
        lock.lock();
        try {
             //隊列已滿直接返回false
            if (count == items.length)
                return false;
            else {
                //反之將元素入隊並直接返回true
                enqueue(e);
                return true;
            }
        } finally {
            //釋放鎖
            lock.unlock();
        }
    }
```

`poll` 方法同理，獲取元素失敗也是直接返回空，並不會阻塞獲取元素的線程。

```java
public E poll() {
        final ReentrantLock lock = this.lock;
        //上鎖
        lock.lock();
        try {
            //如果隊列爲空直接返回null，反之出隊返回元素值
            return (count == 0) ? null : dequeue();
        } finally {
            lock.unlock();
        }
    }
```

`add` 方法其實就是對於 `offer` 做了一層封裝，如下代碼所示，可以看到 `add` 會調用沒有規定時間的 `offer`，如果入隊失敗則直接拋異常。

```java
public boolean add(E e) {
        return super.add(e);
    }


public boolean add(E e) {
        //調用offer方法如果失敗直接拋出異常
        if (offer(e))
            return true;
        else
            throw new IllegalStateException("Queue full");
    }
```

`remove` 方法同理，調用 `poll`，如果返回 `null` 則說明隊列沒有元素，直接拋出異常。

```java
public E remove() {
        E x = poll();
        if (x != null)
            return x;
        else
            throw new NoSuchElementException();
    }
```

`peek()` 方法的邏輯也很簡單，內部調用了 `itemAt` 方法。

```java
public E peek() {
        //加鎖
        final ReentrantLock lock = this.lock;
        lock.lock();
        try {
            //當隊列爲空時返回 null
            return itemAt(takeIndex);
        } finally {
            //釋放鎖
            lock.unlock();
        }
    }

//返回隊列中指定位置的元素
@SuppressWarnings("unchecked")
final E itemAt(int i) {
    return (E) items[i];
}
```

### 指定超時時間內阻塞式獲取和新增元素

在 `offer(E e)` 和 `poll()` 非阻塞獲取和新增元素的基礎上，設計者提供了帶有等待時間的 `offer(E e, long timeout, TimeUnit unit)` 和 `poll(long timeout, TimeUnit unit)` ，用於在指定的超時時間內阻塞式地添加和獲取元素。

```java
 public boolean offer(E e, long timeout, TimeUnit unit)
        throws InterruptedException {

        checkNotNull(e);
        long nanos = unit.toNanos(timeout);
        final ReentrantLock lock = this.lock;
        lock.lockInterruptibly();
        try {
        //隊列已滿，進入循環
            while (count == items.length) {
            //時間到了隊列還是滿的，則直接返回false
                if (nanos <= 0)
                    return false;
                 //阻塞nanos時間，等待非滿
                nanos = notFull.awaitNanos(nanos);
            }
            enqueue(e);
            return true;
        } finally {
            lock.unlock();
        }
    }
```

可以看到，帶有超時時間的 `offer` 方法在隊列已滿的情況下，會等待用戶所傳的時間段，如果規定時間內還不能存放元素則直接返回 `false`。

```java
public E poll(long timeout, TimeUnit unit) throws InterruptedException {
        long nanos = unit.toNanos(timeout);
        final ReentrantLock lock = this.lock;
        lock.lockInterruptibly();
        try {
          //隊列爲空，循環等待，若時間到還是空的，則直接返回null
            while (count == 0) {
                if (nanos <= 0)
                    return null;
                nanos = notEmpty.awaitNanos(nanos);
            }
            return dequeue();
        } finally {
            lock.unlock();
        }
    }
```

同理，帶有超時時間的 `poll` 也一樣，隊列爲空則在規定時間內等待，若時間到了還是空的，則直接返回 null。

### 判斷元素是否存在

`ArrayBlockingQueue` 提供了 `contains(Object o)` 來判斷指定元素是否存在於隊列中。

```java
public boolean contains(Object o) {
    //若目標元素爲空，則直接返回 false
    if (o == null) return false;
    //獲取當前隊列的元素數組
    final Object[] items = this.items;
    //加鎖
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        // 如果隊列非空
        if (count > 0) {
            final int putIndex = this.putIndex;
            //從隊列頭部開始遍歷
            int i = takeIndex;
            do {
                if (o.equals(items[i]))
                    return true;
                if (++i == items.length)
                    i = 0;
            } while (i != putIndex);
        }
        return false;
    } finally {
        //釋放鎖
        lock.unlock();
    }
}
```

## ArrayBlockingQueue 獲取和新增元素的方法對比

爲了幫助理解 `ArrayBlockingQueue` ，我們再來對比一下上面提到的這些獲取和新增元素的方法。

新增元素：

| 方法                                      | 隊列滿時處理方式                                         | 方法返回值 |
| ----------------------------------------- | -------------------------------------------------------- | ---------- |
| `put(E e)`                                | 線程阻塞，直到中斷或被喚醒                               | void       |
| `offer(E e)`                              | 直接返回 false                                           | boolean    |
| `offer(E e, long timeout, TimeUnit unit)` | 指定超時時間內阻塞，超過規定時間還未添加成功則返回 false | boolean    |
| `add(E e)`                                | 直接拋出 `IllegalStateException` 異常                    | boolean    |

獲取/移除元素：

| 方法                                | 隊列空時處理方式                                    | 方法返回值 |
| ----------------------------------- | --------------------------------------------------- | ---------- |
| `take()`                            | 線程阻塞，直到中斷或被喚醒                          | E          |
| `poll()`                            | 返回 null                                           | E          |
| `poll(long timeout, TimeUnit unit)` | 指定超時時間內阻塞，超過規定時間還是空的則返回 null | E          |
| `peek()`                            | 返回 null                                           | E          |
| `remove()`                          | 直接拋出 `NoSuchElementException` 異常              | boolean    |

![](https://oss.javaguide.cn/github/javaguide/java/collection/ArrayBlockingQueue-get-add-element-methods.png)

## ArrayBlockingQueue 相關面試題

### ArrayBlockingQueue 是什麼？它的特點是什麼？

`ArrayBlockingQueue` 是 `BlockingQueue` 接口的有界隊列實現類，常用於多線程之間的數據共享，底層採用數組實現，從其名字就能看出來了。

`ArrayBlockingQueue` 的容量有限，一旦創建，容量不能改變。

爲了保證線程安全，`ArrayBlockingQueue` 的併發控制採用可重入鎖 `ReentrantLock` ，不管是插入操作還是讀取操作，都需要獲取到鎖才能進行操作。並且，它還支持公平和非公平兩種方式的鎖訪問機制，默認是非公平鎖。

`ArrayBlockingQueue` 雖名爲阻塞隊列，但也支持非阻塞獲取和新增元素（例如 `poll()` 和 `offer(E e)` 方法），只是隊列滿時添加元素會拋出異常，隊列爲空時獲取的元素爲 null，一般不會使用。

### ArrayBlockingQueue 和 LinkedBlockingQueue 有什麼區別？

`ArrayBlockingQueue` 和 `LinkedBlockingQueue` 是 Java 併發包中常用的兩種阻塞隊列實現，它們都是線程安全的。不過，不過它們之間也存在下面這些區別：

- 底層實現：`ArrayBlockingQueue` 基於數組實現，而 `LinkedBlockingQueue` 基於鏈表實現。
- 是否有界：`ArrayBlockingQueue` 是有界隊列，必須在創建時指定容量大小。`LinkedBlockingQueue` 創建時可以不指定容量大小，默認是`Integer.MAX_VALUE`，也就是無界的。但也可以指定隊列大小，從而成爲有界的。
- 鎖是否分離： `ArrayBlockingQueue`中的鎖是沒有分離的，即生產和消費用的是同一個鎖；`LinkedBlockingQueue`中的鎖是分離的，即生產用的是`putLock`，消費是`takeLock`，這樣可以防止生產者和消費者線程之間的鎖爭奪。
- 內存佔用：`ArrayBlockingQueue` 需要提前分配數組內存，而 `LinkedBlockingQueue` 則是動態分配鏈表節點內存。這意味着，`ArrayBlockingQueue` 在創建時就會佔用一定的內存空間，且往往申請的內存比實際所用的內存更大，而`LinkedBlockingQueue` 則是根據元素的增加而逐漸佔用內存空間。

### ArrayBlockingQueue 和 ConcurrentLinkedQueue 有什麼區別？

`ArrayBlockingQueue` 和 `ConcurrentLinkedQueue` 是 Java 併發包中常用的兩種隊列實現，它們都是線程安全的。不過，不過它們之間也存在下面這些區別：

- 底層實現：`ArrayBlockingQueue` 基於數組實現，而 `ConcurrentLinkedQueue` 基於鏈表實現。
- 是否有界：`ArrayBlockingQueue` 是有界隊列，必須在創建時指定容量大小，而 `ConcurrentLinkedQueue` 是無界隊列，可以動態地增加容量。
- 是否阻塞：`ArrayBlockingQueue` 支持阻塞和非阻塞兩種獲取和新增元素的方式（一般只會使用前者）， `ConcurrentLinkedQueue` 是無界的，僅支持非阻塞式獲取和新增元素。

### ArrayBlockingQueue 的實現原理是什麼？

`ArrayBlockingQueue` 的實現原理主要分爲以下幾點（這裏以阻塞式獲取和新增元素爲例介紹）：

- `ArrayBlockingQueue` 內部維護一個定長的數組用於存儲元素。
- 通過使用 `ReentrantLock` 鎖對象對讀寫操作進行同步，即通過鎖機制來實現線程安全。
- 通過 `Condition` 實現線程間的等待和喚醒操作。

這裏再詳細介紹一下線程間的等待和喚醒具體的實現（不需要記具體的方法，面試中回答要點即可）：

- 當隊列已滿時，生產者線程會調用 `notFull.await()` 方法讓生產者進行等待，等待隊列非滿時插入（非滿條件）。
- 當隊列爲空時，消費者線程會調用 `notEmpty.await()`方法讓消費者進行等待，等待隊列非空時消費（非空條件）。
- 當有新的元素被添加時，生產者線程會調用 `notEmpty.signal()`方法喚醒正在等待消費的消費者線程。
- 當隊列中有元素被取出時，消費者線程會調用 `notFull.signal()`方法喚醒正在等待插入元素的生產者線程。

關於 `Condition`接口的補充：

> `Condition`是 JDK1.5 之後纔有的，它具有很好的靈活性，比如可以實現多路通知功能也就是在一個`Lock`對象中可以創建多個`Condition`實例（即對象監視器），**線程對象可以註冊在指定的`Condition`中，從而可以有選擇性的進行線程通知，在調度線程上更加靈活。 在使用`notify()/notifyAll()`方法進行通知時，被通知的線程是由 JVM 選擇的，用`ReentrantLock`類結合`Condition`實例可以實現“選擇性通知”** ，這個功能非常重要，而且是 `Condition` 接口默認提供的。而`synchronized`關鍵字就相當於整個 `Lock` 對象中只有一個`Condition`實例，所有的線程都註冊在它一個身上。如果執行`notifyAll()`方法的話就會通知所有處於等待狀態的線程，這樣會造成很大的效率問題。而`Condition`實例的`signalAll()`方法，只會喚醒註冊在該`Condition`實例中的所有等待線程。

## 參考文獻

- 深入理解 Java 系列 | BlockingQueue 用法詳解：<https://juejin.cn/post/6999798721269465102>
- 深入淺出阻塞隊列 BlockingQueue 及其典型實現 ArrayBlockingQueue：<https://zhuanlan.zhihu.com/p/539619957>
- 併發編程大掃盲：ArrayBlockingQueue 底層原理和實戰：<https://zhuanlan.zhihu.com/p/339662987>
<!-- @include: @article-footer.snippet.md -->

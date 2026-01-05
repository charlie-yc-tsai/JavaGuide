---
title: Java IO 設計模式總結
category: Java
tag:
  - Java IO
  - Java基礎
head:
  - - meta
    - name: keywords
      content: IO 設計模式,裝飾器,適配器,職責鏈,流式處理,FilterInputStream
  - - meta
    - name: description
      content: 結合設計模式理解 Java IO 的類結構與擴展方式，掌握流式處理的典型用法。
---

這篇文章我們簡單來看看我們從 IO 中能夠學習到哪些設計模式的應用。

## 裝飾器模式

**裝飾器（Decorator）模式** 可以在不改變原有對象的情況下拓展其功能。

裝飾器模式通過組合替代繼承來擴展原始類的功能，在一些繼承關係比較複雜的場景（IO 這一場景各種類的繼承關係就比較複雜）更加實用。

對於字節流來說， `FilterInputStream` （對應輸入流）和`FilterOutputStream`（對應輸出流）是裝飾器模式的核心，分別用於增強 `InputStream` 和`OutputStream`子類對象的功能。

我們常見的`BufferedInputStream`(字節緩衝輸入流)、`DataInputStream` 等等都是`FilterInputStream` 的子類，`BufferedOutputStream`（字節緩衝輸出流）、`DataOutputStream`等等都是`FilterOutputStream`的子類。

舉個例子，我們可以通過 `BufferedInputStream`（字節緩衝輸入流）來增強 `FileInputStream` 的功能。

`BufferedInputStream` 構造函數如下：

```java
public BufferedInputStream(InputStream in) {
    this(in, DEFAULT_BUFFER_SIZE);
}

public BufferedInputStream(InputStream in, int size) {
    super(in);
    if (size <= 0) {
        throw new IllegalArgumentException("Buffer size <= 0");
    }
    buf = new byte[size];
}
```

可以看出，`BufferedInputStream` 的構造函數其中的一個參數就是 `InputStream` 。

`BufferedInputStream` 代碼示例：

```java
try (BufferedInputStream bis = new BufferedInputStream(new FileInputStream("input.txt"))) {
    int content;
    long skip = bis.skip(2);
    while ((content = bis.read()) != -1) {
        System.out.print((char) content);
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

這個時候，你可以會想了：**爲啥我們直接不弄一個`BufferedFileInputStream`（字符緩衝文件輸入流）呢？**

```java
BufferedFileInputStream bfis = new BufferedFileInputStream("input.txt");
```

如果 `InputStream`的子類比較少的話，這樣做是沒問題的。不過， `InputStream`的子類實在太多，繼承關係也太複雜了。如果我們爲每一個子類都定製一個對應的緩衝輸入流，那豈不是太麻煩了。

如果你對 IO 流比較熟悉的話，你會發現`ZipInputStream` 和`ZipOutputStream` 還可以分別增強 `BufferedInputStream` 和 `BufferedOutputStream` 的能力。

```java
BufferedInputStream bis = new BufferedInputStream(new FileInputStream(fileName));
ZipInputStream zis = new ZipInputStream(bis);

BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream(fileName));
ZipOutputStream zipOut = new ZipOutputStream(bos);
```

`ZipInputStream` 和`ZipOutputStream` 分別繼承自`InflaterInputStream` 和`DeflaterOutputStream`。

```java
public
class InflaterInputStream extends FilterInputStream {
}

public
class DeflaterOutputStream extends FilterOutputStream {
}

```

這也是裝飾器模式很重要的一個特徵，那就是可以對原始類嵌套使用多個裝飾器。

爲了實現這一效果，裝飾器類需要跟原始類繼承相同的抽象類或者實現相同的接口。上面介紹到的這些 IO 相關的裝飾類和原始類共同的父類是 `InputStream` 和`OutputStream`。

對於字符流來說，`BufferedReader` 可以用來增加 `Reader` （字符輸入流）子類的功能，`BufferedWriter` 可以用來增加 `Writer` （字符輸出流）子類的功能。

```java
BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(new FileOutputStream(fileName), "UTF-8"));
```

IO 流中的裝飾器模式應用的例子實在是太多了，不需要特意記憶，完全沒必要哈！搞清了裝飾器模式的核心之後，你在使用的時候自然就會知道哪些地方運用到了裝飾器模式。

## 適配器模式

**適配器（Adapter Pattern）模式** 主要用於接口互不兼容的類的協調工作，你可以將其聯想到我們日常經常使用的電源適配器。

適配器模式中存在被適配的對象或者類稱爲 **適配者(Adaptee)** ，作用於適配者的對象或者類稱爲**適配器(Adapter)** 。適配器分爲對象適配器和類適配器。類適配器使用繼承關係來實現，對象適配器使用組合關係來實現。

IO 流中的字符流和字節流的接口不同，它們之間可以協調工作就是基於適配器模式來做的，更準確點來說是對象適配器。通過適配器，我們可以將字節流對象適配成一個字符流對象，這樣我們可以直接通過字節流對象來讀取或者寫入字符數據。

`InputStreamReader` 和 `OutputStreamWriter` 就是兩個適配器(Adapter)， 同時，它們兩個也是字節流和字符流之間的橋樑。`InputStreamReader` 使用 `StreamDecoder` （流解碼器）對字節進行解碼，**實現字節流到字符流的轉換，** `OutputStreamWriter` 使用`StreamEncoder`（流編碼器）對字符進行編碼，實現字符流到字節流的轉換。

`InputStream` 和 `OutputStream` 的子類是被適配者， `InputStreamReader` 和 `OutputStreamWriter`是適配器。

```java
// InputStreamReader 是適配器，FileInputStream 是被適配的類
InputStreamReader isr = new InputStreamReader(new FileInputStream(fileName), "UTF-8");
// BufferedReader 增強 InputStreamReader 的功能（裝飾器模式）
BufferedReader bufferedReader = new BufferedReader(isr);
```

`java.io.InputStreamReader` 部分源碼：

```java
public class InputStreamReader extends Reader {
    //用於解碼的對象
    private final StreamDecoder sd;
    public InputStreamReader(InputStream in) {
        super(in);
        try {
            // 獲取 StreamDecoder 對象
            sd = StreamDecoder.forInputStreamReader(in, this, (String)null);
        } catch (UnsupportedEncodingException e) {
            throw new Error(e);
        }
    }
    // 使用 StreamDecoder 對象做具體的讀取工作
    public int read() throws IOException {
        return sd.read();
    }
}
```

`java.io.OutputStreamWriter` 部分源碼：

```java
public class OutputStreamWriter extends Writer {
    // 用於編碼的對象
    private final StreamEncoder se;
    public OutputStreamWriter(OutputStream out) {
        super(out);
        try {
           // 獲取 StreamEncoder 對象
            se = StreamEncoder.forOutputStreamWriter(out, this, (String)null);
        } catch (UnsupportedEncodingException e) {
            throw new Error(e);
        }
    }
    // 使用 StreamEncoder 對象做具體的寫入工作
    public void write(int c) throws IOException {
        se.write(c);
    }
}
```

**適配器模式和裝飾器模式有什麼區別呢？**

**裝飾器模式** 更側重於動態地增強原始類的功能，裝飾器類需要跟原始類繼承相同的抽象類或者實現相同的接口。並且，裝飾器模式支持對原始類嵌套使用多個裝飾器。

**適配器模式** 更側重於讓接口不兼容而不能交互的類可以一起工作，當我們調用適配器對應的方法時，適配器內部會調用適配者類或者和適配類相關的類的方法，這個過程透明的。就比如說 `StreamDecoder` （流解碼器）和`StreamEncoder`（流編碼器）就是分別基於 `InputStream` 和 `OutputStream` 來獲取 `FileChannel`對象並調用對應的 `read` 方法和 `write` 方法進行字節數據的讀取和寫入。

```java
StreamDecoder(InputStream in, Object lock, CharsetDecoder dec) {
    // 省略大部分代碼
    // 根據 InputStream 對象獲取 FileChannel 對象
    ch = getChannel((FileInputStream)in);
}
```

適配器和適配者兩者不需要繼承相同的抽象類或者實現相同的接口。

另外，`FutureTask` 類使用了適配器模式，`Executors` 的內部類 `RunnableAdapter` 實現屬於適配器，用於將 `Runnable` 適配成 `Callable`。

`FutureTask`參數包含 `Runnable` 的一個構造方法：

```java
public FutureTask(Runnable runnable, V result) {
    // 調用 Executors 類的 callable 方法
    this.callable = Executors.callable(runnable, result);
    this.state = NEW;
}
```

`Executors`中對應的方法和適配器：

```java
// 實際調用的是 Executors 的內部類 RunnableAdapter 的構造方法
public static <T> Callable<T> callable(Runnable task, T result) {
    if (task == null)
        throw new NullPointerException();
    return new RunnableAdapter<T>(task, result);
}
// 適配器
static final class RunnableAdapter<T> implements Callable<T> {
    final Runnable task;
    final T result;
    RunnableAdapter(Runnable task, T result) {
        this.task = task;
        this.result = result;
    }
    public T call() {
        task.run();
        return result;
    }
}
```

## 工廠模式

工廠模式用於創建對象，NIO 中大量用到了工廠模式，比如 `Files` 類的 `newInputStream` 方法用於創建 `InputStream` 對象（靜態工廠）、 `Paths` 類的 `get` 方法創建 `Path` 對象（靜態工廠）、`ZipFileSystem` 類（`sun.nio`包下的類，屬於 `java.nio` 相關的一些內部實現）的 `getPath` 的方法創建 `Path` 對象（簡單工廠）。

```java
InputStream is = Files.newInputStream(Paths.get(generatorLogoPath))
```

## 觀察者模式

NIO 中的文件目錄監聽服務使用到了觀察者模式。

NIO 中的文件目錄監聽服務基於 `WatchService` 接口和 `Watchable` 接口。`WatchService` 屬於觀察者，`Watchable` 屬於被觀察者。

`Watchable` 接口定義了一個用於將對象註冊到 `WatchService`（監控服務） 並綁定監聽事件的方法 `register` 。

```java
public interface Path
    extends Comparable<Path>, Iterable<Path>, Watchable{
}

public interface Watchable {
    WatchKey register(WatchService watcher,
                      WatchEvent.Kind<?>[] events,
                      WatchEvent.Modifier... modifiers)
        throws IOException;
}
```

`WatchService` 用於監聽文件目錄的變化，同一個 `WatchService` 對象能夠監聽多個文件目錄。

```java
// 創建 WatchService 對象
WatchService watchService = FileSystems.getDefault().newWatchService();

// 初始化一個被監控文件夾的 Path 類:
Path path = Paths.get("workingDirectory");
// 將這個 path 對象註冊到 WatchService（監控服務） 中去
WatchKey watchKey = path.register(
watchService, StandardWatchEventKinds...);
```

`Path` 類 `register` 方法的第二個參數 `events` （需要監聽的事件）爲可變長參數，也就是說我們可以同時監聽多種事件。

```java
WatchKey register(WatchService watcher,
                  WatchEvent.Kind<?>... events)
    throws IOException;
```

常用的監聽事件有 3 種：

- `StandardWatchEventKinds.ENTRY_CREATE`：文件創建。
- `StandardWatchEventKinds.ENTRY_DELETE` : 文件刪除。
- `StandardWatchEventKinds.ENTRY_MODIFY` : 文件修改。

`register` 方法返回 `WatchKey` 對象，通過`WatchKey` 對象可以獲取事件的具體信息比如文件目錄下是創建、刪除還是修改了文件、創建、刪除或者修改的文件的具體名稱是什麼。

```java
WatchKey key;
while ((key = watchService.take()) != null) {
    for (WatchEvent<?> event : key.pollEvents()) {
      // 可以調用 WatchEvent 對象的方法做一些事情比如輸出事件的具體上下文信息
    }
    key.reset();
}
```

`WatchService` 內部是通過一個 daemon thread（守護線程）採用定期輪詢的方式來檢測文件的變化，簡化後的源碼如下所示。

```java
class PollingWatchService
    extends AbstractWatchService
{
    // 定義一個 daemon thread（守護線程）輪詢檢測文件變化
    private final ScheduledExecutorService scheduledExecutor;

    PollingWatchService() {
        scheduledExecutor = Executors
            .newSingleThreadScheduledExecutor(new ThreadFactory() {
                 @Override
                 public Thread newThread(Runnable r) {
                     Thread t = new Thread(r);
                     t.setDaemon(true);
                     return t;
                 }});
    }

  void enable(Set<? extends WatchEvent.Kind<?>> events, long period) {
    synchronized (this) {
      // 更新監聽事件
      this.events = events;

        // 開啓定期輪詢
      Runnable thunk = new Runnable() { public void run() { poll(); }};
      this.poller = scheduledExecutor
        .scheduleAtFixedRate(thunk, period, period, TimeUnit.SECONDS);
    }
  }
}
```

## 參考

- Patterns in Java APIs：<http://cecs.wright.edu/~tkprasad/courses/ceg860/paper/node26.html>
- 裝飾器模式：通過剖析 Java IO 類庫源碼學習裝飾器模式：<https://time.geekbang.org/column/article/204845>
- sun.nio 包是什麼，是 java 代碼麼？ - RednaxelaFX <https://www.zhihu.com/question/29237781/answer/43653953>

<!-- @include: @article-footer.snippet.md -->
